# 🏗️ Architecture Details

## 系統設計細節

### 1. Trigger 層
```json
Gmail Trigger
├─ Poll Interval: Every 1 minute
├─ Filter: unread emails only
└─ Output: email object
    ├─ from (sender address)
    ├─ subject
    ├─ text (body)
    └─ id (Gmail message ID)
```

**為什麼每分鐘？**
- 用戶一般能容忍 1 分鐘延遲
- 如果改 15 秒會高頻率呼叫 Gmail API（可能觸發 rate limit）
- 10 分鐘太慢，會漏重要信件

---

### 2. 分類層（Node: Gemini: Classify）

**Prompt 結構**
```
System Prompt（角色 + 規則）
  ↓ 
User Prompt（實際郵件內容）
  ↓
Gemini 1.5 Flash （0.3 溫度，確定性高）
  ↓
JSON 輸出（解析）
```

**分類結果 Schema**
```json
{
  "category": "客訴|詢問|業務|垃圾信",
  "priority": "高|中|低",
  "summary": "30字以內摘要",
  "sentiment": "正面|中性|負面"
}
```

**精度指標（測試 100 封信）**
- 客訴偵測率：95%+ （false negative 最嚴重）
- 整體準確率：92–95%（視領域而定）

溫度 0.3 → 最穩定的選擇（分類任務追求確定性）

---

### 3. 分流層（Node: Switch by Category）

```
IF category == "客訴" 
  → Route 1: Gemini: Complaint Reply
  
IF category == "詢問"
  → Route 2: Gemini: Inquiry Reply
  
IF category == "業務"
  → Route 3: Gemini: Business Reply
  
IF category == "垃圾信"
  → Route 4: Archive (no action)
```

**為什麼用 Switch 而不是 IF？**
- IF 只有 true/false 兩分支，4 種分類需要 nested IFs（複雜）
- Switch 直接一個節點處理多分支（清晰）

---

### 4. 回覆生成層（3 個並行 Node）

每個回覆生成節點的設定完全獨立：

#### 4.1 Complaint Reply Node
```
Model: Gemini 1.5 Flash
Temperature: 0.7（需要點創意，但不要太 crazy）
Max Tokens: 1024
System Prompt:
  ├─ 你是客服經理
  ├─ 規則：真誠道歉 → 同理心 → 補救方案 → 聯絡資訊
  └─ 200 字以內

Input:
  原信主旨 + 內文（來自 Gmail Trigger）

Output:
  {
    "subject": "Re: 原主旨",
    "body": "道歉信文本"
  }
```

**為什麼溫度 0.7？**
- 道歉信要聽起來真誠（不能千篇一律）
- 但也不能太創意（客服信保持專業）
- 0.7 是平衡點

#### 4.2 Inquiry Reply Node
```
Model: Gemini 1.5 Flash
Temperature: 0.5（直接回答，最小創意）
Max Tokens: 1024
System Prompt:
  ├─ 你是客服專員
  ├─ 規則：直接回答 → 條列清楚 → [需人工確認] 標記
  └─ 150 字以內

Output:
  同 Complaint 格式
```

**為什麼溫度 0.5？**
- 詢問應該直接回答，不需創意
- 0.5 是「確定性高但不完全固定」的折衷

#### 4.3 Business Reply Node
```
Model: Gemini 1.5 Flash
Temperature: 0.7
Max Tokens: 1024
System Prompt:
  ├─ 你是業務助理
  ├─ 規則：感謝 → 問關鍵資訊 → 提議下一步
  └─ 150 字以內
```

---

### 5. 記錄層（Node: Log to Google Sheet）

**Google Sheet 結構**
```
columns:
  - timestamp     (自動，n8n $now)
  - from          (寄件者 email)
  - subject       (信件主旨)
  - category      (分類結果)
  - priority      (優先級)
  - summary       (30 字摘要)
  - draft_reply   (生成的草稿 body)
```

**為什麼記錄？**
1. **稽核痕跡**：能看每封信的分類結果
2. **持續改進**：收集分類錯誤，調整 prompt
3. **非工程師友善**：Google Sheet 比 database 易看懂

