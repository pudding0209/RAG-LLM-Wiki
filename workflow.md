# Workflow

```mermaid
flowchart TD
 A[取得 PDF] --> B[檔名與文字抽取檢查]
 B --> C[逐篇 LLM 整理]
 C --> D[來源與術語檢查]
 D -->|不符| C
 D -->|通過| E[Wiki]
 E --> F[依教學主題查詢 Wiki]
 F --> G[組合簡報]
 G --> H[檢查頁數與來源對應]
 H -->|不符| F
 H -->|通過| I[發布前瀏覽器測試]
```

逐篇整理重複五次；來源不符回到整理；簡報不符回到 Wiki 查詢。將來源檢查提前至 Wiki 完成前，減少錯誤傳遞。實作是人工控制的 LLM 工作流與 Python 檢查，不是自動 LangGraph。