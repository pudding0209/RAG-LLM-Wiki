# Embedding 與 DPR

DPR 使用兩個編碼器，分別將問題與文章片段轉成向量，以內積評分 sim(q,p)=E_Q(q)ᵀE_P(p)，選擇高分片段。單位向量的內積才等於 cosine similarity。

## 教學比喻／提示
例如「壞人」和「反派」可能語意接近，即使文字不同。

## 來源
- [S02 原始論文](https://arxiv.org/abs/2004.04906)，PDF 第 2–3 頁。

## 延伸閱讀
[為什麼需要 RAG？](intro.md) · [RAG 的三個步驟](pipeline.md) · [原始 RAG 與現代簡化流程](original.md) · [RAG 的限制](limits.md) · [Lost in the Middle](context.md) · [Self-RAG 與反思](selfrag.md)