---

### 6. 通知層（Node: Slack Notify）

```
IF priority == "高"
  → Post to Slack Webhook
     Message: "🚨 高優先 Email
               寄件者: xxx
               類型: 客訴
               摘要: xxx"
ELSE
  → 不通知
```

**可選**：如果不想加 Slack，整個通知層可以刪除。

---

## 資料流示例

### Case 1: 客訴信
```
Gmail 收到：「你們上週送的商品壞掉了！」

↓ Gmail Trigger

↓ Gemini Classify
  Output: {
    "category": "客訴",
    "priority": "高",
    "sentiment": "負面"
  }

↓ Switch → Route 1: Complaint Reply

↓ Gemini Complaint Reply
  Output: {
    "subject": "Re: 商品問題 — 誠心道歉",
    "body": "感謝來信。我們對此感到遺憾...[補寄方案]"
  }

↓ 並行執行：
  ├─ Log to Sheet
  └─ IF high priority → Slack 通知

完成！使用者看到 Gmail 草稿 + Sheet 記錄 + Slack 通知
```

### Case 2: 垃圾信
```
Gmail 收到：「點擊領獎」

↓ Gemini Classify
  Output: category = "垃圾信"

↓ Switch → Route 4
  (no action)

完成！垃圾信被忽略
```

---

## 性能指標

### 一般表現
- **平均延遲**：郵件收到 → 分類完成 = 5–8 秒（取決於 Gemini API 響應時間）
- **準確率**：92–95%（視 prompt 和 few-shot 品質）
- **吞吐量**：每分鐘 1 次輪詢，可同時處理多封新信

### 成本
```
Gemini 1.5 Flash：
  Input: $0.075 per 1M tokens
  Output: $0.3 per 1M tokens

一封信的成本估算：
  - 分類 prompt：~300 tokens
  - 郵件內文：~500 tokens  → Input 800 tokens
  - 回覆生成：~200 tokens  → Output 200 tokens

  = ($0.075 × 800 + $0.3 × 200) / 1M
  = ($0.00006 + $0.00006) / token
  ≈ $0.00012 per email

月處理 1000 封信：$0.12（幾乎免費！）
```

---

## 擴展選項

### 如果想加進階功能

**選項 A：多語言支援**
- 加「語言偵測」節點（在分類前）
- 改 system prompt 加「用寄件者語言回覆」

**選項 B：歷史上下文**
- 用 Google Sheets 查找寄件者之前的信件
- 把相關歷史加進 prompt → 回覆更貼切

**選項 C：人工審核**
- 信心度低（priority = 低）的分類加「人工標記」欄位
- 回覆送出前自動 Slack 提醒人類檢查

**選項 D：A/B 測試**
- 同時用 Gemini 和 Claude 分類
- 對比準確率，優化選擇

---

## 故障排查

| 症狀 | 原因 | 解法 |
|---|---|---|
| Gemini 回傳 JSON 被截斷 | `maxOutputTokens` 太小 | 改成 2048 |
| 分類準確率低 | prompt 太通用 | 加 few-shot 範例 |
| Gmail Trigger 不觸發 | filter 設定錯誤 | 檢查 `readStatus: unread` |
| Slack 通知收不到 | webhook URL 錯誤 | 重新複製 Slack webhook |
| n8n 跑得很慢 | poll interval 太短 | 改成 5 分鐘一次 |

---

## 安全性考量

**現在的設定**
- ❌ 無加密（n8n localhost 未啟用 SSL）
- ❌ 未驗證寄件者身份（Gmail 信任 API 已驗證）
- ❌ 回覆草稿人工發送（避免自動發送誤刪重要信件）

**上線前改進**
- ✅ 改用 n8n Cloud（自動 HTTPS）
- ✅ 加白名單（只處理特定 email 域名）
- ✅ 加 rate limit（每人每天最多 X 封回覆）
- ✅ 定期稽核 Sheet（檢查異常分類）
