# 🤖 智能理財還債機器人 (Coze Finance Agent)

[![GitHub](https://img.shields.io/github/license/samulee003/coze-finance-agent)](https://github.com/samulee003/coze-finance-agent)
[![Coze Studio](https://img.shields.io/badge/Built%20with-Coze%20Studio-blue)](https://github.com/opencoze/coze-studio)

一個基於 Coze Studio 開發的智能理財顧問機器人，專門幫助用戶進行債務管理、制定還款策略和財務規劃。

## 🎯 核心功能

### 💳 債務分析引擎
- 智能分析各類債務狀況（信用卡、房貸、車貸、學貸）
- 計算總債務負擔比例和利息支出
- 生成個人化債務總覽報告

### 📊 還款策略優化
- **債務雪球法**：優先償還小額債務，建立成就感
- **債務雪崩法**：優先償還高利率債務，節省利息
- **混合策略**：結合心理學和數學最佳化

### 💰 預算管理系統
- 50/30/20 法則預算規劃
- 零基預算法指導
- 應急基金建立建議

### 📚 理財教育助手
- 個人化理財知識教學
- 複利效應和投資基礎
- 真實案例分析和學習

## 🛠️ 技術架構

### 開發平台
- **基礎框架**：[Coze Studio](https://github.com/opencoze/coze-studio) - 開源 AI Agent 開發平台
- **知識引擎**：RAG (Retrieval-Augmented Generation)
- **工作流引擎**：可視化節點編程
- **對話管理**：自然語言處理與理解

### 專案結構
```
coze-finance-agent/
├── docs/                    # 專案文檔
│   ├── design-blueprint.md  # 設計藍圖
│   ├── user-guide.md       # 使用手冊
│   └── api-reference.md    # API 參考
├── configs/                 # 機器人配置
│   ├── bot-config.json     # 機器人主配置
│   └── prompts/            # 提示詞模板
├── workflows/               # 工作流定義
│   ├── debt-analysis.json  # 債務分析流程
│   ├── repayment-plan.json # 還款計劃制定
│   └── budget-planning.json # 預算規劃流程
├── knowledge-base/          # 知識庫內容
│   ├── debt-management.md  # 債務管理知識
│   ├── budgeting-guide.md  # 預算指南
│   └── financial-formulas.md # 財務計算公式
└── assets/                 # 資源文件
    ├── images/             # 圖片資源
    └── templates/          # 模板文件
```

## 🚀 快速開始

### 前置要求
- [Coze Studio](https://github.com/opencoze/coze-studio) 開發環境
- Node.js >= 21
- Git

### 安裝步驟

1. **克隆倉庫**
   ```bash
   git clone https://github.com/samulee003/coze-finance-agent.git
   cd coze-finance-agent
   ```

2. **在 Coze Studio 中導入**
   - 啟動 Coze Studio 開發環境
   - 導入 `configs/bot-config.json` 配置
   - 載入 `knowledge-base/` 中的知識庫文件
   - 匯入 `workflows/` 中的工作流定義

3. **測試機器人**
   - 在對話界面測試基本功能
   - 驗證債務計算邏輯
   - 檢查知識庫回答準確性

## 💡 使用案例

### 案例 1：債務整理
```
用戶: "我有信用卡債 15 萬，房貸 300 萬，月收入 8 萬，應該先還哪個？"

機器人: "根據您的情況分析：
• 信用卡債利率約 18%，月利息 2,250 元
• 房貸利率約 2.5%，相對較低
• 建議優先償還信用卡債，可節省大量利息
• 制定詳細還款計劃..."
```

### 案例 2：預算規劃
```
用戶: "月收入 5 萬，如何分配比較好？"

機器人: "推薦 50/30/20 法則：
• 必要支出：25,000 元（房租、食物、交通）
• 彈性支出：15,000 元（娛樂、購物）
• 儲蓄投資：10,000 元（應急基金、投資）
讓我幫您制定詳細預算..."
```

## 🔧 進階功能

### 情境模擬器 🎮
- "如果我多還 500 元會如何？"
- "提前還款 vs 投資理財比較"
- "意外支出應急方案模擬"

### 心理支持系統 🧠
- 還款進度追蹤與慶祝
- 挫折時的鼓勵與建議
- 理財習慣養成指導

### 智能提醒 ⏰
- 還款日期提醒
- 預算超支警告
- 投資機會推薦

## 📈 開發路線圖

### Phase 1: 基礎功能 (✅ 已完成)
- [x] 債務分析計算
- [x] 基礎對話邏輯
- [x] 知識庫建立
- [x] 工作流設計

### Phase 2: 進階功能 (🚧 開發中)
- [ ] 情境模擬器
- [ ] 多輪對話優化
- [ ] 個性化推薦
- [ ] 數據可視化

### Phase 3: 企業級功能 (📋 規劃中)
- [ ] 用戶數據分析
- [ ] A/B 測試框架
- [ ] API 接口開發
- [ ] 移動端適配

## 🤝 貢獻指南

歡迎參與專案開發！請參考以下步驟：

1. Fork 本倉庫
2. 創建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 開啟 Pull Request

## 📄 許可證

本專案採用 MIT 許可證。詳見 [LICENSE](LICENSE) 文件。

## 🙏 致謝

- [Coze Studio](https://github.com/opencoze/coze-studio) - 優秀的開源 AI Agent 開發平台
- 所有貢獻者和測試用戶的寶貴反饋

## 📞 聯絡方式

- 專案維護者：[@samulee003](https://github.com/samulee003)
- 問題回報：[GitHub Issues](https://github.com/samulee003/coze-finance-agent/issues)

---

⭐ 如果這個專案對您有幫助，請給我們一個 Star！
