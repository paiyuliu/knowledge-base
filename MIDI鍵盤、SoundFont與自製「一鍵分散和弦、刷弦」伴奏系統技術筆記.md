# MIDI 鍵盤、SoundFont 與自製「一鍵分散和弦 / 刷弦」伴奏系統技術筆記

## 1. MuseScore 連接 MIDI 鍵盤與使用 SoundFont

### 連接與設定步驟（以 MuseScore 4 為例）
1. **硬體連接順序**：務必**先將 MIDI 鍵盤接上電腦並確認系統抓到裝置**，再開啟 MuseScore（若先開軟體才插線，軟體通常偵測不到，需重開）。
2. **設定 MIDI 輸入**：
   - 路徑：`編輯 (Edit)` > `偏好設定 (Preferences)` > `I/O（輸入/輸出）`（macOS 為 `MuseScore` > `Settings`）。
   - 在 **MIDI 輸入** 欄位勾選對應的 MIDI 鍵盤裝置。
3. **開啟即時監聽發聲**：
   - MuseScore **必須開啟或建立一份樂譜**才能發聲（音色綁定在樂譜軌道上，無法在完全無樂譜的狀態下發聲）。
   - 確認上方工具列的 **喇叭圖示（輸入音符時播放聲音）** 處於亮起狀態。
   - 不需開啟 `N（音符輸入模式）`，只要用滑鼠點選任一樂器的五線譜（出現藍色選取框），彈奏 MIDI 鍵盤即可即時發聲。
   - **變通做法**：可建立一份空白鋼琴譜存於桌面（如 `SoundFont測試.mscz`），日後雙擊開啟即可直接試音色。
4. **載入與切換 SoundFont (`.sf2` / `.sf3`)**：
   - 將 `.sf2` / `.sf3` 放入 `偏好設定` > `資料夾 (Folders)` 指定的 SoundFonts 目錄中（或直接雙擊音色檔匯入）。
   - 按 `F10` 開啟 **混音器 (Mixer)**，將對應軌道的 **音源 (Sound)** 切換為 `SoundFonts` 並選擇目標樂器。
5. **低延遲優化**：
   - 在 `偏好設定` > `I/O` 中將 Audio API 設為低延遲驅動（Windows 建議 **WASAPI** 或 **ASIO**），並調小 Buffer size（如 `256` 或 `512`）。

---

## 2. 免開樂譜：使用 FluidSynth CLI 直接掛載 SoundFont 彈奏

若不想開啟肥大的製譜軟體，可直接將 **FluidSynth** 作為獨立輕量音源引擎（Sound Engine）。

