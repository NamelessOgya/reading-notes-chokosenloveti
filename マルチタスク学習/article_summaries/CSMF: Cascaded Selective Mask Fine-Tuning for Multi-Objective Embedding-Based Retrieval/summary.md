# CSMF: Cascaded Selective Mask Fine-Tuning for Multi-Objective Embedding-Based Retrieval

- **著者**: Hao Deng, Haibo Xing, Kanefumi Matsuyama, Moyu Zhang, Jinxin Hu, Hong Wen, Yu Zhang, Xiaoyi Zeng, Jing Zhang（Alibaba International Digital Commerce Group / Wuhan University）
- **発表会議**: SIGIR '25 (Proceedings of the 48th International ACM SIGIR Conference on Research and Development in Information Retrieval)
- **arXiv**: [2504.12920](https://arxiv.org/abs/2504.12920)
- **DOI**: `10.1145/3726302.3729939`

---

## 背景

大規模なEコマース推薦システムでは、膨大な商品候補から厳しいレイテンシ制約のもとで関連性の高い商品を素早く抽出するため、**検索（Retrieval）**と**ランキング（Ranking）**の2段階カスケード構造が広く採用されている。検索段階では、協調フィルタリングなどのルールベース手法に代わり、ユーザー塔（User Tower）とアイテム塔（Item Tower）の2塔型（Two-Tower）ディープニューラルネットワークを用いて、事前計算したアイテム埋め込みに対して近似最近傍探索（ANN: FAISSなど）を行う **Embedding-Based Retrieval（EBR）** が産業界の主流となっている。

近年の実務では、単一の指標だけでなく、**露出（Exposure）→ クリック（Click）→ コンバージョン（Conversion）** という複数の商業目標を同時に満たす **マルチ目的EBR（Multi-Objective EBR）** が不可欠になっている。これらのユーザー行動には、露出された商品のみがクリックされ、クリックされた商品のみが購入に至るという厳密な順次・包含関係（カスケード構造）が存在する（Figure 1）。

### Figure 1: ユーザー行動間のカスケード関係
![Figure 1: The cascading relationships among user actions](./images/lazada_action4.png)

- **Figure 1 の内容と考察**: Lazadaの実画面を例に、(a)推薦一覧ページでの「露出」、(b)商品詳細ページへの遷移による「クリック」および「Buy Now」ボタンの提示、(c)チェックアウトページでの「コンバージョン（購入）」という順次的な行動遷移を示している。このカスケード構造により、下流タスクほど正例データが極端に少なくなる（データ疎性）。

既存のマルチ目的EBR手法は、大きく以下の3つに分類される（Figure 2(a)〜(c)）が、それぞれ深刻な課題を抱えている。

1. **Multi-Model アプローチ（Figure 2(a)）**: 目的ごとに独立したEBRモデルを構築する手法（例: YouTubeDNN-Sep）。目的間の情報共有ができず、特にコンバージョンなどの下流タスクで深刻な**データ疎性（Data Sparsity）**に悩まされる。
2. **単一スコア混合型 Single-Model アプローチ（Figure 2(b)）**: 全目的のデータを混合して単一モデル・単一スコアで学習する手法（例: YouTubeDNN-Mix, MOPPR, DTML）。同一のパラメータ空間内で複数目的を同時に最適化するため、**勾配衝突（Gradient Conflict）**による負の転移が発生しやすい。
3. **MoEベース Single-Model アプローチ（Figure 2(c)）**: 共有エキスパートと目的別エキスパートを設ける手法（例: MVKE, DMMP）。情報共有と衝突緩和は一定程度改善するものの、モデルパラメータ数とANN検索に用いる出力ベクトル次元数が大幅に膨張し、**オンラインの検索レイテンシおよびストレージコストが悪化**する。また、各目的に均等なパラメータを割り当てるためデータ疎性への配慮が不十分であり、目的間の**順次的なカスケード関係（Sequential Relationship）**も考慮できていない。

### Figure 2: マルチ目的EBRの既存手法と提案手法 CSMF の比較
![Figure 2: Methods for multi-objective EBR](./images/intro_nulti_v8.png)

- **Figure 2 の内容と考察**: (a)目的別独立モデル、(b)混合データによる単一モデル、(c)MoEベースモデル、(d)提案手法CSMFの構造を比較している。MoEベース(c)は出力ベクトルが目的数に応じて拡大するのに対し、CSMF(d)は選択的マスク（Selective Mask）によって単一モデル内のパラメータ空間をニューロン単位で分割・再利用するため、パラメータ数や出力ベクトル次元を増やさずに目的間の衝突を抑制できる点が視覚的に示されている。

こうした課題を解決するため、著者らは大規模言語モデル（LLM）におけるパラメータ効率的ファインチューニング（PEFT）の選択的手法（PackNetなど）に着想を得て、カスケード構造を活かしながらパラメータ増加・レイテンシ悪化なしにマルチ目的EBRを実現する **CSMF（Cascaded Selective Mask Fine-Tuning）** を提案した。

---

## 手法

### 問題定式化

ユーザー集合を $\mathcal{U}$ （各ユーザーを $u$）、アイテム集合を $\mathcal{I}$ （各アイテムを $i$）とする。ユーザー特徴量 $\mathcal{B}_{u}$ をユーザーエンコーダ $f_{\theta}$ に入力してユーザーベクトル $\mathbf{e}_{\theta}^{u} = f_{\theta}(\mathcal{B}_{u})$ を、アイテム特徴量 $\mathcal{Q}_{i}$ をアイテムエンコーダ $g_{\theta}$ に入力してアイテムベクトル $\mathbf{v}_{\theta}^{i} = g_{\theta}(\mathcal{Q}_{i})$ を得る。内積による関連度スコア $h_{\theta}(u, i)$ に基づき、上位 $k$ 件の候補集合 $T_{u}$ を検索する。

$$ T_{u} = \mathop{\mathrm{argTopK}}_{i \in \mathcal{I}} h_{\theta}(u, i), \quad h_{\theta}(u, i) = {\mathbf{e}_{\theta}^{u}}^{\top} \mathbf{v}_{\theta}^{i} $$

ユーザー行動のデータセットは露出 $\mathcal{D}$ 、クリック $\mathcal{O}$ 、コンバージョン $\mathcal{R}$ の順に包含関係 $\mathcal{R} \subset \mathcal{O} \subset \mathcal{D} \subset \mathcal{I}$ を満たし、データ量には $|\mathcal{D}| \gg |\mathcal{O}| \gg |\mathcal{R}|$ の関係がある。正例集合 $I^{P}$ と負例集合 $I^{N}$ （In-Batch Negative Sampling: BNS および同一リクエスト内の未露出アイテム）を用いた対照学習により、以下のSoftmax確率の負の対数尤度 $-\log p_{\theta}(i \mid u)$ を最小化する。

$$ p_{\theta}(i \mid u) \propto \frac{\exp(h_{\theta}(u, i))}{\sum_{j = 1}^{I^{N}} \exp(h_{\theta}(u, j))}, \quad i \in I^{P} $$

---

### CSMF 学習フレームワーク（3段階カスケード選択的マスクファインチューニング）

### Figure 3: CSMF フレームワークの全体像
![Figure 3: Illustration of CSMF Framework](./images/csmf_v9.png)

- **Figure 3 の内容と考察**: 左側はユーザー塔・アイテム塔の重み行列の1つを例にとり、露出（Stage 1）→ クリック（Stage 2）→ コンバージョン（Stage 3）の3段階で「事前学習（pre-train）→ 選択的マスク（selective mask: CPP）→ 精度回復（accuracy recovery）→ ファインチューニング（fine-tune）」を繰り返す流れを示している。右側はオンライン推論時の構成であり、1つの2塔モデル内でニューロンが露出（青）・クリック（橙）・コンバージョン（黄）の3つの排他的な部分空間に分割され、ユーザーベクトルの最終層に目的別の重みを掛けるだけで既存ANNインデックスのまま柔軟な多目的検索を実現する仕組みを描いている。

CSMFの学習プロセスは以下の3段階で構成される。

1. **Stage 1: 露出タスクの事前学習（Pre-train）と選択的マスク・精度回復**
   まず大規模な露出データセット $\mathcal{D}$ を正例として、全パラメータ $\theta$ を事前学習し、収束パラメータ $\theta^{\hat{d}} = \{w_{1}^{\hat{d}}, w_{2}^{\hat{d}}, \dots, w_{k}^{\hat{d}}, \dots\}$ を得る。

$$ \theta^{\hat{d}} = \mathop{\mathrm{argmin}}_{\theta} \sum_{u} \sum_{i \in \mathcal{D}_{u}} -\log p_{\theta}(i \mid u) $$

   次に、後続タスクのための学習空間を空けるため、情報価値が低い冗長なパラメータを **CPP（Cumulative Percentile-based Pruning）** により選択的にマスク（枝刈り）し、 $\theta^{\hat{d}}$ を「露出タスク用に保持するパラメータ $\theta^{d}$」と「冗長パラメータ $\theta^{p}$」に分割する。その後、枝刈りによる精度低下を防ぐため、露出データの小規模サブセット $\mathcal{D}' \subset \mathcal{D}$ を用いて $\theta^{d}$ のみを再ファインチューニングする**精度回復（Accuracy Recovery: AR）**を行い、回復後に $\theta^{d}$ を凍結（Freeze）する。これにより露出スコア $s_{d}^{ui} = {\mathbf{e}_{\theta^{d}}^{u}}^{\top} \mathbf{v}_{\theta^{d}}^{i}$ が定義される。

2. **Stage 2: クリックタスクのファインチューニングと選択的マスク・精度回復**
   $\theta^{d}$ を凍結したまま、クリックデータセット $\mathcal{O}$ を正例として空きパラメータ $\theta^{p}$ のみを更新し、 $\theta^{\hat{o}}$ を得る。

$$ \{ \theta^{d}; \theta^{\hat{o}} \} = \mathop{\mathrm{argmin}}_{\theta^{p}} \sum_{u} \sum_{i \in \mathcal{O}_{u}} -\log p_{\{ \theta^{d}; \theta^{p} \}}(i \mid u) $$

   同様に $\theta^{\hat{o}}$ へCPPを適用し、クリック用保持パラメータ $\theta^{o}$ と残りパラメータ $\theta^{r}$ に分割したのち、クリックデータのサブセット $\mathcal{O}' \subset \mathcal{O}$ で $\theta^{o}$ の精度回復を行って凍結する。クリック予測スコアは $s_{o}^{ui} = {\mathbf{e}_{\{\theta^{d}; \theta^{o}\}}^{u}}^{\top} \mathbf{v}_{\{\theta^{d}; \theta^{o}\}}^{i}$ となる。

3. **Stage 3: コンバージョンタスクのファインチューニング**
   $\theta^{d}$ と $\theta^{o}$ を凍結したまま、コンバージョンデータセット $\mathcal{R}$ を正例として残余パラメータ $\theta^{r}$ のみを更新し、コンバージョン予測スコア $s_{r}^{ui}$ を学習する。

$$ s_{r}^{ui} = {\mathbf{e}_{\{ \theta^{d}; \theta^{o}; \theta^{r} \}}^{u}}^{\top} \mathbf{v}_{\{ \theta^{d}; \theta^{o}; \theta^{r} \}}^{i} = {\mathbf{e}_{\theta}^{u}}^{\top} \mathbf{v}_{\theta}^{i} $$

この構造により、上流タスクの知識は凍結パラメータとして下流タスクへ無損失で引き継がれ（破滅的忘却の防止）、同時に各目的が独立した更新可能パラメータ空間を持つため勾配衝突が大幅に抑制される。

---

### CPP: 累積パーセンタイルベース枝刈り（Cumulative Percentile-based Pruning）

従来のPackNetでは各層で一律の固定割合を枝刈りしていたが、ニューラルネットワークの層ごとにパラメータ重要度の分布は異なる。そこでCPPでは、第 $k$ 層の重み $w_{k} \in \theta$ （ニューロン数 $n_{k}$）に対し、重み絶対値の累積和 $\mathcal{C}_{k} = \{c_{1}, c_{2}, \dots, c_{n_{k}}\}$ を計算する。ここで層内の総情報量は $c_{n_{k}} = \sum_{1 \leq j \leq n_{k}} |w_{kj}|$ である。枝刈り率の閾値 $\tau$ （$0 < \tau < 1$）に対して最大累積パーセンタイル $\mathrm{ind}_{k} = c_{n_{k}} \cdot \tau$ を算出し、各ニューロン $w_{kj}$ の枝刈り判定を行う。

$$ c_{n_{k}} = \sum_{1 \leq j \leq n_{k}} |w_{kj}|, \quad \mathrm{ind}_{k} = c_{n_{k}} \cdot \tau, \quad \mathcal{P}(w_{kj}) = f(c_{j} \leq \mathrm{ind}_{k}) $$

ここで $f(\cdot)$ は条件 $c_{j} \leq \mathrm{ind}_{k}$ を満たせば $1$ 、そうでなければ $0$ を返す指示関数であり、 $\mathcal{P}(w_{kj}) > 0$ のニューロンを枝刈りし、それ以外を保持する。これにより各層の情報量分布に応じて適応的に枝刈り数を決定できる。

---

### AML: クロスステージ適応型マージン損失（Cross-Stage Adaptive Margin Loss）

下流タスクは上流タスクの凍結パラメータを継承するため、上流スコアと下流ラベルが矛盾するサンプルでは負の転移が生じうる。AMLでは、上流タスクの予測スコアを利用して正例 $i$ と負例 $j$ の間のマージンを動的に調整する。

クリックタスクにおける損失関数 $\mathcal{L}_{\mathrm{clk}}$ および適応型マージン $m_{d}^{ij}$ は以下で定義される。

$$ \mathcal{L}_{\mathrm{clk}} = \sum_{u} \sum_{i \in \mathcal{O}_{u}} -\log \frac{e^{s_{o}^{ui}}}{e^{s_{o}^{ui}} + \sum_{j \in I_{i}^{N}} e^{(s_{o}^{uj} - m_{d}^{ij})}} $$

$$ m_{d}^{ij} = \begin{cases} s_{d}^{ui} - s_{d}^{uj} + \sigma, & s_{d}^{ui} \geq s_{d}^{uj} \\ (s_{d}^{uj} - s_{d}^{ui}) \cdot \eta + \sigma, & s_{d}^{ui} < s_{d}^{uj} \end{cases} $$

ここで $\sigma$ は正例・負例間の最小マージン、 $\eta$ は矛盾時の補正強度を制御するハイパーパラメータである。露出スコアがクリックラベルと整合している場合（$s_{d}^{ui} \geq s_{d}^{uj}$）は露出スコア差をそのままマージンに反映し、矛盾している場合（$s_{d}^{ui} < s_{d}^{uj}$）は $\eta$ 倍した大きいマージンを課すことで上流バイアスの修正を強く促す。

コンバージョンタスクでは露出とクリックの2つの上流タスクが存在するため、カスケード確率の積 $s_{o'}^{ui} = s_{d}^{ui} \cdot s_{o}^{ui}$ を上流スコアとして定義し、同様にマージン $m_{o}^{ij}$ を計算する。

$$ m_{o}^{ij} = \begin{cases} s_{o'}^{ui} - s_{o'}^{uj} + \sigma, & s_{o'}^{ui} \geq s_{o'}^{uj} \\ (s_{o'}^{uj} - s_{o'}^{ui}) \cdot \eta + \sigma, & s_{o'}^{ui} < s_{o'}^{uj} \end{cases} $$

---

### 柔軟なオンライン多目的検索（Flexible Online Multi-Objective Retrieval）

学習後のパラメータ空間 $\theta$ は互いに排他的な $\theta^{d}, \theta^{o}, \theta^{r}$ に分割されており、ユーザー塔の最終層出力ベクトル $\mathbf{e}_{\theta}^{u} = \{\mathbf{e}_{\theta^{d}}^{u}; \mathbf{e}_{\theta^{o}}^{u}; \mathbf{e}_{\theta^{r}}^{u}\}$ （次元 $m^{e} = m_{d}^{e} + m_{o}^{e} + m_{r}^{e}$）およびアイテム塔出力ベクトル $\mathbf{v}_{\theta}^{i} = \{\mathbf{v}_{\theta^{d}}^{i}; \mathbf{v}_{\theta^{o}}^{i}; \mathbf{v}_{\theta^{r}}^{i}\}$ も同様に3分割される（$\{\cdot;\cdot\}$ はベクトル結合）。

露出・クリック・コンバージョンの重み組 $<k_{d}, k_{o}, k_{r}>$ を用いた線形融合スコア $s^{ui}$ は、以下のように単一の内積へ代数的に書き換えることができる。

$$ s^{ui} = k_{d} \cdot {\mathbf{e}_{\theta^{d}}^{u}}^{\top} \mathbf{v}_{\theta^{d}}^{i} + k_{o} \cdot {\mathbf{e}_{\{\theta^{d}; \theta^{o}\}}^{u}}^{\top} \mathbf{v}_{\{\theta^{d}; \theta^{o}\}}^{i} + k_{r} \cdot {\mathbf{e}_{\{\theta^{d}; \theta^{o}; \theta^{r}\}}^{u}}^{\top} \mathbf{v}_{\{\theta^{d}; \theta^{o}; \theta^{r}\}}^{i} = (k_{d} + k_{o} + k_{r}) \cdot {\mathbf{e}_{\theta^{d}}^{u}}^{\top} \mathbf{v}_{\theta^{d}}^{i} + (k_{o} + k_{r}) \cdot {\mathbf{e}_{\theta^{o}}^{u}}^{\top} \mathbf{v}_{\theta^{o}}^{i} + k_{r} \cdot {\mathbf{e}_{\theta^{r}}^{u}}^{\top} \mathbf{v}_{\theta^{r}}^{i} $$

$$ s^{ui} = \left\{ (k_{d} + k_{o} + k_{r}) \cdot {\mathbf{e}_{\theta^{d}}^{u}}^{\top}; \ (k_{o} + k_{r}) \cdot {\mathbf{e}_{\theta^{o}}^{u}}^{\top}; \ k_{r} \cdot {\mathbf{e}_{\theta^{r}}^{u}}^{\top} \right\} \left\{ \mathbf{v}_{\theta^{d}}^{i}; \ \mathbf{v}_{\theta^{o}}^{i}; \ \mathbf{v}_{\theta^{r}}^{i} \right\} = {\mathbf{e}_{\theta}^{u}}^{\top} \mathbf{v}_{\theta}^{i} $$

すなわち、事前計算済みのアイテムベクトル $\mathbf{v}_{\theta}^{i}$ やANNインデックスを一切変更することなく、**オンライン推論時にユーザーベクトルの3つのセグメントにそれぞれ $(k_{d} + k_{o} + k_{r})$ 、 $(k_{o} + k_{r})$ 、 $k_{r}$ を掛けるだけ**で、出力次元数を一切増やさずに3目的の重み付き線形融合スコアを1回のANN検索で計算できる。ビジネス要件やユーザー群に応じた動的な重み変更も即座に可能である。

---

## 結果

### 実験設定とデータセット（Table 1）

評価は東南アジア大手Eコマースプラットフォーム（Lazada）の広告推薦ログである **Industrial Dataset** と、公開データセットである **AliExpress Dataset（RU）** の2つで行われた。主なハイパーパラメータは、埋め込み次元 $64$ 、バッチサイズ $256$ 、学習率 $0.0001$ 、CPP枝刈り率 $\tau = 0.75$ 、AML係数 $\eta = 1.8$ 、オンライン目的重み $<k_{d}, k_{o}, k_{r}> = <1, 1.8, 1.2>$ である。

#### Table 1: 実験に使用したデータセットの統計量
| Dataset | #Items | #Pvs | #Exposures | #Clicks | #Conversions |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Industrial Dataset | 0.11B | 109M | 2.1B | 19M | 0.3M |
| AliExpress Dataset | 16.7M | 8.7M | 130M | 3.6M | 61.8K |

- **Table 1 の考察**: 両データセットとも露出→クリック→コンバージョンにかけてイベント数が桁違いに減少している（Industrial Datasetでは露出2.1Bに対しコンバージョン0.3Mで約1/7000、AliExpressでは130Mに対し61.8Kで約1/2100）。この極端なデータ疎性が、カスケード型転移学習を必要とする背景を裏付けている。なお、AliExpress Datasetにはリクエストごとの未露出アイテム集合が含まれていないため、事前学習タスクを露出ではなくクリックに変更して評価している。

---

### 全体性能比較（RQ1: Table 2）

#### Table 2: Industrial Dataset および AliExpress Dataset における各手法の性能比較
（太字が最良値、下線付きイタリックが次点。Improvementは最良ベースラインに対するCSMFの相対改善率。全改善は $p < 0.05$ で統計的に有意）

| Method | Industrial Click nDCG@50 | Industrial Click Recall@50 | Industrial Conversion nDCG@50 | Industrial Conversion Recall@50 | AliExpress Click nDCG@50 | AliExpress Click Recall@50 | AliExpress Conversion nDCG@50 | AliExpress Conversion Recall@50 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| YouTubeDNN-Sep | 0.0998 | 0.2715 | 0.0698 | 0.2990 | 0.0453 | 0.1502 | 0.0328 | 0.0514 |
| YouTubeDNN-Mix | 0.0978 | 0.2692 | 0.0715 | 0.3089 | 0.0451 | 0.1497 | 0.0332 | 0.0525 |
| DTML | 0.1098 | 0.2824 | 0.0845 | 0.3283 | 0.0471 | 0.1567 | 0.0442 | 0.1179 |
| MVKE | 0.1118 | 0.2957 | 0.0885 | 0.3338 | *<u>0.0543</u>* | 0.1741 | 0.0477 | 0.1367 |
| DMMP | *<u>0.1138</u>* | *<u>0.2980</u>* | 0.0878 | 0.3319 | 0.0542 | *<u>0.1746</u>* | *<u>0.0481</u>* | *<u>0.1378</u>* |
| MOPPR | 0.1128 | 0.2946 | *<u>0.0895</u>* | *<u>0.3436</u>* | 0.0531 | 0.1738 | 0.0472 | 0.1329 |
| **CSMF (Ours)** | **0.1178** | **0.3177** | **0.0915** | **0.3694** | **0.0551** | **0.1777** | **0.0492** | **0.1397** |
| **Improvement** | **+3.51%** | **+6.61%** | **+2.23%** | **+7.51%** | **+1.47%** | **+1.78%** | **+2.29%** | **+1.38%** |

- **Table 2 の考察**:
  - **Industrial Dataset**: CSMFは全指標でベースラインを大きく上回り、最良ベースライン比でClick Recall@50が **+6.61%**、Conversion Recall@50が **+7.51%**、Click nDCG@50が **+3.51%**、Conversion nDCG@50が **+2.23%** 向上した。
  - 既存ベースライン間の比較では、MoE系のMVKE・DMMPはClickでMOPPRを上回る一方、ConversionではMOPPRに劣っており、MoE系手法がカスケード型マルチ目的のバランス調整に苦労していることがわかる。また、YouTubeDNN-MixはYouTubeDNN-Sepに比べConversionでは改善するがClickでは悪化しており、単純な混合学習は下流の疎なタスクを助ける反面、上流タスクとの情報衝突を引き起こすことが確認された。
  - **AliExpress Dataset**: CSMFが全指標で最良となったが、未露出ラベルの欠如により露出事前学習が使えなかったため、改善幅はIndustrial Datasetより控えめ（+1.38%〜+2.29%）となった。同様に未露出データに依存するMOPPRも、AliExpressではMVKE・DMMPを下回っている。

---

### アブレーション実験（RQ2: Table 3）

Industrial Dataset上で、CSMFの各コンポーネントを除去した3つの変種（`w/o CPP`: PackNet同様の固定枝刈り率 0.75 を使用、`w/o AML`: AML損失なし、`w/o AR`: 精度回復ステップなし）を比較した。

#### Table 3: CSMF のアブレーション実験結果（Industrial Dataset）
| Method | Click nDCG@50 | Click Recall@50 | Conversion nDCG@50 | Conversion Recall@50 |
| :--- | :---: | :---: | :---: | :---: |
| **CSMF (Ours)** | **0.1178** | **0.3177** | **0.0915** | **0.3694** |
| w/o CPP | 0.1158 | 0.3060 | 0.0885 | 0.3529 |
| w/o AML | 0.1148 | 0.3097 | 0.0895 | 0.3574 |
| w/o AR | 0.1134 | 0.3002 | 0.0912 | 0.3690 |

- **Table 3 の考察**:
  - **CPPの効果**: 固定枝刈り率（w/o CPP）と比較して、CPPはClick Recall@50を **+3.68%**（0.3060→0.3177）、Conversion Recall@50を **+4.47%**（0.3529→0.3694）改善しており、層ごとの情報量分布に応じた適応的枝刈りがカスケード間の知識転移に有効であることを示している。
  - **AMLの効果**: w/o AMLと比較して、AMLはRecall@50をClickで **+2.52%**、Conversionで **+3.25%**、nDCG@50をClickで **+2.55%**、Conversionで **+2.19%** 改善しており、目的間の最適化衝突を緩和する効果が確認された。
  - **精度回復（AR）の効果**: w/o ARではClickの性能が大きく低下（Recall@50: 0.3177→0.3002, nDCG@50: 0.1178→0.1134）する一方、最終段階であるConversionへの影響は極めて小さい（0.3694→0.3690）。枝刈り直後は現行タスクの精度が一時的に損なわれるため、後続タスクに進む前のARステップが必須であることが裏付けられた。

---

### ハイパーパラメータ感度分析（RQ3: Figure 4, Figure 5）

#### Figure 4: CPPにおける枝刈り率 $\tau$ の感度分析
![Figure 4: The performance of CSMF with different pruning ratios in the CPP method](./images/prun_ratio_v6.png)

- **Figure 4 の内容と考察**: 枝刈り率 $\tau \in \{25\%, 35\%, 45\%, 55\%, 65\%, 75\%, 85\%, 95\%\}$ を変化させたときのClickおよびConversionのRecall@50の推移を示している。 $\tau$ が25%から75%へ増えるにつれて性能は着実に向上し（Click: 0.267→0.318、Conversion: 0.325→0.3694）、75%でピークに達する。一方、75%から95%へさらに増やすと両タスクとも急激に低下する（Click: 0.290、Conversion: 0.328）。これは、大規模データを持つ上流タスクには十分な保持パラメータ空間が必要である一方、下流タスクにも独立した学習空間を確保するバランスが重要であることを示している。

#### Figure 5: ハイパーパラメータ（$\eta, k_{o}, k_{r}, k_{d}$）の感度分析

**(a) AML適応係数 $\eta$ の感度分析**
![Figure 5(a): Sensitivity Analysis Of eta](./images/loss_ada_weight2.png)

**(b) クリック目的重み $k_{o}$ の感度分析**
![Figure 5(b): Sensitivity Analysis Of k_o](./images/click_weight5.png)

**(c) コンバージョン目的重み $k_{r}$ の感度分析**
![Figure 5(c): Sensitivity Analysis Of k_r](./images/pay_weight4.png)

**(d) 露出目的重み $k_{d}$ の感度分析**
![Figure 5(d): Sensitivity Analysis Of k_d](./images/imp_weight4.png)

- **Figure 5 の内容と考察**:
  - **Figure 5(a)（$\eta$）**: $\eta \in \{1.2, 1.4, 1.6, 1.8, 2.0, 2.2\}$ の変化に対し、Click（0.315〜0.319）よりもConversion（0.3599→0.3694@1.8→0.3669）の方が変動幅が大きい。下流のコンバージョン目的ほど上流との最適化衝突が顕著であり、AMLによる適応的マージン補正が特に有効に機能していることがわかる（$\eta = 1.8$ で最適）。
  - **Figure 5(b)（$k_{o}$）**: $k_{d} = 1, k_{r} = 1.2$ 固定のもと $k_{o}$ を1.2から2.2へ増やすと、ClickのHitrate@50は単調増加（0.312→0.320）するが、 $k_{o} > 1.8$ でConversionが低下に転じる（0.3694→0.3664）。
  - **Figure 5(c)（$k_{r}$）**: $k_{d} = 1, k_{o} = 1.8$ 固定のもと $k_{r}$ を0.6から1.6へ増やすと、Conversionは単調増加（0.3624→0.3724）するが、 $k_{r} > 1.2$ でClickが低下し始める（0.318→0.314）。
  - **Figure 5(d)（$k_{d}$）**: $k_{o} = 1.8, k_{r} = 1.2$ 固定のもと $k_{d}$ を増やすと $k_{d} = 1.0$ でピークを迎え、それ以上（1.2, 1.4）ではClick・Conversionともに低下する。
  - 以上より、CSMFは単一の学習済みモデルでありながら、オンライン重み $<k_{d}, k_{o}, k_{r}>$ の調整によって各目的のトレードオフを滑らかかつ柔軟に制御できることが実証された。

---

### オンラインサービング性能（RQ4: Table 4）および オンラインA/Bテスト

#### Table 4: オンラインサービング時における各手法のシステム性能比較
（ベースラインモデル MOPPR に対する差分を括弧内太字で表記）

| Method | storage size of vectors (MB) | ANN indexing time (ms/request) |
| :--- | :---: | :---: |
| MOPPR | 1020.11 | 1.21 |
| MVKE | 4077.52 (**+299%**) | 3.96 (**+227%**) |
| DMMP | 1022.15 (**+0.20%**) | 2.15 (**+77%**) |
| **CSMF(Ours)** | **1019.95 (-0.02%)** | **1.22 (+0.83%)** |

- **Table 4 の考察**:
  - MoEベースのMVKEは出力ベクトル次元の膨張により、MOPPR比でアイテムベクトルのストレージ容量が **+299%**（約4倍）、ANN検索時間が **+227%**（約3.3倍）と大幅に悪化している。DMMPもANN検索時間が **+77%** 増加している。
  - これに対し、CSMFは出力ベクトル次元を増やさないため、ストレージ容量は **-0.02%**（ほぼ同一）、ANN検索時間は **+0.83%** 増にとどまり、極めて高いオンライン効率を維持している。
  - なお、オフライン学習時間は3段階学習によりMOPPR比で **+34.9%**（3時間23分 → 4時間34分）増加するが、日次更新サイクルの範囲内であり実運用上の問題はないと報告されている。

#### オンライン A/B テスト結果（Section 5.6）
2024年10月5日〜16日に実環境のオンライン広告推薦システムでA/Bテストを実施した（対照群: MOPPR、実験群: CSMF、各25%のランダムユーザー割当）。その結果、ベースラインのMOPPRと比較して以下の有意な改善を達成し、実ビジネスにおける有効性が実証された。
- **RPM（Revenue Per Mille）**: **+0.42%**
- **CTR（Click-Through Rate）**: **+0.57%**
- **CVR（Conversion Rate）**: **+0.67%**


# 読解メモ  
- シングルタスクを学習 -> 枝刈り　-> 空いたパラメータで別タスクを学習を逐次的に繰り返し  
- AMLを使って、上流と一致していない場合には正例負例のマージンを広げる。    
- 累積パーセンタイルでの足切り


