# 實際執行紀錄

以 Python/PyMuPDF 抽取五份上傳 PDF，LLM 依摘要及方法段落整理，接著程式讀回 Wiki 產生簡報。

- S01: 01_RAG.pdf，19 頁，抽取 69078 字元，PASS
- S02: 02_DPR.pdf，13 頁，抽取 55996 字元，PASS
- S03: 03_RAG_Survey.pdf，21 頁，抽取 109718 字元，PASS
- S04: 04_Self_RAG.pdf，30 頁，抽取 105720 字元，PASS
- S05: 05_Lost_in_the_Middle.pdf，18 頁，抽取 65417 字元，PASS
- intro: Wiki 內容出現在簡報且來源檔存在，PASS
- pipeline: Wiki 內容出現在簡報且來源檔存在，PASS
- retrieval: Wiki 內容出現在簡報且來源檔存在，PASS
- original: Wiki 內容出現在簡報且來源檔存在，PASS
- limits: Wiki 內容出現在簡報且來源檔存在，PASS
- context: Wiki 內容出現在簡報且來源檔存在，PASS
- selfrag: Wiki 內容出現在簡報且來源檔存在，PASS
- HTML 靜態檢查：10 個 section，Wiki 連結目標存在，PASS。未執行瀏覽器互動測試。

實際前置問題：上傳檔名為 .pdf.pdf，匯入時統一移除重複副檔名。原始內容未修改。
知識審查：生成前特別區分 DPR 內積與 cosine、Self-RAG 訓練與一般提示詞迴圈，以及 RAG 不保證正確。這是預防性檢查，不是觀測到多次模型錯誤。