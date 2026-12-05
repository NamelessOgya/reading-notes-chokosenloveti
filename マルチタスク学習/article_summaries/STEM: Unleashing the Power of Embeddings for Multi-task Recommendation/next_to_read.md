# 次に読むべき論文（Next to Read）

対象論文『**STEM: Unleashing the Power of Embeddings for Multi-task Recommendation**』（AAAI 2024 / arXiv:2308.13537）を実際に引用している後続研究（Cited by、OpenAlex API にて実在確認済み：総被引用数 76 件）の中から、本論文の「埋め込みレベルの分離・表現学習」や「マルチタスク推薦の負の転移・MoE 設計」を発展させている重要論文、および異なる角度からアプローチしている論文を厳選して列挙する。

---

## 1. 同著者チームによる埋め込み表現のさらなる深掘り（発展研究）

### Ads Recommendation in a Collapsed and Entangled World
- **著者**: Junwei Pan, Wei Xue, Ximei Wang, Haibin Yu, Xun Liu, Shijie Quan, Xueming Qiu, Dapeng Liu, Lei Xiao, Jie Jiang（Tencent Inc.）
- **発表**: KDD 2024（被引用数: 55）
- **リンク**: [https://doi.org/10.1145/3637528.3671607](https://doi.org/10.1145/3637528.3671607)
- **読むべき理由**: STEM の共著者ら（Tencent 広告チーム）による包括的な実産業論文。マルチタスク推薦における「埋め込みのエンタングルメント（Entanglement：タスク間の干渉）」だけでなく「埋め込みの次元崩壊（Dimensional Collapse）」という現象を体系的に分析し、STEM を含む埋め込み表現学習のベストプラクティスを大規模広告システム上で整理している。STEM の理論的背景と実務展開を深く理解する上で必読。

---

## 2. MoE・ゲート構造・Expert 設計を発展させたマルチタスク推薦（手法の発展）

### HoME: Hierarchy of Multi-Gate Experts for Multi-Task Learning at Kuaishou
- **著者**: Xu Wang, Jiangxia Cao, Zhiyi Fu, Kun Gai, Guorui Zhou（Kuaishou）
- **発表**: KDD 2025（被引用数: 61）
- **リンク**: [https://doi.org/10.1145/3690624.3709416](https://doi.org/10.1145/3690624.3709416)
- **読むべき理由**: 快手（Kuaishou）のショート動画推薦における大規模マルチタスク学習の実践と課題をまとめた論文。STEM が埋め込み層の分離に着目したのに対し、HoME は MoE における Expert の崩壊（Expert Collapse）やゲート退化を解決するために、階層的マルチゲート Expert（Hierarchy of Multi-Gate Experts）と特徴量正規化・ゲート設計を導入している。産業界における PLE / STEM 以降の最新デファクト構造を把握できる。

### Bagging-Expert Network for Multi-Task Learning: A Depolarization Solution in Multi-Gate Mixture-of-Experts
- **著者**: Gong-Duo Zhang, Ruiqing Chen, Qian Zhao, et al.
- **発表**: AAAI 2025（被引用数: 6）
- **リンク**: [https://doi.org/10.1609/aaai.v39i21.34395](https://doi.org/10.1609/aaai.v39i21.34395)
- **読むべき理由**: MMoE / PLE / STEM 系の MoE ベース MTL において、ゲート重みが一部の Expert に偏る「分極化（Polarization）」問題を分析し、Bagging の考え方を取り入れた Expert ネットワークで脱分極化（Depolarization）を図る後続研究。ゲート設計の観点からの補完的なアプローチとして有用。

### MIT: A Multi-Tower Information Transfer Framework Based on Hierarchical Task Relationship Modeling
- **著者**: Rui Kun Zhou, Hao Wang, Wei Guo, et al.
- **発表**: WWW 2025（被引用数: 9）
- **リンク**: [https://doi.org/10.1145/3701716.3715249](https://doi.org/10.1145/3701716.3715249)
- **読むべき理由**: タスク間の階層的な依存関係を明示的にモデル化する Multi-Tower 情報転移フレームワーク。STEM のような「埋め込み＋Stop-Gradient ゲートによる並列的な知識転移」とは異なり、タスク間の階層構造を利用した情報伝達に焦点を当てている。

---

## 3. 異なる角度からのアプローチ（動的パラメータ生成・マルチシナリオ・最適化）

### Paragon: Parameter Generation for Controllable Multi-Task Recommendation
- **著者**: Chenglei Shen, Jiahao Zhao, Zhang Xiao, Weijie Yu, et al.
- **発表**: RecSys 2025（被引用数: 17）
- **リンク**: [https://doi.org/10.1145/3705328.3748069](https://doi.org/10.1145/3705328.3748069)
- **読むべき理由**: プラットフォームやユーザーの要求（精度と多様性のバランスなど）が動的に変化する実務環境において、再学習なしでタスク重み付けを制御可能にするパラメータ生成（HyperNetwork 的アプローチ）を提案。固定の埋め込み・Expert 構造を用いる STEM とは異なる「制御可能なマルチタスク推薦」の最新潮流を学べる。

### Combinatorial Optimization Perspective based Framework for Multi-behavior Recommendation
- **著者**: Chenhao Zhai, Chang Meng, Yu Yang, Kexin Zhang, et al.
- **発表**: KDD 2025（被引用数: 37）
- **リンク**: [https://doi.org/10.1145/3690624.3709278](https://doi.org/10.1145/3690624.3709278)
- **読むべき理由**: 複数行動（クリック・お気に入り・購入など）を扱うマルチ行動推薦において、補助行動からの負の転移を「組合せ最適化」の視点から定式化して解決するアプローチ。STEM のアーキテクチャ的解決策とは異なる数理最適化的な視点を提供する。

### LLM4MSR: An LLM-Enhanced Paradigm for Multi-Scenario Recommendation
- **著者**: Yuhao Wang, Yichao Wang, Zichuan Fu, Xiangyang Li, et al.
- **発表**: CIKM 2024（被引用数: 48）
- **リンク**: [https://doi.org/10.1145/3627673.3679743](https://doi.org/10.1145/3627673.3679743)
- **読むべき理由**: マルチタスク推薦と密接に関連するマルチシナリオ推薦（MSR）において、LLM を活用してシナリオ固有・共有の表現を強化する新パラダイム。ID 埋め込みの分離に焦点を当てた STEM に対し、意味表現（LLM）でシナリオ間の知識転移と差別化を行う対照的なアプローチ。

---

## 4. 分野全体の体系的サーベイ（STEM を含む位置づけの把握）

### Multi-Task Deep Recommender Systems: A Survey
- **著者**: Yuhao Wang, Ha Tsz Lam, Yi Wong, Ziru Liu, et al.
- **発表**: ACM Computing Surveys 2026（被引用数: 88）
- **リンク**: [https://doi.org/10.1145/3846376](https://doi.org/10.1145/3846376)
- **読むべき理由**: 深層マルチタスク推薦システム全般を網羅する最新の包括的サーベイ論文。Shared-Bottom、MMoE、PLE から STEM をはじめとする埋め込み分離型・最新 MoE 型モデルまでを体系的に分類しており、今後の研究ロードマップを俯瞰するのに最適。
