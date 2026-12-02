# 次に読むべき論文 (Next to Read)

本論文『**Multi-Objective Personalized Product Retrieval in Taobao Search (MOPPR)**』(Zheng et al., arXiv:2210.04170, 2022) を引用・発展させた後続論文（Cited by）の一覧です。

---

## 1. 多目的Embedding-Based Retrieval（Two-Tower）の最新発展

### 📄 CSMF: Cascaded Selective Mask Fine-Tuning for Multi-Objective Embedding-Based Retrieval
- **著者**: (SIGIR 2025 採録)
- **発表**: ACM SIGIR 2025
- **概要**:
  MOPPRのような多目的EBRにおいて、露出・クリック・購買といったカスケード型マルチ目的の間で発生する表現の競合を抑えるため、選択的マスクを用いたカスケード・ファインチューニング手法を提案。
- **読む理由**: MOPPRの「単一ベクトル＋多目的Softmax」からさらに踏み込んだ、多目的EBRの最新チューニング手法を学ぶため。

### 📄 Enhancing Relevance of Embedding-based Retrieval at Walmart
- **著者**: Walmart Global Tech Research
- **発表**: ACM CIKM 2024
- **概要**:
  EC検索におけるTwo-Tower EBRの「関連性不足（Poor Relevance）」というMOPPRと同じ実務課題に対し、Walmartの大規模検索エンジンでハード負例構築や関連性制約付き学習を導入した事例論文。
- **読む理由**: Alibaba（Taobao）とWalmartという異なる大規模EC検索におけるEBR関連性向上のアプローチを比較するため。

### 📄 Relevance Filtering for Embedding-based Retrieval
- **著者**: (CIKM 2024 採録)
- **発表**: ACM CIKM 2024
- **概要**:
  EBRが引き起こしやすい関連性の低い候補（False Positives）の混入に対し、ANN検索および後段フィルタリングの段階で関連性を担保する手法を提案。
- **読む理由**: MOPPRのRelevance損失による学習時制御と、推論時フィルタリングの組み合わせを学ぶため。

---

## 2. RetrievalとPre-ranking（粗ランキング）のカスケード統合

### 📄 Rethinking the Role of Pre-ranking in Large-scale E-Commerce Searching System
- **著者**: Alibaba Search Team (arXiv 2023)
- **発表**: arXiv (2023)
- **概要**:
  MOPPRの7.3節（Retrievalから粗ランキングへの多目的展開）の流れを汲み、大規模EC検索におけるRetrieval・Pre-ranking・Rankingの役割分担と多目的カスケード最適化を再設計した研究。
- **読む理由**: Two-Tower Retrievalの多目的化が下流のPre-rankingやRankingとどう協調すべきかをシステム全体で理解するため。

### 📄 Beyond Relevance: Improving User Engagement by Personalization for Short-Video Search
- **著者**: (arXiv 2024)
- **発表**: arXiv (2024)
- **概要**:
  MOPPRを引用し、ショート動画検索のRetrieval/Rankingにおいて関連性だけでなくパーソナライズされたユーザーエンゲージメントを同時最適化する手法を探求。
- **読む理由**: EC検索（MOPPR）の多目的パーソナライズ検索が、動画・コンテンツ検索ドメインへどう応用されているかを知るため。
