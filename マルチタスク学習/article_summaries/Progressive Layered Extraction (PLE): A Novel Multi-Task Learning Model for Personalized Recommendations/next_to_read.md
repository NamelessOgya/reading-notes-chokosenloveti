# 次に読むべき論文 (Next to Read)

本論文『**Progressive Layered Extraction (PLE): A Novel Multi-Task Learning Model for Personalized Recommendations**』(Tang et al., RecSys 2020) を引用・発展させた重要な後続論文（Cited by）の一覧です。

---

## 1. PLEのアーキテクチャ・ルーティングの直接的発展

### 📄 AdaTT: Adaptive Task-to-Task Fusion Network for Multitask Learning in Recommendations
- **著者**: Dan Li, Zheng Liu, et al. (Meta AI)
- **発表**: ACM SIGKDD 2023 (arXiv:2304.04959)
- **概要**:
  PLEの「共有Expert＋タスク固有Expert」構造をさらに一般化し、タスク固有モジュール間で直接的な適応的タスク間融合（Adaptive Task-to-Task Fusion）と残差接続を導入。複雑な複数タスク間の非対称な知識転移を高精度に学習する。
- **読む理由**: PLE以降にMeta等の産業界で提案された次世代MTLベースラインとの設計差を理解するため。

### 📄 STEM: Unleashing the Power of Embeddings for Multi-task Recommendation
- **著者**: Liangcai Su, Junwei Pan, Ximei Wang, Xi Xiao, Shijie Quan, Xihua Chen, Jie Jiang (Tencent)
- **発表**: AAAI 2024 (arXiv:2308.13537)
- **概要**:
  PLE（同じくTencent発）が隠れ層（Expert層）の分離に注力したのに対し、**埋め込み層（Embedding Table）レベルでタスク間の負の転移が起きている**ことを指摘。共有Embeddingとタスク固有Embeddingを分離し、勾配のストップ・ルーティングと組み合わせることでPLEをさらに上回る性能を達成。
- **読む理由**: PLEの「隠れ層分離」から「Embedding層分離」への発展を学ぶため。

### 📄 HoME: Hierarchy of Multi-Gate Experts for Multi-Task Learning at Kuaishou
- **著者**: Kuaishou Technology Research
- **発表**: arXiv / Industrial RecSys Track (2024)
- **概要**:
  快手（Kuaishou）の大規模ショート動画推薦において、PLE/MMoEが抱えるExpert崩壊（Expert Collapse）や表現の劣化を防ぐため、Feature-gate・Self-gate・階層型MoE構造を導入した実運用論文。
- **読む理由**: PLEを超大規模・多タスク（10タスク以上）の本番推薦へスケールさせる際の課題を学ぶため。

---

## 2. Two-Towerモデル・マルチシナリオ推薦への展開

### 📄 Mixture of Virtual-Kernel Experts for Multi-Objective User Profile Modeling (MVKE)
- **著者**: Zhenhui Xu, Meng Zhao, Liqun Liu, Lei Xiao, Xiaopeng Zhang, Bifeng Zhang (Tencent)
- **発表**: ACM SIGKDD 2022 (arXiv:2106.07356)
- **概要**:
  PLEと同じTencentから発表された、Two-Towerアーキテクチャ向けのマルチタスク表現学習手法。Virtual-Kernel Expertとゲート融合により、複数行動のユーザープロファイルを統合的に学習する。
- **読む理由**: PLEのようなMoE系MTL設計をTwo-Tower（Retrieval）へ落とし込む際のアプローチを学ぶため。

### 📄 PEPNet: Parameter and Embedding Personalized Network for Infusing with Personalized Prior Information
- **著者**: Jianxin Chang, Chenbin Zhang, Yiqun Hui, Dewei Leng, Yanan Niu, Yang Song, Kun Gai (Kuaishou)
- **発表**: ACM SIGKDD 2023 (arXiv:2302.01115)
- **概要**:
  マルチドメイン・マルチタスク推薦において、PLE等のMTLバックボーンと直交して組み込めるパーソナライズゲート機構（EPNet / PPNet）を提案し、ドメイン・タスク間のシーソー現象をさらに抑制。
- **読む理由**: マルチタスクだけでなく「マルチドメイン×マルチタスク」への拡張手法を把握するため。
