# DSelect-k: Differentiable Selection in the Mixture of Experts with Applications to Multi-Task Learning

- **著者**: Hussein Hazimeh, Zhe Zhao, Aakanksha Chowdhery, Maheswaran Sathiamoorthy, Yihua Chen, Rahul Mazumder, Lichan Hong, Ed H. Chi (Google, MIT)
- **発表**: NeurIPS 2021 (arXiv:2106.03760)
- **実装**: https://github.com/google-research/google-research/tree/master/dselect_k_moe

---

## 背景

Mixture of Experts (MoE) は、複数のエキスパート（ニューラルネットワーク）とそれらに重みを割り当てる学習可能なゲート（gating network）から構成されるアーキテクチャであり、大容量ニューラルネットワークにおける効率的な条件付き計算（conditional computation）や、マルチタスク学習（Multi-Task Learning; MTL）における柔軟なパラメータ共有の基盤として広く用いられている。特に MTL においては、関連性の低いタスク間で無差別にパラメータを共有すると性能劣化（negative transfer）を招くため、各タスクに専用のゲートを設けてどのエキスパートをどの程度共有するかを適応的に学習する Multi-gate MoE (MMoE) が有効とされている。

従来の MoE 研究では、すべてのエキスパートに非ゼロの重みを割り当てる Softmax ゲートのような密（dense）なゲートが主流であった。しかし、計算効率や解釈性の向上、さらには過学習の抑制を図るため、入力やタスクごとに少数のエキスパートのみを選択する**スパースゲート（sparse gate）**への関心が高まっている。既存の代表的なスパースゲートには、以下のような課題が存在した。

1. **非微分可能性と不連続性による最適化の困難さ**:
   - 従来のスパースゲート（例: 強化学習ベースのルーティング）は微分不可能であり、エンドツーエンドな勾配法による学習が困難であった。
   - Shazeer ら (2017) が提案した **Top-k ゲート**（$\sigma(\text{KeepTopK}(Ax + b))$）は、選択するエキスパート数 $k$ を直接制御でき、確率的勾配降下法（SGD）でエンドツーエンドに学習できる点で魅力的である。しかし、Top-k 演算は不連続であり特定の点で勾配が存在しないため、SGD による学習中に重みが急激にジャンプ・振動し、収束性や統計的（予測・エキスパート選択）性能が損なわれるという深刻な問題がある。
2. **スパース性の直接制御の欠如と計算コスト**:
   - Gumbel-Softmax や sparsemax 系の変換（単体へのスパース写像）を用いるアプローチは、正則化項のペナルティ係数を通じて間接的にスパース性を誘導するため、選択されるエキスパート数 $k$ を明示的に制御できない。また、確率的 $k$-subset 選択や Top-k の微分可能緩和（Paulus et al., 2020; Xie et al., 2020）は、入力サンプルごとに内部の最適化サブ問題を解く必要があり、サンプル単位（per-example）のゲーティングでは計算コストが膨大になる。

著者らはこれらの課題を解決するため、**連続微分可能（continuously differentiable）かつスパースであり、選択するエキスパート数の上限 $k$ を明示的に制御できる新しい MoE ゲート「DSelect-k」**を提案した。また、入力サンプルごとに重みを変える **Per-example gating** と、入力に依存せずタスク固有のエキスパート部分集合を学習する **Static gating** の双方をサポートし、合成データから実世界の大規模推薦システムに至る MTL タスクでその有効性を検証した。

---

## 手法

### MoE の基本定式化

入力空間を $\mathcal{X} \subset \mathbb{R}^{p}$ とし、$n$ 個のエキスパート $f_{i}: \mathcal{X} \to \mathbb{R}^{u}$ （$i \in \{1, 2, \dots, n\}$）および確率ベクトルを出力するゲート $g: \mathcal{X} \to \mathbb{R}^{n}$ （$g(x) \geq 0$、$\sum_{i=1}^{n} g(x)_{i} = 1$）を考える。入力 $x \in \mathcal{X}$ に対する MoE の出力は次のように表される。

$$ \sum_{i=1}^{n} f_{i}(x) g(x)_{i} $$

簡単のため、以下ではエキスパートがスカラー出力であり、エキスパート数 $n = 2^{m}$ （$m$ は整数）である単一タスク設定で導出を行う（任意の $n$ への拡張および MTL への適用は後述）。また、$[i] := \{1, 2, \dots, i\}$ と表記する。

