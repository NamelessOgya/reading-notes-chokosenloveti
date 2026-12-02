# Modeling Task Relationships in Multi-task Learning with Multi-gate Mixture-of-Experts

論文の背景, 手法, 結果の3項目でまとめます。

---

## 背景

近年の大規模推薦システム（映画推薦、コンテンツ推薦など）では、単一の指標だけでなく複数の目的を同時に最適化するマルチタスク学習（Multi-task Learning: MTL）が広く導入されている。例えば動画・映画推薦においては、ユーザーが「購入・視聴する（Engagement）」だけでなく、視聴後に「高評価・満足する（Satisfaction）」ことまで同時に予測し最適化したいという要求がある。

従来のDNNベースMTLで最も一般的な構成は **Shared-Bottomモデル** であり、入力に近い下位層を全タスクで共有し、上位にタスク固有のTowerネットワークを配置する。しかし、実務におけるMTLには以下の重大な課題が存在した。

1. **タスク間の相関性（Task Relatedness）に対する脆弱性**:
   タスク間のデータ分布の違いや目的の競合が大きい（相関が低い）場合、全タスクが同一の共有パラメータを更新し合うことで勾配の衝突（最適化コンフリクト）が発生し、一部のタスクでは単一タスクモデルより性能が劣化してしまう（負の転移: Negative Transfer）。
2. **既存ソフトパラメータ共有手法の計算コスト・過学習問題**:
   Cross-StitchネットワークやL2制約、テンソル分解（Tucker分解）といった既存手法は、タスクごとに独立したパラメータを追加してタスク間の関係を学習する。しかし数百万〜数十億のパラメータを持つ大規模推薦システムでは、タスクあたりのパラメータ増大がサービング時の計算コストを大幅に悪化させ、また疎なタスクではパラメータが十分に制約されず品質低下を招く。

本論文では、パラメータ数と推論コストをほとんど増やさずに、データからタスク間の関係性を自動的に学習・モデル化する新しいアーキテクチャ **Multi-gate Mixture-of-Experts (MMoE)** を提案している。

---

## 手法

### 1. Shared-BottomモデルとオリジナルのMoE構造

$K$ 個のタスクが与えられたとき、従来のShared-Bottomモデルは共有ボトムネットワーク $f$ と各タスク $k \in \{1, \dots, K\}$ のTowerネットワーク $h^{k}$ を用いて次のように定式化される。

$$ y_{k} = h^{k}(f(x)) $$

一方、オリジナルのMixture-of-Experts（MoE）モデルでは、 $n$ 個のExpertネットワーク $f_{i}$ ( $i = 1, \dots, n$ )と、入力 $x$ に応じて各Expertへの重み分布を出力するゲートネットワーク $g(x)$ を用いて、以下のように出力を重み付き和として計算する。

$$ y = \sum_{i=1}^{n} g(x)_{i} f_{i}(x) $$

ここで、 $\sum_{i=1}^{n} g(x)_{i} = 1$ であり、 $g(x)_{i}$ は $g(x)$ の $i$ 番目の要素（Expert $f_{i}$ の選択確率）を表す。

### 2. Multi-gate Mixture-of-Experts (MMoE)

MMoEの核心は、Shared-Bottomモデルの共有層 $f$ を複数のExpertネットワーク群に置き換えた上で、**タスクごとに独立したゲートネットワーク $g^{k}$ を設ける**点にある（比較対象として全タスクで1つのゲートを共有する構造を One-gate MoE: OMoE と呼ぶ）。

タスク $k$ の最終出力 $y_{k}$ は次式で定義される。

$$ y_{k} = h^{k}\left(f^{k}(x)\right) $$

$$ f^{k}(x) = \sum_{i=1}^{n} g^{k}(x)_{i} f_{i}(x) $$

各タスクのゲートネットワーク $g^{k}(x)$ は、入力特徴量 $x \in \mathbb{R}^{d}$ に対する線形変換とSoftmax関数によって構成される。

$$ g^{k}(x) = \text{softmax}\left(W_{gk} x\right) $$

