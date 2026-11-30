# RAG 的三個步驟

Indexing：將文件清理、切塊、向量化並建立索引。Retrieval：依問題找出相關的 top-k 片段。Generation：將問題與片段一同交給 LLM 生成答案。

## 教學比喻／提示
先整理圖書館，再找書，最後用找到的資料回答。

## 來源
- [S03 原始論文](https://arxiv.org/abs/2312.10997)，PDF 第 2–3 頁。

## 延伸閱讀
[為什麼需要 RAG？](intro.md) · [Embedding 與 DPR](retrieval.md) · [原始 RAG 與現代簡化流程](original.md) · [RAG 的限制](limits.md) · [Lost in the Middle](context.md) · [Self-RAG 與反思](selfrag.md)
