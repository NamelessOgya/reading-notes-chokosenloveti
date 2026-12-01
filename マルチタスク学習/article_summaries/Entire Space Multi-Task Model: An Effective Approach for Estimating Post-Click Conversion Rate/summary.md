# Entire Space Multi-Task Model: An Effective Approach for Estimating Post-Click Conversion Rate

論文の背景, 手法, 結果の3項目でまとめます。

---

## 背景

ECサイトのレコメンドやオンライン広告（OCPC: Optimized Cost-Per-Click など）のランキングシステムにおいて、クリック後のコンバージョン率（Post-Click Conversion Rate: CVR）を高精度に予測することはビジネス上の極めて重要な課題である。ユーザーの行動は通常「**露出（Impression）→ クリック（Click）→ 購買/コンバージョン（Conversion）**」という順序パターン（Sequential Pattern）に従う。

従来のCVR予測手法の多くは、クリック率（CTR）予測で成功した深層学習モデル（Embedding & MLP構造など）をそのまま流用し、「クリックされた露出サンプルのみ」でモデルを学習してきた。しかし、この従来アプローチにはCVR特有の2つの深刻な課題が存在した。

1. **サンプル選択バイアス（Sample Selection Bias: SSB）**:
   訓練時は「クリックされたサンプルの部分空間 $\mathcal{X}_{c}$ 」のみを用いて $q(z=1|\bm{x}_{c})$ を学習する一方、推論時は「すべての露出サンプルからなる全空間 $\mathcal{X}$ 」に対して予測を行う。クリックは稀なイベントであり特徴空間上で確率が大きく偏るため、訓練分布と推論分布の間に乖離（Distribution Drift）が生じ、汎化性能が大きく損なわれる。
2. **データスパース性（Data Sparsity: DS）**:
   クリックが発生したサンプル数は全露出数に対して1〜3桁少なく（本論文の実験データではCTR訓練データのわずか約4%）、さらにコンバージョン数はそのごく一部である。高次元スパース特徴量を持つ深層ネットワークのEmbeddingパラメータを、極めて少ないCVRデータだけで学習することは非常に困難である。

既存の対策（オーバーサンプリング、未クリックを負例としてランダムサンプリングするAMAN、棄却サンプリングによるUnbias手法など）は、数値的不安定性や予測値の過小評価を招き、SSBとDSを同時に解決できていなかった。本論文では、ユーザー行動の順序構造を明示的に活用したマルチタスクモデル **ESMM（Entire Space Multi-Task Model）** を提案し、SSBとDSの同時解消を実現している。

---

## 手法

### 1. 問題設定と確率の連鎖則

観測データセットを全露出サンプル集合 $\mathcal{S} = \{(\bm{x}_{i}, y_{i} \rightarrow z_{i})\}_{i=1}^{N}$ とする。ここで $\bm{x}_{i} \in \mathcal{X}$ はユーザー・アイテム等のマルチフィールドな高次元スパース特徴ベクトル、 $y_{i} \in \{0, 1\}$ はクリックラベル、 $z_{i} \in \{0, 1\}$ はコンバージョンラベルであり、 $y_{i} \rightarrow z_{i}$ はコンバージョンが必ずクリックの後に発生するという順序依存関係を表す。

3つの確率（post-view CTR、post-click CVR、post-view CTCVR）の間には次の確率の連鎖則が成り立つ。

$$ \underbrace{p(y=1, z=1 \mid \bm{x})}_{\text{pCTCVR}} = \underbrace{p(y=1 \mid \bm{x})}_{\text{pCTR}} \times \underbrace{p(z=1 \mid y=1, \bm{x})}_{\text{pCVR}} $$

これを変形すると、CVRは全空間で定義される2つの確率の比として表現できる。

$$ p(z=1 \mid y=1, \bm{x}) = \frac{p(y=1, z=1 \mid \bm{x})}{p(y=1 \mid \bm{x})} $$

### 2. ESMM（Entire Space Multi-Task Model）の構造と損失関数

上式の割り算（DIVISION手法）をそのまま行うと、分母である $\text{pCTR}$ が非常に小さい値であるため数値的不安定性が生じ、推定値が $[0, 1]$ の範囲を超えてしまう問題がある。そこでESMMでは、**割り算を掛け算（乗算形式）に置き換え、 $\text{pCVR}$ を直接損失計算せず中間変数として間接学習する**。

- **ネットワーク構成**:
  ESMMは同じEmbedding & MLP構造を持つ **CVRネットワーク** $f(\bm{x}; \theta_{\text{cvr}})$ と **CTRネットワーク** $f(\bm{x}; \theta_{\text{ctr}})$ の2つのサブネットワークからなり、両者の出力の積を **CTCVRの予測値** $\text{pCTCVR} = f(\bm{x}; \theta_{\text{ctr}}) \times f(\bm{x}; \theta_{\text{cvr}})$ とする。
- **全空間モデリング（SSBの解消）**:
  損失関数は全露出サンプル $\mathcal{S}$ 上で直接観測可能なCTRタスク（ラベル $y_{i}$ ）とCTCVRタスク（ラベル $y_{i} \& z_{i}$ ）のクロスエントロピー損失 $l(\cdot)$ の和として定義される。

$$ L(\theta_{\text{cvr}}, \theta_{\text{ctr}}) = \sum_{i=1}^{N} l\left(y_{i}, f(\bm{x}_{i}; \theta_{\text{ctr}})\right) + \sum_{i=1}^{N} l\left(y_{i} \& z_{i}, f(\bm{x}_{i}; \theta_{\text{ctr}}) \times f(\bm{x}_{i}; \theta_{\text{cvr}})\right) $$

  CTRもCTCVRも全空間 $\mathcal{X}$ 上で学習されるため、中間変数として導出される $\text{pCVR}$ も全空間で適用可能となり、サンプル選択バイアス（SSB）が理論的に排除される。また乗算形式により $\text{pCVR} \in [0, 1]$ が常に保証される。
