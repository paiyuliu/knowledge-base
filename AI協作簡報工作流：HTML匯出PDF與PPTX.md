# AI 協作簡報工作流：HTML 播放、匯出 PDF 與轉原生 PPTX 筆記

## 1. 簡報工作流策略總覽

在與 AI Agent 協作製作簡報（特別是包含 **2 列 × 3 欄網格卡片** 等複雜版面）時，不同交付目標對應的最佳工作流如下：

| 交付情境 / 需求 | 推薦工作流 | 核心優勢與注意事項 |
| :--- | :--- | :--- |
| **自己投影報告**（現場有瀏覽器） | **純單檔 HTML 簡報** | 支援互動特效、CSS Grid 排版最自由、按 `F11` 即可播放；需注意離線資源與螢幕自適應縮放。 |
| **靜態分享 / 留存歸檔**（不需改字） | **HTML 編輯 → 匯出 PDF** | 100% 所見即所得、絕對不跑版；需在 CSS 設定 `@media print` 強制分頁與保留背景色。 |
| **必須交付可編輯 `.pptx`**（給他人用 PPT 修改） | **HTML → DOM 測量轉 PPTX 工具**（或 Pandoc + `python-pptx`） | 透過無頭瀏覽器測量 DOM 座標與樣式，呼叫底層引擎重建原生文字框與形狀（非整頁死圖）。 |

---

## 2. HTML 簡報直接播放與匯出 PDF 黃金工作流

### 為什麼「HTML → PDF / 瀏覽器播放」最推薦？
1. **排版自由度最高**：現代 LLM 極度擅長 HTML/CSS，用 CSS Grid（`grid-template-columns: repeat(3, 1fr)`）可精準控制 2×3 卡片對齊、圓角、陰影與內部清單，無需計算英吋座標。
2. **局部修改最省力**：每頁對應一個 `<section class="slide">`，修改特定頁面時只需調整該區塊，不影響其他投影片。
3. **兼顧現場播放與 PDF 備案**：同一份 HTML 檔平時可用瀏覽器播放，需要交付檔案時一鍵列印成無邊界 16:9 PDF。

### 現場報告防呆 3 原則
* **離線自包含（Portable）**：避免依賴外部 CDN（如 Tailwind CDN、Google Fonts），所有 CSS/JS 直接寫在單一 `.html` 內或放於本機資料夾，確保無網路會議室也能正常顯示。
* **螢幕自適應縮放（Auto-Scale）**：加入 JS 依視窗比例自動縮放 `1280×720` 畫布，並綁定方向鍵（`←` / `→`）、空白鍵、PageUp / PageDown（相容簡報筆）。
* **列印樣式鎖定（`@media print`）**：鎖定 `@page { size: 1280px 720px; margin: 0; }` 並開啟 `print-color-adjust: exact`，避免轉 PDF 時背景色消失或分頁切斷。

### 自包含 HTML 簡報基礎範本（支援 2×3 網格 + 簡報筆 + 匯出 PDF）