### 1. Static Gating のための DSelect-k

Static gating では、入力 $x$ に依存しない確率ベクトル $w \in \mathbb{R}^{n}$ によって高々 $k$ 個のエキスパートを選択する。訓練データ $\mathcal{D} = \{(x_{i}, y_{i})\}_{i=1}^{N}$ と損失関数 $\ell$ に対する経験リスク最小化は、以下の基数制約付き最適化問題（Problem 2）として定式化される。

$$ \min_{f_{1}, \dots, f_{n}, w} \frac{1}{N} \sum_{(x, y) \in \mathcal{D}} \ell\left(y, \sum_{i=1}^{n} f_{i}(x) w_{i}\right) \quad \text{s.t.} \quad \|w\|_{0} \leq k, \quad \sum_{i=1}^{n} w_{i} = 1, \quad w \geq 0 $$

ここで $\|w\|_{0}$ は $w$ の非ゼロ要素数（$L_{0}$ ノルム）である。この問題は基数制約と単体制約を含む組合せ最適化問題であり、直接 SGD で解くことができない。DSelect-k はこれを以下の2段階の変換によって SGD で最適化可能な連続微分可能問題へと帰着させる。

#### ステップ 1: 二進符号化による単一エキスパート選択器（Single Expert Selector）

まず、$n = 2^{m}$ 個のエキスパートから1つを選び、その one-hot ベクトルを返す関数 $r: \mathbb{R}^{m} \to \{0, 1\}^{n}$ を $m = \log_{2} n$ 個の二値変数 $z = [z_{1}, z_{2}, \dots, z_{m}]^{T} \in \{0, 1\}^{m}$ でパラメータ化する。二進数 $z_{m} z_{m-1} \dots z_{1}$ が表す整数を $l$ としたとき、$r(z)$ は整数 $l+1$ の one-hot ベクトルを出力する。

例えば $n = 4$ （$m = 2$）の場合、$\bar{z}_{i} := 1 - z_{i}$ として次のように定義される。

$$ r(z) = \begin{bmatrix} \bar{z}_{1} \bar{z}_{2}, & z_{1} \bar{z}_{2}, & \bar{z}_{1} z_{2}, & z_{1} z_{2} \end{bmatrix}^{T} $$

一般の $n = 2^{m}$ の場合、非負整数 $l$ の二進表現における非ゼロビットのインデックス集合（最下位ビットを1とする）を $\mathcal{B}(l)$ と定義する（例: $\mathcal{B}(0) = \emptyset, \mathcal{B}(1) = \{1\}, \mathcal{B}(2) = \{2\}, \mathcal{B}(3) = \{1, 2\}$）。このとき、$r(z)$ の第 $i$ 成分（$i \in [n]$）は以下で与えられる。

$$ r(z)_{i} = \prod_{j \in \mathcal{B}(i-1)} (z_{j}) \prod_{j \in [m] \setminus \mathcal{B}(i-1)} (1 - z_{j}) $$

#### ステップ 2: 無制約最適化問題への等価変換（Combinatorial Gate）

次に、単一エキスパート選択器 $r(\cdot)$ のインスタンスを $k$ 個用意し、それぞれの二値ベクトル $z^{(i)} \in \{0, 1\}^{m}$ （$i \in [k]$）を行に持つ行列 $Z \in \{0, 1\}^{k \times m}$ と、各選択器への重みを決める学習可能ベクトル $\alpha \in \mathbb{R}^{k}$ を導入する。これらを用いて**組合せゲート（combinatorial gate）** $q(\alpha, Z)$ を次式で定義する。

$$ q(\alpha, Z) = \sum_{i=1}^{k} \sigma(\alpha)_{i} r(z^{(i)}) $$

ここで $\sigma(\cdot)$ は Softmax 関数である。各 $r(z^{(i)})$ が one-hot ベクトルであるため、$q(\alpha, Z)$ は自動的に $\|q(\alpha, Z)\|_{0} \leq k$、$q(\alpha, Z) \geq 0$、$\sum_{i=1}^{n} q(\alpha, Z)_{i} = 1$ を満たす。

**Proposition 1（等価性）**: 元の基数制約付き最適化問題（Problem 2）は、$w$ を $q(\alpha, Z)$ に置き換えた以下の無制約（二値変数制約のみ）最適化問題と等価である（最適目的関数値が一致し、一方の最適解から他方の最適解を構成可能）。

