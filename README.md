# 專業基本級術科練習場（3D 模擬器）

遙控無人機專業基本級術科的 3D 練習網頁。單一 HTML 檔，放上 GitHub Pages 就能用，不需要後端。

## 功能

- 七個科目的示範與自己飛：定點起降及四面停懸、矩形航線、8 字水平圓、側面停懸及前進後退、高度保持五邊飛行、緊急處置程序、自由飛行
- 即時判定：停懸秒數、高度、機頭方向、航線偏移，飛完列出結果（練習用，非正式評分）
- 多視角：操作手、俯視、追蹤、機頭第一人稱、側面、自由旋轉，加上俯視小地圖與機頭指示箭頭
- 風向與風速設定、定位／姿態模式、讀秒語音
- 操控：鍵盤、螢幕搖桿、手機全螢幕雙搖桿、遊戲手把（Gamepad）、美國手／日本手切換
- 手機遙控：電腦按「這台當螢幕」產生 QR Code，手機掃描即成為遙控器

## 部署到 GitHub Pages

1. 在 GitHub 建立一個新的公開儲存庫，例如 `uav-exam-sim`。
2. 把這個資料夾裡的所有檔案（`index.html`、`manifest.webmanifest`、`icon-192.png`、`icon-512.png`、`README.md`、`.nojekyll`）上傳到儲存庫根目錄（網頁上按 **Add file → Upload files** 即可）。
3. 到儲存庫的 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等一兩分鐘，網址會是 `https://你的帳號.github.io/uav-exam-sim/`。

用指令上傳的話：

```bash
git init
git add .
git commit -m "專業基本級術科練習場"
git branch -M main
git remote add origin https://github.com/你的帳號/uav-exam-sim.git
git push -u origin main
```

## 手機全螢幕（建議加入主畫面）

- 手機橫放時，模擬畫面會自動撐滿螢幕，標題自動隱藏。
- iPhone 的 Safari 不允許網頁進入真正的全螢幕。用 Safari 打開網址後按「分享 → 加入主畫面」，之後從主畫面圖示打開，就沒有網址列、固定橫向，等於真正的全螢幕。
- Android 的 Chrome 可按右上角選單 →「加到主畫面」或「安裝應用程式」，效果相同。

## 手機遙控怎麼連線

- 在 GitHub Pages 上，手機與電腦透過 PeerJS（WebRTC 點對點）連線，由 PeerJS 的免費公用伺服器協助配對，控制訊號直接在兩台裝置間傳送。
- 兩台裝置都要能上網。少數公司或學校網路會擋 WebRTC，連不上時換手機熱點試試。
- 手機超過 1 秒沒有訊號，模擬機會自動原地停懸。
- GitHub Pages 是 HTTPS，手機相機掃 QR Code 後會直接開啟遙控器畫面。

## 外部函式庫（皆由 CDN 載入）

- three.js r128（3D）
- qrcodejs 1.0.0（QR Code）
- PeerJS 1.5.4（手機遙控）

## 說明

- 判定的容許值與部分場地尺寸（8 字圓半徑、五邊航線位置、內圈大小等）為示意，考試以民航局「遙控無人機術科測驗規範」最新版與考場說明為準。
- 機體為簡化示意造型，未含任何品牌標誌。
