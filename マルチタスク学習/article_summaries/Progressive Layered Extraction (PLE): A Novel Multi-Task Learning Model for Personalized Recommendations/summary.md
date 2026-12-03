# Progressive Layered Extraction (PLE): A Novel Multi-Task Learning Model for Personalized Recommendations

論文の背景, 手法, 結果の3項目でまとめます。

---

## 背景

パーソナライズ推薦システム（Tencent Newsの動画推薦など）では、クリック（CTR）、有効視聴（VTR: View-Through Rate）、視聴完了率（VCR: View Completion Ratio）、シェア（SHR）、コメント（CMR）といった多様なユーザーフィードバックを同時にモデル化するマルチタスク学習（MTL）が主流となっている。

しかし、実世界の推薦システムではタスク間の相関が複雑かつサンプル依存であることが多い。例えばVTR（一定時間以上の有効視聴の二値分類）とVCR（視聴完了率の回帰）は、Wi-Fi環境下での自動再生と明示的クリックでサンプル分布が大きく異なり、複雑な相関パターンを持つ。著者らはTencentの大規模動画推薦データおよび公開ベンチマークでの網羅的実験を通じて、既存のSOTAマルチタスクモデル（Hard Parameter Sharing、Cross-Stitch、Sluice Network、さらにはMMoEであっても）において **シーソー現象（Seesaw Phenomenon）** が頻発することを発見した。

- **シーソー現象（Seesaw Phenomenon）**: あるタスクの性能が単一タスクモデルより向上する一方で、別のタスクの性能が犠牲になって悪化してしまい、全タスクを同時に改善できない現象。
- **MMoEの限界**: MMoEは入力依存のゲートを用いてExpertを重み付けするが、**全Expertが全タスクに共有されておりタスク固有と共有の区別がない**ため、複雑な相関下では他タスクの勾配ノイズが混入しやすい。また、多層化してもExpert間の相互作用や段階的な知識分離が設計されていない。

本論文では、共有コンポーネントとタスク固有コンポーネントを明示的に分離する **CGC（Customized Gate Control）** と、それを多層に拡張して段階的に深い意味表現を抽出・分離する **PLE（Progressive Layered Extraction）** を提案し、シーソー現象と負の転移の解消を実証している。

---

## 手法

### 1. オンラインランキングにおけるスコア結合式

Tencent Newsの動画推薦ランキングシステムでは、MTLモデルが出力する各タスクの予測値（VTR, VCR, SHR, CMRなど）を重み付き乗算形式で結合し、最終ランキングスコアを算出する。

$$ \text{Score} = \text{VTR}^{w_{\text{VTR}}} \times \text{VCR}^{w_{\text{VCR}}} \times \text{SHR}^{w_{\text{SHR}}} \times \text{CMR}^{w_{\text{CMR}}} \times f(\text{video\_len}) $$

ここで $f(\text{video\_len})$ は動画長に対する非線形変換（Sigmoidや対数関数など）、各 $w$ はオンライン実験で調整されるハイパーパラメータである。

### 2. Customized Gate Control (CGC)

CGCは単層の抽出ネットワークにおいて、全タスクで共有される **Shared Experts** と、各タスク $k$ 専用の **Task-specific Experts** を明示的に分離する。各タスク $k$ のゲートネットワークは「Shared Experts」と「自身のTask-specific Experts」のみを選択的に統合し、他タスクの固有Expertとは接続を持たない。

入力表現 $x \in \mathbb{R}^{d}$ に対するタスク $k$ のゲート出力 $g^{k}(x)$ は次式で与えられる。

$$ g^{k}(x) = w^{k}(x) S^{k}(x) $$

ここで重みベクトル $w^{k}(x)$ は線形変換とSoftmaxで計算される。

$$ w^{k}(x) = \text{softmax}\left(W_{g}^{k} x\right) $$

$W_{g}^{k} \in \mathbb{R}^{(m_{k} + m_{s}) \times d}$ は学習可能なパラメータ行列、 $m_{s}$ は共有Expert数、 $m_{k}$ はタスク $k$ の固有Expert数である。選択対象となるExpert出力行列 $S^{k}(x)$ は次式で定義される。

$$ S^{k}(x) = \left[E_{(k,1)}^{\top}, E_{(k,2)}^{\top}, \dots, E_{(k,m_{k})}^{\top}, E_{(s,1)}^{\top}, E_{(s,2)}^{\top}, \dots, E_{(s,m_{s})}^{\top}\right]^{\top} $$