$$ \min_{f_{1}, \dots, f_{n}, \alpha, Z} \frac{1}{N} \sum_{(x, y) \in \mathcal{D}} \ell\left(y, \sum_{i=1}^{n} f_{i}(x) q(\alpha, Z)_{i}\right) \quad \text{s.t.} \quad z^{(i)} \in \{0, 1\}^{m}, \quad i \in [k] $$

#### ステップ 3: Smooth-step 関数による平滑化（DSelect-k ゲート）

二値変数 $Z$ を連続変数 $Z \in \mathbb{R}^{k \times m}$ に緩和し、各要素に **Smooth-step 関数** $S(\cdot)$ を適用する。Smooth-step 関数は、非負のスケーリングパラメータ $\gamma$ を持つ区分3次多項式であり、ロジスティック関数に似た S 字形状を持ちながら、入力の絶対値が $\gamma/2$ 以上で**厳密に 0 または 1 を出力**し、かつ全域で連続微分可能（境界点 $\pm \gamma/2$ で $S'(-\gamma/2) = S'(\gamma/2) = 0$）である。

$$ S(t) = \begin{cases} 0 & \text{if } t \leq -\gamma/2 \\ -\frac{2}{\gamma^{3}} t^{3} + \frac{3}{2\gamma} t + \frac{1}{2} & \text{if } -\gamma/2 \leq t \leq \gamma/2 \\ 1 & \text{if } t \geq \gamma/2 \end{cases} $$

これを用いて、Static gating 用の DSelect-k ゲート $\tilde{q}(\alpha, Z)$ を次式で定義する。

$$ \tilde{q}(\alpha, Z) := q(\alpha, S(Z)) = \sum_{i=1}^{k} \sigma(\alpha)_{i} r\left(S(z^{(i)})\right) $$

このゲートの学習可能パラメータ数は $k + k \log_{2} n$ であり、Top-k や Softmax ゲートの $n$ に対してエキスパート数 $n$ の対数オーダーと非常にコンパクトである。さらに、出力は閉形式で高速に計算できる。

#### 初期化とエントロピー正則化による二値収束の促進

- **初期化**: Smooth-step 関数の性質上、$S(Z_{ij})$ が 0 または 1 に到達すると $S'(Z_{ij}) = 0$ となり、以降 $Z_{ij}$ は更新されない。そのため、学習開始時にすべての $Z_{ij}$ が $0 < S(Z_{ij}) < 1$ の範囲（勾配が非ゼロの領域）に入るよう初期化する。
- **エントロピー正則化**: **Proposition 2** により、任意の連続値 $z \in \mathbb{R}^{m}, \alpha \in \mathbb{R}^{k}, Z \in \mathbb{R}^{k \times m}$ に対して $r(S(z))$ と $\tilde{q}(\alpha, Z)$ は確率単体（probability simplex）に属することが数学的帰納法で証明される。各単一エキスパート選択器 $r(S(z^{(i)}))$ のエントロピー $h(\cdot)$ は one-hot ベクトルで最小化されるため、学習中に $S(Z)$ が速やかに二値行列へ収束して基数制約（選択数 $\leq k$）を満たすよう、エントロピー正則化項 $\Omega(Z) := \sum_{i=1}^{k} h(r(S(z^{(i)})))$ を加えた次の目的関数を最小化する。

$$ \min_{f_{1}, \dots, f_{n}, \alpha, Z} \frac{1}{N} \sum_{(x, y) \in \mathcal{D}} \ell\left(y, \sum_{i=1}^{n} f_{i}(x) \tilde{q}(\alpha, Z)_{i}\right) + \lambda \Omega(Z) $$

ここで $\lambda \geq 0$ は収束速度を制御するハイパーパラメータである。

### 2. Per-example Gating への拡張

入力サンプル $x \in \mathbb{R}^{p}$ ごとに選択するエキスパートを変えるため、$\alpha$ と $z^{(i)}$ を入力の線形関数 $\alpha = G x$、$z^{(i)} = W^{(i)} x$ （学習可能行列 $G \in \mathbb{R}^{k \times p}, W^{(i)} \in \mathbb{R}^{m \times p}$）とする。Per-example 版の DSelect-k ゲート $v(G, W, x)$ は次式で定義される。

$$ v(G, W, x) = \sum_{i=1}^{k} \sigma(G x)_{i} r\left(S(W^{(i)} x)\right) $$

