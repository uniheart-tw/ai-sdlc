# AI Agent 開發指引（EZ-Deploy 版）
> 供 AI agent 閱讀的精簡指引：只列**技術、結構與規則**，不描述功能。
> 功能需求放在各自的目錄（見「功能與規格在哪裡」），以那裡為準，勿憑本檔臆測。
> 本專案**沒有自建後端**：伺服器端功能一律使用 EZ-Deploy 平台提供的 **Email 通知服務 API**，不要撰寫任何後端程式。

## 技術棧
| 層 | 技術 |
|----|------|
| 後端 | 不自建。使用 EZ-Deploy **Email 通知服務 API**（寄信、Email Template 管理），規格見下方「Email 通知服務 API」 |
| 前端 | React 18 + Vite 5（純 JSX，函式元件 + Hooks）；`fetch` 呼叫 Email 通知服務 API |
| 建置產物 | **單一 HTML 檔**（JS / CSS 內嵌，用 `vite-plugin-singlefile`），以符合 EZ-Deploy「上傳系統 HTML」的部署方式 |
| Email Template | `email-templates/*.html`，含 `<!-- SUBJECT -->` / `<!-- BODY -->` 區塊與 `{variable}` 變數 |
| 測試 | 前端 Vitest + React Testing Library；部署後從 EZ-Deploy 分享網址做 E2E 測試 |
| 環境 | npm，相依列在 `frontend/package.json` |
| 開發伺服器 | **不跑本機伺服器，直接部署到 EZ-Deploy 平台**：`npm run build` 產生單一 HTML → 上傳 EZ-Deploy → 分享取得短網址 / QR Code → 從分享網址測試 |
| 設定 | Vite 環境變數（本機 `frontend/.env`，範本 `frontend/.env.example`），只能放公開值（`VITE_SITE_KEY`、`VITE_TEMPLATE_ID`） |

## 目錄結構
```
.
├── ez-deploy-agent.md        ← 本檔
├── frontend/
│   ├── package.json          ← 相依與 npm scripts
│   ├── vite.config.js        ← 單一 HTML 建置、Vitest 設定
│   ├── .env.example          ← 環境變數範本（只放公開值；實際值放 .env，不進版控）
│   ├── dist/                 ← 建置產物（要上傳 EZ-Deploy 的單一 HTML；不進版控）
│   └── src/
│       ├── config.js         ← 設定集中處（讀 VITE_* 環境變數）
│       ├── api/              ← 所有 HTTP 呼叫集中於此（Email 通知服務 API）
│       ├── components/       ← 共用元件
│       ├── pages/            ← 頁面
│       └── test/             ← 測試共用設定
├── email-templates/          ← Email Template（一個 template_id 一個 .html）
├── .kiro/steering/           ← 專案規範（hook 會注入）
├── .github/                  ← Issue / PR 範本
├── temp/user_reps/           ← 原始需求（輸入）
└── ai-dev-tools/             ← 開發工具（獨立 repo，已 gitignore）
```

