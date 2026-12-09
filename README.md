# 法庭冒險：從高中生到大法官

給高中生的台灣法律互動劇情遊戲。題目都附官方條文，部分題目附實際判決。

- 前台（玩家）：`index.html`
- 後台（管理者）：`admin.html`

## 檔案說明

| 檔案 | 用途 |
|---|---|
| `index.html` | 前台遊戲。玩家打開網址就能玩，不用登入 |
| `admin.html` | 後台。上傳角色立繪、場景背景，修改題目和劇情台詞 |
| `bank.json` | 題庫與劇情（後台修改的內容會存回這裡） |
| `media.json` | 哪個角色、哪個場景用哪張圖（後台自動維護） |
| `media/` | 後台上傳的圖片 |
| `img/` | 內建的三張立繪 |
| `.nojekyll` | 讓 GitHub Pages 直接提供檔案，不經過 Jekyll |

## 第一次上架

1. 登入 GitHub，按右上角「+」→「New repository」。
   - Repository name 填英文，例如 `law-quest`。
   - 選 **Public**（免費帳號的 GitHub Pages 需要公開儲存庫）。
   - 按「Create repository」。
2. 在新儲存庫頁面按「uploading an existing file」，把這個資料夾裡的**所有檔案和資料夾**拖進去（包含 `img`、`media` 資料夾和 `.nojekyll`），按「Commit changes」。
   - `.nojekyll` 在 Mac／Windows 預設是隱藏檔。看不到的話，可以略過它，或在 GitHub 上按「Add file」→「Create new file」，檔名打 `.nojekyll`、內容留空後存檔。
3. 到儲存庫的「Settings」→ 左側「Pages」。
   - Source 選「Deploy from a branch」。
   - Branch 選 `main`、資料夾選 `/ (root)`，按「Save」。
4. 等 1～3 分鐘，頁面上方會出現網址，格式是 `https://你的帳號.github.io/law-quest/`。這就是給玩家的前台。

## 建立後台用的 token（只需要做一次）

後台要能把檔案存回 GitHub，需要一組只對這個儲存庫有寫入權限的 token。

1. GitHub 右上角頭像 →「Settings」→ 左側最下方「Developer settings」→「Personal access tokens」→「Fine-grained tokens」→「Generate new token」。
2. 設定：
   - Token name：例如 `law-quest-admin`
   - Expiration：建議 90 天，到期再重新產生
   - Repository access：選「Only select repositories」，只勾這個遊戲的儲存庫
   - Permissions → Repository permissions → **Contents** 選「Read and write」，其他都不用開
3. 按「Generate token」，複製那串 `github_pat_` 開頭的文字。**它只會顯示一次**，請存在密碼管理工具裡，不要貼到任何公開的地方。

## 使用後台

1. 打開 `https://你的帳號.github.io/law-quest/admin.html`。
2. 填入帳號、儲存庫名稱、分支（`main`）和 token，按「連線並載入」。
3. 可以做的事：
   - **角色立繪**：每個角色按「上傳」選圖，建議去背 PNG，約 400×500。按「還原」改回遊戲內建的畫法。
   - **場景背景**：可以依場景類型（校園、住家、夜晚、法院、辦公室）設定，也可以指定某一集專用。建議橫式 JPG，約 1200×700。
   - **題目**：用題號或關鍵字搜尋，修改題目、選項、正確答案、解析，以及題目前角色說的台詞。
   - **劇情台詞**：選章節或單集，修改開場和尾聲。一行一句，格式是 `角色｜台詞`。
4. 改好後按畫面最下方的「發布到 GitHub」。所有變更會合併成一次存檔。
5. 等 1～3 分鐘，前台重新整理就會看到新內容。

## 注意事項

- `admin.html` 本身是公開網址，但沒有 token 的人只能看到登入畫面，無法修改任何東西。
- 公用電腦不要勾「記住 token」。用完可以按「清除已記住的 token」。
- 後台不提供修改法條原文。條文來自全國法規資料庫，若法律修正，請重新產生題庫。
- 改錯了也不用擔心：GitHub 會保留每一次存檔。到儲存庫的「Commits」可以看到歷史版本，需要時可以把舊版的 `bank.json` 或 `media.json` 複製回來。
- 玩家的作答進度只存在各自的瀏覽器裡，不會上傳到 GitHub。