Static gating と同様に、サンプルごとのエントロピー正則化項 $\Omega(W, x) := \sum_{i \in [k]} h(r(S(W^{(i)} x)))$ を導入し、次の目的関数を最小化する。

$$ \sum_{(x, y) \in \mathcal{D}} \left( \frac{1}{N} \ell\left(y, \sum_{i=1}^{n} f_{i}(x) v(G, W, x)_{i}\right) + \lambda \Omega(W, x) \right) $$

各サンプルで厳密に基数制約を満たす必要がある場合は、Smooth-step 関数の $\gamma$ を 0 に向かってアニーリングすることも可能である。

### 3. 任意のエキスパート数 $n$ への拡張（Appendix B.2）

$n$ が 2 のべき乗でない場合、$n < 2^{m}$ を満たす最小の整数 $m$ をとり、見かけ上 $2^{m}$ 個のエキスパートがあるものとして二進符号化ベクトル $z \in \mathbb{R}^{m}$ を構成する。実在するエキスパートに対応しない余剰インデックス $i \in \{n+1, \dots, 2^{m}\}$ に非ゼロ確率が割り当てられるのを防ぐため、目的関数に次のペナルティ項（$\xi \geq 0$）を追加する。

$$ \frac{\xi}{\sum_{i \in [n]} r(z)_{i}} $$

これにより、$\xi$ が十分大きければ $\sum_{i \in [n]} r(z)_{i} \to 1$ に収束することが確認されている。

---

## 結果

### アーキテクチャおよび基本挙動の可視化

#### Figure 1: MoE および Multi-gate MoE のアーキテクチャ

![MoE Single](./images/MoE_single.png)

![MoE Multi](./images/MoE_multi.png)

- **内容と考察**:
  - 左図（`MoE_single.png`）は単体学習器またはニューラルネットワークの1層として機能する基本的な MoE を示しており、ゲートが入力 $x$ に応じて各エキスパート（E1〜E4）の出力を重み付け結合する構造である。
  - 右図（`MoE_multi.png`）は2タスク同時学習のための Multi-gate MoE（MMoE）であり、Task 1 と Task 2 がそれぞれ独立したゲート（Gate 1, Gate 2）を持つことで、どのタスク同士がどのエキスパートを共有すべきかを適応的に学習できる。本研究ではこの Multi-gate MoE 枠組みで DSelect-k の有効性を評価している。

#### Figure 2: 合成データにおける Top-k と DSelect-k のエキスパート重み推移の比較

![Top-k Training Dynamics](./images/topk-1.png)

![DSelect-k Training Dynamics](./images/dselectk-1.png)

- **内容と考察**:
  - 4つの真のエキスパートから生成された合成データに対し、16個のエキスパート（真の4個＋ランダム初期化12個、重み固定）から Static gating で4個を選択する実験での、学習中の各エキスパート重みの推移を示している。
  - 左図の **Top-k** は不連続性に起因する激しい振動挙動を示し、入力やパラメータの微小変化で重みが急激にジャンプするため、真のエキスパートを1つしか復元できなかった（3つ誤選択）。
  - 右図の **DSelect-k** は連続微分可能性のおかげで滑らかに重みが遷移し、真の4つのエキスパートすべてを正確に復元している。

#### Figure B.1: Smooth-step 関数とロジスティック関数の比較

![Smooth-step vs Logistic](./images/smooth-step.png)

- **内容と考察**:
  - Smooth-step 関数（$\gamma = 1$）とスケール調整されたロジスティック関数 $L(x) = (1 + e^{-6x})^{-1}$ の比較である。
  - ロジスティック関数は漸近的にしか 0・1 に近づかないのに対し、Smooth-step 関数は $|t| \geq \gamma/2$ （ここでは $|t| \geq 0.5$）で**厳密に 0 および 1 に到達**し、かつ全域で微分可能であるため、有限ステップで厳密な one-hot ベクトル（およびスパースなエキスパート選択）へ収束できるという理論的・実用的優位性を視覚的に示している。

---

### 実験 1: MovieLens データセット

MovieLens（4,000映画、6,000ユーザ、訓練160万件・検証20万件・テスト20万件）に対し、Task 1（視聴有無の二値分類、クロスエントロピー損失）と Task 2（1〜5評価の回帰、二乗誤差損失）の2タスクを重み付き損失 $\alpha (\text{Task 1 損失}) + (1 - \alpha) (\text{Task 2 損失})$ で同時学習した。エキスパート数は $8$ （256ユニット ReLU 全結合層＋Dropout 0.5）で、チューニング後 100 回のランダム初期化実行の平均と標準誤差を報告している。

