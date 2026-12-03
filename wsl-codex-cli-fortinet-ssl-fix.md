# Windows 下透過 AI CLI 跨界操作 WSL 與解決 Fortinet 憑證連線問題筆記

## 1. Windows 端啟動 AI CLI 操作 WSL 的可行性

### 核心結論
* **無法自動穿透**：在 Windows（PowerShell / CMD）直接啟動的原生版 Codex CLI 或 GitHub Copilot CLI，其底層 Shell 執行器為 Windows 環境，無法自動將指令轉譯並投遞進 WSL。
* **變通解法（可行）**：可透過 Windows 內建的 `wsl` 指令橋樑，讓 Windows 端的 AI CLI 將指令送入 WSL 執行（適合用於**「Windows 網路正常、但 WSL 網路異常」**的急救情境）。

### 實務操作方式
1. **指令前綴要求**：在 Windows 啟動 Codex CLI 後，於對話中明確指示加上 `wsl` 前綴：
   * *Prompt 範例*：「幫我在 **wsl** 裡執行 `npm run build`，路徑在 `/home/user/project`」
   * *AI 產生指令*：`wsl cd /home/user/project && npm run build`
2. **路徑與環境注意事項**：
   * 建議在 Windows 啟動 CLI 前，先將工作目錄切換至掛載路徑（如 `cd \\wsl.localhost\Ubuntu\home\帳號\專案`），避免 AI 讀不懂 Linux 原生路徑而報錯。
   * 注意跨系統修改檔案時，可能產生 Windows `CRLF` 與 Linux `LF` 換行符號衝突的問題。

---

## 2. 疑難排解：為什麼 Copilot CLI 在 WSL 正常，Codex CLI 卻連不上？

### 問題根源：企業防火牆（Fortinet）與 SSL 深層檢查
* 企業網路的 Fortinet (FortiGate) 設備通常會開啟 **SSL/TLS Deep Inspection（中間人憑證攔截）**，使用公司自簽的私有憑證重新加密流量。
* Windows 系統通常已由 IT 預裝公司憑證，但 **WSL 內部的 Linux 預設沒有此憑證**，導致連線被視為不安全而阻斷。

### 兩大 CLI 底層架構差異（為何設定方式不同）

| 工具名稱 | 底層技術架構 | 憑證讀取機制 | 排除方式 |
| :--- | :--- | :--- | :--- |
| **GitHub Copilot CLI** | Node.js | 讀取環境變數 `NODE_EXTRA_CA_CERTS` | 只要下載憑證並設定 Node 環境變數即可放行。 |
| **Codex CLI** | **Rust** (`reqwest`) | **忽略 Node 環境變數**，直接讀取作業系統底層憑證庫（OS Trust Store） | 必須將憑證正式註冊進 Linux 系統的根憑證庫中。 |

---

## 3. 根治方案：在 WSL 內導入 Fortinet 憑證（適用 Codex CLI）

### 步驟一：從 Windows 匯出公司的 Fortinet 憑證
1. 在 Windows 搜尋並開啟 **「管理電腦憑證」**（執行 `certlm.msc`）。
2. 前往 `受信任的根憑證授權單位` > `憑證`，找到公司的 Fortinet 相關憑證。
3. 右鍵點擊憑證 > `所有工作` > `匯出`。
4. 格式選擇 **Base-64 加密 X.509 (.CER)**，存檔命名為 `fortinet.crt`。
5. 將 `fortinet.crt` 複製到 WSL 內部目錄（例如 `/home/<你的帳號>/fortinet.crt`）。

### 步驟二：將憑證註冊至 WSL (Ubuntu) 系統信任庫
打開 WSL 終端機，依序執行以下指令：

```bash
# 1. 將憑證複製到 Linux 系統憑證目錄
sudo cp /home/<你的帳號>/fortinet.crt /usr/local/share/ca-certificates/fortinet.crt

# 2. 更新系統憑證信任庫（成功會顯示 1 added）
sudo update-ca-certificates
```

### 步驟三：設定 OpenSSL 環境變數（確保 Rust 核心正確讀取）
編輯 WSL 內的 `~/.bashrc` 或 `~/.zshrc`，在檔案最底部加入以下兩行設定：

```bash
export SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
export SSL_CERT_DIR=/etc/ssl/certs
```

儲存檔案後，執行以下命令使設定生效，即可在 WSL 內正常啟動 `codex`：

```bash
source ~/.bashrc
```

---

## 💡 補充：WSL2 網路與 VPN 衝突通用解法（Mirrored Mode）
若遇到開啟公司 VPN 後 WSL 整體斷網，可在 Windows 的 `C:\Users\<你的使用者名稱>\.wslconfig` 加入以下設定（若無檔案請自行建立）：

```ini
[wsl2]
networkingMode=mirrored
dnsTunneling=true
firewall=true
autoProxy=true
```
存檔後在 Windows PowerShell 執行 `wsl --shutdown` 重啟 WSL 即可。
