# 會議紀錄工具的開源套件

網站不需要建置步驟。下列套件採用固定版本，與網站一起發佈。上游授權檔案位於各自的 `vendor/` 目錄。

- [PDF.js](https://github.com/mozilla/pdf.js) 6.5.438：讀取 PDF 議程，也可將頁面轉成圖片供 Poe 分析。只有選用 PDF 時才載入程式和背景工作模組。與頁面一起提供中文字碼表、標準字型及解碼元件。
- [Mammoth](https://github.com/mwilliamson/mammoth.js) 1.13.1：在瀏覽器提取 DOCX 的文字。
- [DOMPurify](https://github.com/cure53/DOMPurify) 3.5.1：清理 Poe 生成的 HTML，移除主動內容及外部資源；預覽在隔離框架中顯示。
- [Lucide](https://github.com/lucide-icons/lucide) 1.89.0：提供說明及下載按鈕的 SVG 圖示。
- [FileSaver.js](https://github.com/eligrey/FileSaver.js) 2.0.5：將會議紀錄下載為 HTML。

錄音轉寫使用 [Poe Chat Completions 的音訊檔案輸入](https://creator.poe.com/docs/external-applications/openai-compatible-api#file-inputs)。PDF 讀取需要在 HTTP 或 HTTPS 網站使用；直接開啟本機的 `index.html` 可能無法載入背景工作模組。