#### Table 1: MovieLens におけるテスト損失（$\times 10^{4}$）と選択エキスパート数の平均

| カテゴリ | 手法 | $\alpha = 0.1$ Loss | $\alpha = 0.1$ Experts | $\alpha = 0.5$ Loss | $\alpha = 0.5$ Experts | $\alpha = 0.9$ Loss | $\alpha = 0.9$ Experts |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Static** | DSelect-k | $4015 \pm 5$ | $2.7$ | **3804** $\pm 3$ | **1.5** | $3690 \pm 2$ | **1.3** |
| **Static** | Top-k | **4012** $\pm 4$ | **2.0** | $3818 \pm 2$ | $2.0$ | $3693 \pm 6$ | $2.0$ |
| **Static** | Gumbel Softmax | $4171 \pm 3$ | $2.7$ | $3898 \pm 2$ | $2.6$ | **3688** $\pm 4$ | $3.6$ |
| **Per-example** | DSelect-k | **4006** $\pm 6$ | **1.5** | **3823** $\pm 3$ | **1.2** | **3679** $\pm 2$ | **1.1** |
| **Per-example** | Top-k | $4027 \pm 8$ | $2.0$ | $3841 \pm 4$ | $2.0$ | $3741 \pm 3$ | $2.0$ |
| **Baselines** | Softmax MoE | $4090 \pm 1$ | $8.0$ | $3960 \pm 3$ | $8.0$ | $3847 \pm 10$ | $8.0$ |
| **Baselines** | Shared Bottom | $4037 \pm 2$ | - | $3868 \pm 2$ | - | $3687 \pm 1$ | - |

- **考察**:
  - すべての $\alpha$ （$0.1, 0.5, 0.9$）において、DSelect-k（Static または Per-example のいずれか）がテスト損失と選択エキスパート数の両面で他の全手法を上回った。特に Per-example DSelect-k はすべての $\alpha$ で Per-example Top-k を大きく上回りつつ、平均選択エキスパート数を $1.1 \sim 1.5$ 個という極めて少ない数に抑えている。
  - 全8エキスパートを使用する Softmax MoE は、DSelect-k および Top-k にすべての設定で劣っている。著者らは Softmax MoE が過学習を起こしており、スパースゲーティングによる正則化効果が有効に働いていると考察している。
  - Static gating と Per-example gating の間には絶対的な優劣はなく（$\alpha = 0.5$ では Static DSelect-k が最良、$\alpha = 0.1, 0.9$ では Per-example DSelect-k が最良）、設定に応じて両方を検証すべきであることが示唆されている。

#### Table C.2: MovieLens におけるタスク別テスト性能（Task 2 損失 $\times 10^{4}$ および Task 1 正解率）

| カテゴリ | 手法 | $\alpha = 0.1$ T2 Loss | $\alpha = 0.1$ T1 Accuracy | $\alpha = 0.5$ T2 Loss | $\alpha = 0.5$ T1 Accuracy | $\alpha = 0.9$ T2 Loss | $\alpha = 0.9$ T1 Accuracy |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Static** | DSelect-k | $4038 \pm 5$ | $83.03 \pm 0.07$ | $3926 \pm 6$ | $83.86 \pm 0.02$ | $3943 \pm 5$ | $84.04 \pm 0.01$ |
| **Static** | Top-k | $4056 \pm 4$ | $84.09 \pm 0.05$ | $4002 \pm 4$ | $84.21 \pm 0.02$ | $3884 \pm 4$ | $84.17 \pm 0.02$ |
| **Static** | Gumbel Softmax | $4172 \pm 2$ | $80.76 \pm 0.04$ | $4085 \pm 3$ | $83.71 \pm 0.01$ | $3878 \pm 4$ | $84.17 \pm 0.02$ |
| **Per-example** | DSelect-k | $4030 \pm 7$ | $83.03 \pm 0.12$ | $3981 \pm 7$ | $83.92 \pm 0.03$ | $3932 \pm 1$ | $84.07 \pm 0.02$ |
| **Per-example** | Top-k | $4057 \pm 9$ | $83.28 \pm 0.1$ | $3995 \pm 8$ | $83.91 \pm 0.03$ | $3914 \pm 4$ | $84.05 \pm 0.01$ |
| **Baselines** | Softmax MoE | $4047 \pm 1$ | $78.73 \pm 0.01$ | $4028 \pm 3$ | $83.56 \pm 0.01$ | $3970 \pm 3$ | $83.86 \pm 0.02$ |
| **Baselines** | Shared Bottom | $3993 \pm 2$ | $79.06 \pm 0.02$ | $3875 \pm 2$ | $82.65 \pm 0.02$ | $3991 \pm 2$ | $84.01 \pm 0.01$ |

