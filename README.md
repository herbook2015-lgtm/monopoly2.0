# English City Adventure

英語城市大富翁：以英語挑戰、城市地圖與小遊戲為主題的單頁網頁遊戲。

## 使用方式

直接以瀏覽器開啟 `index.html`。Firebase 課堂連線功能會載入 Firebase SDK，使用時需要網路連線。

## 功能概覽

- 單機遊戲與角色選擇
- 英語答題、地圖導航及小遊戲
- 語音挑戰與背景音樂
- Firebase 課堂房間及排行榜功能

## 發布前待確認

`index.html` 保留了原始檔中的 Firebase Web 設定與課堂連線程式。公開或啟用課堂連線前，請確認 Firebase Authentication 設定、Firestore Security Rules、資料存取權限與隱私需求。此專案尚未包含 Firebase 規則或後端設定；不要只依賴前端程式保護資料。

題庫與地圖資料目前依原始檔保留；本整理沒有補寫或修改遊戲內容。

## 專案檔案

- `index.html`：由原始 `thenew.html` 複製，作為網站入口。
- `README.md`：專案說明與發布前注意事項。
- `.gitignore`：忽略常見本機編輯器與系統檔案。