タスク $k$ の最終予測 $\hat{y}^{k}(x)$ は、タスク固有Towerネットワーク $t^{k}$ を通して得られる。

$$ \hat{y}^{k}(x) = t^{k}\left(g^{k}(x)\right) $$

### 3. Progressive Layered Extraction (PLE)

深い表現学習では中間層の特徴が「共有すべき知識」か「タスク固有の知識」かを初期層だけで完全に切り分けることは難しい。そこでPLEはCGCを多層（Multi-level Extraction Networks）に一般化し、**プログレッシブ分離ルーティング（Progressive Separation Routing）** を導入する。

- 各抽出層 $j$ において、タスク固有ゲートだけでなく **共有モジュール専用のゲートネットワーク** も設ける。
- タスク $k$ の第 $j$ 層のゲート $g^{k, j}(x)$ は、前層の自身のゲート出力 $g^{k, j-1}(x)$ をセレクタ（入力）として受け取り、第 $j$ 層の「タスク $k$ 固有Expert」と「共有Expert」を統合する。

$$ g^{k, j}(x) = w^{k, j}\left(g^{k, j-1}(x)\right) S^{k, j}(x) $$

- 一方、共有モジュールの選択行列 $S^{s, j}(x)$ は、その層の **全タスク固有Expertと全共有Expertのすべて** から構成される。これにより下位層の多様な情報を共有Expertが集約・抽象化し、上位層へ向かうにつれてタスク固有パラメータを段階的に分離できる。
- 最終層 $N$ のゲート出力を各タスクTower $t^{k}$ に入力して予測値を得る。

$$ \hat{y}^{k}(x) = t^{k}\left(g^{k, N}(x)\right) $$

### 4. 結合損失関数の最適化（異種サンプル空間と動的損失重み）

実務のMTL学習における2つの課題に対処するため、結合損失関数を以下のように設計した。

$$ L(\theta_{1}, \dots, \theta_{K}, \theta_{s}) = \sum_{k=1}^{K} \omega_{k} L_{k}(\theta_{k}, \theta_{s}) $$

1. **異種サンプル空間（Heterogeneous Sample Space）の処理**:
   「露出 → クリック → シェア/コメント」のような順序行動ではタスクごとに有効な訓練サンプル集合が異なる。全タスクのサンプル空間の和集合を訓練セットとし、各タスク $k$ の損失計算時には該当空間に属するかを示す指示変数 $\delta_{k}^{i} \in \{0, 1\}$ でマスクする。

$$ L_{k}(\theta_{k}, \theta_{s}) = \frac{1}{\sum_{i} \delta_{k}^{i}} \sum_{i} \delta_{k}^{i} \cdot \text{loss}_{k}\left(\hat{y}_{k}^{i}, y_{k}^{i}\right) $$

2. **動的損失重み（Dynamic Loss Weight）**:
   学習フェーズによって各タスクの重要度が変化するため、初期重み $\omega_{k, 0}$ と更新率 $\gamma_{k}$ を用いてエポック $t$ ごとに損失重みを動的に更新する。

$$ \omega_{k}(t) = \omega_{k, 0} \times \gamma_{k}^{t} $$

### 5. 評価指標：MTL Gain

マルチタスク化による単一タスクモデルからの純粋な改善量を定量化するため、同一のネットワーク構造・訓練データで学習した単一タスクモデル（Single-Task）との性能差を **MTL Gain** として定義した（AUCでは高いほど正、MSEでは低いほど正となるよう符号を揃える）。

$$ \text{MTL\_Gain}(A, q) = \text{Metric}(A, q) - \text{Metric}(A, \text{Single\_Task}) $$

---

## 結果

### 1. アーキテクチャ比較とシーソー現象の可視化（Figure 1〜6）

![Figure 1: Network Routing of MTL Models](./images/figure_1.png)

#### Figure 1 に関する考察
Figure 1は、単層MTL（a: Hard Sharing, b: Asymmetric Sharing, c: Customized Sharing, d: MMoE, e: CGC）と多層MTL（f: Cross-Stitch, g: Sluice Network, h: ML-MMoE, i: PLE）のルーティング構造を体系的に比較した図である。MMoEやML-MMoEが全Expertを全タスクで無差別に共有する（Full Connection）のに対し、CGCは早期分離（Early Separation）、PLEは多層を通じた段階的分離（Progressive Separation）を行う点が構造上の決定的な違いである。

---

![Figure 2: An MTL Ranking System for Video Recommendation](./images/figure_2.png)