- **考察**:
  - タスク別の内訳を見ると、Shared Bottom や Softmax MoE は $\alpha = 0.1$ 時に Task 1 正解率が大きく低下する（約 79%）のに対し、DSelect-k は両タスクのバランスを保ちつつ総合損失（Table 1）を最も低く抑えている。特に $\alpha = 0.1, 0.5$ では DSelect-k が Top-k や Gumbel Softmax よりも優れた Task 2 回帰損失を達成している。

---

### 実験 2: Multi-MNIST および Multi-Fashion MNIST

2枚の画像を4ピクセルずつ左上・右下にずらして重ね合わせた $36 \times 36$ 画像から、左上のクラス（Task 1）と右下のクラス（Task 2）を同時分類するベンチマーク（訓練10万件、検証・テスト各2万件）。8個の CNN エキスパートを持つ Multi-gate MoE を用い、100回のランダム初期化実行の平均と標準誤差を報告している。

#### Table 2: Multi-MNIST および Multi-Fashion MNIST におけるテスト精度と選択エキスパート数

| カテゴリ | 手法 | Multi-MNIST Accuracy 1 | Multi-MNIST Accuracy 2 | Multi-MNIST Experts | Multi-Fashion MNIST Accuracy 1 | Multi-Fashion MNIST Accuracy 2 | Multi-Fashion MNIST Experts |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Static** | DSelect-k | **92.56** $\pm 0.03$ | **90.98** $\pm 0.04$ | **1.7** | **83.78** $\pm 0.05$ | **83.34** $\pm 0.05$ | $1.8$ |
| **Static** | Top-k | $91.93 \pm 0.06$ | $90.03 \pm 0.08$ | $4$ | $83.44 \pm 0.07$ | $82.66 \pm 0.08$ | $4$ |
| **Static** | Gumbel Softmax | $92.3 \pm 0.05$ | $90.63 \pm 0.05$ | $1.8$ | $83.66 \pm 0.07$ | $83.28 \pm 0.05$ | **1.5** |
| **Per-example** | DSelect-k | **92.42** $\pm 0.03$ | **90.7** $\pm 0.03$ | **1.5** | **83.69** $\pm 0.04$ | $83.13 \pm 0.04$ | **1.5** |
| **Per-example** | Top-k | $92.27 \pm 0.03$ | $90.45 \pm 0.03$ | $4$ | $83.66 \pm 0.04$ | **83.15** $\pm 0.04$ | $4$ |
| **Baselines** | Softmax MoE | $92.61 \pm 0.03$ | $91.0 \pm 0.03$ | $8$ | $83.48 \pm 0.04$ | $82.81 \pm 0.04$ | $8$ |
| **Baselines** | Shared Bottom | $91.3 \pm 0.04$ | $89.47 \pm 0.04$ | - | $82.05 \pm 0.05$ | $81.37 \pm 0.06$ | - |

- **考察**:
  - **Multi-MNIST**: Static DSelect-k は Static Top-k および Gumbel Softmax を両タスクの精度・選択エキスパート数の双方で上回った（特に Task 2 では Static Top-k に対し約 $1\%$ の改善）。全8エキスパートを使う Softmax MoE（$92.61\% / 91.0\%$）に匹敵する精度を、わずか平均 $1.7$ 個のエキスパートで達成している。
  - **Multi-Fashion MNIST**: Static DSelect-k が全手法中で最高の精度（$83.78\% / 83.34\%$）を達成し、全8エキスパートを用いる Softmax MoE（$83.48\% / 82.81\%$）すら明確に上回った。
  - MovieLens とは異なり、この2データセットでは Per-example gating よりも Static gating の方が高い精度を示した。これは、タスク構造が空間的に固定されている（常に左上と右下）ため、入力に依存しない静的なエキスパート割り当ての方が過学習を防ぎやすいためと考えられる。

---

### 実験 3: 大規模実世界推薦システム

