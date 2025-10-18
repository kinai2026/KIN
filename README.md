# AI 音樂生成器（3 分鐘，含曲風介面）

這是一個純前端（無需後端）即可運行的 AI 風格音樂生成器範例，使用 WebAudio API 實時合成 3 分鐘左右的音樂，並可選擇曲風（EDM、Lo‑Fi、Ambient、Classical、Hip‑Hop）。支援即時錄音，生成完成後可下載音檔（webm/ogg）。

## 使用方式

1. 直接用瀏覽器開啟 index.html（建議使用 Chrome/Edge/Firefox 最新版）。
2. 在頁面上選擇曲風、可選填寫「隨機種子」，點「開始生成（3 分鐘）」。
3. 生成過程會即時播放並錄音，完成後可點「下載音檔」。

> 注意：錄音使用 MediaRecorder，實作會以 webm/opus 或 ogg/opus 為主，依瀏覽器支援而定。

## 特色

- 純前端程式性作曲（procedural composition），模擬 AI 音樂生成。
- 多曲風：
  - EDM：四拍重擊、低音律動、簡單 lead、pad 和絃。
  - Lo‑Fi：輕鬆鼓點、爵士感和絃、稀疏旋律、類黑膠底噪。
  - Ambient：長音墊樂、隨機氛圍音符，無鼓或極少鼓。
  - Classical：大調和聲、琶音伴奏與簡單主旋律。
  - Hip‑Hop：808 低音、基本鼓點與稀疏和聲點綴。
- 可設定長度（預設 180 秒 = 3 分鐘）。
- 可設定隨機種子以重現同一首音樂。

## 檔案結構

- index.html：主頁面與介面
- src/styles.css：簡易樣式
- src/app.js：音訊合成與曲風邏輯、錄音與下載

## 開發說明

- 不依賴第三方函式庫，全部使用原生 WebAudio API 與標準 DOM。
- 錄音透過 AudioContext 的 createMediaStreamDestination 串接 MediaRecorder。
- 若瀏覽器不支援 MediaRecorder，仍可播放，但無法下載音檔。

## 已知限制

- 生成邏輯為程式性與隨機的組合，非深度學習模型；適合 Demo 與原型。
- 不同瀏覽器對於音色與壓縮器、濾波器的表現會略有差異。
- 若裝置效能較低，長時間合成與錄音可能導致音訊爆音或延遲。

## 授權

此範例程式碼可作為學習與原型用途，自由調整與擴充。
