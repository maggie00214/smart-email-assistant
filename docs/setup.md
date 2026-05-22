# 🛠️ 完整設置指南（Gemini 免費版）

預估時間：**60 分鐘**（全部免費！無需信用卡）

---

## Step 0：前置準備

- [ ] 一個 Gmail 帳號（拿來測試）
- [ ] 一個 Google 帳號（用來申請 Gemini API）
- [ ] Docker Desktop（或直接用 n8n Cloud 免費試用）

---

## Step 1：安裝 n8n（10 min）

### 選項 A：Docker（推薦，完全免費）

```bash
docker volume create n8n_data
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n
```

打開瀏覽器：http://localhost:5678 → 註冊本地帳號。

### 選項 B：n8n Cloud

去 https://n8n.cloud 用 Google 帳號直接登入，有免費試用（不限時間，好像改成可以一直用了）。

---

## Step 2：申請 Google Gemini API Key（3 min，無需信用卡！）

這是關鍵，Gemini 完全免費：

1. 去 [Google AI Studio](https://aistudio.google.com)
2. 用你的 Google 帳號登入（就用平常 Gmail 的帳號）
3. 左側 → **Get API Key** → **Create API key in new project**
4. 複製 `AIza...` 開頭的金鑰

**重要**：Gemini 免費方案額度：
- **gemini-1.5-flash**：每分鐘 15 個請求，每天 100 萬 tokens
- **gemini-1.5-pro**：每分鐘 2 個請求

對於 Email 助手（平均每封信 500–1000 tokens），**每天 100 萬 tokens 夠用**。

---

## Step 3：設定 Gmail OAuth（20 min）

1. 去 https://console.cloud.google.com/
2. 建立新專案「n8n-email-bot」
3. APIs & Services → Library → 啟用「Gmail API」
4. OAuth consent screen → External → 填基本資訊
   - App name：「Smart Email Assistant」
   - User support email：你的 Gmail
5. Credentials → Create Credentials → OAuth client ID → Web application
6. Authorized redirect URI 填：`http://localhost:5678/rest/oauth2-credential/callback`
7. 複製 **Client ID** 與 **Client Secret**
8. 回 n8n → Credentials → New → Gmail OAuth2 → 貼上 → 按 Connect

---

## Step 4：設定環境變數（2 min）

n8n 需要知道你的 Gemini API Key。有兩種方法：

### 方法 A：設環境變數（推薦）

啟動 n8n 時加上環境變數：

```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e GEMINI_API_KEY="AIza..." \
  n8nio/n8n
```

### 方法 B：直接在 n8n UI 設定

1. n8n → Credentials → New → Generic credential holder
2. Key 填 `GEMINI_API_KEY`
3. Value 貼你的 API key
4. 每個 HTTP Request 節點都用 `{{$credentials.geminiKey.gemini_api_key}}` 引用

---

## Step 5：匯入工作流（2 min）

1. n8n 左側 → Workflows → Import from File
2. 選 `n8n-workflow.json`
3. 每個紅色警告的節點點進去修正：
   - **Gmail Trigger** → 選擇你的 Gmail 憑證
   - **Gemini: Classify / Reply** → 已經設好環境變數，檢查 URL 有沒有 `?key={{...}}`
   - **Log to Google Sheet** → 可以跳過（這步可選）
   - **Slack Notify** → 跳過（可選，想要通知再設）

---

## Step 6：建立 Google Sheet（5 min，可選）

想要保存分類紀錄的話：

1. 去 [Google Sheets](https://sheets.google.com) → 新增試算表「Email Records」
2. 第一列加標題：`timestamp | from | subject | category | priority | summary | draft_reply`
3. 複製試算表 URL 的 ID（`/spreadsheets/d/` 後面那串）
4. n8n 的「Log to Google Sheet」節點：
   - Document ID 貼試算表 ID
   - Sheet Name 改成你的分頁名稱（預設「Sheet1」）
   - 按 Authorize 連結 Google 帳號

---

## Step 7：測試（5 min）

1. 工作流右上 → Execute Workflow
2. 寄一封測試信到你的 Gmail：
   ```
   主旨：商品壞了
   內文：我上週買的耳機，剛拆開就沒聲音，怎麼辦？
   ```
3. 回 n8n 看執行紀錄：
   - Gemini 應該分類為「客訴」
   - 生成道歉草稿
   - 寫進 Google Sheet（如果設定了）

---

## Step 8：啟用自動執行（1 min）

工作流右上角 **Toggle Active**。
現在每分鐘會自動檢查新信。Docker 容器別關掉就行。

---

## 🐛 常見錯誤

| 錯誤 | 解法 |
|---|---|
| `400 Bad Request` (Gemini) | URL 的 API key 環境變數沒設好，檢查 `{{$env.GEMINI_API_KEY}}` 或改用 credentials 方式 |
| `401 Unauthorized` | 金鑰錯誤或過期，回 Google AI Studio 重新複製一次 |
| `redirect_uri_mismatch` | Gmail OAuth 的 redirect URI 沒加或打錯 |
| Gmail Trigger 不觸發 | `Poll Times` 要設成「Every Minute」；確認信件在 INBOX 而非其他分頁 |
| Gemini 回傳被截斷 | HTTP Request 中 `maxOutputTokens` 改高一點（試試 2048） |

---

## 💰 成本檢查

| 項目 | 費用 |
|---|---|
| n8n 自架 | 免費（只需 Docker） |
| Gemini API（1M tokens/天） | 免費 |
| Gmail | 免費 |
| Google Sheets | 免費 |
| Slack（可選） | 免費（Webhook） |
| **總費用** | **$0** |

---

## 📋 驗收清單

- [ ] n8n 跑起來，打開 http://localhost:5678
- [ ] Gemini API key 申請好
- [ ] Gmail OAuth 授權完成
- [ ] 匯入 workflow，無紅色錯誤
- [ ] 測試一封信，看到 Gemini 分類 + 草稿產生
- [ ] 開啟 Active，自動執行跑起來
- [ ] 寫一篇 Medium 記錄（下週做）
