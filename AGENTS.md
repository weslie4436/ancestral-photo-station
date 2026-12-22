# Famiphoto 門面 — 代理進場須知

家用相簿的公開門面：https://weslie4436.github.io/ancestral-photo-station/ 。畫面只依自己的產品設計，不必跟別的門面一樣。

- GitHub Pages 靜態門面 → `config.js` 的 `VAULT_ORIGIN`（隧道）→ 家裡保險庫。資料、封面、個人鑰匙不上 Pages。
- 規則在 `.cursor/rules/`：`wait-ui`（等待必須有畫面）、`ios-keyboard`（鍵盤 `--kb`）、`surfaces`（三套表面）、`always-push-github`（改了必推 `main`）。
- iPhone／iPad／電腦三端、子視窗的坑、零件叫法：skill `ios-home-web`。

## 這個門面自己的東西

- `gate.js` 裡的 **FamiphotoGate**（邀請連結、Apple 帳密與 MFA）只有這裡有，別的門面不要整包複製。
- 鍵盤處理 `gate.js` 與 `tags.js` 各一套，不要合併成一支。

## 主要檔案

| 檔案 | 角色 |
|---|---|
| `hey.html` | 邀請入口頁 |
| `index.html` | 個人相簿主頁 |
| `gate.js` | 入口＋FamiphotoGate |
| `drive.js` | 隨身碟模式：選 Famiphoto 資料夾、本機相簿源 |
| `door.js`、`gallery.js` | 個人頁、相簿、上傳、備份、家人格子 |
| `tags.js` | 標籤列＋鍵盤 |
| `app.css` | 色票與樣式 |
| `config.js` | `VAULT_ORIGIN`（由家裡的守護程式改寫） |
| `backup.shortcut` | iOS 捷徑：把新照片存進隨身碟 |

只被要求改文件或規則時，不要順手動執行期的檔案。改會上 Pages 的檔：驗證 → 提高 `index.html` 的 `?v=` → commit → push `main`。不推金鑰、`status.json`、照片本體。