#### Figure 2 に関する考察
Figure 2は、Tencent News動画推薦におけるMTLランキングシステムの全体フローを示している。オフラインのユーザー行動ログから複数タスクを学習し、オンラインリクエスト時には各タスク予測値を重み付き乗算で結合して最終ランキングを生成する。

---

![Figure 3: Seesaw Phenomenon under Complex Task Correlation](./images/figure_3.png)

#### Figure 3 に関する考察
Figure 3は、複雑な相関を持つVTR/VCRタスク群における各手法の性能プロット（右上ほど高AUC・低MSEで優秀）である。Asymmetric SharingやSluice NetworkはVTRを改善する代わりにVCRを悪化させ、Customized SharingはVCRを改善する代わりにVTRを悪化させる明確な「シーソー現象」が生じている。MMoEもVCR改善は+0.0001と境界線上にとどまる中、PLEのみが両タスクで大きく右上に位置しシーソー現象を完全に解消している。

---

![Figure 4: Customized Gate Control (CGC) Model](./images/figure_4.png)

![Figure 5: Progressive Layered Extraction (PLE) Model](./images/figure_5.png)

![Figure 6: Training Space of Different tasks](./images/figure_6.png)

#### Figure 4・Figure 5・Figure 6 に関する考察
- Figure 4（CGC）とFigure 5（PLE）は提案アーキテクチャの詳細を示している。PLEでは下位抽出層の全Expert出力が上位層の共有ゲートへ集約され、より抽象度の高い共通表現を抽出しながら各タスクへ段階的に分配される。
- Figure 6は、露出（CTR/VTR）と視聴後行動（VCR/SHR/CMR）の間で訓練サンプル空間が包含・異種関係にあることを示しており、マスク付き損失による統合学習の必要性を視覚化している。

---

### 2. Tencent大規模動画推薦データセットでのオフライン・オンライン評価（Table 1〜4）

Tencent Newsの8日間の実データ（約4,692.6万ユーザー、268.2万動画、9.95億サンプル）を用いて、複雑相関（VTR/VCR）、通常相関（CTR/VCR）、多タスク（3〜4タスク）、および4週間のオンラインA/Bテストを実施した。

#### Table 1: Performance on VTR/VCR Task Group

| Models | AUC (VTR) | MSE (VCR) | MTL Gain (VTR) | MTL Gain (VCR) |
| :--- | :---: | :---: | :---: | :---: |
| Single-Task | 0.6787 | 0.1321 | - | - |
| Hard Parameter Sharing | 0.6740 | 0.1320 | -0.0047 | +1.8E-5 |
| Asymmetric Sharing | 0.6823 | 0.1346 | +0.0036 | -0.0025 |
| Cross-Stitch | 0.6740 | 0.1320 | -0.0047 | +1.6E-5 |
| Sluice Network | 0.6825 | 0.1329 | +0.0038 | -0.0008 |
| Customized Sharing | 0.6780 | 0.1318 | -0.0007 | +0.0002 |
| MMOE | 0.6803 | 0.1319 | +0.0016 | +0.0001 |
| ML-MMOE | 0.6815 | 0.1329 | +0.0028 | -0.0009 |
| CGC | **0.6832** | 0.1320 | **+0.0045** | +3.5E-5 |
| PLE | **0.6831** | **0.1307** | **+0.0044** | **+0.0013** |

#### Table 2: Performance on CTR/VCR Task Group

| Models | AUC (CTR) | MSE (VCR) | MTL Gain (CTR) | MTL Gain (VCR) |
| :--- | :---: | :---: | :---: | :---: |
| Single-Task | 0.7379 | 0.1179 | - | - |
| Cross-Stitch | 0.7220 | 0.1158 | -0.0158 | +0.0021 |
| Sluice Network | 0.7382 | 0.1157 | +0.0004 | +0.0021 |
| MMOE | 0.7382 | 0.1175 | +0.0003 | +0.0004 |
| ML-MMOE | 0.7378 | 0.1169 | -0.0001 | +0.0010 |
| CGC | 0.7398 | 0.1155 | +0.0020 | +0.0023 |
| PLE | **0.7406** | **0.1150** | **+0.0027** | **+0.0029** |

#### Table 3: Improvement over Single-task Model on Online A/B Test

| Models | Total View Count | Total Watch Time |
| :--- | :---: | :---: |
| Hard Parameter Sharing | -1.65% | -1.79% |
| Sluice Network | +0.75% | +1.29% |
| MMOE | +1.94% | +1.73% |
| ML-MMOE | +1.96% | +1.10% |
| CGC | +3.92% | +2.75% |
| PLE | **+4.17%** | **+3.57%** |