ここで $W_{gk} \in \mathbb{R}^{n \times d}$ は学習可能な重み行列、 $n$ はExpert数、 $d$ は入力特徴次元である。各Expert $f_{i}$ はReLU活性化関数を持つ多層パーセプトロン（MLP）として実装される。

この構造により、タスク間の相関が高い場合は複数のタスクのゲートが同じExpert群に高い重みを割り当てて知識を共有し、逆に相関が低い場合は各タスクのゲートが異なるExpertを選択することで負の転移を回避できる。追加されるパラメータは軽量なゲート行列 $W_{gk}$ のみであるため、大規模推薦システムでもサービング負荷をほぼ増やさずに導入可能である。

### 3. 合成データによるタスク相関制御実験の設計

タスク相関が学習ダイナミクスに与える影響を定量検証するため、著者らは非線形（正弦波の重ね合わせ）な2つの回帰タスクを生成する合成データ実験を設計した。

1. 入力次元 $d$ に対し、直交する2つの単位ベクトル $u_{1}, u_{2} \in \mathbb{R}^{d}$ （ $u_{1}^{\top} u_{2} = 0, \|u_{1}\|_{2} = \|u_{2}\|_{2} = 1$ ）を生成する。
2. 相関パラメータ $p \in [-1, 1]$ とスケーリング定数 $c$ を用いて、2つの重みベクトル $w_{1}, w_{2}$ を構成する（ $\cos(w_{1}, w_{2}) = p$ となる）。

$$ w_{1} = c u_{1}, \quad w_{2} = c \left(p u_{1} + \sqrt{1 - p^{2}} u_{2}\right) $$

3. 入力 $x \in \mathbb{R}^{d}$ の各要素を標準正規分布 $\mathcal{N}(0, 1)$ からサンプリングする。
4. 2つの回帰ラベル $y_{1}, y_{2}$ を次式で生成する（ $\epsilon_{1}, \epsilon_{2} \sim \mathcal{N}(0, 0.01)$ ）。

$$ y_{1} = w_{1}^{\top} x + \sum_{i=1}^{m} \sin\left(\alpha_{i} w_{1}^{\top} x + \beta_{i}\right) + \epsilon_{1} $$

$$ y_{2} = w_{2}^{\top} x + \sum_{i=1}^{m} \sin\left(\alpha_{i} w_{2}^{\top} x + \beta_{i}\right) + \epsilon_{2} $$

### 4. 実データ実験における比較ベースライン

実データ（UCI Census-incomeおよびGoogleの大規模推薦システム）では、以下のベースラインと比較を行った。

- **L2-Constrained**: タスクごとのパラメータ $\theta_{1}, \theta_{2}$ にL2正則化項 $\alpha \|\theta_{1} - \theta_{2}\|_{2}^{2}$ を課してソフト共有する。
- **Cross-Stitch**: 2タスクの中間層表現 $x_{1}, x_{2}$ を学習可能な結合係数 $\alpha_{jk}$ で線形結合して次層へ渡す。
- **Tensor-Factorization (Tucker分解)**: 隠れ層重みテンソル $\mathcal{W} \in \mathbb{R}^{m \times n \times k}$ をコアテンソル $S$ と各軸の行列 $U_{1}, U_{2}, U_{3}$ に分解して共有する。

---

## 結果

### 1. アーキテクチャおよび合成データ実験（Figure 1〜5）

![Figure 1: Shared-Bottom, OMoE, MMoE Architecture](./images/figure_1.png)

#### Figure 1 に関する考察
Figure 1は、(a) Shared-Bottomモデル、(b) 全タスクで1つのゲートを共有するOMoEモデル、(c) タスクごとに専用ゲートを持つMMoEモデルの構造比較を示している。MMoEでは各タスク（Gate A, Gate B）が同一のExpert群（Expert 0〜2）から異なる重み配分で表現を合成してTower A / Tower Bへ渡すため、パラメータ効率を保ちながらタスク固有の表現抽出が可能になる。

---

![Figure 2: Label Pearson correlation vs. weight cosine similarity](./images/figure_2.png)

#### Figure 2 に関する考察
Figure 2は、合成データにおける重みベクトルのコサイン類似度 $p$（横軸）と、実際に生成された非線形ラベル $y_{1}, y_{2}$ のピアソン相関係数（縦軸）の関係を示している。非線形変換（正弦波項）を含んでいても、重みコサイン類似度とラベル相関の間には明確な単調増加関係があり、実験の制御変数として機能していることが確認できる。

