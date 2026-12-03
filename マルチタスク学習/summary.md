# マルチタスク学習（レコメンド・Two-Towerモデル周辺） 調査まとめ

## 要約

本ドキュメントでは、`./マルチタスク学習/article_summaries/` 配下にまとめた **計6本** の重要論文（2018年〜2022年）を対象に、レコメンドおよび検索システムにおけるマルチタスク学習（Multi-Task Learning: MTL）の発展系譜と相互関係を整理する。

全体の潮流は大きく2段階に分かれる。前半（2018〜2020年）では、主に **ランキング段** において「タスク間の負の転移・シーソー現象の克服（**MMoE → YouTube Multitask Ranking → PLE**）」と「順序依存ファネルにおけるサンプル選択バイアス・データスパース性の克服（**ESMM**）」という2大基盤が確立された。後半（2022年）では、これらの知見が **Two-Towerモデル（Retrieval / ユーザープロファイリング段）** へと波及し、**ネットワーク構造側を分岐させるアプローチ（MVKE）** と、**サンプル構築・損失関数側で階層的多目的を解くアプローチ（MOPPR）** という対照的な2つの設計パラダイムへ発展している。

---

## 年表

詳細なCSVファイルは [timeline.csv](./timeline.csv) に出力しています。

| 発表年 | 発表場所 | 提案モデル | 論文名 | 概要 | リンク |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 2018 | KDD 2018 | **MMoE** | Modeling Task Relationships in Multi-task Learning with Multi-gate Mixture-of-Experts | 複数Expertとタスク別Softmaxゲートにより、タスク相関に応じたパラメータ共有・分離を自動学習し負の転移を軽減。 | [summary.md](./article_summaries/Modeling%20Task%20Relationships%20in%20Multi-task%20Learning%20with%20Multi-gate%20Mixture-of-Experts/summary.md) |
| 2018 | SIGIR 2018 | **ESMM** | Entire Space Multi-Task Model: An Effective Approach for Estimating Post-Click Conversion Rate | 露出→クリック→購買の順序依存を活用し、$\text{pCTCVR} = \text{pCTR} \times \text{pCVR}$ とEmbedding共有で全空間CVR学習を実現。 | [summary.md](./article_summaries/Entire%20Space%20Multi-Task%20Model:%20An%20Effective%20Approach%20for%20Estimating%20Post-Click%20Conversion%20Rate/summary.md) |
| 2019 | RecSys 2019 | **MMoE + Shallow Tower** | Recommending What Video to Watch Next: A Multitask Ranking System | 共有隠れ層の上段にMMoE＋10% Gate Dropoutを配置してYouTube本番へ展開し、Shallow Towerでポジションバイアスを分離。 | [summary.md](./article_summaries/Recommending%20What%20Video%20to%20Watch%20Next:%20A%20Multitask%20Ranking%20System/summary.md) |
| 2020 | RecSys 2020 | **CGC / PLE** | Progressive Layered Extraction (PLE): A Novel Multi-Task Learning Model for Personalized Recommendations | 共有Expertとタスク固有Expertを明示分離（CGC）し、下位層の共有ゲートで多層に段階的抽出・分離（PLE）してシーソー現象を解消。 | [summary.md](./article_summaries/Progressive%20Layered%20Extraction%20(PLE):%20A%20Novel%20Multi-Task%20Learning%20Model%20for%20Personalized%20Recommendations/summary.md) |
| 2022 | KDD 2022 | **MVKE** | Mixture of Virtual-Kernel Experts for Multi-Objective User Profile Modeling | Two-TowerのUser Towerに共有/固有VKEとタグ埋め込み駆動のタスク別VKGを導入し、トピック×行動の2次元多目的学習を実現。 | [summary.md](./article_summaries/Mixture%20of%20Virtual-Kernel%20Experts%20for%20Multi-Objective%20User%20Profile%20Modeling/summary.md) |
| 2022 | arXiv 2022 | **MOPPR** | Multi-Objective Personalized Product Retrieval in Taobao Search | 1ページビュー単位の全空間マルチポジティブサンプルと4目的改良Softmax損失により、Two-Tower候補生成段から多目的最適化を実現。 | [summary.md](./article_summaries/Multi-Objective%20Personalized%20Product%20Retrieval%20in%20Taobao%20Search/summary.md) |

---

## 引用関係

各論文の参考文献リストから直接の引用関係（実線矢印：下＝引用された古い論文、上＝引用した新しい論文）を抽出し、発表年代別に色分けした有向非巡回グラフ（DAG）として以下に示す。なお、**MOPPR (2022)** は他の5論文への直接引用を持たず、Two-Tower検索（DSSM / YouTube DNN / Facebook EBR / Taobao MGDSPR）および多目的最適化（Pareto-Efficient Rec）の文脈から独立して発展した系譜である。

