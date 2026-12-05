# 次に読むべき論文（Next to Read）

対象論文『CSMF: Cascaded Selective Mask Fine-Tuning for Multi-Objective Embedding-Based Retrieval』（SIGIR 2025, DOI: `10.1145/3726302.3729939`）について、OpenAlex API により実在する被引用論文（Cited by）を調査した結果、2025年〜2026年にかけて **12件の被引用論文** が確認された。その中から、マルチタスク学習・疎なコンバージョンモデリング・大規模検索（Retrieval）および著者グループ（Alibaba International Digital Commerce Group）の後続展開の観点で特に重要な論文を以下に厳選してまとめる。

---

## 1. マルチタスク推薦の体系的サーベイ（CSMFを引用）

### Advances and challenges of multi-task learning method in recommender systems: A survey
- **著者**: Mingzhu Zhang, Ruiping Yin, Zhen Yang, Yipeng Wang
- **発表**: *Neurocomputing* (2025)
- **DOI**: `10.1016/j.neucom.2025.132510`
- **関連性・読む理由**: 推薦システムにおけるマルチタスク学習（MTL）の最新動向・課題を網羅したサーベイ論文であり、CSMFも引用されている。CSMFが取り組んだ「カスケード型マルチ目的」「勾配衝突・負の転移」「検索（Retrieval）段階とランキング段階でのMTLの差異」を業界全体の文脈で位置づけるのに最適である。

---

## 2. 検索（Retrieval）段階の別アプローチ（CSMFを引用）

### MISS: Multi-Modal Tree Indexing and Searching with Lifelong Sequential Behavior for Retrieval Recommendation
- **著者**: Chengcheng Guo, Junda She, Kuo Cai, Shiyao Wang, Qigen Hu ほか
- **発表**: *CIKM 2025* (ACM International Conference on Information and Knowledge Management)
- **DOI**: `10.1145/3746252.3761528`
- **関連性・読む理由**: CSMFと同じ大規模推薦のRetrieval（検索）段階を対象としつつ、Two-Tower＋ANNの枠組みを超えた「マルチモーダル木構造インデックス」と「長期（Lifelong）行動系列モデリング」という異なる角度から検索性能とシステム効率の両立を図っている。CSMFのTwo-Towerベース検索と対比して読むことで、次世代Retrievalアーキテクチャの選択肢を比較できる。

---

## 3. 疎なコンバージョン・多目的行動モデリングへの発展（CSMF著者らによる後続研究）

### RCLRec: Reverse Curriculum Learning for Modeling Sparse Conversions in Generative Recommendation
- **著者**: Yulei Huang, Hao Deng, Haibo Xing, Jinxin Hu, Chuanfei Xu ほか（CSMF著者チームによる後続研究）
- **発表**: *SIGIR 2026*
- **DOI**: `10.1145/3805712.3809887`
- **関連性・読む理由**: CSMFの筆頭著者ら（Hao Deng, Haibo Xing, Jinxin Hu）が、CSMFで扱った「露出→クリック→コンバージョンにおける極端なコンバージョン疎性」という課題を生成推薦（Generative Recommendation: GR）のパラダイムへ展開した最新作。逆カリキュラム学習（Reverse Curriculum Learning）を用いて疎なコンバージョン信号を効果的に学習する手法を提案しており、EBRからGRへの移行に伴うマルチ目的最適化の進化を追う上で必読である。

### MDGR: Masked Diffusion Generative Recommendation
- **著者**: Lingyu Mu, Hao Deng, Haibo Xing, Jinxin Hu, Yu Zhang ほか（CSMF著者チームによる後続研究）
- **発表**: *RecSys 2026*
- **DOI**: `10.1145/3773078.3831862`
- **関連性・読む理由**: 同じくCSMF著者チームによる生成推薦への展開論文。自己回帰デコーディングの限界を克服するため、マスク付き拡散モデル（Masked Diffusion）を導入して多面的なアイテム属性間の大域的依存関係を捉える。CSMFにおける「選択的マスク」の発想から、生成推薦における「マスク拡散」へと研究テーマがどう発展したかを知る手がかりになる。

### LWGR: Lagrangian-Constrained Personalized World Knowledge for Generative Recommendation
- **著者**: Lingyu Mu, Hao Deng, Haibo Xing, Kaican Lin, Zhitong Zhu ほか
- **発表**: *SIGIR 2026*
- **DOI**: `10.1145/3805712.3809677`
- **関連性・読む理由**: 同じくCSMF著者チームによるSIGIR 2026論文。LLMの世界知識を生成推薦に統合する際に生じる「意味知識とユーザー行動シグナルの衝突」をラグランジュ制約付き最適化で制御しており、CSMFのAML（目的間衝突の制御）と問題意識を共有する発展研究である。

---

## 4. マルチステージ・マルチ目的推薦からエージェント型推薦へのパラダイム転換（CSMFを引用）

### Rethinking Recommendation Paradigms: From Pipelines to Agentic Recommender Systems
- **著者**: Jinxin Hu, Hao Deng, Lingyu Mu, Hao Zhang, Shizhun Wang ほか
- **発表**: arXiv:2603.26100 (2026)
- **URL**: https://arxiv.org/abs/2603.26100
- **関連性・読む理由**: CSMFの責任著者（Jinxin Hu）や筆頭著者（Hao Deng）らが、従来の検索・ランキングの固定パイプラインや静的マルチ目的最適化の限界を論じ、多様な商業制約・マルチ目的要件を自律的に最適化し続ける「Agentic Recommender Systems」を提案したポジション・フレームワーク論文。CSMFのような静的パイプライン最適化の先にどのような産業推薦の将来像があるかを俯瞰できる。
