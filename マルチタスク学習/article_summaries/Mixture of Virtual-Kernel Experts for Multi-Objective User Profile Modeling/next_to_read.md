# 次に読むべき論文 (Next to Read)

本論文『**Mixture of Virtual-Kernel Experts for Multi-Objective User Profile Modeling (MVKE)**』(Xu et al., KDD 2022) を引用・発展させた後続論文（Cited by）の一覧です。

---

## 1. マルチエンベディング・多目的Two-Tower Retrievalへの最新発展

### 📄 CSMF: Cascaded Selective Mask Fine-Tuning for Multi-Objective Embedding-Based Retrieval
- **著者**: (SIGIR 2025 採録)
- **発表**: ACM SIGIR 2025
- **概要**:
  多目的Embedding-Based Retrieval（Two-Tower）において、カスケード型ファネル（クリック・購買等）に応じた選択的マスクファインチューニングを導入し、複数目的間の表現干渉を抑えながらRetrieval精度を向上させる手法。
- **読む理由**: MVKEのような多目的Two-Tower表現学習を、より汎用的なEBR（Embedding-Based Retrieval）へ発展させた最新手法を学ぶため。

### 📄 Optimizing Recall or Relevance? A Multi-Task Multi-Head Approach for Item-to-Item Retrieval in Recommendation
- **著者**: (KDD 2025 採録)
- **発表**: ACM SIGKDD 2025
- **概要**:
  Two-Tower / I2I Retrievalにおいて、Recall（網羅性）とRelevance（意味的関連性）という異なる目的をマルチタスク・マルチヘッド構造で同時最適化するアプローチ。
- **読む理由**: MVKEの「複数VKE（マルチヘッド的表現）」の発想が、アイテム間検索や最新の多目的Retrievalでどう応用されているかを知るため。

### 📄 Synergizing Implicit and Explicit User Interests: A Multi-Embedding Retrieval Framework at Pinterest
- **著者**: Pinterest Research
- **発表**: ACM SIGKDD 2025
- **概要**:
  PinterestのTwo-Tower Retrievalにおいて、暗黙的興味（Differentiable Clustering Module）と明示的興味（Conditional Retrieval）を複数のユーザー埋め込み（Multi-Embedding）で統合するフレームワーク。
- **読む理由**: MVKEと同様に「単一ユーザーベクトルでは多面的な興味を表せない」という課題を、Pinterestが最新のマルチエンベディングRetrievalでどう解決したか比較するため。

---

## 2. ユーザープロファイリング・長期多興味モデリングの発展

### 📄 A Feature-Based Coalition Game Framework with Privileged Knowledge Transfer for User-tag Profile Modeling
- **著者**: Xianghui Zhu et al.
- **発表**: ACM SIGKDD 2023
- **概要**:
  MVKEを直接引用し、ユーザータグプロファイルモデリングにおけるタスク・トピック間のデータギャップ問題を、特徴量ベースの協力ゲーム理論と特権知識転移（Privileged Knowledge Transfer）によって解決する手法。
- **読む理由**: MVKEと同じ「大規模ユーザープロファイリング（Tagging）」タスクにおける後続の発展手法を学ぶため。

### 📄 Trinity: Syncretizing Multi-/Long-Tail/Long-Term Interests All in One
- **著者**: ByteDance Research
- **発表**: ACM SIGKDD 2024
- **概要**:
  大規模推薦のRetrieval段階において、複数興味（Multi-interest）・ロングテール興味・長期興味を統合的にモデリングする実運用フレームワーク。
- **読む理由**: ユーザーの多面的な興味を大規模Retrievalで扱う最新の産業界アーキテクチャを把握するため。