---

![Figure 3: Shared-Bottom performance on synthetic data](./images/figure_3.png)

#### Figure 3 に関する考察
Figure 3は、Shared-Bottomモデルを異なるタスク相関（1.0, 0.9, 0.5など）の合成データで200回独立学習した際の平均損失推移である。タスク相関が低くなるにつれて収束後の損失が顕著に悪化しており、従来のShared-Bottom構造がタスク間の非類似性に対して極めて脆弱であることが実証されている。

---

![Figure 4: Average performance of MMoE, OMoE, and Shared-Bottom](./images/figure_4.png)

#### Figure 4 に関する考察
Figure 4は、タスク相関が (a) 0.5、(b) 0.9、(c) 1.0（同一タスク）の3条件におけるMMoE、OMoE、Shared-Bottomの平均損失比較である。
- 全モデルでタスク相関が高いほど性能が良いが、**MMoEは相関低下による性能劣化幅が他の2手法より圧倒的に小さい**。
- 相関1.0ではMMoEとOMoEにほとんど差がない一方、相関が0.5まで下がるとOMoEは明確に性能劣化するのに対し、MMoEは高い精度を維持した。これにより、低相関タスクではタスク別のMulti-gate構造が不可欠であることが示された。

---

![Figure 5: Histogram of performance on synthetic data](./images/figure_5.png)

#### Figure 5 に関する考察
Figure 5は、200回の独立実行における最終損失のヒストグラムであり、モデルの学習容易性（Trainability）と初期値・データランダム性への頑健性を示している。
- Shared-Bottomは全相関条件で損失の分散が極めて大きく、質の悪い局所解（Local Minima）に陥りやすい。
- 相関1.0ではOMoEとMMoEともに分散が小さいが、相関0.5ではOMoEの分散が増大する一方、MMoEは低い分散と良好な収束を維持している。
- 3モデルとも「最良の1回」の最小損失自体はほぼ同等であるが、MMoEはゲートによる変調機構により安定して良い局所解へ到達できるというTrainability上の大きな利点を持つ。

---

### 2. UCI Census-income ベンチマーク実験（Table 1・Table 2）

UCI Census-incomeデータセット（訓練199,523件、検証・テスト計99,762件）から2組のマルチタスク問題（Group 1: Income予測＋Marital Status予測、相関0.1768 / Group 2: Education予測＋Marital Status予測、相関0.2373）を構成し、400回実行の平均AUCおよび最良AUCを比較した。

#### Table 1: Performance on the first group of UCI Census-income dataset

| Group 1 | AUC/Income (best) | AUC/Income (mean) | AUC/Marital Stat (w/ best income) | AUC/Marital Stat (mean) |
| :--- | :---: | :---: | :---: | :---: |
| Single-Task | 0.9398 | 0.9337 | **0.9933** | 0.9922 |
| Shared-Bottom | 0.9361 | 0.9295 | 0.9915 | 0.9921 |
| L2-Constrained | 0.9389 | 0.9359 | 0.9922 | 0.9918 |
| Cross-Stitch | 0.9406 | **0.9361** | 0.9917 | 0.9922 |
| Tensor-Factorization | 0.7460 | 0.6765 | 0.8175 | 0.8412 |
| OMoE | 0.9387 | 0.9319 | 0.9928 | 0.9923 |
| MMoE | **0.9410** | 0.9359 | 0.9926 | **0.9927** |

#### Table 2: Performance on the second group of UCI Census-income dataset

| Group 2 | AUC/Education (best) | AUC/Education (mean) | AUC/Marital Stat (w/ best education) | AUC/Marital Stat (mean) |
| :--- | :---: | :---: | :---: | :---: |
| Single-Task | 0.8843 | 0.8792 | **0.9933** | 0.9922 |
| Shared-Bottom | 0.8836 | 0.8813 | 0.9927 | 0.9917 |
| L2-Constrained | 0.8855 | 0.8823 | 0.9923 | 0.9918 |
| Cross-Stitch | 0.8855 | 0.8819 | 0.9919 | 0.9921 |
| Tensor-Factorization | 0.7367 | 0.7256 | 0.7453 | 0.7497 |
| OMoE | 0.8852 | 0.8813 | 0.9915 | 0.9912 |
| MMoE | **0.8860** | **0.8826** | 0.9932 | **0.9924** |

