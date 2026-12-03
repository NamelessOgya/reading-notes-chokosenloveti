# Recommending What Video to Watch Next: A Multitask Ranking System

論文の背景, 手法, 結果の3項目でまとめます。

---

## 背景

YouTubeのような世界最大級の動画共有プラットフォーム（月間アクティブユーザー19億人規模、1日数千億件のユーザー行動ログ）において、「現在視聴中の動画に対して次に視聴すべき動画を推薦する（Watch Next）」ランキングシステムは、以下の2つの本質的な課題に直面していた。

1. **競合する複数目的（Multiple Competing Ranking Objectives）の存在**:
   ユーザーの真の効用（Utility）は単一の暗黙的フィードバックでは測れない。例えば、クリックや視聴時間といった **エンゲージメント目的（Engagement Objectives）** を最大化しようとすると、クリックベイト動画が上位に出やすくなる一方、高評価（Like）やサーベイ評価・非表示（Dismissal）といった **満足度目的（Satisfaction Objectives）** とは競合しやすい。これらを単一モデルで効率よく同時最適化する必要がある。
2. **暗黙的フィードバックに含まれる選択バイアス（Implicit Selection Biases）**:
   訓練データとなるユーザー行動ログは現行の本番ランキングシステムによって生成されている。ユーザーは動画本来の価値だけでなく、「画面の上位に表示されたからクリックした」という **ポジションバイアス（Position Bias）** に強く影響される。この偏ったログでモデルを再学習すると、現行システムを過剰に強化するフィードバックループが生じてしまう。

さらに、動画コンテンツ・サムネイル・音声・テキスト・ユーザー属性など **マルチモーダルな特徴空間** と、リアルタイム推論における **厳格なスケーラビリティ（レイテンシ制約）** の両立も求められる。本論文では、これらを解決するため **MMoE（Multi-gate Mixture-of-Experts）** を拡張したマルチタスクランキングモデルと、ポジションバイアスを分離・除去する **Shallow Tower（Wide & Deep構造の拡張）** を提案し、YouTube本番環境で実証している。

---

## 手法

### 1. システム構成とPoint-wiseマルチタスク定式化

システムは「候補生成（Candidate Generation：数百件を抽出）」と「ランキング（Ranking：数百件をスコアリングして順位付け）」の2段階構成をとり、本論文は後者のランキング段を扱う。サービング時の計算効率とスケーラビリティを優先し、Pair-wise/List-wiseではなく **Point-wiseアプローチ** を採用している。

予測対象となる複数目的は大きく2カテゴリに分類される。

- **Engagement Objectives（エンゲージメント目的）**: クリック（二値分類：Cross-Entropy損失）、視聴時間（回帰：Squared Loss）。
- **Satisfaction Objectives（満足度目的）**: 高評価・非表示（二値分類：Cross-Entropy損失）、ユーザーサーベイ評価（回帰：Squared Loss）。

推論時は、各タスクの予測値を受け取る **重み付き乗算形式の結合関数（Weighted Multiplication）** によって最終ランキングスコアを算出し、重みはオンラインA/Bテストによりエンゲージメントと満足度の両立を基準に調整する。

### 2. MMoEによるタスク関係・競合のモデリング

従来のShared-Bottom構造ではタスク間の相関が低い場合に負の転移が起きるため、著者らは **MMoE** を導入・拡張した。特に、入力層はマルチモーダル特徴量の連結により極めて高次元であるため、入力層に直接MoEを配置すると計算コストが膨大になる。そこで **下位に1層の共有隠れ層（Shared Hidden Layer）を配置し、その低次元出力 $x \in \mathbb{R}^{d}$ の上にMMoE層を構築** する設計を採用した。

タスク $k$ の予測値 $y_{k}$ および最終隠れ層（Task Tower） $h^{k}$ 、 $n$ 個のExpertネットワーク $f_{i}$ を用いると、MMoE層は次式で定式化される。

$$ y_{k} = h^{k}\left(f^{k}(x)\right) $$

$$ f^{k}(x) = \sum_{i=1}^{n} g^{k}(x)_{i} f_{i}(x) $$

各タスクのゲートネットワーク $g^{k}(x) \in \mathbb{R}^{n}$ は、線形変換とSoftmaxにより計算される。

$$ g^{k}(x) = \text{softmax}\left(W_{gk} x\right) $$

ここで $W_{gk} \in \mathbb{R}^{n \times d}$ は学習可能な重み行列である。

- **ゲート分極（Gating Network Polarization）への対策**:
  分散ミニバッチSGD学習において、ゲート出力が特定のExpertに極端に偏り他がゼロになる現象（約20%の確率で発生）が確認された。これを防ぐため、**ゲート出力に対して10%の確率でExpert利用を0にし再正規化するDropout** を導入し、全ゲートで分極問題を解消した。

### 3. Shallow Towerによるポジションバイアスの分離と除去

暗黙的フィードバックからポジションバイアスを除去するため、Wide & Deepに着想を得た **Shallow Side Tower** を導入した。訓練データのラベル（クリック等）を「メインタワーが学習する不偏なユーザー効用（Unbiased User Utility）」と「Shallow Towerが学習する選択バイアス（傾向スコア: Propensity Score）」の和としてロジット空間で分解する。

- **訓練時**: 表示順位（Position）とデバイス種別（Device：モバイル・PC・TV等でポジションバイアスの強さが異なるため）をクロス特徴量としてShallow Towerに入力し、そのスカラー出力をメインモデルの最終ロジットに加算する。メインモデルがPosition特徴量に過依存しないよう、**Position特徴量には10%のDropout** を適用する。
- **推論（サービング）時**: Position特徴量を欠損値（Missing）として扱うことで、バイアス項を切り離した不偏なユーザー効用スコアのみでランキングを行う。ランダム化実験（Randomized Experiment）を別途実施せずに、通常のログからオンラインで変化するバイアスを自動学習できる点が大きな利点である。