## 功能與規格在哪裡
| 要知道什麼 | 去哪裡看 |
|-----------|---------|
| 這個 repo 要做什麼（原始需求） | `temp/user_reps/*.md` |
| 整理後的需求規格 | `temp/user_reps_report/`（hook 產出） |
| 目前要實作的任務 | 對應的 GitHub Issue |
| Email 通知服務 API 的完整說明 | [EZ-Deploy Email 通知服務 實戰指南（網頁版）](https://github.com/uniheart-tw/EZ-Deploy-demo/blob/main/docs/technique_report_gui.md) |
| 前端呼叫與 Template 的範例 | [EZ-Deploy-demo](https://github.com/uniheart-tw/EZ-Deploy-demo) 的 `demo/test_order.html`、`demo/templates/test_email.html` |
| 本專案有哪些 Email Template、各自的變數 | `email-templates/*.html` |
| 需要哪些環境變數 | `frontend/.env.example` |
| 哪些檔案不進版控 | `.gitignore` |

## Email 通知服務 API
> 以 EZ-Deploy 官方說明為準；下表是本專案會用到的部分。

| 用途 | 方法與路徑 | 驗證 | 誰呼叫 |
|------|-----------|------|-------|
| 寄信（觸發通知） | `POST /api/email/notify` | Header `X-Site-Key: <SITE_KEY>` | 前端系統頁面 |
| 列出 Template | `GET /api/email/template` | `SITE_KEY` | 管理網頁（人工操作） |
| 查看單一 Template | `GET /api/email/template/{id}` | `SITE_KEY` | 管理網頁（人工操作） |
| 上傳 / 更新 Template（upsert） | `POST /api/email/template` | `SITE_KEY` + `API_KEY` | 管理網頁（人工操作） |
| 刪除 Template | `DELETE /api/email/template/{id}` | `SITE_KEY` + `API_KEY` | 管理網頁（人工操作） |

**寄信的 Request Body**（欄位名稱不可更改）：
```json
{
  "template_id": "order_confirmation",
  "to": "customer@example.com",
  "variables": { "order_id": "DX-20260930-1234", "customer_name": "王小明", "total": "NT$95" }
}
```
- `variables` 的 key 必須與 Template 中的 `{placeholder}` 完全一致；Template 沒有的變數不要送。
- 負責人副本（`owner_notify_emails`，最多 5 筆）、寄件者名稱、回信地址都設定在 Template 上，前端不送。

**常見回應**：

| 回應 | 意義 |
|------|------|
| `200` + `SUCCESS` | 通過驗證，進入寄信流程 |
| `400 MISSING_REQUIRED_FIELD` | 缺少必要欄位或 JSON 格式錯誤 |
| `403 INVALID_SITE_KEY` / `INVALID_API_KEY` | 金鑰錯誤 |
| `403 ORIGIN_NOT_ALLOWED` / `TENANT_MISMATCH` | 請求來源不是 EZ-Deploy 上允許的網址（例如從本機開啟） |
| `404` | 找不到指定的 Template |
| `429` | 超過寄送頻率限制 |
| `Failed to fetch` | 網路或瀏覽器 CORS 問題，**不是**金鑰錯誤 |

**Email Template 檔案規則**（`email-templates/<template_id>.html`）：
- 主旨寫在 `<!-- SUBJECT -->` … `<!-- /SUBJECT -->`，內文寫在 `<!-- BODY -->` … `<!-- /BODY -->`；標記必須**獨立成行**。
- 變數用 `{variable_name}`；`allowed_variables` 由管理網頁掃描 SUBJECT 與 BODY 自動產生，不需手寫。
- 檔名（不含 `.html`）即 `template_id`，前端 `VITE_TEMPLATE_ID` 要與它一致。
- Template 由人透過部署在 EZ-Deploy 上的 `template_manage.html` 上傳；**AI 只負責撰寫檔案，不上傳**。

## 前端分層
`pages/` → `components/` → `api/` → Email 通知服務 API。
- 元件與頁面不得直接呼叫 `fetch`；HTTP 一律經 `src/api/`，請求與回應形狀以上方「Email 通知服務 API」為準。
- `API_BASE` 取**當前頁面的主機**（`window.location.origin`），不要寫死網域；API 會檢查請求來源，網域不同就會被拒絕。
- 設定一律從 `src/config.js` 讀取，不要在元件中直接讀 `import.meta.env`。
- 送出按鈕在請求進行中要停用，避免重複觸發寄信。

## 絕對不能踩的雷
1. **`API_KEY` 絕對不能進前端、程式碼或版控**：它只在人工操作管理網頁時當場輸入。前端只能用公開的 `SITE_KEY`。
2. **不要撰寫後端程式**：不建 Flask / Node 伺服器、不建 API 路由；需要伺服器端功能時，先確認 Email 通知服務是否提供，沒有就在 Issue 中提出，不要自行補上後端。
3. **不要從本機（`file://` 或本機伺服器）呼叫真實 API**：來源檢查會失敗，也可能誤寄信。真實呼叫只從 EZ-Deploy 分享網址進行。
4. **測試不得呼叫真實 Email 通知服務**：單元測試一律 mock `src/api/`。
5. **個資不進 log、不進版控**：範例與測試資料用假資料（email 用 `@example.com`）；不要 `console.log` 收件人資料。
6. **注意寄送限制**：同一瀏覽器 / IP 每分鐘最多 20 封，單一 Site 每小時最多 1,000 封；退信率過高服務會被暫停。不要寫會迴圈寄信的程式。
7. **`ai-dev-tools/` 勿修改、勿把其內容寫進文件或 commit**：它是獨立的開發工具 repo，不屬於本專案。
8. **建置產物勿手動編輯**：`frontend/dist/` 由 `npm run build` 產生，要改就改 `src/` 後重新建置。

## 開發慣例
- 文件 / 註解使用繁體中文。
- Commit 用 Conventional Commits（scope：`frontend` / `templates` / `docs`）。
- 動手前先讀相關既有檔，沿用既有風格與相依；勿擅自引入新框架。
- 新增套件用 `npm install`，`package-lock.json` 一併提交。
- 新增或修改 Template 變數時，`email-templates/*.html` 與前端送出的 `variables` 成對更新。

## 部署（EZ-Deploy）
| 步驟 | 做法 | 誰做 |
|------|------|------|
| 1. 建置 | `cd frontend && npm run build`，確認 `dist/` 只有一個 HTML 檔 | AI 或人 |
| 2. 檢查金鑰 | 確認產物中只有 `SITE_KEY`，沒有 `API_KEY`（例如 `grep -c api_key dist/*.html` 應為 0） | AI 或人 |
| 3. 上傳 Template | 用部署在 EZ-Deploy 上的 `template_manage.html` 上傳 `email-templates/*.html` | 人 |
| 4. 上傳系統 HTML | 登入 EZ-Deploy，上傳 `dist/` 的 HTML | 人 |
| 5. 分享 | 設定分享方式與天數，取得短網址 / QR Code | 人 |
| 6. E2E 測試 | 從分享網址操作一次完整流程，確認收件人收到確認信、負責人收到副本，信中變數都正確代入 | 人 |

> 平台帳號與 `API_KEY` 只有人持有，所以步驟 3～6 由人執行；AI 完成步驟 1～2 後，列出要人確認的項目即可。

## 測試
- Vitest + React Testing Library（jsdom）；測試檔與被測檔放在一起，命名 `*.test.jsx` / `*.test.js`。
- 測試中 mock `src/api/`，不打真實 API；至少驗證：送出的 payload 欄位（`template_id`、`to`、`variables`）、錯誤回應的提示（400 / 403 / 429 / `Failed to fetch`）、送出中按鈕停用。
- 執行：`cd frontend && npm run test:run`（`npm test` 是 watch 模式）
- 真實寄信只在部署後，依「部署（EZ-Deploy）」步驟 6 進行。
