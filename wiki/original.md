# 原始 RAG 與現代簡化流程

原始 RAG 結合 DPR 與 BART，對 top-K 文件的生成機率做邊際化。RAG-Sequence 與 RAG-Token 的文件邊際化方式不同。現代常見的拼接提示詞流程是教學簡化，不等同原論文全部模型細節。

## 教學比喻／提示
不要把所有 RAG 實作都當成同一個演算法。

## 來源
- [S01 原始論文](https://arxiv.org/abs/2005.11401)，PDF 第 2–3 頁。

## 延伸閱讀
[為什麼需要 RAG？](intro.md) · [RAG 的三個步驟](pipeline.md) · [Embedding 與 DPR](retrieval.md) · [RAG 的限制](limits.md) · [Lost in the Middle](context.md) · [Self-RAG 與反思](selfrag.md)