```html
<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: #111; overflow: hidden; font-family: "Microsoft JhengHei", sans-serif; }

  /* 16:9 畫布基準 */
  .slide {
    width: 1280px; height: 720px; background: #fff; padding: 48px;
    position: absolute; top: 50%; left: 50%;
    transform-origin: center center;
    display: none; flex-direction: column;
  }
  .slide.active { display: flex; }

  /* 2列 x 3欄 網格元件 */
  .grid-2x3 {
    display: grid; grid-template-columns: repeat(3, 1fr); grid-template-rows: repeat(2, 1fr);
    gap: 20px; flex: 1; margin-top: 24px;
  }
  .card { border: 1px solid #e2e8f0; border-radius: 12px; padding: 20px; background: #f8fafc; }

  /* 列印 / 匯出 PDF 專用樣式（瀏覽器列印記得勾選「背景圖形」、邊界設為「無」） */
  @media print {
    @page { size: 1280px 720px; margin: 0; }
    body { background: #fff; overflow: visible; }
    .slide {
      display: flex !important; position: relative; top: auto; left: auto;
      transform: none !important; page-break-after: always;
      -webkit-print-color-adjust: exact; print-color-adjust: exact;
    }
  }
</style>
</head>
<body>

  <!-- 第 1 頁 -->
  <section class="slide active">
    <h1>簡報主標題</h1>
    <p>副標題或報告人資訊</p>
  </section>

  <!-- 第 2 頁：2x3 卡片 -->
  <section class="slide">
    <h2>重點架構（2 列 × 3 欄）</h2>
    <div class="grid-2x3">
      <div class="card"><h3>卡片 1</h3><p>說明內容</p></div>
      <div class="card"><h3>卡片 2</h3><p>說明內容</p></div>
      <div class="card"><h3>卡片 3</h3><p>說明內容</p></div>
      <div class="card"><h3>卡片 4</h3><p>說明內容</p></div>
      <div class="card"><h3>卡片 5</h3><p>說明內容</p></div>
      <div class="card"><h3>卡片 6</h3><p>說明內容</p></div>
    </div>
  </section>

<script>
  const slides = document.querySelectorAll('.slide');
  let current = 0;

  function showSlide(n) {
    slides[current].classList.remove('active');
    current = (n + slides.length) % slides.length;
    slides[current].classList.add('active');
  }

  // 自動依螢幕解析度等比例縮放
  function resize() {
    const scale = Math.min(window.innerWidth / 1280, window.innerHeight / 720);
    slides.forEach(s => s.style.transform = `translate(-50%, -50%) scale(${scale})`);
  }
  window.addEventListener('resize', resize);
  resize();

  // 支援方向鍵、空白鍵與一般簡報筆翻頁
  document.addEventListener('keydown', e => {
    if (['ArrowRight', ' ', 'PageDown'].includes(e.key)) showSlide(current + 1);
    if (['ArrowLeft', 'PageUp'].includes(e.key)) showSlide(current - 1);
  });
</script>
</body>
</html>
```

### CLI 自動轉 PDF 指令（Marp CLI 範例）
```bash
npx @marp-team/marp-cli slide.md --pdf --allow-local-files -o output.pdf
```

---

## 3. HTML 轉「原生可編輯 PPTX」生態系

若最終必須交付可編輯的 `.pptx`，現代轉換工具不再只是「整頁截圖貼上」，而是採用 **DOM 測量技術**：

> **核心運作原理**：透過無頭瀏覽器（Headless Browser）實際渲染 HTML → 讀取每個 DOM 元素的座標（`getBoundingClientRect`）與計算樣式（`getComputedStyle`） → 底層呼叫 `PptxGenJS` 或 `python-pptx` 重建為 PowerPoint 原生的文字方塊、圓角矩形、表格與 SVG。

### 主流開源工具與 AI Agent 技能