- **特徴表現の転移学習（DSの解消）**:
  深層推薦モデルのパラメータの大部分を占める **Embedding層（Embedding Dictionary）をCVRネットワークとCTRネットワークの間で共有** する。全露出データという圧倒的に豊富なサンプルで学習されるCTRタスクの表現をCVRタスクへ転移させることで、データスパース性（DS）を大幅に緩和する。

---

## 結果

### 1. 問題構造およびESMMアーキテクチャ（Figure 1・Figure 2）

![Figure 1: Illustration of sample selection bias problem in conventional CVR modeling](./images/path-label-4.png)

#### Figure 1 に関する考察
Figure 1は、従来のCVR予測におけるサンプル選択バイアス（SSB）の構造を示している。推論空間はすべての露出（All Impressions）であるのに対し、従来の訓練空間はその一部であるクリック済み露出（Clicked Impressions）に限定されているため、未クリック領域での予測精度が著しく低下する原因となっている。

---

![Figure 2: Architecture overview of ESMM for CVR modeling](./images/mtl-aux-5.png)

#### Figure 2 に関する考察
Figure 2は、ESMMのアーキテクチャ全体像を示している。左側のCVRネットワークと右側のCTRネットワークが最下部のEmbedding層を共有（Share Embedding）し、両者の出力（pCVRとpCTR）を掛け合わせてpCTCVRを生成する。CVRタスクの直接的な損失を用いず、CTRとCTCVRの2つの補助タスクを全露出データで同時最適化することで、シンプルかつ汎用的にSSBとDSの両方を解決している。

---

### 2. データセット統計および公開データセットでの比較実験（Table 1・Table 2）

Taobaoの本番レコメンドシステムから収集した89.5億露出規模のログ（Product Dataset）と、その1%をランダムサンプリングして一般公開したデータセット（Public Dataset、現在のAli-CCPの原典）を用いて評価を行った。ベースラインとしてBASE（通常のクリック後CVR学習）、AMAN、OVERSAMPLING、UNBIAS、DIVISION、およびEmbedding共有を行わないESMM-NSを比較した（全モデル共通でEmbedding次元18、MLP構造 $360 \times 200 \times 80 \times 2$ 、10回実行の平均AUC±標準偏差）。

#### Table 1: Statistics of experimental datasets

| dataset | #user | #item | #impression | #click | #conversion |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Public Dataset | 0.4M | 4.3M | 84M | 3.4M | 18k |
| Product Dataset | 48M | 23.5M | 8950M | 324M | 1774k |

#### Table 2: Comparison of different models on Public Dataset

| Model | AUC (mean ± std) on CVR task | AUC (mean ± std) on CTCVR task |
| :--- | :---: | :---: |
| BASE | 66.00 ± 0.37 | 62.07 ± 0.45 |
| AMAN | 65.21 ± 0.59 | 63.53 ± 0.57 |
| OVERSAMPLING | 67.18 ± 0.32 | 63.05 ± 0.48 |
| UNBIAS | 66.65 ± 0.28 | 63.56 ± 0.70 |
| DIVISION | 67.56 ± 0.48 | 63.62 ± 0.09 |
| **ESMM-NS** | **68.25 ± 0.44** | **64.44 ± 0.62** |
| **ESMM** | **68.56 ± 0.37** | **65.32 ± 0.49** |

#### Table 1・Table 2 に関する考察
- **データスパース性の実態（Table 1）**: Public/Productともにクリック数は露出数の約3.6〜4%、コンバージョン数はクリック数の約0.5%に過ぎず、CVR学習の極端なスパース性が確認できる。
- **Public Datasetでの優位性（Table 2）**:
  - 既存手法のうちAMANはサンプリング感度の高さからCVRタスクでBASEを下回った（65.21 vs 66.00）が、OVERSAMPLINGとUNBIASは双方のタスクでBASEを改善した。
  - 全空間モデリングを行うDIVISIONはBASEを大きく上回り（CVR +1.56pt, CTCVR +1.55pt）、さらに割り算の数値不安定性を排除した **ESMM-NS** はDIVISIONからさらに大きく伸長した（CVR 68.25, CTCVR 64.44）。
  - Embedding共有を加えた **ESMM** は全手法中で最高性能を達成し、BASEに対し **CVRタスクで+2.56pt（68.56）、全空間評価であるCTCVRタスクで+3.25pt（65.32）** の絶対AUC向上を記録した。

---

### 3. 本番大規模データセット（89.5億露出）でのサンプリング率別検証（Figure 3）

![Figure 3: Comparison of different models w.r.t. different sampling rates on Product Dataset](./images/cvr-ccr-auc.png)

#### Figure 3 に関する考察
Figure 3は、89.5億サンプルのProduct Datasetにおいて訓練データのサンプリング率（データ規模）を変化させた際の各モデルのCVR AUCおよびCTCVR AUC推移を示している。
- すべての手法でデータ量の増加に伴いAUCが向上しており、CVR予測におけるデータスパース性の影響の大きさが裏付けられている。
- どのサンプリング率においてもESMM-NSとESMMが他の全ベースラインを一貫して上回り、特にESMMは全データを用いた本番規模の実験でも、本番稼働中のBASEモデルに対して **CVR AUCで+2.18%、CTCVR AUCで+2.32%** という産業界（0.1%のAUC改善でも有意とされる）において極めて大きな改善を達成した。
