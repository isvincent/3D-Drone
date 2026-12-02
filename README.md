# ✈ 無人機飛行學院｜3D 互動教學

以 **Three.js** 建構的瀏覽器 3D 無人機訓練場。學習者可以自由旋轉、縮放場景，點擊人物對話、點擊設備看解說，跟著 12 個單元學習無人機知識，最後親手駕駛訓練機穿越障礙門，並完成隨堂測驗。所有教學內容都有**文字與語音朗讀**。

- 單一頁面、免安裝、免建置：把檔案放上 GitHub Pages 就能使用
- 支援 **RWD**：桌機、平板、手機直向／橫向
- 支援 **PWA**：可「安裝」到桌面或手機主畫面，瀏覽過一次後可離線使用

---

## 📸 功能總覽

### 3D 場景
| 類別 | 內容 |
|---|---|
| 建築 | 教學大樓（旋轉雷達、航空障礙燈、LED 跑馬燈、太陽能板、冷氣風扇）、半圓形機庫、地面控制站帳篷、農舍、民宅 |
| 設施 | H 字起降坪、4 道彩色障礙門、30 m 高度標竿、氣象站（風杯、風向標、百葉箱）、風向袋、旗幟、環場道路、飛行管制區三角錐 |
| 移動物件 | 自動巡航的四軸訓練機、盤旋的固定翼、噴灑作業的六軸植保機（含噴霧粒子）、投遞包裹的物流機、道路上的車輛、機動指揮車的旋轉衛星天線、飄動的雲、可開關的雨 |
| 人物（可點擊對話） | 林教官、學員小美（手持遙控器）、學員阿哲與佳佳、安全官、會走動的維修技師、農友陳伯、收件人林小姐 |
| 儀表板與顯示器 | 飛行遙測（姿態儀）、雷達地圖、即時 FPV 影像（由無人機鏡頭即時渲染）、氣象看板、電池充電站、LED 跑馬燈、教學白板、筆電航線圖，以及畫面左上角的馬達轉速／搖桿位置儀表 |

### 課程單元
| # | 單元 | 互動 |
|---|---|---|
| 0 | 歡迎與場景導覽 | 自動繞場導覽 |
| 1 | 無人機的種類 | 鏡頭追蹤多旋翼、固定翼、植保機、物流機 |
| 2 | 構造與元件 | 爆炸圖拆解／組裝，點選 10 個元件標籤看說明 |
| 3 | 飛行原理 | 四力向量、馬達推力箭頭、油門／偏航／俯仰／橫滾示範 |
| 4 | 遙控器與搖桿模式 | Mode 1／Mode 2 切換 |
| 5 | 飛行前檢查 | 12 項互動檢查表 |
| 6 | 法規與空域 | 120 m 高度上限、禁航區、電子圍籬視覺化 |
| 7 | 氣象與環境 | 微風／和風／強風、下雨切換，場景即時反應 |
| 8 | 電池管理 | 充電站、低電量警告模擬 |
| 9 | 緊急應變與失控保護 | 模擬失聯返航、GPS 失效漂移、低電量返航 |
| 10 | 應用領域 | 植保、物流、測繪作業追蹤 |
| 11 | 飛行練習 | 鍵盤／虛擬搖桿操控、計時穿門任務 |
| 12 | 隨堂測驗 | 10 題選擇題與解析 |

---

## 🎮 操作方式

| 動作 | 桌機 | 手機／平板 |
|---|---|---|
| 旋轉視角 | 左鍵拖曳 | 單指拖曳 |
| 縮放 | 滾輪 | 雙指開合 |
| 平移 | 右鍵拖曳 | 雙指拖曳 |
| 回到全景 | 上方「🏠 全景」 | 同左 |
| 切換視角（自由／追蹤／第一人稱） | 「🎥」按鈕或 `C` 鍵 | 「🎥」按鈕 |

**飛行練習（Mode 2）**

| 按鍵 | 功能 |
|---|---|
| `W` / `S` | 油門：上升／下降 |
| `A` / `D` | 偏航：機頭左轉／右轉 |
| `↑` / `↓` | 俯仰：前進／後退 |
| `←` / `→` | 橫滾：左移／右移 |
| `T` / `G` / `H` | 起飛／降落／一鍵返航 |

手機與平板在飛行練習單元會出現兩個虛擬搖桿。

---

## 📁 專案結構