#### Table 1・Table 2 に関する考察
- タスク間の相関が弱い両グループにおいて、Shared-Bottomは（Tensor-Factorizationを除き）ほぼ最下位となり、低相関時の限界が表れている。
- L2-ConstrainedやCross-Stitchはタスクごとにパラメータを持つためShared-Bottomより改善するが、固定的なパラメータ制約に依存するため、MMoEの柔軟なゲート変調機構に及ばない。
- MMoEはGroup 1のIncome (best)・Marital Stat (mean)およびGroup 2の全平均指標で他手法を上回った。Tensor-Factorizationは低ランク近似による過度な一般化が起き、低相関タスクでは大幅に性能が低下した。

---

### 3. Google大規模コンテンツ推薦システムでの評価（Table 3・Table 4・Figure 6）

数十億ユーザー・数億アイテム規模の本番コンテンツ推薦システムにおいて、EngagementタスクとSatisfactionタスクの2つの二値分類を同時学習した。オフライン評価では300億件の暗黙的フィードバックで訓練し、100万件のホールドアウトデータで評価した（Satisfactionラベルは極めて疎でノイズが大きいため、オフライン指標はEngagementタスクのAUCと $R^{2}$ を報告）。

#### Table 3: Engagement performance on the real large-scale recommendation system

| Metric | AUC@2M | AUC@4M | AUC@6M | R2@2M | R2@4M | R2@6M |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Shared-Bottom | 0.6879 | 0.6888 | 0.6900 | 0.08812 | 0.09159 | 0.09287 |
| L2-Constrained | 0.6866 | 0.6881 | 0.6895 | 0.08668 | 0.09030 | 0.09213 |
| Cross-Stitch | 0.6880 | 0.6885 | 0.6899 | 0.08949 | 0.09112 | 0.09332 |
| OMoE | 0.6876 | 0.6891 | 0.6893 | 0.08749 | 0.09085 | 0.09230 |
| MMoE | **0.6894** | **0.6897** | **0.6908** | **0.08978** | **0.09263** | **0.09362** |

#### Table 4: Live experiment results

| Live experiment | Engagement Metric | Satisfaction Metric |
| :--- | :---: | :---: |
| Shared-Bottom Improvement over Single-Task | -0.22% * | 19.72% ** |
| MMoE Improvement over Shared-Bottom | 0.25% ** | 2.65% ** |

![Figure 6: Softmax Gate Distribution for Engagement and Satisfaction Subtasks](./images/figure_6.png)

#### Table 3・Table 4・Figure 6 に関する考察
- **オフライン評価（Table 3）**: 2M・4M・6Mの全ステップにおいて、MMoEがAUCおよび $R^{2}$ のすべてで最高性能を達成した。一方、L2-ConstrainedやCross-StitchはShared-Bottomより約2倍のパラメータを持つため十分に制約できず、むしろShared-Bottomを下回る結果となった。
- **ゲート分布の解釈（Figure 6）**: Engagementタスクは複数のExpert（特にGate ID 0を中心に2, 3にも分散）をバランスよく利用しているのに対し、ラベルが疎なSatisfactionタスクは特定の単一Expert（Gate ID 1、約0.78）に重みを集中させている。MMoEが2つのタスクの性質の違いを自動学習し、共有パラメータと非共有パラメータのバランスを自律的に調整していることが視覚的に確認できる。
- **オンラインA/Bテスト（Table 4）**: Single-Task（Engagementのみ学習）からShared-Bottomへ移行するとSatisfaction指標は+19.72%と劇的に改善するものの、Engagement指標が-0.22%とわずかに悪化するトレードオフが生じた。これに対し、Shared-Bottomの最上位層をMMoEに置き換えることで、サービング計算量をほとんど増やさずに **Engagement（+0.25%）とSatisfaction（+2.65%）の両方を統計的有意に同時改善** することに成功した。
