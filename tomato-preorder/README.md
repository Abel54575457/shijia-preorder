# 阿嘟與罔市「紅麗旺」小番茄｜校內團購＆全台宅配預購網站

參考 `shijia-preorder` 預購網站架構製作之單頁靜態預購網頁（零建置步驟、雙模式收單設計）。主打嚴選「紅麗旺」品種（果實飽滿、酸甜平衡且帶有獨特濃郁果香），加上蜂場隔壁蜜蜂自然授粉與草生栽培，風味與一般小番茄截然不同。

## 檔案結構

- `index.html`：完整預購頁面、校內自取／宅配郵寄雙方案自動計價邏輯、訂單確認／成功視窗、管理後台與 CSV 匯出
- `images/tomato_box.jpg`：阿嘟與罔市小番茄實品盒裝特寫（正向可讀）
- `images/tomato_harvest.jpg`：番茄園現採人物主視覺照片
- `images/tomato_group.jpg`：南大附中師生園區大合照

## 計價與預購規則

1. **校內自取（2026/12/30 週三中午・南大附中校內指定地點自取）**：
   - **1 盒**：NT$80
   - **2 盒優惠**：NT$150
   - **多盒自動計算**：`Math.floor(盒數 / 2) * 150 + (盒數 % 2) * 80`（例如：3 盒 = $230、4 盒 = $300）
2. **宅配郵寄（全台可寄送）**：
   - **整箱 1 箱**：NT$400，**郵資 NT$150**（每箱含運合計 **NT$550**）
   - **多箱計算**：依箱數計算，總金額 = `箱數 * (400 + 150)`（例如：2 箱含運 = $1,100）
   - 表單選擇「宅配郵寄」時會動態顯示「收件地址」必填欄位。

## 部署方式

本網站為純靜態 HTML + 圖片資源，可任選以下方式直接上線：

1. **GitHub Pages（與釋迦網站相同架構）**：
   - 方案 A：於 GitHub 建立新 Repository（例如 `tomato-preorder`），將 `tomato-preorder/` 內所有檔案推上 `main` 分支並開啟 GitHub Pages，即可獲得 `https://<帳號>.github.io/tomato-preorder/` 網址。
   - 方案 B：直接將 `tomato-preorder/` 資料夾保留於現有 `shijia-preorder` 專案中推上 `main`，即可透過 `https://abel54575457.github.io/shijia-preorder/tomato-preorder/` 存取（不影響原釋迦預購首頁）。
2. **Netlify / Cloudflare Pages**：直接將 `tomato-preorder/` 資料夾拖曳上傳（Drag & Drop）即可立即取得公開預覽網址。
3. **多人同步收單（雲端資料庫）**：
   - 預設為「本機展示模式」（使用瀏覽器 `localStorage` 暫存，管理後台 PIN 碼為 `8888`）。
   - 若需全校師生跨裝置即時同步寫入同一份訂單資料庫，請在 Firebase Console 建立專案與 Firestore（collections：`tomato_orders`、`metadata/tomato_stats`），並將 `index.html` 中的 `firebaseConfig` 替換為新專案設定即可。
