# 龍舟排位板（龍舟比賽排座位 App）

專為龍舟隊設計的互動式比賽排座位網頁工具，無需安裝或後端伺服器，開啟瀏覽器即可使用，並會自動儲存資料到本機 `localStorage`。

**線上試用：**
- **Firebase Hosting：** https://dragon-boat-d32ff.web.app
- **GitHub Pages：** https://stevenyani.github.io/dragon-boat-seating/

## 主要功能

- **俯視龍舟排位圖**：支援**標準龍（20+2人）**、**中龍（16+2人）**及**小龍（10+2人）**，標示鼓手、領槳、前段、動力區、後段、尾槳與舵手位置；逆慣用邊會以 `!` 提醒。
- **拖拉／點選對調（支援手機）**：桌面可直接拖曳上下船或互換座位，手機點選座位再點選另一座位／隊員即可對調，每排設有 `⇄` 一鍵左右對調，亦支援 `Ctrl+Z` / `Ctrl+Y` 撤銷及重做。
- **即時平衡與賽規檢核**：
  - 左右重量平衡條（總重、差值 kg 及每排左右差）
  - 前後重心 (CG %) 指標
  - 混合組、公開組、女子組與自由練習的人數及男女比例檢核
- **智慧自動平衡**：可選擇「只重排已在船隊員」或「從全部隊員自動選陣」，並可切換尊重慣用槳位、中段放重磅／動力手、第 1 排優先放領槳。
- **隊員名單與多場次管理**：支援單筆新增／編輯、批量貼上匯入（例如 `大雄 76 男 左 領槳`）、搜尋排序、篩選，以及多個場次分頁（新增／複製／改名／刪除）。
- **分享與備份**：
  - 一鍵複製 **WhatsApp 文字排位表**
  - 匯出高畫質 **PNG 排位圖片**
  - 支援列印 / 存為 PDF 及 **JSON 備份／還原**
- **深色／淺色主題**：自動跟隨系統主題，亦可於右上角手動切換。

## 本機使用

直接用瀏覽器打開 [`index.html`](./index.html) 即可使用（已預先編譯靜態 [`styles.css`](./styles.css)，無需額外執行 npm 或連線至外部 CDN）。

## 部署到 Firebase Hosting

Repo 已內建 [`firebase.json`](./firebase.json) 及自動部署流程 [`.github/workflows/firebase-hosting.yml`](./.github/workflows/firebase-hosting.yml)，你可選擇以下任一方式上線：

### 方法一：本機指令部署
```bash
npm install -g firebase-tools
firebase login
firebase use --add   # 選擇你的 Firebase Project ID
firebase deploy --only hosting
```

### 方法二：GitHub Actions 自動部署
喺 GitHub Repo 的 **Settings → Secrets and variables → Actions** 設定：
1. **Secrets**：新增 `FIREBASE_SERVICE_ACCOUNT`，貼上 Firebase Project 的 Service Account JSON。
2. **Variables**：新增 `FIREBASE_PROJECT_ID`，填入你的 Firebase Project ID。

設定好之後，每次 push 到 `main` 都會自動同步部署到 Firebase Hosting。