```
drone-academy/
├── index.html              # 首頁（全部的 3D 場景、課程與程式）
├── manifest.webmanifest    # PWA 設定（名稱、圖示、主題色、捷徑）
├── sw.js                   # Service Worker（離線快取）
├── icons/
│   ├── favicon.svg
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-192.png
│   ├── icon-maskable-512.png
│   └── apple-touch-icon.png
├── .nojekyll               # 讓 GitHub Pages 直接提供檔案，不經 Jekyll 處理
├── .gitignore
└── README.md
```

---

## 🚀 上傳到 GitHub 並發布

### 方法一：網頁上傳（不需安裝 Git）
1. 登入 GitHub → 右上角「＋」→ **New repository**，例如命名為 `drone-academy`，設為 **Public**。
2. 進入新的 repository，點 **Add file → Upload files**。
3. 把專案資料夾內的**所有檔案與 `icons` 資料夾**拖曳上傳（`.nojekyll` 是隱藏檔，若沒看到可在 GitHub 上用 **Add file → Create new file** 建立一個空白的 `.nojekyll`）。
4. 按 **Commit changes**。
5. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)`，按 **Save**。
6. 約 1～2 分鐘後，網址會是：`https://<你的帳號>.github.io/drone-academy/`

### 方法二：使用 Git 指令
```bash
git init
git add .
git commit -m "無人機飛行學院 3D 互動教學"
git branch -M main
git remote add origin https://github.com/<你的帳號>/drone-academy.git
git push -u origin main
```
接著同樣到 **Settings → Pages** 開啟 GitHub Pages。

---

## 💻 在本機執行

可以直接雙擊 `index.html` 開啟（3D 與課程都能用，但 **PWA 與離線功能需要透過網址開啟**）。建議用本機伺服器：

```bash
# Python
python -m http.server 8000
# 或 Node.js
npx serve .
```
然後開啟 `http://localhost:8000`。

---

## 📲 PWA 說明

- **安裝**：Chrome／Edge 網址列右側會出現安裝圖示，頁面上方也會出現「📲 安裝」按鈕；iPhone／iPad 請用 Safari 的「分享 → 加入主畫面」。
- **離線**：第一次連網開啟時會快取網頁、圖示與 Three.js／Tone.js 函式庫，之後離線也能開啟（中文網路字型若未快取，會改用系統字型）。
- **更新版本**：修改內容後，請把 `sw.js` 開頭的 `VERSION` 改成新的版本號（例如 `drone-academy-v1.0.1`），使用者重新整理後就會取得新版。
- **捷徑**：安裝後長按 App 圖示，可直接進入「飛行練習」或「隨堂測驗」。也可用網址 `index.html#lesson-11` 直接開啟指定單元（0～12）。

---

## 🛠 使用技術

| 技術 | 用途 |
|---|---|
| [Three.js r160](https://threejs.org/) | 3D 幾何模型、光源、陰影、相機、OrbitControls、CSS2D 標籤、即時 FPV 影像（RenderTarget） |
| [Tone.js 14.8](https://tonejs.github.io/) | 螺旋槳嗡嗡聲（隨油門與距離變化）、風聲、雨聲、鳥叫、提示音 |
| Web Speech API | 中文語音朗讀課程與人物對話 |
| Canvas 2D | 場景中各種儀表板、看板與螢幕的即時繪製 |
| Service Worker + Web App Manifest | PWA 安裝與離線快取 |

所有函式庫都以 CDN（jsDelivr）載入，不需要 `npm install` 或建置步驟。

---

## 🌐 瀏覽器支援

- 建議：最新版 **Chrome、Edge、Safari、Firefox**（需支援 WebGL 與 ES Module／import maps）。
- **語音朗讀**取決於作業系統是否有中文語音：Windows（Edge／Chrome）、macOS、iOS、Android 通常內建；若沒有聲音，請到系統設定新增「中文（台灣）」語音。
- 瀏覽器規定音效必須在使用者點擊後才能播放，所以開場需按「進入學院」。

---

## ✏️ 自訂內容

都在 `index.html` 裡：

| 想修改 | 搜尋關鍵字 |
|---|---|
| 課程文字、重點、按鈕 | `const LESSONS` |
| 測驗題目 | `const quiz` |
| 飛行前檢查表 | `const checklistItems` |
| 人物台詞 | `makePerson(` |
| LED 跑馬燈文字 | `const ledTips` |
| 障礙門位置與顏色 | `const gateDefs` |
| 場景導覽路線 | `const tourStops` |

---

## ⚠️ 聲明

- 法規單元整理自我國《民用航空法》遙控無人機專章的重點，**實際規定請以交通部民用航空局最新公告為準**。
- 本專案為教學模擬，飛行物理經過簡化，不能取代實機訓練與正式術科課程。