---

## 結果

### 1. アーキテクチャおよびシステム全体像（Figure 1〜4）

![Figure 1: Model architecture of the proposed ranking system](./images/figure_1.png)

#### Figure 1 に関する考察
Figure 1は、提案するYouTubeマルチタスクランキングシステムの全体構成を示している。中央のメインモデルは共有ボトム層の上にMMoE層と各タスクTower（Engagement系・Satisfaction系）を積み上げ、左側のShallow Tower（Selection Bias）から出力されるバイアス項をロジットに加算して訓練する。最上部で各タスクの予測値を結合関数により統合し、最終ランキングスコアを生成する。

---

![Figure 2: Replacing shared-bottom layers with MMoE](./images/figure_2.png)

#### Figure 2 に関する考察
Figure 2は、(a) 従来のShared-Bottom構造と、(b) 共有隠れ層の上段にMMoE層を配置した提案構造の比較を示している。入力層直下にMoEを置かず共有隠れ層を挟むことで、乗算回数（サービングコスト）を抑えつつマルチモーダル特徴のモジュール化を実現している。

---

![Figure 3: Adding a shallow side tower to learn selection bias](./images/figure_3.png)

#### Figure 3 に関する考察
Figure 3は、ポジションバイアス等の選択バイアスを学習するShallow Side Towerの構造を示している。Position特徴量とDevice特徴量の組み合わせを軽量なShallow Towerに入力し、その出力をメインモデルのロジットに足し合わせるシンプルな設計により、不偏効用とバイアスをエンドツーエンドに分離している。

---

![Figure 4: Recommending what to watch next on YouTube](./images/figure_4.png)

#### Figure 4 に関する考察
Figure 4は、YouTubeの「次に視聴する動画（Watch Next）」UIの実例である。現在視聴中の動画の横に推薦リストが表示され、ユーザーはクリック・視聴・高評価・非表示といった多様なフィードバックを返すため、画面上部への強いポジションバイアスと複数目的の最適化が不可欠であることがわかる。

---

### 2. MMoEによるマルチタスクランキングのライブ実験結果（Table 1・Figure 5）

同じ計算量（サービング時の乗算回数: Number of Multiplications）の条件下で、Shared-BottomベースラインとMMoE（4 Experts / 8 Experts）をYouTube本番トラフィック上のA/Bテストで比較した。

#### Table 1: YouTube live experiment results for MMoE

| Model Architecture | Number of Multiplications | Engagement Metric | Satisfaction Metric |
| :--- | :---: | :---: | :---: |
| Shared-Bottom | 3.7M | / | / |
| Shared-Bottom | 6.1M | +0.1% | +1.89% |
| MMoE(4 experts) | 3.7M | +0.20% | +1.22% |
| MMoE(8 Experts) | 6.1M | +0.45% | +3.07% |

![Figure 5: Expert utilization for multiple tasks on YouTube](./images/figure_5.png)

#### Table 1・Figure 5 に関する考察
- **同一計算量での優位性（Table 1）**: 計算量3.7M同士の比較で、MMoE（4 Experts）はShared-Bottomに対しEngagement +0.20%、Satisfaction +1.22%を達成した。さらに計算量6.1M同士では、Shared-Bottom（+0.1% / +1.89%）に対し、**MMoE（8 Experts）はEngagement +0.45%、Satisfaction +3.07%** と大幅な改善を記録した。
- **タスク別のExpert利用傾向（Figure 5）**: Engagement系タスク同士は複数のExpertを広く共有しているのに対し、Satisfaction系タスクは少数の特定Expertに高い確率を集中させている。なお、ゲートの入力を「共有隠れ層」ではなく「生入力層」に直接接続する検証も行ったがライブ指標に有意差はなく、図2(b)の効率的な構造で十分にタスク関係・競合をモジュール化できることが示された。

---

### 3. ポジションバイアスの分析と除去実験（Figure 6・Figure 7・Table 2）

![Figure 6: CTR for position 1 to 9](./images/figure_6.png)

![Figure 7: Learned position bias per position](./images/figure_7.png)

#### Table 2: YouTube live experiment results for modeling position bias

| Method | Engagement Metric |
| :--- | :---: |
| Input Feature | -0.07% |
| Adversarial Loss | +0.01% |
| Shallow Tower | +0.24% |

#### Figure 6・Figure 7・Table 2 に関する考察
- **ポジションバイアスの実態（Figure 6）**: 表示順位1位から9位にかけて相対CTRが急激に低下しており、上位ほどクリックされやすい強い位置依存性（関連性とポジションバイアスの複合効果）が確認できる。
- **学習されたバイアス項の妥当性（Figure 7）**: Shallow Towerが学習した各ポジションのバイアス値は、1位が最大で順位が下がるにつれて単調減少しており、偏った暗黙的フィードバックのみから妥当な傾向スコア（Propensity Score）を推定できていることがわかる。
- **ベースラインとの比較（Table 2）**: Positionを単純に入力特徴量として投入し推論時に固定値化する手法（Input Feature）は-0.07%と悪化し、敵対的学習（Adversarial Loss）も+0.01%と効果が限定的であった。一方、提案の **Shallow TowerはEngagement Metricを+0.24%有意に改善** し、シンプルかつ軽量でありながら本番環境で極めて有効であることが実証された。
