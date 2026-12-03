# MariaDB 雙連接埠（3308 與 3306）內網測試環境建置與排錯實戰紀錄

## 1. 測試需求與環境背景
* **測試目的**：驗證報表軟體能否透過預設埠（`3306`）與非預設埠（`3308`）正常連線 MariaDB 並執行 `SELECT` 查詢。
* **網路環境**：報表軟體主機與 MariaDB VM 位於**不同區網（VLAN / Subnet），但皆在公司內網中**。
* **虛擬化平台與 OS**：Nutanix + Windows Server 2025 Standard。
* **安全管控需求**：
  * `3308`（預設服務埠）：不特別限制來源，開放內網一般測試連線。
  * `3306`（對外轉發埠）：僅限特定的網段（如 `10.0.5.0/24`）與特定來源 IP（Origin）白名單連線存取。

---

## 2. Nutanix VM 建議規格 (Windows Server)
* **CPU**：2 vCPU
* **記憶體 (RAM)**：4 GB
* **硬碟 (vDisk)**：40 GB ~ 50 GB（精簡配置 Thin Provision 即可）
* **網路介面 (NIC)**：掛載至目標內網 VLAN（Subnet，例如 `10.0.xx.xx`）

---

## 3. 架構設計原理
由於單一 MariaDB 實例原生的 `port` 參數一次只能綁定一個埠號，採用以下架構實現「單一資料庫同時支援雙 Port 且差異化控管」：
1. **MariaDB 本體**直接運行在非預設的 **`3308`** 埠。
2. 利用 **Windows 內建 Port Proxy（連接埠轉發）**，將進入本機 `3306` 的流量無縫轉發給 `127.0.0.1:3308`。
3. 透過 **Windows 防火牆（PowerShell）**針對 `3306` 設定特定網段與 IP 白名單。

---

## 4. 完整建置步驟

### 步驟一：MariaDB 資料庫連接埠設定 (`3308`)
1. 修改 MariaDB 設定檔（`my.ini`），將連接埠設為 `port=3308`，並確認 `bind-address=0.0.0.0`。
2. 重新啟動 MariaDB 服務。

### 步驟二：設定 Windows Port Proxy（將 `3306` 轉發至 `3308`）
以「系統管理員身分」開啟 Windows CMD 或 PowerShell，執行以下指令：

```cmd
netsh interface portproxy add v4tov4 listenport=3306 listenaddress=0.0.0.0 connectport=3308 connectaddress=127.0.0.1
```

* **參數說明**：
  * `listenaddress=0.0.0.0`：監聽本機所有網卡 IPv4 位址（包含 `10.0.xx.xx`），未來 VM 若更換內網 IP 亦無需修改此規則。
  * `connectaddress=127.0.0.1`：透過本機內部迴路（Loopback）直接轉交給本機 `3308` 埠，速度最快且不受外部 IP 異動影響。
* **常用維護指令（備查）**：
  * 檢視現有轉發規則：`netsh interface portproxy show all`
  * 刪除該轉發規則：`netsh interface portproxy delete v4tov4 listenport=3306 listenaddress=0.0.0.0`

### 步驟三：Windows Server 2025 防火牆設定（僅需控管 `3306`）
以「系統管理員身分」開啟 **PowerShell**，依序進行「先全開測試 → 再收斂白名單」：

#### 1. 階段一：先全部開放 `3306` 進行連通測試
```powershell
New-NetFirewallRule -DisplayName "MariaDB_3306_Restricted" -Direction Inbound -Protocol TCP -LocalPort 3306 -Action Allow
```

#### 2. 階段二：確認測試無誤後，收斂為「網段 + 特定 IP」白名單
* *(註：Windows 防火牆原生不支援直接填寫 Hostname，為避免 Infra 日後異動 Client IP，建議直接放行該主機所在的 `/24` 子網段，並可同時並列特定單一 IP。)*

```powershell
Set-NetFirewallRule -DisplayName "MariaDB_3306_Restricted" -RemoteAddress "10.0.5.0/24","10.0.5.50"
```

#### 3. 防火牆規則查詢與復原指令（備查）
* **確認目前白名單清單**：
  ```powershell
  (Get-NetFirewallRule -DisplayName "MariaDB_3306_Restricted" | Get-NetFirewallAddressFilter).RemoteAddress
  ```