数億のアイテムと数十億のユーザを抱える実世界の大規模コンテンツ推薦システム（数十億件のユーザログ、90/10 分割）のマルチタスクランキングモデルで評価した。6つの分類タスクと2つの回帰タスクの計8タスクからなり、Engagement（クリック、滞在時間など5タスク）と Satisfaction（高評価・低評価など3タスク）の2カテゴリに分かれる。8エキスパート（256ユニット ReLU 全結合層のスタック）の Multi-gate MoE に対し、$k = 2$ の Static gating で DSelect-k と Top-k を比較した（5回実行の平均・標準誤差）。

#### Table 3: 大規模推薦システム（8タスク）における性能比較（AUC は高いほど良、RMSE は低いほど良）

| Tasks / Methods | DSelect-k | Top-k |
| :--- | :---: | :---: |
| E. Task 1 (AUC) | **0.8103** $\pm 0.0002$ | $0.7481 \pm 0.0198$ |
| E. Task 2 (AUC) | **0.8161** $\pm 0.0002$ | $0.7624 \pm 0.0169$ |
| E. Task 3 (RMSE) | **0.2874** $\pm 0.0002$ | $0.3406 \pm 0.0180$ |
| E. Task 4 (RMSE) | **0.8781** $\pm 0.0014$ | $1.1213 \pm 0.0842$ |
| E. Task 5 (AUC) | **0.7524** $\pm 0.0003$ | $0.5966 \pm 0.0529$ |
| S. Task 1 (AUC) | **0.6133** $\pm 0.0066$ | $0.5080 \pm 0.0047$ |
| S. Task 2 (AUC) | **0.8468** $\pm 0.0289$ | $0.5981 \pm 0.0616$ |
| S. Task 3 (AUC) | **0.9259** $\pm 0.0008$ | $0.6665 \pm 0.0091$ |

- **考察**:
  - DSelect-k は全8タスクすべてにおいて Top-k を圧倒的に上回り、全体として $22\%$ 以上の予測性能向上を達成した。特にデータ疎になりやすい Satisfaction タスクでの改善幅が顕著である（例: S. Task 3 の AUC が $0.6665 \to 0.9259$、S. Task 2 が $0.5981 \to 0.8468$）。
  - さらに、標準誤差の小ささ（Top-k の数十分の一〜数百分の一）から、DSelect-k が Top-k の不連続性に起因する学習の不安定さを解消し、大規模実運用環境でも極めて再現性高く収束することがわかる。

#### Figure 3: 大規模推薦システムにおける DSelect-k ゲートのエキスパート重みヒートマップ

![Gating Visualization on Recommender System](./images/gating_vis.png)

- **内容と考察**:
  - 縦軸に8タスク、横軸に8エキスパート（0〜7）をとり、DSelect-k が学習した各タスクのエキスパート重みをヒートマップで可視化したものである。
  - 全 Engagement タスク（1〜5）が少なくとも1つのエキスパートを共有しており（特に Expert 6 と Expert 3 が Engagement 系タスク群の中核として共有されている）、一方で Satisfaction タスク 1 と 3 は Expert 5 を共通して選択し、Satisfaction タスク 2 は主に Expert 4 を選択している。
  - この結果は、DSelect-k が関連性の高いタスク間ではエキスパートを共有し、性質の異なるタスク群（Engagement vs Satisfaction）間では適切にエキスパートを分離して negative transfer を回避する、高い解釈性を持った表現共有構造を自動発見できたことを示している。

---

### 追加実験（Appendix C）: 合成データ（最大 128 タスク）、学習ダイナミクス、収束速度と FLOPS

#### Figure C.1: 合成データ（16〜128タスク）における予測性能およびエキスパート選択性能とアブレーション

![Synthetic MSE](./images/synthetic_var_tasks_relative.png)

![Synthetic Related Tasks Jaccard](./images/synthetic_var_tasks_jaccard.png)

![Synthetic Unrelated Tasks Jaccard](./images/synthetic_var_tasks_jaccard_out.png)

