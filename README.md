# 🏗️ n8n AI 產品公司 - 完整 Workflow 套件

## 📦 8 個 Workflow 匯入檔

| # | 檔案 | 部門 | 觸發方式 |
|---|------|------|----------|
| 01 | `01-pain-hunter.json` | 🔍 痛點獵手 | ⏰ 每天 06:00 |
| 02 | `02-product-design.json` | 🧠 產品設計 | 🔗 Webhook |
| 03 | `03-n8n-core-dev.json` | ⚡ n8n 開發 | 🔗 Webhook |
| 04 | `04-frontend-ux.json` | 🎨 前端體驗 | 🔗 Webhook |
| 05 | `05-growth-ops.json` | 📈 增長營運 | 🔗 Webhook |
| 06 | `06-qa-ops.json` | 🛡️ 品質維運 | ⏰ 每小時 |
| 07 | `07-ceo-dashboard.json` | 🎯 CEO 戰報 | ⏰ 每天 08:00 |
| 08 | `08-master-pipeline.json` | 🚀 總管線 | ⏰ 每天 05:30 |

## 🔧 匯入步驟

### 1. 準備 n8n 環境
```bash
docker run -d --name n8n \
  -p 5678:5678 \
  -e N8N_ENCRYPTION_KEY=your-encryption-key \
  -e OPENAI_API_KEY=sk-your-key \
  -e API_KEYS=your-api-keys \
  -v n8n_data:/home/node/.n8n \
  n8nio/n8n
```

### 2. 設定環境變數
在 n8n Settings → Environment Variables 添加：
```
OPENAI_API_KEY=sk-xxxxxxxx
API_KEYS=key1,key2,key3
TELEGRAM_BOT_TOKEN=123456:ABC-DEF
PRODUCT_HUNT_TOKEN=your-ph-token
```

### 3. 設定 Credentials
- **Google Sheets**: OAuth2 憑證
- **Telegram**: Bot Token
- **OpenAI**: API Key

### 4. 匯入 Workflow
1. 打開 n8n → Workflows → Import from File
2. 依序匯入 01-08 的 JSON 檔
3. 修改每個 workflow 中的 webhook URL:
   - 將 `n8n.yourdomain.com` 改為你的實際網域
4. 手動啟用所有 workflow (Active toggle)

### 5. 建立 Google Sheets
在 Google Sheets 建立以下工作表：
- `每日痛點排行`
- `產品規格庫`
- `開發管線`
- `前端部署追蹤`
- `行銷追蹤`
- `系統健康記錄`
- `CEO日報存檔`
- `管線執行記錄`

### 6. 測試管線
手動執行 `08-master-pipeline` 測試整條管線

## 🏗️ 管線架構

```
05:30  MASTER PIPELINE 啟動
  │
06:00  Pain Hunter 爬取痛點
  │
  ├─→ Product Design 生成 Spec
  │     │
  │     └─→ n8n Dev 建後端
  │           │
  │           └─→ Frontend 做前端
  │                 │
  │                 └─→ Growth Ops 行銷
  │                       │
  │                       ├─→ QA Ops 品質檢查
  │                       └─→ CEO Dashboard 日報
  │
08:00  CEO 收到 Telegram 日報
```

## 💡 自訂化指南

1. **修改痛點來源**: 編輯 Pain Hunter 的 HTTP Request URL
2. **調整評分權重**: 修改 Pain Hunter 的 Code 節點中 `srcW` 物件
3. **更換 AI 模型**: 修改各 workflow 中的 OpenAI model 參數
4. **自訂定價**: 修改 Growth Ops 的 pricing 區塊
5. **新增監控端點**: 修改 QA Ops 的 `code-endpoints` 節點

## 📊 預期產出

啟動後，每天自動：
- ✅ 爬取 100+ 個痛點來源
- ✅ 產出 Top 10 痛點排行榜
- ✅ AI 生成完整產品規格書
- ✅ 後端 workflow 程式碼生成
- ✅ 前端 UI 代碼生成
- ✅ 行銷素材 + SEO 文章
- ✅ 系統健康檢查
- ✅ CEO 日報推送到 Telegram