1. **瀏覽器 DOM 測量轉換工具**
   * **[dom-to-pptx](https://github.com)**（Node.js / 瀏覽器 / CLI）：支援將文字、圓角矩形、漸層、表格、SVG 向量圖轉為 PPTX 原生可編輯物件，並支援講者備忘稿（`data-pptx-notes`）與 CLI 無頭匯出（`npx dom-to-pptx-exporter slides.html -o out.pptx`）。
   * **[html-to-pptx](https://pypi.org)**（Python）：基於瀏覽器 DOM 測量，將 HTML 投影片轉為可編輯 `.pptx`，適合 Python 工作流。
   * **[html2pptx](https://github.com)**（Node.js / CLI）：計算 Flexbox/Grid 位置並透過 `PptxGenJS` 輸出原生簡報。
2. **AI Agent 專屬 Skill**
   * **[Microsoft Research Studio - html2pptx Skill](https://mcpservers.org)**：微軟開源 Agent Skill，將渲染後的 HTML 走訪 DOM 節點並轉出具備可編輯文字與圖形的 `.pptx`。
   * **dom-to-pptx-skills**：可安裝至 AI Coding Agent（`npx dom-to-pptx skills`），讓 Agent 寫完 HTML 後直接轉檔。

### HTML 轉 PPTX 避坑規範（給 AI 寫 HTML 時的限制）
* **預留文字呼吸空間**：瀏覽器與 PowerPoint 的字體渲染行高（Line-height）略有差異，卡片內部建議保留 **10%～15% 留白**，避免轉檔後最後一行文字意外換行或溢出邊框。
* **避免不支援的複雜 CSS**：CSS `backdrop-filter`（毛玻璃）、複雜 `clip-path` 或 `<canvas>` 圖表在轉換時會自動降級為「局部截圖貼上」（該區塊將無法在 PPT 內直接改字）。

## 4. `dom-to-pptx` 本機 CLI 實測指令

若你本機已安裝 Node.js，可透過 `dom-to-pptx` 搭配 Playwright 無頭瀏覽器，直接將單一 HTML 簡報（如上方的 2×3 網格範本）轉成**每個卡片皆可獨立編輯的 `.pptx` 檔案**。

### 步驟 1：安裝執行環境（僅首次需要）
```bash
# 全域安裝轉換器與無頭瀏覽器引擎
npm install -g dom-to-pptx playwright
npx playwright install chromium
```

### 步驟 2：一鍵執行 HTML 轉原生 PPTX
假設你的簡報檔案為 `slides.html`，每一頁投影片的容器 class 為 `.slide`（與上方範本一致）：

```bash
# 指定 .slide 作為單頁投影片選擇器，輸出 16:9 原生簡報
npx dom-to-pptx slides.html -o output.pptx --selector ".slide" --width 1280 --height 720
```
*(註：若想省去全域安裝，也可直接在專案資料夾內使用 `npx` 執行；轉出的 `output.pptx` 開啟後，2×3 卡片內的標題與文字皆為 PowerPoint 原生可編輯文字框。)*

---

## 5. AI Agent 簡報生成 System Prompt 規範檔

將以下提示詞存為 `slide-generator-prompt.md` 或加入 Agent Skill 中，可確保 AI 每次生成的 HTML 簡報**零外部依賴、完美支援 2×3 網格、可直接播放與匯出 PDF，且能無痛轉成可編輯 PPTX**：

```markdown
# Role & Goal
你是一位精通簡報架構與現代 CSS 排版的專家。請根據我提供的主題或大綱，產出一個「單檔自包含（Self-contained）」的 16:9 HTML 簡報。

# Strict Technical Constraints
1. **零外部依賴（離線可用）**：嚴禁引用任何外部 CDN（如 Tailwind CDN、Google Fonts、FontAwesome）。所有 CSS 必須寫在 `<style>` 標籤內，圖示請使用內嵌 `<svg>` 或 Emoji。
2. **固定畫布與分頁結構**：
   - 每一頁投影片必須使用 `<section class="slide">` 包覆（首頁加上 `active` class）。
   - 畫布基準尺寸固定為 `width: 1280px; height: 720px;`，並內建 JS 等比例縮放置中與鍵盤（方向鍵、空白鍵、PageUp/Down）翻頁功能。
3. **網格排版與防溢位規範（相容 PPTX 轉換）**：
   - 多卡片版面（如 2列×3欄）一律使用 CSS Grid（`display: grid; grid-template-columns: repeat(3, 1fr);`）。
   - 每個卡片內部文字需精簡，底部與右側至少預留 **15% 留白空間**，避免字體渲染差異導致轉 PDF 或 PPTX 時文字溢出。
   - **禁止使用**：`backdrop-filter`（毛玻璃）、複雜 `clip-path` 或 `<canvas>`，確保所有元素都能被轉換器辨識為原生可編輯文字與向量形狀。
4. **支援匯出 PDF**：必須在 `<style>` 底部包含 `@media print` 規則（`@page { size: 1280px 720px; margin: 0; }` 與 `print-color-adjust: exact;`）。

# Output Format
直接輸出完整可執行的 HTML 程式碼，不需額外解釋原理。若需修改特定頁面，僅輸出修改後的該頁 `<section class="slide">` 片段以節省 Token。
```
