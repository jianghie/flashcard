# 閩南語圖卡抽籤系統 - 網站版本

## 📋 檔案結構

```
flashcard_website/
├── index.html          # 主程式頁面
├── images/             # 40張圖卡圖片
│   ├── card_01.jpg
│   ├── card_02.jpg
│   └── ... (共40張)
└── README.md           # 此說明文件
```

## 🚀 部署方式（三選一）

### 方式 1: GitHub Pages（推薦 - 完全免費）

**步驟：**

1. 創建 GitHub 帳號（如果沒有）：https://github.com

2. 在 GitHub 上創建新的 Repository：
   - 名稱：`minnan-flashcard`（或任意名稱）
   - 選擇「Public」
   - 點擊「Create repository」

3. 將這個資料夾的所有檔案上傳到 Repository：
   - 點擊「Add file」→「Upload files」
   - 上傳所有檔案和資料夾（包括 images 資料夾）

4. 設置 GitHub Pages：
   - 進入 Repository 的「Settings」
   - 左側選擇「Pages」
   - 在「Source」選擇「Deploy from a branch」
   - 選擇「main」分支
   - 點擊「Save」

5. 等待 1-2 分鐘，GitHub Pages 會生成你的網站 URL：
   ```
   https://你的用戶名.github.io/minnan-flashcard/
   ```

6. 分享這個 URL 給老師或學生，可以直接在瀏覽器或 iPad 上開啟！

---

### 方式 2: Vercel（也是完全免費）

**步驟：**

1. 登入 Vercel：https://vercel.com（使用 GitHub 帳號登入最方便）

2. 點擊「New Project」

3. 選擇剛才創建的 GitHub Repository

4. 使用預設設置，點擊「Deploy」

5. 等待部署完成，Vercel 會提供你一個網址：
   ```
   https://你的項目名.vercel.app
   ```

---

### 方式 3: Netlify（也是完全免費）

**步驟：**

1. 登入 Netlify：https://netlify.com（使用 GitHub 帳號登入）

2. 點擊「Add new site」→「Import an existing project」

3. 選擇 GitHub，授權並選擇你的 Repository

4. 使用預設設置，點擊「Deploy」

5. Netlify 會提供你一個網址自動部署

---

## 📱 使用方式

開啟網站後：

1. **點擊「開始抽籤」** - 隨機選擇 8 張圖卡
2. **學生完成練習** - 觀看或練習抽籤的內容
3. **點擊「重新開始」** - 清空結果
4. **下一位學生點「開始抽籤」** - 進行新的隨機選擇

## 💡 優點

✅ 輕量級設計 - 快速加載
✅ 移動端優化 - iPad 完美適配
✅ 無需安裝任何軟體
✅ 只需一個網址就能使用
✅ 支援離線使用（可保存網頁）

## 🔧 本地測試

如果你想在本地電腦先測試：

1. 下載整個 `flashcard_website` 資料夾

2. 在 Windows：
   - 在資料夾空白處右鍵
   - 選「用 Code 開啟」（或任何編輯器）
   - 右鍵點擊 `index.html`，選「用預設瀏覽器開啟」

3. 在 Mac：
   - 雙擊 `index.html` 直接在瀏覽器中開啟

## 📧 分享連結

部署完成後，只需要分享一個簡單的 URL 給老師或學生：

```
https://你的網址.com
```

在任何瀏覽器（電腦、iPad、手機）上都可以直接使用！

---

## ❓ 常見問題

**Q: 學生需要登入嗎？**
A: 不需要，完全匿名使用。

**Q: 如果網路斷線怎麼辦？**
A: 可以先加入書籤，之後重新連線時就能快速開啟。

**Q: 能改變圖卡數量嗎？**
A: 可以，編輯 `index.html` 中的 `startDraw()` 函數，把 `slice(0, 8)` 改成其他數字。

**Q: 可以自己修改網站嗎？**
A: 完全可以！編輯 HTML 檔案即可修改樣式、按鈕文字等。

---

## 📞 技術支援

如有任何問題，請檢查：
1. 確認 `images` 資料夾和 40 張圖片都已上傳
2. 圖片路徑是否正確（應為 `images/card_XX.jpg`）
3. 在瀏覽器開發工具 (F12) 查看 Console 是否有錯誤訊息