```mermaid
graph BT
    classDef y2018 fill:#FFF9C4,stroke:#333,stroke-width:1px,color:#000;
    classDef y2019 fill:#E8F5E9,stroke:#333,stroke-width:1px,color:#000;
    classDef y2020 fill:#E3F2FD,stroke:#333,stroke-width:1px,color:#000;
    classDef y2022 fill:#F3E5F5,stroke:#333,stroke-width:1px,color:#000;

    MMOE["MMoE (2018, KDD / Google)"]:::y2018
    ESMM["ESMM (2018, SIGIR / Alibaba)"]:::y2018
    YT19["YouTube Multitask Ranking (2019, RecSys / Google)"]:::y2019
    PLE["PLE / CGC (2020, RecSys / Tencent)"]:::y2020
    MVKE["MVKE (2022, KDD / Tencent)"]:::y2022
    MOPPR["MOPPR (2022, arXiv / Alibaba)"]:::y2022

    MMOE --> YT19
    MMOE --> PLE
    ESMM --> PLE
    YT19 --> PLE
    MMOE --> MVKE
    ESMM --> MVKE
    YT19 --> MVKE
    PLE --> MVKE
```

---

## 研究の相互関係

本テーマの6論文は、**「① ランキング段におけるMoE系アーキテクチャの進化」「② 順序行動ファネルの全空間モデリング」「③ Two-Tower（Retrieval）段へのマルチタスク展開」** の3つの軸で有機的に結びついている。

### 1. MoE系マルチタスク構造の進化（MMoE → YouTube 2019 → PLE）
- **出発点（MMoE, 2018）**: 従来の Shared-Bottom が低相関タスクで負の転移を起こす課題に対し、複数の Expert とタスク別 Softmax Gate を導入し、データから動的に共有度合いを学習する枠組みを確立した。
- **大規模本番化とバイアス分離（YouTube Multitask Ranking, 2019）**: MMoE をそのまま超高次元マルチモーダル入力に繋ぐ計算コスト問題に対し「1層の共有隠れ層の上段に MMoE を配置」する実務設計を導入。さらに分散学習でのゲート分極を防ぐ **10% Gate Dropout** や、ポジションバイアスを切り離す **Shallow Tower** を組み合わせ、大規模動画推薦での実用性を証明した。
- **シーソー現象の抜本解消（PLE, 2020）**: MMoE では全 Expert が全タスクに共有されているため、複雑な相関下では依然として片方のタスクが他方を犠牲にする「シーソー現象」が残ることを実証。**共有 Expert とタスク固有 Expert の明示的分離（CGC）** と、下位層の共有ゲートを経由して段階的に深い共通表現を抽出・分離する **多層プログレッシブルーティング（PLE）** により、MoE系MTLの決定版となった。

### 2. 順序行動ファネルの全空間モデリング（ESMM → PLE・MVKE・MOPPR への波及）
- **ESMM (2018)** は、「露出 → クリック → 購買」という順序依存関係に着目し、クリック後データのみで CVR を学習することによる **サンプル選択バイアス（SSB）** と **データスパース性（DS）** を、$\text{pCTCVR} = \text{pCTR} \times \text{pCVR}$ の全空間同時学習と Embedding 共有で解決した。
- この「順序ファネル・異種サンプル空間をどう扱うか」という問題意識は後続研究すべてに波及している：
  - **PLE (2020)** は異種サンプル空間に対するマスク付き結合損失（ $\delta_{k}^{i} \in \{0, 1\}$ ）と動的損失重みで対処した。
  - **MVKE (2022)** は「深いタスク（CVR）が浅いタスク（CTR）の VKE の多くを包含する」という非対称な Expert 割り当て（CTR: 1〜3、CVR: 2〜5）で順序依存を構造に組み込んだ。
  - **MOPPR (2022)** は1ページビュー内の「購買・クリック・非クリック露出・未露出・ランダム負例」を同一サンプルへ統合し、Retrieval 段で全空間ファネルを再現した。

### 3. Two-Tower（Retrieval）におけるマルチタスク学習の2大パラダイム（MVKE vs. MOPPR）
ランキング段で発展した MTL を、ユーザー側とアイテム側が分離した **Two-Towerモデル** へ持ち込む際、2022年の2論文は極めて対照的なアプローチをとっている。

| 観点 | MVKE (Tencent, KDD 2022) | MOPPR (Alibaba, arXiv 2022) |
| :--- | :--- | :--- |
| **マルチタスク化の場所** | **ネットワーク構造側**（User Tower 内の分岐） | **サンプル構築＋損失関数側**（タワー出力は1本） |
| **ベースとなる思想** | MMoE / PLE（CGC）の共有＋固有 Expert 構造 | 全空間ファネル（ESMM的発想）＋ List-wise Softmax |
| **タワー出力の形式** | ユーザー側 $K$ 本の VKE 出力 ＋ タグ側タスク別埋め込み＆VKG重み | ユーザー・クエリ側 1 本（128次元）× 商品側 1 本（128次元） |
| **強み・適した用途** | タスクごとに異なる表現空間を持ちつつ、Virtual Kernel 経由でタワー間相互作用を補強できる（ユーザープロファイリング・複数目的マッチング向き） | 既存の単一ベクトル ANN インフラ（内積検索）を一切変えずに、「購買＞クリック＞露出＞関連＞無関連」の階層序列や GMV 最大化を埋め込める（超大規模EC検索 Retrieval 向き） |

このように、**「単一 ANN インデックスのシンプルさを優先して損失・サンプル設計で多目的化する MOPPR 型」** と、**「事前計算の空間コスト $O(k \cdot |\mathcal{U}|)$ を許容してネットワーク構造側でタスク別・トピック別の表現力を高める MVKE 型」** の2軸を把握しておくことで、実務の Two-Tower レコメンドにおけるマルチタスク設計の選択肢を網羅的に見通すことができる。
