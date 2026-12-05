# STEM: Unleashing the Power of Embeddings for Multi-task Recommendation

- **著者**: Liangcai Su, Junwei Pan, Ximei Wang, Xi Xiao, Shijie Quan, Xihua Chen, Jie Jiang（Tsinghua University / Tencent Inc.）
- **arXiv ID**: [2308.13537](https://arxiv.org/abs/2308.13537)（AAAI 2024 採択）
- **公式コード**: [https://github.com/LiangcaiSu/STEM](https://github.com/LiangcaiSu/STEM)

---

## 背景

推薦システムにおいて、マルチタスク学習（Multi-Task Learning: MTL）は複数の目的（例：`Like`、`Share`、`Finish` など）を同時に最適化し、タスク間の知識転移によって各タスクの予測性能を向上させる手法として広く利用されている。しかし、先行研究ではマルチタスクモデルが単一タスクモデル（Single-Task）の性能を下回る **負の転移（Negative Transfer）** や **シーソー現象（Seesaw Phenomenon）** が課題として指摘されてきた。

従来の MTL 推薦モデル（Embedding–Expert–Gate–Tower アーキテクチャ）は、負の転移を緩和するためにタスク固有モジュールを上流から下流へと徐々に配置してきた。

- **Tower レベルのタスク固有化**: Shared-Bottom や OMoE、Cross-stitch など。各タスクが独立した Tower を持つが、それ以外のパラメータはすべて共有する。
- **Gate レベルのタスク固有化**: MMoE、Dselect-k、MoSE、MT-FwFM など。各タスクに独立した Gating Network を導入し、共有 Expert の出力を重み付け統合する。
- **Expert レベルのタスク固有化**: PLE、PFE、MLPR、TAML、SNR、CSRec など。共有 Expert に加えてタスク固有の Expert を導入する。

しかし、これらの既存手法には以下の2つの重要な盲点があった。

1. **サンプル内部の多様性の見落とし（「どこで負の転移が起きているか」の未解明）**:
   既存研究はデータセット全体で負の転移を評価しており、タスク間のフィードバック量の相対関係による違いを分析していなかった。本論文では、TikTok データセット（`Finish` と `Like` の2タスク）のテストサンプルを、各タスクの単一タスクモデルが予測する期待正例フィードバックの相対差（10等分バケットのインデックス差 $b(f_{A}(x)) - b(f_{B}(x))$）に基づき、以下の3つのサブセットに分割して分析した。
   - **Finish-Overwhelming（$\mathcal{D}_{\text{Finish-O}}$）**: バケット差 $[-9, -4]$（`Finish` のフィードバックが圧倒的に多いサンプル）
   - **Comparable（$\mathcal{D}_{\text{Comp}}$）**: バケット差 $(-4, 6]$（両タスクから同程度のフィードバックがあるサンプル）
   - **Like-Overwhelming（$\mathcal{D}_{\text{Like-O}}$）**: バケット差 $(6, 9]$（`Like` のフィードバックが圧倒的に多いサンプル）

   分析の結果、MMoE や PLE は `Finish-Overwhelming` や `Like-Overwhelming` サブセットでは単一タスクモデルを上回る正の転移を示したものの、驚くべきことに **両タスクから同程度の正例フィードバックが得られる Comparable サブセットにおいて、単一タスクモデルより性能が低下する（負の転移が発生する）** ことが判明した。

2. **共有埋め込みパラダイム（Shared-Embedding Paradigm）の限界**:
   Comparable サブセットでは両タスクに十分なシグナルが存在するため、アイテムに対するユーザーの嗜好がタスク間で多様、さらには相反する（Contradictory）ケースが顕著に表れる（例：動画は最後まで視聴する（`Finish`）が、高評価（`Like`）はしない）。推薦モデルにおいてユーザー嗜好はユーザーおよびアイテムの埋め込みベクトル（Embedding）によって表現されるが、MMoE や PLE を含む既存手法はすべて **全タスクで単一の共有埋め込みテーブルを用いる共有埋め込みパラダイム** を採用している。そのため、タスク間で相反するユーザー嗜好を表現できず、これが負の転移の根本原因になっていると著者は仮説を立てた。

この課題を解決するため、著者は **Embedding レベルのタスク固有化** を実現する新パラダイム **STEM（Shared and Task-specific EMbeddings）** と、その具体的なモデルである **STEM-Net** を提案した。

---

## 手法

### 1. STEM パラダイム（Shared and Task-specific EMbeddings）

推薦システムにおける各サンプルは $M$ 個のアクティブ特徴量 $x = \{x_{1}, x_{2}, \cdots, x_{M}\}$ から構成される（$M$ はフィールド数、 $x_{i}$ は第 $i$ フィールドのアクティブ特徴量）。全フィールドの総特徴量数を $N$ 、埋め込み次元数を $K$ とする。

従来の共有埋め込みパラダイムでは単一の共有埋め込みテーブル $E^{S} \in \mathbb{R}^{N \times K}$ のみを用いていたが、STEM パラダイムでは共有埋め込みテーブル $E^{S}$ に加え、各タスク $t \in \{1, \dots, T\}$ に対して専用のタスク固有埋め込みテーブル $\{E^{1}, \dots, E^{t}, \dots, E^{T}\}$ を導入する。

各特徴量 $x_{i}$ に対し、タスク固有埋め込み $\bm{v}_{i}^{t}$ および共有埋め込み $\bm{v}_{i}^{S}$ を以下のようにルックアップする。

$$ \bm{v}_{i}^{t} = \texttt{Lookup}(x_{i}, E^{t}), \quad \bm{v}_{i}^{S} = \texttt{Lookup}(x_{i}, E^{S}) $$

次に、全フィールドのアクティブ特徴量について埋め込みを連結し、タスク固有の連結埋め込み $\bm{h}_{0}^{t}$ と共有連結埋め込み $\bm{h}_{0}^{S}$ を得る。

$$ \bm{h}_{0}^{t} = [\bm{v}_{1}^{t}, \dots, \bm{v}_{i}^{t}, \dots, \bm{v}_{M}^{t}], \quad \bm{h}_{0}^{S} = [\bm{v}_{1}^{S}, \dots, \bm{v}_{i}^{S}, \dots, \bm{v}_{M}^{S}] $$

### 2. STEM-Net のアーキテクチャ

STEM パラダイムの下で、タスク固有埋め込みの学習とタスク間の直接的な知識転移を両立するために設計されたモデルが **STEM-Net** である。

#### 2.1 Shared & Task-Specific Experts

PLE と同様に、共有 Expert グループ（$K_{2}$ 個）とタスク固有 Expert グループ（各タスク $K_{1}$ 個）を設ける。ただし、パラメータ干渉を防ぐため、**共有 Expert は共有埋め込み $\bm{h}_{0}^{S}$ のみを入力とし、タスク $t$ の固有 Expert はタスク $t$ の固有埋め込み $\bm{h}_{0}^{t}$ のみを入力とする**。各 Expert は多層パーセプトロン（MLP）で構成される。

$$ \bm{h}_{i}^{t} = \texttt{MLP}_{i}^{t}(\bm{h}_{0}^{t}), \quad \forall i = 1, \dots, K_{1} $$

$$ \bm{h}_{j}^{S} = \texttt{MLP}_{j}^{S}(\bm{h}_{0}^{S}), \quad \forall j = 1, \dots, K_{2} $$

ここで、 $\bm{h}_{i}^{t}$ はタスク $t$ の第 $i$ 固有 Expert の出力、 $\bm{h}_{j}^{S}$ は第 $j$ 共有 Expert の出力を表す。

#### 2.2 All Forward Task-specific Backward Gating Network

各タスクの Tower へ Expert の出力を統合する際、「他タスクからの知識転移の最大化」と「タスク固有埋め込みの純粋な学習（他タスクの勾配による汚染の防止）」を両立するため、**All Forward Task-specific Backward Gating Network** を導入する。

具体的には、タスク $t$ のゲートは共有 Expert・自タスク固有 Expert・他タスク固有 Expert の **すべての出力を順伝播（All Forward）で受け取る** 一方、**他タスク固有 Expert の出力に対して勾配停止（Stop-Gradient: $\texttt{SG}(\cdot)$）を適用** する。これにより、逆伝播（Backward）では自タスクの固有 Expert と共有 Expert にのみ勾配が流れ、他タスクの固有埋め込みが更新されるのを防ぐ（Task-specific Backward）。

タスク $t$ に対する Gating Network の出力 $\bm{o}^{t}$ は以下のように定式化される。

$$ \bm{o}^{t} = \sum_{i=1}^{K_{1}} \bm{g}_{i}^{t \rightarrow t} \bm{h}_{i}^{t} + \sum_{i=1}^{K_{2}} \bm{g}_{i}^{S \rightarrow t} \bm{h}_{i}^{S} + \sum_{t' \in \mathcal{T},\, t' \neq t} \sum_{i=1}^{K_{1}} \bm{g}_{i}^{t' \rightarrow t} \texttt{SG}(\bm{h}_{i}^{t'}) $$

ここで、 $\bm{g}^{t \rightarrow t} \in \mathbb{R}^{K_{1}}$ はタスク $t$ の固有 Expert からタスク $t$ の Tower への注意重み、 $\bm{g}^{t' \rightarrow t} \in \mathbb{R}^{K_{1}}$ は他タスク $t'$ の固有 Expert からタスク $t$ の Tower への重み、 $\bm{g}^{S \rightarrow t} \in \mathbb{R}^{K_{2}}$ は共有 Expert からタスク $t$ の Tower への重みである。これらのゲート重みは、タスク固有埋め込みと共有埋め込みの和 $\bm{h}_{0}^{t} + \bm{h}_{0}^{S}$ を入力として Softmax により算出される。

$$ [\bm{g}^{t \rightarrow t}, \{\bm{g}^{t' \rightarrow t}\}, \bm{g}^{S \rightarrow t}] = \texttt{Softmax}(W_{g}^{t}(\bm{h}_{0}^{t} + \bm{h}_{0}^{S})) $$

ここで、 $W_{g}^{t} \in \mathbb{R}^{d \times (K_{1} \times T + K_{2})}$ である（$d$ は連結埋め込みの次元数）。

#### 2.3 Towers と損失関数

各タスク $t$ に独立した Tower（MLP）を割り当て、シグモイド関数 $\sigma$ を通じて予測確率 $\hat{y}_{t}$ を出力する。

$$ \hat{y}_{t} = \sigma(\texttt{MLP}^{t}(\bm{o}^{t})) $$

損失関数には各タスクの二値交差エントロピー（Binary Cross-Entropy）の総和を用いる。

$$ \mathcal{L} = - \sum_{t=1}^{T} \left( y_{t} \log(\hat{y}_{t}) + (1 - y_{t}) \log(1 - \hat{y}_{t}) \right) $$

ここで、 $y_{t}$ はタスク $t$ の正解ラベルである。

#### 2.4 既存手法の Gating Network との比較

- **MMoE（All Forward All Backward）**: 各 Tower はすべての Expert の出力を受け取り、すべての Expert へ勾配を逆伝播する。そのため、Expert ごとに独立した埋め込みテーブルを与えた Multi-Embedding MMoE（ME-MMoE）であっても、全タスクの勾配が混ざるためタスク固有埋め込みを学習できない。
- **PLE（Task-specific Forward Task-specific Backward）**: 各 Tower は共有 Expert と自タスクの固有 Expert からのみ順伝播を受け取り、それらにのみ勾配を逆伝播する。独立埋め込みを与えた ME-PLE は STEM パラダイムに従いタスク固有埋め込みを学習できるが、他タスク固有 Expert からの順伝播経路が遮断されているため、共有 Expert 以外の直接的な知識転移ができない。
- **STEM-Net（All Forward Task-specific Backward）**: 順伝播ですべての Expert から情報を統合しつつ、他タスク Expert への逆伝播を Stop-Gradient で遮断することで、タスク固有埋め込みの学習と他タスクからの直接的な知識転移の両方を実現している。

---

## 結果

### 1. 各図（Figure）の分析と考察

#### Figure 1: サンプルサブセット別の負の転移分析（TikTok `Like` タスク）

![Figure 1: Existing MTL models suffer from negative transfer on the comparable subset](./images/Intro.png)

- **内容**: TikTok データセットのテストサンプルを `Finish` と `Like` の期待フィードバック差に基づき `Finish-Overwhelming`、 `Comparable`、 `Like-Overwhelming` の3サブセットに分割し、単一タスク（ST）モデルに対する各 MTL モデル（MMoE、PLE、STEM-Net）の `Like` タスクにおける AUC ゲイン（$\Delta\text{AUC}$）を比較した図。
- **考察**:
  - `Finish-Overwhelming` サブセットでは `Like` の正例が疎であるため、MMoE・PLE ともに `Finish` の知識を活用して大きな性能向上を得ている。`Like-Overwhelming` サブセットでも補完知識によりわずかな向上を示す。
  - しかし、両タスクのフィードバックが拮抗する `Comparable` サブセットでは、MMoE と PLE がともに単一タスクモデルを下回る **負の転移** を起こしている。
  - 一方、**STEM-Net はすべてのサブセットで MMoE と PLE を上回り、特に `Comparable` サブセットにおいても単一タスクモデルを超える正の転移（Positive Transfer）を達成** している。これは、タスク固有埋め込みによってタスク間の相反するユーザー嗜好を分離表現できたことによる成果である。

#### Figure 2: 代表的な MTL モデルと STEM-Net のアーキテクチャ比較

![Figure 2: Comparison between representative MTL models and our proposed STEM-Net](./images/related_work.png)

- **内容**: Embedding–Expert–Gate–Tower フレームワークにおける代表的な MTL モデル（(a) Shared-Bottom、(b) MMoE、(c) PLE、(d) ME-MMoE、(e) ME-PLE、(f) STEM-Net）の構造比較。点線は Stop-Gradient 操作を伴う接続を表す。
- **考察**:
  - 既存研究の進化は Tower レベル（Shared-Bottom）→ Gate レベル（MMoE）→ Expert レベル（PLE）へとタスク固有化を下流に広げてきたが、いずれも埋め込み層は全タスク共有のままであった。
  - 単純に複数埋め込みテーブルを導入した ME-MMoE（d）では全勾配が混在し、ME-PLE（e）では他タスクからの直接的な順伝播経路が失われる。STEM-Net（f）は Embedding レベルまでタスク固有化を拡張しつつ、点線で示された Stop-Gradient 付き接続により全 Expert からの直接転移を可能にしている。

#### Figure 3: STEM-Net の全体アーキテクチャ

![Figure 3: Overview of STEM-Net](./images/overview.png)

- **内容**: STEM-Net 全体のデータフローを示した概念図。入力特徴量からタスク固有埋め込みテーブル $E^{t}$ と共有埋め込みテーブル $E^{S}$ をルックアップし、それぞれ対応するタスク固有 Expert と共有 Expert に入力する。All Forward Task-specific Backward Gating Network を経て各タスクの Tower で予測を行う。
- **考察**:
  - 各 Expert グループが完全に独立した埋め込みテーブルを持つことで、ボトム層でのパラメータ干渉を構造的に排除している。
  - Gating Network の入力には自タスク固有埋め込み $\bm{h}_{0}^{t}$ と共有埋め込み $\bm{h}_{0}^{S}$ の和を用いることで、自タスクの特性とタスク共通の文脈の双方を考慮した重み付けを実現している。

#### Figure 4: Gating Network の順伝播・逆伝播の比較

![Figure 4: Comparison of gating networks](./images/custom_gate.png)

- **内容**: MMoE（All Forward All Backward）、PLE（Task-specific Forward Task-specific Backward）、STEM-Net（All Forward Task-specific Backward）における、順伝播（Forward）と逆伝播（Backward）の接続パターンの違いを図示したもの。
- **考察**:
  - MMoE は順伝播・逆伝播ともに全結合であるため、タスク間の勾配競合が埋め込み層まで波及する。
  - PLE は他タスク Expert との順伝播・逆伝播をともに遮断するため、勾配競合は防げるものの、他タスク Expert が獲得した有用な表現を直接参照できない。
  - STEM-Net は順伝播のみ全結合、逆伝播は自タスクと共有に限定する非対称構造を採用しており、知識転移の最大化と表現の分離をシンプルかつ効果的に両立している。

#### Figure 5: 相反するユーザー・アイテムペア（Contradictory User-Item Pairs）における埋め込み距離分布

TikTok データセットにおいて、単一タスク `Like` モデルの埋め込みではユークリッド距離が上位 40%（遠い＝非類似）、かつ単一タスク `Finish` モデルの埋め込みでは下位 40%（近い＝類似）に位置する「相反する嗜好を持つユーザー・アイテムペア集合 $S$」（全サンプルの 9.63%）を抽出し、全サンプル（斜線）と集合 $S$（塗りつぶし）の距離分布を比較したものである。

- **(a) Single Task (`Like` Embedding)**
  ![Figure 5(a): Single Task Like Embedding](./images/emb_dis_ST_like_0.png)
- **(b) Single Task (`Finish` Embedding)**
  ![Figure 5(b): Single Task Finish Embedding](./images/emb_dis_ST_finish_0.png)
- **(c) PLE (Shared-Embedding)**
  ![Figure 5(c): PLE Shared-Embedding](./images/emb_dis_PLE_0.png)
- **(d) STEM-Net (`Like` Embedding)**
  ![Figure 5(d): STEM-Net Like Embedding](./images/emb_dis_STEM_like_0.png)
- **(e) STEM-Net (`Finish` Embedding)**
  ![Figure 5(e): STEM-Net Finish Embedding](./images/emb_dis_STEM_finish_0.png)
- **(f) STEM-Net (Shared Embedding)**
  ![Figure 5(f): STEM-Net Shared Embedding](./images/emb_dis_STEM_shared_0.png)

- **考察**:
  - (a) と (b) は定義より集合 $S$ が `Like` では遠い側、`Finish` では近い側に分布している。
  - (c) の PLE（共有埋め込み）を見ると、集合 $S$ の大部分が「距離が近い側」に偏っており、サンプル数の多い `Finish` タスクの分布に支配され、`Like` タスクの嗜好とは矛盾した表現しか学習できていないことが視覚的に実証されている。
  - 一方、STEM-Net では (d) `Like` 固有埋め込みが遠い側に、(e) `Finish` 固有埋め込みが近い側に分布しており、**それぞれの単一タスクモデルの分布と一致する形で相反するユーザー嗜好を正しく学習できている**。
  - なお、(f) STEM-Net の共有埋め込みは (c) の PLE と同様に `Finish` 寄りの分布を示しており、共通・支配的タスクの表現は共有埋め込みが担い、タスク固有の相反嗜好はタスク固有埋め込みが担うという明確な役割分担が機能していることがわかる。

---

### 2. 各表（Table）の完全転記と考察

実験設定として、PyTorch と Adam オプティマイザを使用し、学習率 $\{1e^{-3}, 5e^{-4}, 1e^{-4}\}$ 、バッチサイズ $4096$ 、埋め込みの $l_{2}$ 正則化係数 $1e^{-6}$ 、埋め込み次元 $16$ 、各 Expert/Bottom の MLP 隠れ層 $[512, 512, 512]$ 、Tower および Gate の MLP 隠れ層 $[128, 64]$ 、Expert 数 $\{1, 2, 4, 8\}$ からグリッドサーチで最適値を探索している。また、訓練セットで出現回数 10 回未満の特徴量はデフォルト値に置換している。

#### Table 1: 処理済みデータセットの統計量（Statistics of processed datasets）

| Dataset | #User | #Items | #Samples | #Fields | #Tasks | Positive Ratio (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| TikTok | 560K | 1800K | 223.4M/24.8M/27.6M | 8 | 2 | 28.31/1.60 |
| QK-Video | 970K | 760K | 95.9M/12.0M/12.5M | 16 | 2 | 24.01/2.03 |
| KuaiRand1K | 1K | 189K | 10.9M/0.39M/0.42M | 32 | 8 | 37.76/1.54/0.10/0.26/0.08/0.10/26.17/1.78 |

- **考察**:
  - 評価には3つの大規模公開マルチタスク推薦データセット（TikTok、QK-Video、KuaiRand1K）を使用している。
  - いずれのデータセットもタスク間で正例率（Positive Ratio）に大きな不均衡が存在する（例：TikTok では `Finish` が 28.31% に対し `Like` は 1.60%、KuaiRand1K では 37.76% から 0.08% まで極端な差がある）。この不均衡こそが、疎なタスクにおける負の転移を引き起こしやすい現実的な設定となっている。

#### Table 2: TikTok データセットにおける総合性能（Overall performance on TikTok）

| Model | Finish Logloss ↓ | Finish AUC ↑ | Like Logloss ↓ | Like AUC ↑ | Average AUC ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Single-Task | 0.5111 | 0.7505 | 0.0558 | 0.9058 | 0.8281 |
| Shared-Bottom | 0.5112 | 0.7504 | 0.0560 | 0.9022 | 0.8263 |
| OMoE | **0.5103** | **0.7516** | 0.0559 | 0.9029 | 0.8273 |
| MMoE | 0.5105 | 0.7511 | 0.0560 | 0.9018 | 0.8265 |
| PLE | 0.5105 | 0.7511 | 0.0560 | 0.9016 | 0.8264 |
| ESMM | 0.5111 | 0.7503 | 0.0564 | 0.9012 | 0.8258 |
| AITM | 0.5109 | 0.7506 | 0.0560 | 0.9026 | 0.8266 |
| ME-MMoE | 0.5114 | 0.7502 | 0.0557 | 0.9045 | 0.8274 |
| ME-PLE | 0.5120 | 0.7492 | 0.0560 | 0.9058 | 0.8275 |
| STEM-Net | 0.5104 | 0.7513 | **0.0553** | **0.9095** | **0.8304** |

#### Table 3: QK-Video データセットにおける総合性能（Overall performance on QK-Video）

| Model | Click Logloss ↓ | Click AUC ↑ | Like Logloss ↓ | Like AUC ↑ | Average AUC ↑ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Single-Task | 0.2826 | 0.9234 | 0.0378 | 0.9400 | 0.9317 |
| Shared-Bottom | 0.2857 | 0.9235 | 0.0380 | 0.9389 | 0.9312 |
| OMoE | 0.2826 | 0.9238 | **0.0373** | 0.9394 | 0.9316 |
| MMoE | 0.2813 | 0.9238 | 0.0379 | 0.9401 | 0.9319 |
| PLE | 0.2832 | 0.9238 | 0.0375 | 0.9399 | 0.9318 |
| ESMM | 0.2847 | 0.9208 | 0.0378 | 0.9368 | 0.9288 |
| AITM | 0.2836 | 0.9237 | 0.0386 | 0.9398 | 0.9318 |
| ME-MMoE | 0.2815 | **0.9239** | 0.0375 | 0.9407 | 0.9323 |
| ME-PLE | 0.2818 | 0.9238 | 0.0374 | 0.9410 | 0.9324 |
| STEM-Net | 0.2816 | 0.9237 | 0.0381 | **0.9426** | **0.9331** |

#### Table 4: KuaiRand1K データセットにおける総合性能（Overall performance on KuaiRand1K）

| Model | Task `A` | Task `B` | Task `C` | Task `D` | Task `E` | Task `F` | Task `G` | Task `H` | Avg. AUC | MTL Gain |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Single-Task | 0.7534 | 0.9293 | 0.8294 | 0.8943 | 0.8572 | 0.8821 | 0.7650 | 0.8358 | 0.8433 | - |
| Shared-Bottom | 0.7535 | 0.9261 | 0.8162 | 0.8881 | 0.8228 | 0.7820 | 0.7642 | 0.8340 | 0.8234 | -0.0199 |
| OMoE | 0.7549 | 0.9273 | 0.8404 | 0.8923 | 0.8352 | 0.8750 | 0.7655 | 0.8349 | 0.8407 | -0.0026 |
| MMoE | 0.7541 | 0.9278 | 0.8268 | 0.8901 | 0.8591 | 0.8908 | 0.7647 | 0.8360 | 0.8437 | +0.0003 |
| PLE | 0.7537 | 0.9290 | 0.8362 | 0.8885 | 0.8449 | 0.8940 | 0.7643 | 0.8374 | 0.8435 | +0.0002 |
| ME-MMoE | **0.7555** | 0.9288 | 0.8310 | 0.8912 | 0.8500 | 0.8668 | **0.7658** | **0.8385** | 0.8410 | -0.0024 |
| ME-PLE | 0.7536 | **0.9294** | 0.8353 | **0.8970** | 0.8521 | 0.8871 | 0.7637 | 0.8381 | 0.8445 | +0.0012 |
| STEM-Net | 0.7523 | 0.9282 | **0.8420** | 0.8910 | **0.8635** | **0.9070** | 0.7637 | 0.8359 | **0.8480** | **+0.0047** |

- **Table 2〜4 に関する考察**:
  - **全データセットでの大幅な優位性**: STEM-Net は3つのデータセットすべてで最高の Average AUC を記録し、既存 SOTA の PLE に対して TikTok で約 $+4e^{-3}$（0.8304 vs 0.8264）、QK-Video で約 $+1.3e^{-3}$（論文記述では約 $2e^{-3}$ 、0.9331 vs 0.9318）、KuaiRand1K で $+4.5e^{-3}$（約 $4e^{-3}$ 、0.8480 vs 0.8435）という推薦システムにおいて極めて大きな改善を達成している。
  - **疎タスクでの初の正の転移**: TikTok および QK-Video の `Like` タスクでは、既存の共有埋め込みモデル（Shared-Bottom、OMoE、MMoE、PLE、ESMM、AITM）のほぼすべてが Single-Task モデルを下回る負の転移を起こしていたが、STEM-Net は TikTok で `0.9058 → 0.9095`、QK-Video で `0.9400 → 0.9426` と明確な正の転移を初めて達成した。8タスクの KuaiRand1K でも、極めて正例率が低い Task `C`（0.10%）、`E`（0.08%）、`F`（0.10%）で圧倒的な性能向上を示している。
  - **パラメータ数を揃えた公正な比較**: STEM-Net と同じく $T+1$ 個の埋め込みテーブルを持つ ME-PLE、さらに Expert 数と同等（通常 $T$ より多い）の埋め込みテーブルを持つ ME-MMoE との比較でも、STEM-Net は3データセットすべてで勝利している。また、STEM パラダイムに従う ME-PLE が ME-MMoE を上回っていることも、単純なパラメータ増加ではなく「タスク固有埋め込みの分離学習」と「All Forward Task-specific Backward ゲートによる直接知識転移」の双方が不可欠であることを裏付けている。

#### Table 5: タスク固有埋め込みを適用する特徴量フィールドの検証（Performance of STEM-Net variants where only selected feature fields deploy task-specific）

| Variants | TikTok AUC | TikTok #Param | KuaiRand1K AUC | KuaiRand1K #Param |
| :--- | :---: | :---: | :---: | :---: |
| STEM-Net-$\varnothing$ | 0.8261 | 1.00x | 0.8382 | 1.00x |
| STEM-Net-(user id, item id) | 0.8302 | 1.95x | 0.8448 | 1.36x |
| STEM-Net-(user side) | 0.8301 | 1.23x | 0.8437 | 1.00x |
| STEM-Net-(item side) | 0.8260 | 2.62x | 0.8193 | 2.05x |
| STEM-Net-(all features) | 0.8304 | 2.85x | 0.8480 | 2.06x |

- **考察**:
  - **STEM パラダイムの決定的寄与**: どの特徴量もタスク固有化しない `STEM-Net-∅` は MMoE や PLE と同等の性能にとどまることから、性能向上の源泉はネットワーク構造そのものではなくタスク固有埋め込みの導入（STEM パラダイム）にあることが証明された。
  - **ユーザー・アイテム ID の重要性**: `user id` と `item id` のみをタスク固有化した `STEM-Net-(user id, item id)` でも、全特徴量版（`all features`）に迫る極めて高い性能（TikTok: 0.8302 vs 0.8304）を達成しており、「アイテムに対する多様なユーザー嗜好のモデル化」という著者の仮説を強く支持している。
  - **ユーザー側特徴量 vs アイテム側特徴量**: `STEM-Net-(user side)`（TikTok では user id や device id）はパラメータ増加をわずか 1.23x（KuaiRand1K では 1.00x）に抑えながら非常に高い AUC を記録する一方、`STEM-Net-(item side)` はパラメータ数が 2.62x / 2.05x と大きく増えるにもかかわらず性能が伸びない（KuaiRand1K では逆に悪化）。このことから、**タスク間の嗜好の多様性を捉える上ではアイテム側よりもユーザー側特徴量のタスク固有化が圧倒的に効果的かつメモリ効率が高い** という実務上きわめて有益な知見が得られている。

#### Table 6: Gating Network の入力および Stop-Gradient（SG）のアブレーション実験（The effect of input and stop gradient to gating network）

| Input | SG | Finish AUC | Finish Logloss | Like AUC | Like Logloss | Average AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| $\bm{h}_{0}^{t}$ | ✓ | 0.7509 | 0.5107 | 0.9077 | 0.0555 | 0.8293 |
| $\bm{h}_{0}^{t}$ | ✗ | 0.7511 | 0.5106 | 0.9023 | 0.0560 | 0.8267 |
| $\bm{h}_{0}^{t}$ | $\Delta$ | +0.0001 | -0.0001 | -0.0054 | +0.0005 | -0.0026 |
| $\bm{h}_{0}^{S}$ | ✓ | 0.7510 | 0.5106 | 0.9089 | 0.0553 | 0.8300 |
| $\bm{h}_{0}^{S}$ | ✗ | 0.7511 | 0.5105 | 0.9037 | 0.0558 | 0.8274 |
| $\bm{h}_{0}^{S}$ | $\Delta$ | +0.0001 | 0.0000 | 0.0052 | +0.0005 | -0.0026 |
| $\bm{h}_{0}^{t} + \bm{h}_{0}^{S}$ | ✓ | 0.7513 | 0.5104 | 0.9095 | 0.0553 | 0.8304 |
| $\bm{h}_{0}^{t} + \bm{h}_{0}^{S}$ | ✗ | 0.7510 | 0.5106 | 0.9008 | 0.0562 | 0.8259 |
| $\bm{h}_{0}^{t} + \bm{h}_{0}^{S}$ | $\Delta$ | -0.0002 | +0.0003 | -0.0080 | +0.0009 | -0.0045 |

（※原著 Table 6 において、 $\bm{h}_{0}^{S}$ の Like AUC の $\Delta$ 行は原文で `0.0052`（符号なし）、また各 $\Delta$ 行の数値は原著表記をそのまま転記している。）

- **考察**:
  - **Stop-Gradient（SG）の決定的な効果**: どの入力設定においても、SG を導入する（✓）ことで `Like` タスクの AUC が約 $5e^{-3}$ 〜 $8e^{-3}$ 大幅に向上している。SG を外す（✗）と全タスクの勾配が埋め込みに混入し、実質的に ME-MMoE と同様の状態になって性能が大きく低下する。
  - **ゲート入力の最適化**: タスク固有埋め込み $\bm{h}_{0}^{t}$ のみ、または共有埋め込み $\bm{h}_{0}^{S}$ のみを入力とするよりも、両者の和 $\bm{h}_{0}^{t} + \bm{h}_{0}^{S}$ を入力とした場合に最高性能（Average AUC 0.8304、 $\bm{h}_{0}^{t}$ のみに対し約 $+1e^{-3}$ 向上）を達成している。これは、タスク固有埋め込みが自タスクの勾配のみで更新されるため他タスクの情報を知覚しにくい一方、共有埋め込みを加えることでタスク横断の共通情報をゲートが活用できるようになるためである。

#### Table 7: オンライン A/B テストにおける AUC リフト（AUC Lift of Online A/B Test）

| Scenario | Follow | Activation | Fulfill Sheet | Pay | Avg. |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Scenario 1 | +0.29% | +0.33% | +0.29% | +0.35% | +0.32% |
| Scenario 2 | +0.13% | +0.22% | +0.33% | +0.27% | +0.24% |
| Scenario 3 | +0.47% | +0.39% | +0.28% | +0.78% | +0.48% |

- **考察**:
  - 2022 年より Tencent のディスプレイ広告プラットフォーム（複数シナリオ、タスク：`Follow`、`Activation`、`Fulfill Sheet`、`Pay`）において、本番の MMoE（各 Expert は NFwFM）に STEM（共有およびタスク固有埋め込み）を組み込んでオンライン A/B テストおよび実運用デプロイを実施した。
  - 3つの代表的シナリオすべてにおいて、全タスクで一貫した正の AUC リフト（平均 +0.32%、+0.24%、+0.48%）を達成し、特に収益に直結する `Pay` タスクでは Scenario 3 で +0.78% という顕著な改善を記録した。
  - これにより、オンライン A/B テストで **GMV（流通取引総額）がそれぞれ +4.2%、+3.9%、+7.1% 向上** し、STEM パラダイムの実産業システムにおける極めて高い有効性と実用性が実証された。
  
# 読解メモ  
- Embeddingをタスクごとに分ける  
- タスクAの誤差はタスクBのexpertに逆伝播しないように(task-specific backward)

Shared-Bottom: Tower だけタスク固有化
MMoE: Gate までタスク固有化
PLE / AdaTT: Expert までタスク固有化
STEM (2024): ついに最下層の Embedding テーブル自体分離