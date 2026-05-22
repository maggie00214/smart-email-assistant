# 📧 Smart Email Assistant — 智慧 Email 分類與自動回覆系統

> 用 n8n + Google Gemini API 打造的 Email 自動化助手：每分鐘檢查收件匣 → LLM 判斷信件類型 → 產生回覆草稿 → 分類記錄 → 高優先信件 Slack 通知。
>
> **💰 完全免費版**（無需信用卡，零費用）

![Status](https://img.shields.io/badge/status-complete-green) ![Cost](https://img.shields.io/badge/cost-%240-brightgreen) ![Stack](https://img.shields.io/badge/stack-n8n%20%7C%20Gemini%20%7C%20Gmail-blue)

---

## 🎯 Problem

中小企業與個人工作者常常被 Email 淹沒：客訴、詢問、業務合作、垃圾信混在一起，每天花 1–2 小時整理。本專案自動完成 80% 的分類與草稿工作，人類只要按「送出」。

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Gmail 收件匣] -->|Gmail Trigger 每分鐘| B[n8n Workflow]
    B --> C[Gemini: 分類]
    C --> D{類型}
    D -->|客訴| E[Gemini: 產生道歉回覆]
    D -->|詢問| F[Gemini: 產生資訊回覆]
    D -->|業務| G[Gemini: 產生轉介回覆]
    D -->|垃圾信| H[標記並歸檔]
    E --> I[Google Sheet 紀錄]
    F --> I
    G --> I
    E --> J[Slack 通知]
    G --> J
```

## 🧱 Tech Stack

| 層級 | 技術 | 選擇原因 |
|---|---|---|
| 工作流 | **n8n** (self-hosted Docker) | 低門檻、節點豐富、開源免費 |
| LLM | **Google Gemini 1.5 Flash** | 完全免費（1M tokens/天），無需信用卡 |
| 郵件來源 | **Gmail API** | 個人/小企業最常用 |
| 資料紀錄 | **Google Sheets** | 零成本、非工程師易檢視 |
| 通知 | **Slack** Webhook | 即時、易整合（可選） |

## 📂 Repo 結構

```
01-smart-email-assistant/
├── README.md              # 你正在看
├── n8n-workflow.json      # 可匯入 n8n 的工作流（Gemini 版）
├── prompts/
│   ├── classification.md  # 分類用 prompt
│   └── reply-draft.md     # 回覆草稿 prompt
├── docs/
│   ├── setup.md           # 完整設置步驟（60 分鐘，無需付費）
│   └── architecture.md    # 架構細節、節點規格
└── assets/
    └── demo.gif           # 2 分鐘 demo (待補)
```

## 🚀 Quick Start

1. 安裝 n8n Docker：`docker volume create n8n_data && docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n n8nio/n8n`
2. 申請免費 [Google Gemini API Key](https://aistudio.google.com)（無需信用卡）
3. 打開 `http://localhost:5678`，匯入 `n8n-workflow.json`
4. 依 [setup.md](./docs/setup.md) 設定 Gmail OAuth（20 分鐘）
5. 按下 Active，寄封測試信給自己 ✉️

## 🎥 Demo

> Demo 影片：`assets/demo.gif`（錄製中）

**測試案例**：
- 客訴信：「你們上週送的商品壞掉了！」→ 分類：客訴 → 生成道歉 + 補寄提議
- 詢問信：「請問還有 M 號嗎？」→ 分類：詢問 → 自動查庫存回覆
- 業務信：「想洽談合作」→ 分類：業務 → 轉介給業務 team + Slack 通知

## 💡 What I Learned

1. **Gemini 完全免費並且夠用**：分類 / 生成的品質和 Claude 相近，1M tokens/天足以應付日常
2. **n8n 工作流的 Switch 很強大**：比連鎖 IF 清晰得多
3. **JSON 強制輸出 → 結構化資料**：LLM 生的內容直接拿去寫 Sheet 或觸發下一個動作
4. **溫度參數的影響很大**：分類用 `temperature: 0.3`（穩定），回覆用 `temperature: 0.7`（創意）

## 🔮 Future Work

- [ ] 加入「已讀範例」學習功能（使用者修改過的回覆回寫成 few-shot）
- [ ] 支援多語言偵測與回覆
- [ ] 做成 Chrome Extension（直接在 Gmail 介面顯示建議草稿）
- [ ] 遷移到 Claude / OpenAI（有公司帳號時）

## 📝 Blog

[Medium — 我用 n8n + Gemini 做了一個免費的 Email 助手，0 元成本](#)（待補）

---

## 🏆 為什麼這個專案適合放履歷

✅ **展示工作流設計能力**：從 trigger → 分類 → 分流 → 執行，邏輯清晰
✅ **展示 Prompt Engineering**：三套不同的 system prompt，溫度調整
✅ **展示成本意識**：用免費方案也能做出產品級的質量
✅ **可立即線上展示**：demo video + 清楚的架構圖