* **若需暫時改回全開測試**：
  ```powershell
  Set-NetFirewallRule -DisplayName "MariaDB_3306_Restricted" -RemoteAddress "Any"
  ```

---

## 5. 【經典實戰排錯】Port Proxy 轉發導致 `Access denied for user 'xxx'@'localhost'`

### 狀況描述
* 網路層測試（`Test-NetConnection`）`3306` 與 `3308` 皆已通暢（`True`）。
* 從外部 PC（如 HeidiSQL）直接連 `3308` 正常，但報表系統連 `3306` 時卻出現錯誤：
  `Access denied for user 'umeat_query'@'localhost' (using password: YES)`
* 若直接執行 `GRANT`，會出現：`Can't find any matching row in the user table`。

### 根本原因分析
1. **MariaDB 的帳號識別機制**：在 MariaDB 中，「帳號名稱 + 連線來源（`User@Host`）」合起來才是一個獨立帳號。因此 `'umeat_query'@'%'` 與 `'umeat_query'@'localhost'` 被視為**兩個完全不同的帳號**。
2. **本機轉發的來源轉換**：外部流量連入 `3306` 後，經由 Windows `netsh`（`127.0.0.1`）轉發給本機 `3308`。MariaDB 收到封包時，會判定連線來自**本機內部（`localhost`）**，且 `localhost` 的比對優先順序高於 `%`。
3. **建置順序限制**：MariaDB 必須先透過 `CREATE USER` 建立對應的 `Host` 帳號，才能執行 `GRANT` 授權。

### 解決方法：補建 `localhost` 與 `127.0.0.1` 帳號分身
在 MariaDB 執行以下 SQL（同時建立 `localhost` 與 `127.0.0.1` 以相容是否開啟 `skip-name-resolve` 的設定）：

```sql
-- 1. 建立允許本機連線的帳號分身（密碼需與遠端帳號一致）
CREATE USER IF NOT EXISTS 'umeat_query'@'localhost' IDENTIFIED BY '您的密碼';
CREATE USER IF NOT EXISTS 'umeat_query'@'127.0.0.1' IDENTIFIED BY '您的密碼';

-- 2. 賦予目標資料庫的 SELECT 權限
GRANT SELECT ON umeat.* TO 'umeat_query'@'localhost';
GRANT SELECT ON umeat.* TO 'umeat_query'@'127.0.0.1';

-- 3. 重新載入權限使其立即生效
FLUSH PRIVILEGES;
```

* **驗證帳號是否建立成功**：
  ```sql
  SELECT User, Host FROM mysql.user WHERE User = 'umeat_query';
  -- 正常應同時看到 %、localhost、127.0.0.1 三筆資料
  ```

---

## 6. 帳號擴充授權（查詢其他資料庫或資料表）
由於帳號在系統中有三個來源分身（`'%'`、`localhost`、`127.0.0.1`），為確保 `3308`（直接連線）與 `3306`（本機轉發）權限一致，**新增查詢權限時需對三個分身同步授權**：

* **情況 A：開放查詢「另一個資料庫」的所有資料表（例如 `hr_db`）**
  ```sql
  GRANT SELECT ON hr_db.* TO 'umeat_query'@'%';
  GRANT SELECT ON hr_db.* TO 'umeat_query'@'localhost';
  GRANT SELECT ON hr_db.* TO 'umeat_query'@'127.0.0.1';
  FLUSH PRIVILEGES;
  ```

* **情況 B：只開放查詢「特定幾張資料表」（例如 `sales_db.orders`）**
  ```sql
  GRANT SELECT ON sales_db.orders TO 'umeat_query'@'%';
  GRANT SELECT ON sales_db.orders TO 'umeat_query'@'localhost';
  GRANT SELECT ON sales_db.orders TO 'umeat_query'@'127.0.0.1';
  FLUSH PRIVILEGES;
  ```

* **情況 C：開放查詢「整台伺服器所有資料庫」的所有資料表**
  ```sql
  GRANT SELECT ON *.* TO 'umeat_query'@'%';
  GRANT SELECT ON *.* TO 'umeat_query'@'localhost';
  GRANT SELECT ON *.* TO 'umeat_query'@'127.0.0.1';
  FLUSH PRIVILEGES;
  ```