- **実験設定**: 128個の回帰タスクを4つの互いに素なグループ（各グループは4つの固有エキスパートを共有しタスク間重み相関 $0.8$）に分けて生成し、タスク数 $T \in \{16, 32, 64, 128\}$ （エキスパート数 $T/4$、各ゲートが $k = 4$ 個選択）に対して100回実行した。また、二進符号化の効果を検証するアブレーションとして、単一エキスパート選択器 $r(S(z^{(i)}))$ を Softmax 選択器 $\sigma(\beta^{(i)})$ に置換したゲート $h(\alpha, \beta) := \sum_{i=1}^{k} \sigma(\alpha)_{i} \sigma(\beta^{(i)})$ を用意し、温度アニーリング（`Ablation (Annealing)`）とエントロピー正則化（`Ablation (Entropy)`）の2種を比較した。
- **内容と考察**:
  - 左図（テスト MSE）、中央図（関連タスク間の Jaccard 指数、高いほど良い）、右図（非関連タスク間の Jaccard 指数、低いほど良い）のすべての指標において、DSelect-k は Top-k および2種のアブレーション手法を大きく上回った。
  - タスク数が増えるほど差は顕著になり、**128タスク時には Top-k に対して MSE で $40\%$ 以上、関連タスクの Jaccard 指数で $76\%$ の改善**を達成した。
  - 二進符号化を Softmax に置換した `Ablation (Entropy)` は性能が著しく低く、調査の結果 $k = 4$ に設定しても複数の Softmax 選択器が同一エキスパートに崩壊して実質約2個しか選択できていなかった。これに対し二進符号化を用いた DSelect-k は $4$ 個のエキスパートを適切に選択できており、二進符号化定式化の有効性が実証された。

#### Figure C.2: MovieLens 学習時における Top-k と DSelect-k のエキスパート重み推移

![MovieLens Gate Dynamics](./images/MovieLens_Viz.png)

- **内容と考察**:
  - 実データ（MovieLens）でのチューニング済み最良モデルにおける学習ステップごとのエキスパート重み推移である。
  - Top-k は学習終盤（約 $10^{5}$ ステップ付近）に至るまで、1ステップでエキスパートの重みが非ゼロからゼロへ急変する「ジャンプ」を頻繁に繰り返しているのに対し、DSelect-k は学習全体を通じて滑らかに遷移して安定収束している。

#### Figure C.3 および Figure C.4: 合成データにおける Top-k と DSelect-k の詳細重み推移

![Top-k Synthetic Detailed](./images/Top-K_Viz.png)

![DSelect-k Synthetic Detailed](./images/DSelect-K_Viz.png)

- **内容と考察**:
  - Figure 2 の実験（16エキスパート中4つの真のエキスパートを復元する二値分類タスク）の全学習ステップ推移（右図）とその拡大図（左図）である。
  - Figure C.3（Top-k）では学習初期から終盤まで鋭い振動が継続しており、真のエキスパートを1つしか特定できない様子が詳細に確認できる。一方、Figure C.4（DSelect-k）では全エキスパートに広く分散した初期状態から、滑らかな軌道を描いて真の4エキスパートのみに重みが集約され、他の12エキスパートが厳密に 0 に収束していく様子が確認できる。

#### Table C.1: $S(Z)$ が二値行列に収束するまでの学習ステップ割合と学習時 FLOPS 比

| 指標 | MovieLens ($\alpha = 0.1$) | MovieLens ($\alpha = 0.5$) | MovieLens ($\alpha = 0.9$) | Multi-MNIST | Multi-Fashion |
| :--- | :---: | :---: | :---: | :---: | :---: |
| \% Training Steps until Binary $S(Z)$ | $11.37$ | $9.39$ | $0.04$ | $42.33$ | $80.02$ |
| FLOPS(DSelect-k)/FLOPS(Top-k) | $1.5$ | $1.2$ | $0.6$ | $0.8$ | $1.2$ |

- **考察**:
  - DSelect-k は学習初期には全エキスパートを評価するため条件付き学習（conditional training）ができないが、$S(Z)$ が二値行列に収束した後は選択されたエキスパートのみを計算すればよくなる。
  - 二値収束までのステップ割合はデータセットに依存し、MovieLens（$\alpha = 0.9$）のわずか $0.04\%$ から Multi-Fashion の $80.02\%$ まで幅がある。
  - 特筆すべき点として、MovieLens（$\alpha = 0.9$）では FLOPS 比が $0.6$、Multi-MNIST では $0.8$ と、**DSelect-k の方が Top-k よりも学習時の総 FLOPS が少ない**ケースが存在する。これは DSelect-k が早期に二値収束しつつ、Top-k よりも少ないエキスパート数（Table 1, 2 参照）を選択するためである。他の設定でも $1.2 \sim 1.5$ 倍に収まっており、大幅な統計的性能向上と推論時のさらなる高速化（選択エキスパート数削減）を現実的な学習コストで両立している。
