# 次に読むべき論文 (Next to Read)

本論文『**Recommending What Video to Watch Next: A Multitask Ranking System**』(Zhao et al., RecSys 2019) を引用・発展させた重要な後続論文（Cited by）の一覧です。

---

## 1. マルチタスクアーキテクチャおよび学習安定性の発展

### 📄 Progressive Layered Extraction (PLE): A Novel Multi-Task Learning (MTL) Model for Personalized Recommendations
- **著者**: Hongyan Tang, Junning Liu, Ming Zhao, Xudong Gong (Tencent)
- **発表**: ACM RecSys 2020 (Best Long Paper Award, DOI: 10.1145/3383313.3412236)
- **概要**:
  YouTube論文で実用化されたMMoEの課題である「シーソー現象（負の転移）」を、共有Expertとタスク固有Expertの明示的分離および多層ルーティングによって抜本的に解決した動画推薦向けMTLモデル。
- **読む理由**: MMoEベースの大規模動画ランキングの次のデファクトスタンダードを理解するため。

### 📄 Improving Training Stability for Multitask Ranking Models in Recommender Systems
- **著者**: Jiaxi Tang, Yoel Drori, Daryl Chang, Maheswaran Sathiamoorthy, Justin Gilmer, Li Wei, Xinyang Yi, Lichan Hong, Ed H. Chi (Google / YouTube)
- **発表**: ACM SIGKDD 2023 (arXiv:2302.09178)
- **概要**:
  本論文の著者グループ自身による後続研究。YouTubeの大規模マルチタスクランキングモデルで発生する学習不安定性（勾配爆発・損失発散）の原因を理論・実証的に分析し、ClippingやNormalization等の具体的対策を提示している。
- **読む理由**: 本論文の5.2.4節で言及された「大規模分散学習におけるマルチタスクモデルの不安定性」の最新解決策を学ぶため。

---

## 2. ポジションバイアス・選択バイアス除去（Debiasing）の発展

### 📄 PAL: a position-bias aware learning framework for CTR prediction in live recommender systems
- **著者**: Huifeng Guo, Jinkai Yu, Qing Liu, Ruiming Tang, Yuzhou Zhang (Huawei)
- **発表**: ACM RecSys 2019 (Concurrent Work, DOI: 10.1145/3298689.3347033)
- **概要**:
  同時期に発表されたポジションバイアス除去フレームワーク。Shallow Towerによる加算分解ではなく、クリック確率を「閲覧確率（Position依存）」と「閲覧後の関連性クリック確率」の積としてモデル化する。
- **読む理由**: Shallow Tower（ロジット加算）と乗算型分解（PAL）の設計思想の違いを比較するため。

### 📄 Unbiased Learning to Rank in Feeds Recommendation
- **著者**: Yunan Zhang, Le Yan, Zhen Qin, Honglei Zhuang, Jiaming Shen, Xuanhui Wang, Michael Bendersky, Marc Najork (Google)
- **発表**: ACM WSDM 2023
- **概要**:
  フィード型推薦におけるポジションバイアスやコンテキスト依存の選択バイアスに対し、Shallow Towerアプローチを含む不偏ランキング学習（ULTR）の一般化と反実仮想評価を体系的に検証している。
- **読む理由**: Shallow Towerでモデル化できるバイアスの限界と、より高度な不偏ランキング手法への橋渡しを学ぶため。

---

## 3. 長期ユーザー満足度と強化学習・探索への展開

### 📄 SlateQ: A Tractable Decomposition for Reinforcement Learning with Recommendation Sets
- **著者**: Eugene Ie, Vihan Jain, Jing Wang, Sanmit Narayanan, Ritesh Agarwal, Rui Wu, Heng-Tze Cheng, Tushar Chandra, Craig Boutilier (Google)
- **発表**: IJCAI 2019 / 関連後続研究 (YouTube RL Ranking)
- **概要**:
  単発のクリック・視聴時間だけでなく、セッション全体を通じた長期的なユーザーエンゲージメントを強化学習で最適化する枠組み。
- **読む理由**: Point-wiseなマルチタスク予測から、リスト全体・長期効用最適化への発展方向を掴むため。