* **查詢目前帳號擁有的所有權限（驗證指令）**：
  ```sql
  SHOW GRANTS FOR 'umeat_query'@'localhost';
  SHOW GRANTS FOR 'umeat_query'@'%';
  ```

---

## 7. 連線測試與跨網段排查檢核表
* **Client 端連通性測試指令（PowerShell）**：
  ```powershell
  Test-NetConnection -ComputerName 10.0.xx.xx -Port 3306
  Test-NetConnection -ComputerName 10.0.xx.xx -Port 3308
  ```
* **跨網段網路層確認**：若本機 Windows 防火牆已開，但跨網段 Client 端測試仍為 `False`，請確認：
  1. **企業硬體防火牆（如 FortiGate / Palo Alto）**：跨 VLAN 策略已允許「白名單來源 → `10.0.xx.xx:3306`」。
  2. **Nutanix Flow（若環境有啟用微隔離）**：Prism Central 安全策略已放行該來源的 `TCP 3306` 流量。

---

## 8. 報表系統改用 `3308` 後，逐步取消 `3306` 轉送

報表系統管理者將 ODBC 連接埠由 `3306` 改為 `3308` 後，原有 `3306` 與 `3308` 都可連線時，**報表查詢正常仍不足以證明報表已走 `3308`**。應先做可回復的驗證，再移除舊設定。以下指令在 MariaDB VM 上以系統管理員身分執行；Client 連線測試則在報表系統主機執行。

### 1. 確認 Windows 防火牆仍啟用

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

此處要停用的是 **`3306` 的放行規則**，不是整台 Windows 防火牆。若先前關閉的是整個防火牆設定檔，須先恢復原本啟用的設定檔，並重新確認 `3308` 連線與報表查詢；在整台防火牆關閉時查詢成功，無法驗證停用 `3306` 規則後的連線狀況。

### 2. 暫停 `3306` 放行規則並驗證報表

先記錄既有白名單，供必要時恢復：

```powershell
(Get-NetFirewallRule -DisplayName "MariaDB_3306_Restricted" | Get-NetFirewallAddressFilter).RemoteAddress
Disable-NetFirewallRule -DisplayName "MariaDB_3306_Restricted"
```

在**報表系統主機**測試（將範例 IP 換成 MariaDB VM 的實際 IP）：

```powershell
Test-NetConnection -ComputerName 10.0.xx.xx -Port 3306
Test-NetConnection -ComputerName 10.0.xx.xx -Port 3308
```

預期 `3306` 的 `TcpTestSucceeded` 為 `False`，`3308` 為 `True`。接著確認 ODBC 設定為 `3308`，**重新建立報表連線並執行實際查詢**；既有連線或連線池可能讓原本開著的報表繼續運作，不能單憑既有畫面判定切換成功。若 `3306` 仍可連線，須檢查是否有其他防火牆放行規則；若報表查詢失敗，立即恢復原規則：

```powershell
Enable-NetFirewallRule -DisplayName "MariaDB_3306_Restricted"
```

### 3. 驗證成功後移除舊規則與轉送

```powershell
Remove-NetFirewallRule -DisplayName "MariaDB_3306_Restricted"
netsh interface portproxy delete v4tov4 listenport=3306 listenaddress=0.0.0.0
```

確認規則與轉送已移除：

```powershell
Get-NetFirewallRule -DisplayName "MariaDB_3306_Restricted" -ErrorAction SilentlyContinue
netsh interface portproxy show all
```

第一個指令應無輸出；第二個指令不應再有 `0.0.0.0:3306` → `127.0.0.1:3308`。最後從報表系統主機確認 `3308` 可連線、`3306` 無法連線，並再次執行報表查詢。

### 4. 若移除後必須恢復 `3306`

```powershell
netsh interface portproxy add v4tov4 listenport=3306 listenaddress=0.0.0.0 connectport=3308 connectaddress=127.0.0.1
New-NetFirewallRule -DisplayName "MariaDB_3306_Restricted" -Direction Inbound -Protocol TCP -LocalPort 3306 -RemoteAddress "10.0.5.0/24","10.0.5.50" -Action Allow
```

`-RemoteAddress` 請改為步驟 2 記錄的實際白名單。原本為 Port Proxy 建立的 MariaDB `localhost`／`127.0.0.1` 帳號與權限不會因移除轉送而自動刪除；是否清理須另行確認其他用途。