#### Table 4: MTL gain of CGC and PLE on Multiple Tasks

| Task Group | Models | MTL Gain (VTR) | MTL Gain (VCR) | MTL Gain (SHR) | MTL Gain (CMR) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| VTR+VCR+SHR | CGC | **+0.0131** | **+0.0019** | -0.0001 | - |
| VTR+VCR+SHR | PLE | **+0.0132** | **+0.0036** | **+0.0013** | - |
| VTR+VCR+CMR | CGC | **+0.0180** | **+0.0012** | - | +0.0000 |
| VTR+VCR+CMR | PLE | **+0.0197** | **+0.0033** | - | +0.0001 |
| VTR+VCR+SHR+CMR | CGC | **+0.0097** | **+0.0016** | +0.0008 | **+0.0012** |
| VTR+VCR+SHR+CMR | PLE | **+0.0128** | **+0.0017** | **+0.0058** | **+0.0080** |

#### Table 1〜4 に関する考察
- **複雑相関（Table 1）**: ML-MMoE（多層化MMoE）はVTRを伸ばす代わりにVCRを-0.0009悪化させたのに対し、PLEはVTR（+0.0044）とVCR（+0.0013）の双方で大幅な正のMTL Gainを達成した。
- **通常相関（Table 2）**: シーソー現象が起きにくいCTR/VCRペアにおいても、CGCとPLEはMMoE・ML-MMoEを大きく上回り、PLEが両タスクで最高精度（CTR +0.0027, VCR +0.0029）を記録した。
- **オンラインA/Bテスト（Table 3）**: 単一タスク比でMMoEがView Count +1.94% / Watch Time +1.73%だったのに対し、**PLEはView Count +4.17% / Watch Time +3.57%**（MMoE比で+2.23% / +1.84%相当の上積み）という極めて大きなビジネスインパクトを実証し、本番採用された。
- **多タスク拡張性（Table 4）**: 3〜4タスク（VTR+VCR+SHR+CMR）へ拡張しても、PLEは全タスクで正のMTL Gainを維持し、特にスパースなSHR（+0.0058）とCMR（+0.0080）でCGCを大きく引き離した。

---

### 3. 公開データセット検証とExpert利用率分析（Figure 7・Table 5・Figure 8）

![Figure 7: MTL gain on Synthetic Data](./images/figure_7.png)

#### Table 5: Experiment Results on Census-income and Ali-CCP Dataset

| Models | Census-income Task1 AUC | Census-income Task1 MTL Gain | Census-income Task2 AUC | Census-income Task2 MTL Gain | Ali-CCP CTR AUC | Ali-CCP CTR MTL Gain | Ali-CCP CVR AUC | Ali-CCP CVR MTL Gain |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Single-Task | 0.9445 | - | 0.9923 | - | 0.6088 | - | 0.6040 | - |
| MMOE | 0.9393 | +0.0048 | 0.9928 | +0.0005 | 0.6094 | +0.0006 | 0.5738 | -0.0302 |
| PLE | **0.9522** | **+0.0078** | **0.9945** | **+0.0022** | **0.6112** | **+0.0024** | **0.6097** | **+0.0057** |

*(注: Table 5のCensus-income Task1におけるMMoEの数値は原著Table 5の記載通り転記している)*

![Figure 8: Expert Utilization in Gate-Based Models](./images/figure_8.png)

#### Figure 7・Table 5・Figure 8 に関する考察
- **合成データ（Figure 7）**: 様々なタスク相関条件下において、Hard SharingやMMoEはしばしばシーソー現象に陥るが、PLEは全相関帯で両タスクのバランスを保ち、平均MTL GainでMMoEを87.2%上回った。
- **公開ベンチマーク（Table 5）**: Ali-CCP（CTR/CVR）ではMMoEがCVRのAUCを-0.0302と大幅に悪化させたのに対し、PLEはCTR（+0.0024）・CVR（+0.0057）の双方を安定して改善し、推薦以外のCensus-incomeでも最高性能を示した。
- **Expert利用率分析（Figure 8）**: MMoEとML-MMoEでは全Expertに対してゼロ重みになることがなく、VTRとVCRのゲート重み分布が酷似していた。理論上はMMoEがCGC/PLEと同じ構造に収束し得るとしても、事前構造（Inductive Bias）なしでは実際には到達できないことが実証された。一方、CGC/PLEではタスク間のExpert分化が鮮明であり、さらにPLEでは上位層の共有Expertが特にVTRタスクへ強く寄与しており、深い共有意味表現の重要性が裏付けられた。
