# 次に読むべき論文 (Next to Read)

OpenAlex API にて本論文（*DSelect-k: Differentiable Selection in the Mixture of Experts with Applications to Multi-Task Learning*, NeurIPS 2021）の被引用文献（Cited by: 215件、2026年時点）を確認した上で、本論文の「マルチタスク学習（MTL）× スパース MoE / 微分可能ルーティング」の文脈を発展させている重要論文、および異なる角度から課題にアプローチしている後続論文を厳選して列挙する。

---

## 1. マルチタスク学習における適応的スパース MoE の発展

### 1-1. AdaMV-MoE: Adaptive Multi-Task Vision Mixture-of-Experts
- **著者**: Tianlong Chen, Xuxi Chen, Xianzhi Du, Abdullah Rashwan, Fan Yang, Huizhong Chen, Zhangyang Wang, Yeqing Li
- **発表**: ICCV 2023 (DOI: `10.1109/iccv51070.2023.01591`)
- **関連性と読むべき理由**:
  DSelect-k は選択するエキスパート数の上限 $k$ をハイパーパラメータとして固定・指定する必要があるのに対し、AdaMV-MoE はタスクの難易度や学習の進行度に応じて**各タスクが活性化するエキスパート数（モデルのキャパシティ）を自動的に調整する**適応的マルチタスク MoE を提案している。DSelect-k の固定 $k$ 制約をさらに柔軟に発展させた研究として極めて関連性が高い。

### 1-2. M3ViT: Mixture-of-Experts Vision Transformer for Efficient Multi-Task Learning with Model-Accelerator Co-Design
- **著者**: Hanxue Liang, Zhiwen Fan, Rishov Sarkar, Ziyu Jiang, Tianlong Chen, Kai Zou, Yu Cheng, Cong Hao, Zhangyang Wang
- **発表**: NeurIPS 2022 (DOI: `10.52202/068431-2062`)
- **関連性と読むべき理由**:
  Vision Transformer (ViT) ベースのマルチタスク学習において、タスクごとにスパースなエキスパートを活性化する MoE 層を導入し、タスク間の干渉（gradient conflict）を軽減しつつハードウェアアクセラレータとの協調設計（co-design）によって推論効率を大幅に向上させた研究。DSelect-k が議論した「MTL におけるスパース MoE の計算効率と精度のトレードオフ」を ViT と実ハードウェアの文脈に拡張している。

---

## 2. スパース MoE の学習安定化・ルーティング設計の深化

### 2-1. ST-MoE: Designing Stable and Transferable Sparse Expert Models
- **著者**: Barret Zoph, Irwan Bello, Sameer Kumar, Nan Du, Yanping Huang, Jeff Dean, Noam Shazeer, William Fedus
- **発表**: arXiv 2022 (`2202.08906`, DOI: `10.48550/arxiv.2202.08906`)
- **関連性と読むべき理由**:
  DSelect-k が指摘した「Top-k ルーティングに伴う学習の不安定性」という核心的課題に対し、大規模言語モデル（エンコーダ・デコーダ型 MoE）の文脈から **Router z-loss** などの正則化手法やアーキテクチャ設計指針によって学習安定性とマルチタスク転移性能を両立するアプローチを提案している。DSelect-k（ゲート構造そのものを連続微分可能化）とは異なる角度（損失設計・最適化安定化）からの解決策を比較理解するのに最適。

### 2-2. Modular Deep Learning
- **著者**: Jonas Pfeiffer, Sebastian Ruder, Ivan Vulić, Edoardo Maria Ponti
- **発表**: TMLR 2023 (arXiv:`2302.11529`, DOI: `10.48550/arxiv.2302.11529`)
- **関連性と読むべき理由**:
  マルチタスク学習・転移学習におけるモジュラー構造（MoE、Adapter、LoRA、ルーティング関数）を統一的に体系化したサーベイ・フレームワーク論文。DSelect-k のような微分可能ルーティング関数が、より広い「モジュラー深層学習」の中でどのような位置づけにあり、他のルーティング手法（ソフト・ハード・確率的）とどう対比されるかを俯瞰できる。

---

## 3. マルチタスク学習・推薦システムにおける異なるアプローチと最新動向

### 3-1. AdaMerging: Adaptive Model Merging for Multi-Task Learning
- **著者**: Enneng Yang, Zhenyi Wang, Li Shen, Shiwei Liu, Guibing Guo, Xingwei Wang, Dacheng Tao
- **発表**: ICLR 2024 (arXiv:`2310.02575`, DOI: `10.48550/arxiv.2310.02575`)
- **関連性と読むべき理由**:
  DSelect-k が「同時学習時にゲートでパラメータ共有構造を学ぶ（Multi-gate MoE）」アプローチをとるのに対し、AdaMerging は個別タスクで学習済みモデルをエントロピー最小化によって適応的に重み統合（Model Merging）する全く異なる角度から MTL の負の転移問題に取り組んでいる。パラメータ共有の代替パラダイムとして比較価値が高い。

### 3-2. Multi-Task Deep Recommender Systems: A Survey
- **著者**: Yuhao Wang, Ha Tsz Lam, Yi Wong, Ziru Liu, Xiangyu Zhao, Yichao Wang, Bo Chen, Huifeng Guo, Ruiming Tang
- **発表**: ACM Computing Surveys 2026 (DOI: `10.1145/3846376`)
- **関連性と読むべき理由**:
  DSelect-k の主要な応用先である大規模マルチタスク推薦システム（MMoE、PLE、DSelect-k などの系譜）におけるアーキテクチャ設計・最適化手法・実運用課題を網羅的に整理した最新サーベイ。DSelect-k 以降の推薦システム向けマルチタスク共有構造の進化を把握するのに有用である。
