# AI 驅動之台灣歷史景點地圖探索（免 Colab 獨立資料夾版）

## 內容檔案
- `index.html`：前端互動式網頁
- `landmarks.json`：靜態台灣歷史景點 JSON 清單（10 個景點與經緯度）

## 本機執行方式
1. 解壓縮後進入 `taiwan_history_map_standalone` 資料夾。
2. 於該資料夾啟動本機靜態伺服器（例如在終端機執行 `python3 -m http.server 8000` 或使用 VS Code Live Server）。
3. 瀏覽器開啟 `http://localhost:8000`，點擊右上角「API 設定」填入 Groq API Key（與/或 Google Maps API Key）即可使用。