### 下載與環境建置（Windows 免安裝版）
- **下載來源**：[FluidSynth GitHub Releases](https://github.com)（下載對應架構的 `.zip` 壓縮檔，如 `fluidsynth-v2.6.4-win10-x64-cpp11.zip`）。
- **免安裝配置**：解壓縮至自訂工具目錄（如 `D:\Tools\fluidsynth\`），將其 `bin` 資料夾加入系統 `PATH` 環境變數即可在任意終端機呼叫。

### 常用啟動與互動指令
1. **啟動單一 SoundFont（對齊 Windows 48000Hz 取樣率）**：
   ```powershell
   fluidsynth -a wasapi -m winmidi -r 48000 -g 1.0 "SGM-V2.01.sf2"
   ```
   *(註：啟動時若出現 `No preset found on channel 9 [bank=128 prog=0]` 為正常現象，代表該純樂器音色庫未包含第 10 軌鼓組，不影響彈奏。)*

2. **同時掛載多個 SoundFont**：
   ```powershell
   fluidsynth -a wasapi -m winmidi -r 48000 -g 1.0 "GeneralUser GS v1.471.sf2" "Nylon_and_Steeel_Guitars-4U-v2.sf2" "SGM-V2.01.sf2"
   ```
   *(依載入順序編號為 1、2、3，預設套用最後載入的音色庫。)*

3. **互動模式 (`>`) 常用指令**：
   - `inst 1`：列出編號 1 SoundFont 內建的所有 `Bank-Prog` 樂器清單。
   - `prog 0 24`：將第 1 軌（Channel 0）切換為 GM 編號 `24`（尼龍吉他）。
   - `select 0 2 0 24`：跨音色庫切換（格式：`select 頻道 SoundFont編號 Bank 音色編號`）。
   - `gain 1.5`：即時調整總輸出音量。
   - `quit`：結束程式。

---

## 3. 跨平台支援對照表（Windows / macOS / Linux）

MuseScore（Linux 提供 AppImage）與 FluidSynth 皆為原生跨平台開源軟體，`.sf2` 與伴奏邏輯可無痛共用，僅底層驅動與虛擬 MIDI 機制不同：

| 項目 | Windows | macOS | Linux (Ubuntu/Debian/Arch) |
| :--- | :--- | :--- | :--- |
| **FluidSynth 音訊驅動 (`-a`)** | `-a wasapi` 或 `-a dsound` | `-a coreaudio` | `-a pipewire` 或 `-a pulseaudio` |
| **FluidSynth MIDI 驅動 (`-m`)** | `-m winmidi` | `-m coremidi` | `-m alsa_seq` |
| **程式間虛擬 MIDI 導線** | 需安裝免費工具 **[loopMIDI](https://tobias-erichsen.de)** | **系統原生內建**（音訊 MIDI 設定 > 啟用 `IAC 驅動程式`） | **系統原生內建**（ALSA / `aconnect` 串接埠號） |

---

## 4. 單純播放 `.mxl` (MusicXML) 樂譜檔案

- **FluidSynth 本身不直接支援 `.mxl`**（僅支援 `.mid`），但可透過輕量轉換串接播放：
  1. **MuseScore CLI 無頭模式轉 MIDI + FluidSynth 播放（`.bat` 拖曳腳本）**：
     ```bat
     @echo off
     "C:\Path\To\MuseScore4.exe" -o "temp.mid" "%~1"
     fluidsynth -a wasapi -r 48000 -g 1.0 "SGM-V2.01.sf2" "temp.mid"
     ```
  2. **純程式化轉換**：使用 Python `music21` 或輕量 C++/CLI 引擎 **Verovio**（`verovio -t midi song.mxl`）將 `.mxl` 轉為 `.mid`（可順便於轉換時執行移調或靜音特定軌道），再交由 FluidSynth 播放。

---

## 5. 自製「一鍵分散和弦 / 經典刷弦」伴奏系統架構

### 核心訊號流與應用場景
```text
[實體 MIDI 鍵盤] ──(單鍵 Note On)──▶ [自製伴奏邏輯程式] ──(和弦序列)──▶ [虛擬 MIDI 埠] ──▶ [本機 FluidSynth]
```
- **搭配 MuseScore 練習**：MuseScore 播放背景伴奏（將想練的軌道 Mute），自製程式負責即時和弦或旋律發聲（Windows WASAPI 共享模式下兩者可同時發聲）。
- **純自彈自唱模式（一指神功）**：左手按單鍵觸發「Latch 自動循環分散和弦或刷弦」，右手可彈主旋律或專心唱歌；搭配一鍵升降 Key（Transpose）功能即可隨時配合音域。

### 吉他分散和弦與刷弦（Strumming）擬真關鍵演算法
1. **BPM 精準時間換算**：
   - 四分音符（1 拍）\(= \frac{60,000}{\text{BPM}}\text{ ms}\)
   - 八分音符（分散和弦 / 基本刷弦格）\(= \frac{30,000}{\text{BPM}}\text{ ms}\)
   - 十六分音符（切分節奏）\(= \frac{15,000}{\text{BPM}}\text{ ms}\)
2. **弦與弦的微小時間差（Strum Delay）**：
   - 避免所有音符同一毫秒發聲（會像風琴）。慢歌刷弦每弦間隔 **`15ms ~ 30ms`**，快歌間隔 **`5ms ~ 12ms`**。
   - **下刷（↓）**：音高 **由低到高** 依序觸發（第 6 弦 → 第 1 弦）。
   - **上刷（↑）**：音高 **由高到低** 依序觸發（僅刷高音 3～4 根弦）。
3. **力道曲線（Velocity）與真實把位（Voicing）**：
   - 下刷力道重（根音 `95~110` 往高音遞減），上刷力道輕（`65~80`）以營造律動感（Groove）。
   - 採用真實吉他開放把位音高陣列（如 C 和弦 `[48, 52, 55, 60, 64]`），而非鋼琴密集三和弦。
   - 分散和弦撥響時不立即關閉前一個音，讓各弦自然疊加共鳴，直到換和弦才統一消音。

### 小節中間「隨時換和弦」的實作機制
- **模式 A（即時重頭開始 / Hard Re-trigger，適合自彈自唱）**：
  - 偵測到新和弦 `Note On` 的瞬間，立刻對舊和弦正在發聲的音符送出 `note_off`，將節奏步進計數器（Step Index）**歸零**，0 延遲從新和弦的第 1 拍（根音或重刷）重新開始（同時可作為與 MuseScore 同步對拍的校正點）。
- **模式 B（無縫接軌律動 / Seamless Groove）**：
  - 背景 BPM 計時器不歸零，僅對舊和弦送出 `note_off` 並替換當前和弦資料，接續執行當前拍點的刷弦方向或撥弦動作。
- **消音細節**：使用陣列/集合（Active Notes Set）精準追蹤並針對已發聲音符送出 `note_off`，避免使用全域 `All Notes Off (CC 123)` 導致 SoundFont 殘響被硬切斷；可額外配置一顆專屬「休止符 / 消音鍵（Mute Key）」應對副歌前的全場靜止拍。

---

## 6. Web Application 整合方案（零後端直連本機 FluidSynth）

若想以網頁介面（HTML/JS）提供視覺化鍵盤、和弦顯示、節拍器燈號與滑桿調參，同時保留本機大型 `.sf2` 音色庫的高音質：

- **推薦架構（Web MIDI API + 本機 FluidSynth）**：
  ```text
  [實體 MIDI 鍵盤] ──(Web MIDI In)──▶ [Chrome/Edge 網頁] ──(Web MIDI Out)──▶ [loopMIDI] ──▶ [本機 FluidSynth]
  ```
- **技術優勢**：
  1. **無需後端伺服器**：Chrome 與 Edge 原生支援 `navigator.requestMIDIAccess()`，純前端靜態網頁即可直接讀寫本機 MIDI 裝置與虛擬埠。
  2. **零載入負擔**：247MB 的 `SGM-V2.01.sf2` 由本機 C 語言編譯的 `fluidsynth.exe` 載入，不佔用瀏覽器記憶體，延遲極低（相比之下 `js-synthesizer` WASM 方案載入大型音色庫較吃記憶體）。
- **開發注意事項**：Web MIDI API 基於瀏覽器安全規範，需透過本機 HTTP Server（如 `http://localhost`）開啟網頁以取得 MIDI 裝置授權（直接雙擊 `file://` 開啟會被阻擋）。
