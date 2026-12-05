# HoME: Hierarchy of Multi-Gate Experts for Multi-Task Learning at Kuaishou

- **著者**: Xu Wang, Jiangxia Cao, Zhiyi Fu, Kun Gai, Guorui Zhou (Kuaishou Technology)
- **arXiv ID**: `2408.05430`

## 背景

TikTok や Kuaishou のようなショート動画プラットフォームは近年急速に成長している。検索エンジン（Google）や EC サイト（Amazon）のようにユーザーが明確な検索クエリや購買意図を入力するサービスとは異なり、Kuaishou ではユーザーが画面を上下にスワイプするだけで自動再生される動画を次々と視聴するエンターテインメント体験が中心である（Figure 1）。そのため、ユーザーの興味を正確に捉えるには、長視聴（Long-view）や有効視聴（Effective-view）といった受動的な視聴行動と、いいね（Like）・コメント（Comment）・お気に入り（Collect）・シェア（Forward）・フォロー（Follow）といった能動的なインタラクション行動という、希少かつ多様な暗黙的フィードバックを同時に予測する **マルチタスク学習（Multi-Task Learning, MTL）** が推薦ランキングの中核を担う。

![Figure 1: Typical multi-task behaviors at Kuaishou.](./images/kuaishou_0808.png)

産業界のマルチタスク学習では、共有エキスパート（Shared Experts）やタスク固有エキスパート（Specific Experts）の表現をゲートネットワーク（Gate Network）で重み付け統合する **Mixture-of-Experts（MoE）** パラダイム（MMoE、CGC、PLE、AdaTT など）が広く採用されている。Kuaishou でもオンラインのマルチタスクモジュールに MMoE を導入して大きな A/B テスト改善を達成した。しかし、その後数年間、エキスパート層の多層化、共有エキスパートの増設、タスク固有エキスパートの追加といった改良を試みたものの、ことごとく失敗に終わった。

著者は大規模実データストリーム上で徹底的な原因分析を行い、従来の MoE 系マルチタスク学習の性能と安定性を深刻に阻害する **3つの異常現象（Anomalies）** を発見した。

1. **Expert Collapse（エキスパートの崩壊）**
   MMoE における6つの共有エキスパートに対するゲート重みを確認したところ（Figure 2(b)）、すべてのタスクのゲートがほぼ一貫して Expert 6 に 0.98 以上の極端に大きな重みを割り当て、他のエキスパート（Expert 1〜5）をほとんど無視していた。出力分布を調べると（Figure 2(c)）、Expert 6 の出力平均値が他のエキスパートに比べて約 100 倍も小さく、出力分布のスケールが大きく乖離していた。さらに、ReLU 活性化後の出力の 90% 以上が 0 になっており、勾配消失とパラメータの学習不足を引き起こしていた。このような出力スケールの不一致により、ゲートネットワークがエキスパート間で公平な重み比較を行えなくなり、エキスパート同士が排他的になって崩壊する。

![Figure 2: Illustration of a naive MMoE and the expert collapse issue occurring in practice.](./images/expert_collapse_final.png)

2. **Expert Degradation（共有エキスパートの劣化）**
   Expert Collapse を解消した上で、共有エキスパートとタスク固有エキスパートを併用する CGC へアップグレードしたところ、新たな異常が観測された（Figure 3）。本来、共有エキスパートは全タスクに対して共通の予測情報を提供するべきであるが、実際には2つの共有エキスパートがそれぞれ特定のごく少数のタスク（Task 2 や Task 7 など）に事実上独占されてしまい、タスク固有エキスパートと同等の振る舞いに劣化していた。これは、単純な共有・固有分離構造ではタスク間の競合（シーソー現象）により理想的な均衡状態へ収束しにくいことを示している。

![Figure 3: Expert degradation issue in CGC, where the two shared experts are almost monopolized by task2 and task7, respectively, working in a specific style.](./images/expert_degradation_final_opt_crop.png)

3. **Expert Underfitting（スパースタスク固有エキスパートの学習不足）**
   Expert Degradation を改善して共有エキスパートの効率を高めた後、今度は一部のタスク固有エキスパートに対するゲート重みが極端に小さくなり、タスク固有パラメータが活用されない現象が観測された（Figure 4）。Kuaishou のランキングモデルでは 20 以上の行動タスクを同時に予測しており、正例率（密度）は密なタスク（Click など）とスパースなタスク（Collect など）で 100 倍以上の差がある。共有エキスパートは複数の密なタスクから豊富な勾配更新を受けられるのに対し、スパースなタスクの固有エキスパートは勾配が乏しく学習不足（Underfitting）に陥りやすい。その結果、スパースタスク（Task 1 や Task 6 など）のゲートは固有エキスパートを無視して共有エキスパートに過度に依存してしまう。

![Figure 4: Expert underfitting issue, where task1 and task6 almost rely on shared experts only and ignore their own specific expert, making less use of the specific expert network.](./images/expert_underfitting_final_crop.png)

これら3つの実運用上の課題を根本的に解決し、シンプル・高効率かつ均衡の取れたマルチタスク MoE システムを実現するため、著者は **HoME（Hierarchy of Multi-Gate Experts）** を提案した。

## 手法

### 1. 前提：産業用推薦システムにおけるマルチタスク学習（XTR 予測）

産業用の大規模推薦システムは、(1) 候補生成（Candidate Generation）と (2) 候補ランキング（Candidate Ranking）の2段階で構成される。マルチタスク学習はランキング段階で用いられ、ユーザーとアイテムのペアに対して各種行動確率（XTR：クリック率 `ctr`、有効視聴率 `evtr`、いいね率 `ltr`、コメント率 `cmtr` など）を複数の二値分類タスクとして同時予測する。

各学習サンプルは、実ログから得られる二値ラベル群 $\{y^{ctr}, y^{evtr}, \dots\}$ （各ラベルは $\{0, 1\}$）と、4種類の入力特徴量（ID・カテゴリ特徴量、バケット化された統計特徴量、DIN/DIEN/SIM/TWIN 等による行動系列特徴量、事前学習済みテキスト・音声・動画マルチモーダル埋め込み）を結合した入力ベクトル $\mathbf{v} = [\mathbf{v}_{1}, \mathbf{v}_{2}, \dots, \mathbf{v}_{n}]$ で構成される（$n$ は総特徴量数）。

従来の共有・固有型 MoE（CGC）による XTR 予測は以下の式で表される（原著 Eq. (1)）。

$$ \hat{y}^{ctr} = \texttt{Tower}^{ctr}\big(\texttt{Sum}\big(\texttt{Gate}^{ctr}(\mathbf{v}), \{\texttt{Experts}^{\{shared, ctr\}}(\mathbf{v})\}\big)\big),\quad \hat{y}^{evtr} = \texttt{Tower}^{evtr}\big(\texttt{Sum}\big(\texttt{Gate}^{evtr}(\mathbf{v}), \{\texttt{Experts}^{\{shared, evtr\}}(\mathbf{v})\}\big)\big),\quad \hat{y}^{ltr} = \texttt{Tower}^{ltr}\big(\texttt{Sum}\big(\texttt{Gate}^{ltr}(\mathbf{v}), \{\texttt{Experts}^{\{shared, ltr\}}(\mathbf{v})\}\big)\big) $$

ここで、各モジュールは以下の通り定義される。

$$ \texttt{Tower}(\cdot) = \texttt{Sigmoid}\big(\texttt{MLP\_T}(\cdot)\big),\quad \texttt{Experts}(\cdot) = \texttt{ReLU}\big(\texttt{MLP\_E}(\cdot)\big),\quad \texttt{Gate}(\cdot) = \texttt{Softmax}\big(\texttt{MLP\_G}(\cdot)\big) $$

$\texttt{Expert}^{shared}:\mathbb{R}^{|\mathbf{v}|}\to \mathbb{R}^{D}$ および $\texttt{Expert}^{xtr}:\mathbb{R}^{|\mathbf{v}|}\to \mathbb{R}^{D}$ は ReLU 活性化の共有・固有エキスパート、 $\texttt{Gate}^{xtr}:\mathbb{R}^{|\mathbf{v}|}\to \mathbb{R}^{N}$ は関連する $N$ 個のエキスパートに重みを割り当てる Softmax ゲート、 $\texttt{Sum}$ はゲート重みによる加重和、 $\texttt{Tower}^{xtr}:\mathbb{R}^{D}\to \mathbb{R}$ は確率 $\hat{y}$ を出力する Sigmoid タワーである。

モデルの学習には全タスクの二値交差エントロピー損失の和を最小化する（原著 Eq. (2)）。

$$ \mathcal{L} = - \sum_{xtr \in \{ctr, \dots\}} \big(y^{xtr}\log(\hat{y}^{xtr}) + (1-y^{xtr})\log(1-\hat{y}^{xtr})\big) $$

オンライン推論時は、予測された各 XTR をハイパーパラメータ $\alpha, \beta, \gamma$ 等で統合したランキングスコアを算出して並び替える（原著 Eq. (3)）。

$$ \texttt{ranking\_score} = \alpha \cdot \hat{y}^{ctr} + \beta \cdot \hat{y}^{evtr} + \gamma \cdot \hat{y}^{cmtr} + \dots $$

HoME はこのマルチタスク学習モジュール（原著 Eq. (1)）に対し、Figure 5 に示す通り3つの核心的な改良を導入する。

![Figure 5: The HoME and other MoE-style multi-task learning architectures.](./images/home_structure_v3.png)

### 2. Expert Normalization & Swish 機構（Expert Collapse 対策）

エキスパート間の出力分布の乖離を防ぎ、ゲートネットワークが公平に重みを比較できるようにするため、各エキスパートの $\texttt{MLP\_E}$ 出力 $\mathbf{z}$ に対して Batch Normalization を導入し、出力分布を標準正規分布 $\mathcal{N}(0, \mathbf{I})$ に近づける（原著 Eq. (4)）。

$$ \mathbf{z}_{norm} = \texttt{Batch\_Normalization}(\mathbf{z}) = \bm{\gamma}\frac{\mathbf{z} - \bm{\mu}}{\sqrt{\bm{\delta}^{2} + \bm{\epsilon}}} + \bm{\beta},\quad \text{where}\ \ \bm{\mu} = \texttt{Batch\_Mean}(\mathbf{z}),\quad \bm{\delta}^{2} = \texttt{Batch\_Mean}\big((\mathbf{z} - \bm{\mu})^{2}\big) $$

ここで $\bm{\gamma} \in \mathbb{R}^{D}$ と $\bm{\beta} \in \mathbb{R}^{D}$ は学習可能なスケール・バイアスパラメータ（原著本文ではバイアス記号に $\bm{\mu}$ との誤記があるが数式上は $\bm{\beta}$）、 $\bm{\epsilon} \in \mathbb{R}^{D}$ はゼロ除算防止の微小定数、 $\bm{\mu}, \bm{\delta}^{2} \in \mathbb{R}^{D}$ は同一バッチ内における同一エキスパート出力の平均と分散である。

しかし、正規化により $\mathbf{z}_{norm}$ の平均が 0 付近になると、要素の約半分が負値となり、ReLU をそのまま適用すると出力の半分が 0 になって勾配消失と収束遅延を引き起こす。そこで ReLU を Swish 関数に置き換え、最終的なエキスパート構造 $\texttt{HoME\_Expert}$ を定義する（原著 Eq. (5)）。

$$ \texttt{HoME\_Expert}(\cdot) = \texttt{Swish}\Big(\texttt{Batch\_Normalization}\big(\texttt{MLP\_E}(\cdot)\big)\Big) $$

これにより、すべてのエキスパートの出力が同程度の数値スケールに揃い、パラメータ利用率の向上と学習高速化、ならびにゲートによる公平な重み付けが可能となる。以降の数式では $\texttt{HoME\_Expert}(\cdot)$ を簡潔に $\texttt{Expert}(\cdot)$ と表記する。

### 3. Hierarchy Mask 機構（Expert Degradation 対策）

共有エキスパートが特定タスクに占有される劣化現象（タスク競合・シーソー現象）を抑えるため、タスク間の事前関連性（帰納バイアス）を明示的にモデル化する階層型マスク機構（Cascading Hierarchy Mask Mechanism）を導入する。

Figure 1 に示した通り、ショート動画におけるユーザー行動は、(1) **受動的な視聴時間系タスク**（Effective-view、Long-view など：`watch`）と (2) **能動的なインタラクション系タスク**（Click、Like、Comment など：`inter`）の2つのメタカテゴリに大別できる。そこで HoME では、第1層に粗粒度のメタエキスパート層を配置し、カテゴリ内知識と全体共有知識の3種類のメタ表現 $\mathbf{z}^{inter}_{meta}, \mathbf{z}^{watch}_{meta}, \mathbf{z}^{shared}_{meta}$ を生成する（原著 Eq. (6)）。

$$ \mathbf{z}^{inter}_{meta} = \texttt{Sum}\big(\texttt{Gate}^{inter}_{meta}(\mathbf{v}), \{\texttt{Experts}^{\{shared, inter\}}_{meta}(\mathbf{v})\}\big),\quad \mathbf{z}^{watch}_{meta} = \texttt{Sum}\big(\texttt{Gate}^{watch}_{meta}(\mathbf{v}), \{\texttt{Experts}^{\{shared, watch\}}_{meta}(\mathbf{v})\}\big),\quad \mathbf{z}^{shared}_{meta} = \texttt{Sum}\big(\texttt{Gate}^{shared}_{meta}(\mathbf{v}), \{\texttt{Experts}^{\{shared, inter, watch\}}_{meta}(\mathbf{v})\}\big) $$

続く第2層では、これらのメタ表現をもとに以下の3種類のエキスパートを構築する。
- 全タスク共通のグローバル共有エキスパート（入力： $\mathbf{z}^{shared}_{meta}$）
- 同一メタカテゴリ内で部分共有するローカル共有エキスパート（入力： $\mathbf{z}^{inter}_{meta}$ または $\mathbf{z}^{watch}_{meta}$）
- 各タスク固有のエキスパート（入力： $\mathbf{z}^{inter}_{meta}$ または $\mathbf{z}^{watch}_{meta}$）

タスク固有のゲートネットワークには、全体共有メタ表現 $\mathbf{z}^{shared}_{meta}$ と対応するカテゴリメタ表現を結合（$\oplus$）したベクトルを入力する。Click（`ctr`）と Effective-view（`evtr`）を例にとると、第2層の予測は次のように表される（原著 Eq. (7)）。

$$ \hat{y}^{ctr} = \texttt{Tower}^{ctr}\Big(\texttt{Sum}\big(\texttt{Gate}^{ctr}(\mathbf{z}^{inter}_{meta} \oplus \mathbf{z}^{shared}_{meta}), \{\texttt{Experts}^{shared}(\mathbf{z}^{shared}_{meta}), \texttt{Experts}^{\{inter, ctr\}}(\mathbf{z}^{inter}_{meta})\}\big)\Big) $$

$$ \hat{y}^{evtr} = \texttt{Tower}^{evtr}\Big(\texttt{Sum}\big(\texttt{Gate}^{evtr}(\mathbf{z}^{watch}_{meta} \oplus \mathbf{z}^{shared}_{meta}), \{\texttt{Experts}^{shared}(\mathbf{z}^{shared}_{meta}), \texttt{Experts}^{\{watch, evtr\}}(\mathbf{z}^{watch}_{meta})\}\big)\Big) $$

このように第1層でタスクの事前意味に基づくメタ抽象化を行い、無関係なタスク間の接続をマスクして遮断する点が PLE との最大の構造的差異であり、タスク競合を最小化しつつ共有効率を最大化する。

### 4. Feature-gate & Self-gate 機構（Expert Underfitting 対策）

スパースタスクの固有エキスパートに適切な勾配を供給し、学習不足を防ぐために、入力側と出力側の双方に2つのゲート機構を導入する。

#### (a) Feature-gate（入力特徴量の個別化）
同一層の全エキスパートが同一の入力特徴量 $\mathbf{v}$ を共有すると、異なるタスクからの勾配が衝突しやすい。これを緩和するため、各エキスパートに対して入力特徴量の要素ごとの重要度を算出する $\texttt{Fea\_Gate}:\mathbb{R}^{|\mathbf{v}|}\to \mathbb{R}^{|\mathbf{v}|}$ を設ける。ただし産業用推薦システムでは $|\mathbf{v}| > 3000$ と高次元であり、通常の全結合行列では計算・パラメータコストが膨大になる。そこで LLM の効率的微調整手法 LoRA に着想を得て、2つの低ランク行列 $\mathbf{B} \in \mathbb{R}^{|\mathbf{v}|\times d}$ と $\mathbf{A} \in \mathbb{R}^{d\times |\mathbf{v}|}$ で近似する $\texttt{Fea\_LoRA}$ を定義する（原著 Eq. (8)）。

$$ \texttt{Fea\_LoRA}(\mathbf{v}, d) = 2 \times \texttt{Sigmoid}\big(\mathbf{v}(\mathbf{B}\mathbf{A})\big),\quad \text{where}\ \ \mathbf{B} \in \mathbb{R}^{|\mathbf{v}|\times d},\ \ \mathbf{A} \in \mathbb{R}^{d\times |\mathbf{v}|},\ \ \mathbf{B}\mathbf{A} \in \mathbb{R}^{|\mathbf{v}|\times |\mathbf{v}|} $$

`Sigmoid` の出力に $2\times$ を掛けることで、値域を $(0, 2)$ とし、特徴量の拡大（zoom-in）と縮小（zoom-out）の双方を柔軟に表現できる。さらに多角的な特徴重要度を捉えるため、 $L$ 個の $\texttt{Fea\_LoRA}$ （ただし $L$ は $|\mathbf{v}|$ の約数）を専用ゲート $\texttt{Gate}^{fea}:\mathbb{R}^{|\mathbf{v}|}\to \mathbb{R}^{L}$ で統合して $\texttt{Fea\_Gate}$ を構成する（原著 Eq. (9)）。

$$ \texttt{Fea\_Gate}(\mathbf{v}) = \texttt{Sum}\big(\texttt{Gate}^{fea}(\mathbf{v}), \{\texttt{Fea\_LoRA}^{\{1, 2, \dots, L\}}(\mathbf{v}, |\mathbf{v}|/L)\}\big) $$

これを元の入力特徴量 $\mathbf{v}$ と要素積（$\odot$）することで、エキスパートごとに個別化された入力表現（例として第1層のメタ共有エキスパート入力 $\mathbf{v}^{shared}_{meta}$）を得る（原著 Eq. (10)）。

$$ \mathbf{v}^{shared}_{meta} = \mathbf{v} \odot \texttt{Fea\_Gate}^{shared}_{meta}(\mathbf{v}) $$

#### (b) Self-gate（層間の残差ゲート接続）
多層 MoE では上位層から下位層へ向かってゲートネットワークにより勾配が層ごとに希釈されやすく、特にスパースタスクのエキスパート学習に悪影響を与える。そこでエキスパート出力側に、隣接する関連エキスパートのみを対象とする残差型の $\texttt{Self\_Gate}$ を導入する（原著 Eq. (11)）。

$$ \mathbf{z}^{shared}_{meta,self} = \texttt{Sum}\Big(\texttt{Self\_Gate}^{shared}_{meta}(\mathbf{v}), \{\texttt{Experts}^{shared}(\mathbf{v})\}\Big) $$

ここで、関連エキスパート数 $K$ に応じて活性化関数を切り替える。

$$ \texttt{Self\_Gate}(\cdot) = \texttt{Sigmoid}\big(\texttt{MLP\_G}(\cdot)\big)\ \ \text{if only 1 Expert},\qquad \texttt{Self\_Gate}(\cdot) = \texttt{Softmax}\big(\texttt{MLP\_G}(\cdot)\big)\ \ \text{others} $$

同様に $\mathbf{z}^{inter}_{meta,self}$ や $\mathbf{z}^{watch}_{meta,self}$ も算出し、元のメタ表現に加算（例： $\mathbf{z}^{inter}_{meta} + \mathbf{z}^{inter}_{meta,self}$）して次層へ渡すことで、上位層の勾配を下位層へ効果的に伝播させ、深い MoE の学習を安定化させる。

## 結果

### 実験設定
Kuaishou 最大の推薦シナリオであるショート動画データストリーム（デイリーアクティブユーザー **4億人以上**、1日あたり **500億ログ以上**）上でオフラインおよびオンライン実験を実施した。公平な比較のため、原著 Eq. (1) のマルチタスク学習モジュールのみを差し替え、他のモジュールはすべて同一条件とした。ベースラインは MMoE、CGC、PLE、AdaTT であり、評価指標には AUC と、ショート動画サービスで最重要のオフライン指標である **GAUC**（ユーザーごとの AUC をログ数比率で重み付け平均した値）を用いた（原著 Eq. (12)）。

$$ \texttt{GAUC} = \sum_{u} w_{u} \texttt{AUC}_{u}\quad \text{where}\ \ w_{u} = \frac{\texttt{\#logs}_{u}}{\sum_{i} \texttt{\#logs}_{i}} $$

なお、Kuaishou のオフライン評価では AUC または GAUC の **0.03%〜0.05%** の改善がオンラインのビジネス収益に有意な貢献をもたらす水準である。

### 1. オフライン実験およびアブレーション分析（Table 1）

Table 1 に8つの主要タスク（Effective-view、Long-view、Click、Like、Comment、Collect、Forward、Follow）におけるオフライン評価結果（%）とパラメータ数を示す。`*` 付きのベースラインは公平な比較のためベースエキスパートに $\texttt{HoME\_Expert}$ を搭載した改良版である。また、`CGC* w/o shared` は CGC* から共有エキスパートと全ゲートを除いた変種、HoME のアブレーションにおいて `w/o fg2` は第2層 Feature-gate 除去、`w/o fg` は全 Feature-gate 除去、`w/o sg` は全 Self-gate 除去、`w/o mask` は構造を保ったまま全エキスパートを共有化した変種を表す。最良値を **太字**、次点を <u>下線</u> で示す。

**Table 1: Offline results (%) (AUC and GAUC) on Short-Video services at Kuaishou.**

| Model | Effective-view AUC | Effective-view GAUC | Long-view AUC | Long-view GAUC | Click AUC | Click GAUC | Like AUC | Like GAUC | Comment AUC | Comment GAUC | Collect AUC | Collect GAUC | Forward AUC | Forward GAUC | Follow AUC | Follow GAUC | #Params |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| MMoE | 77.56 | 71.90 | 82.91 | 77.04 | 73.43 | 69.38 | 96.94 | 84.85 | 92.44 | 78.55 | 92.85 | 80.12 | 92.44 | 76.75 | 95.42 | 84.30 | 224.70Mil |
| MMoE* | 77.66 | 72.03 | 82.98 | 77.15 | 73.66 | 69.62 | 96.96 | 84.97 | 92.49 | 78.68 | 92.91 | 80.27 | 92.53 | 76.93 | 95.50 | 84.51 | 224.85Mil |
| CGC* w/o shared | 77.72 | 72.10 | 83.03 | 77.21 | 73.84 | 69.85 | <u>97.02</u> | 85.11 | 92.51 | 78.76 | 93.03 | 80.51 | 92.67 | 77.12 | 95.57 | 84.70 | 279.43Mil |
| CGC* | 77.72 | 72.11 | 83.04 | 77.23 | 73.88 | 69.89 | <u>97.02</u> | 85.12 | 92.51 | 78.78 | 93.03 | 80.53 | 92.68 | 77.16 | 95.59 | 84.76 | 325.83Mil |
| PLE* | 77.74 | 72.14 | 83.04 | 77.24 | <u>73.92</u> | <u>69.92</u> | <u>97.02</u> | <u>85.15</u> | <u>92.54</u> | <u>78.82</u> | <u>93.05</u> | <u>80.57</u> | <u>92.70</u> | <u>77.22</u> | <u>95.61</u> | <u>84.80</u> | 351.29Mil |
| AdaTT* | <u>77.76</u> | <u>72.16</u> | <u>83.07</u> | <u>77.27</u> | 73.84 | 69.83 | 97.01 | 85.12 | 92.53 | 78.79 | 92.98 | 80.45 | <u>92.70</u> | 77.18 | 95.59 | 84.73 | 305.01Mil |
| HoME | **77.87** | **72.34** | **83.19** | **77.42** | **73.95** | **69.98** | **97.03** | **85.23** | **92.61** | **79.03** | **93.12** | **80.77** | **92.76** | **77.42** | **95.64** | **84.87** | 292.24Mil |
| **Improve over MMoE** | +0.31 | +0.44 | +0.28 | +0.38 | +0.52 | +0.60 | +0.09 | +0.38 | +0.17 | +0.48 | +0.27 | +0.65 | +0.32 | +0.67 | +0.22 | +0.57 | - |
| HoME w/o fg2 | 77.85 | 72.30 | 83.16 | 77.39 | 73.94 | 69.95 | 97.02 | 85.19 | 92.60 | 78.99 | 93.10 | 80.71 | 92.74 | 77.34 | 95.62 | 84.83 | 268.18Mil |
| HoME w/o fg | 77.78 | 72.22 | 83.11 | 77.32 | 73.89 | 69.89 | 97.01 | 85.15 | 92.58 | 78.91 | 93.06 | 80.62 | 92.70 | 77.24 | 95.60 | 84.77 | 204.51Mil |
| HoME w/o fg-sg | 77.77 | 72.19 | 83.09 | 77.29 | 73.83 | 69.83 | 97.02 | 85.14 | 92.58 | 78.90 | 93.05 | 80.60 | 92.70 | 77.22 | 95.60 | 84.75 | 202.38Mil |
| HoME w/o fg-sg-mask | 77.63 | 72.01 | 82.96 | 77.13 | 73.68 | 69.65 | 96.98 | 84.98 | 92.47 | 78.61 | 92.95 | 80.35 | 92.54 | 76.97 | 95.51 | 84.52 | 202.70Mil |

**Table 1 からの結果と筆者の考察**:
- **Expert Normalization & Swish の効果**: MMoE* はパラメータ増がほぼ無いにもかかわらず（224.70Mil → 224.85Mil）、通常の MMoE を全タスクで大幅に上回った。これは BatchNorm + Swish により Expert Collapse が解消され、各エキスパートが本来の役割を果たせるようになったことを示す。
- **既存 MoE の脆弱性と劣化**: MMoE* は単純な構造の `CGC* w/o shared`（Shared-bottom にタスク固有エキスパートを加えた構造、パラメータ数 +24%）に劣っており、大規模ストリームデータ環境では MMoE が容易に劣化する脆弱性を持つ。また `CGC*` は `CGC* w/o shared` に対してほとんど有意な改善を示しておらず、共有エキスパートが固有エキスパートへと劣化していることが裏付けられた。
- **多層化と HoME の優位性**: Expert Collapse 解消後であれば、PLE* や AdaTT* のように多層化・パラメータ拡張を行うことで性能が向上する。その中で HoME は、PLE*（351.29Mil）や AdaTT*（305.01Mil）よりも少ないパラメータ数（292.24Mil）でありながら、全8タスクの AUC・GAUC すべてで統計的に有意な最良性能を達成した（MMoE 比で平均 **+0.52% GAUC** 改善）。
- **アブレーションによる各コンポーネントの検証**:
  - `HoME w/o fg-sg-mask` は MMoE* と同程度の性能にとどまるが、Hierarchy Mask のみを加えた `HoME w/o fg-sg` はパラメータを増やすことなく（202.70Mil → 202.38Mil）ほぼ全タスクで AUC +0.15% 程度の大幅な改善を達成しており、Hierarchy Mask 機構が低コストかつ極めて強力な Expert Degradation 対策であることが実証された。
  - Self-gate を追加した `HoME w/o fg` は `HoME w/o fg-sg` より安定的かつ着実な改善を示し、層間の残差接続がエキスパート学習に有効であることが確認された。
  - Feature-gate については、第2層のみを除いた `HoME w/o fg2` と完全な HoME、および全除去の `HoME w/o fg` を比較すると、第2層 Feature-gate にも一定の向上効果はあるものの、**第1層 Feature-gate の改善幅がはるかに大きく頑健**であった。これは第1層が情報源となる生入力を粗粒度メタ層へ渡す段階であり、第2層の細粒度層よりもタスク間の勾配競合が深刻であるためと考察されている。

### 2. ハイパーパラメータ感度分析（Table 2・Table 3）

エキスパート数の影響を検証するため、パラメータ消費の大きい Feature-gate を除いた `HoME w/o fg` 上でエキスパート数を 1〜4 に変化させた結果を Table 2 に示す。

**Table 2: Hyper-Parameter Sensitivity discussion of expert networks regarding the number of expert numbers.**

| Variant | Expert Number | Effective-view AUC | Effective-view GAUC | Long-view AUC | Long-view GAUC | Click AUC | Click GAUC | Like AUC | Like GAUC | Comment AUC | Comment GAUC | Collect AUC | Collect GAUC | Forward AUC | Forward GAUC | Follow AUC | Follow GAUC | #Parameter |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| HoME w/o fg | 1 | 77.78 | 72.22 | 83.11 | 77.32 | 73.89 | 69.89 | 97.01 | 85.15 | 92.58 | 78.91 | 93.06 | 80.62 | 92.70 | 77.24 | 95.60 | 84.77 | 204.51Mil |
| HoME w/o fg | 2 | 77.81 | 72.26 | 83.13 | 77.36 | 73.90 | 69.92 | 97.02 | 85.18 | 92.59 | 78.94 | 93.08 | 80.68 | 92.72 | 77.28 | 95.62 | 84.80 | 243.28Mil |
| HoME w/o fg | 3 | 77.83 | 72.29 | 83.15 | 77.37 | 73.94 | 69.93 | **97.03** | 85.19 | 92.60 | 78.97 | 93.10 | 80.73 | 92.74 | 77.33 | 95.63 | 84.85 | 282.04Mil |
| HoME w/o fg | 4 | **77.85** | **72.31** | **83.17** | **77.40** | **73.96** | **69.95** | **97.03** | **85.21** | **92.61** | **78.99** | **93.11** | **80.77** | **92.76** | **77.38** | **95.66** | **84.89** | 320.81Mil |

**Table 2 からの結果と筆者の考察**:
- エキスパート数を 1 から 4 へ増やすだけで、全8タスクの AUC・GAUC がパラメータ数の増加に伴って単調かつ着実に向上する **スケーリング則（HoME scaling-law phenomenon）** が観測された。これは HoME が崩壊や偏りのない均衡した MoE システムであり、追加したすべてのエキスパートの表現能力を余すことなく引き出せている証拠である。

次に、Feature-gate における LoRA の数 $L$ の影響を検証するため、第1層 Feature-gate のみを持つ `HoME w/o fg2` 上で LoRA 数を 1, 2, 4, 6 に変化させた結果を Table 3 に示す。

**Table 3: Hyper-Parameter Sensitivity discussion of Feature-Gate regarding the number of LoRA.**

| Variant | LoRA Number | Effective-view AUC | Effective-view GAUC | Long-view AUC | Long-view GAUC | Click AUC | Click GAUC | Like AUC | Like GAUC | Comment AUC | Comment GAUC | Collect AUC | Collect GAUC | Forward AUC | Forward GAUC | Follow AUC | Follow GAUC | #Parameter |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| HoME w/o fg2 | 1 | 77.83 | 72.27 | 83.14 | 77.36 | 73.89 | 69.92 | 97.00 | 85.17 | 92.58 | 78.95 | 93.09 | 80.69 | 92.72 | 77.31 | 95.61 | 84.80 | 268Mil |
| HoME w/o fg2 | 2 | **77.85** | **72.30** | **83.16** | **77.39** | **73.94** | **69.95** | **97.02** | **85.19** | **92.60** | **78.99** | 93.10 | **80.71** | **92.74** | **77.34** | **95.62** | **84.83** | 268Mil |
| HoME w/o fg2 | 4 | 77.84 | 72.29 | **83.16** | 77.37 | 73.91 | 69.94 | 97.01 | 85.18 | 92.59 | 78.97 | **93.11** | **80.71** | 92.73 | **77.34** | 95.61 | 84.80 | 268Mil |
| HoME w/o fg2 | 6 | 77.84 | 72.28 | 83.15 | **77.39** | 73.91 | 69.94 | 97.00 | 85.17 | 92.59 | 78.96 | 93.10 | **80.71** | 92.73 | 77.32 | 95.61 | 84.82 | 268Mil |

**Table 3 からの結果と筆者の考察**:
- 実装上、総パラメータ数（268Mil）を一定に保つため、LoRA 数 $L$ を増やすと各 LoRA の隠れ次元（$|\mathbf{v}|/L$）が小さくなり、単一 LoRA の表現力が低下するトレードオフが存在する。結果として **LoRA 数 2** がほぼ全タスクで最良となり、LoRA の多様性と単一 LoRA の表現力の間には最適なバランス点（ボトルネック）が存在することが確認された。

### 3. HoME の内部挙動の可視化分析（Figure 6）

HoME における Feature-gate のヒートマップ、エキスパート出力分布、およびゲート重みの流れを Figure 6 に示す。

![Figure 6: The feature-gate heatmap, expert output distributions and gate weights flow of our HoME.](./images/home_current_final_new.png)

**Figure 6 からの結果と筆者の考察**:
1. **柔軟な要素単位の特徴選択**: ランダムに抽出した 64 次元の Feature-gate ヒートマップから、エキスパートごとに異なる重みパターンが学習されており、入力特徴量の柔軟な要素単位選択（個別化）が機能していることが確認できる。
2. **出力スケールの統一と役割分化**: すべての共有・固有エキスパートの出力が同程度の数値スケールに揃っている。さらに、メタ共有エキスパートの出力分布とタスク固有エキスパートの出力分布は明確に異なっており、共通知識はメタネットワークに、タスク固有の差分知識は固有エキスパートに自然と分離してエンコードされている。
3. **均衡したゲート重み配分**: 共有エキスパートと固有エキスパートの双方が全タスクから有意なゲート重みを受け取っており、Expert Collapse・Expert Degradation・Expert Underfitting のいずれも解消された均衡状態に到達している。

### 4. オンライン A/B テスト（Table 4）

HoME を Kuaishou の3つのショート動画シナリオ（Kuaishou Single Page、Kuaishou Lite Single Page、Kuaishou Double Page）のオンラインランキングモデルとしてデプロイし、若年層（Young People）および全ユーザー（Total）を対象にオンライン A/B テストを実施した結果を Table 4 に示す。

**Table 4: Online A/B testing results of Short-Video services at Kuaishou.**

| Applications | Groups | Average Play-time | Play-time | Video View | Click | Like | Comment | Collect | Forward | Follow |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Kuaishou Single Page | Young People | **+0.770%** | **+1.041%** | **+0.547%** | **-** | **+1.036%** | **+2.124%** | **+2.048%** | **+2.390%** | **+2.741%** |
| Kuaishou Single Page | Total | **+0.311%** | **+0.636%** | **+0.059%** | **-** | **+0.601%** | **+1.966%** | **+0.548%** | **+2.008%** | **+1.351%** |
| Kuaishou Lite Single Page | Young People | **+0.512%** | **+0.729%** | -0.215% | **-** | **+0.198%** | **+1.533%** | **+1.049%** | **+5.241%** | **+1.910%** |
| Kuaishou Lite Single Page | Total | **+0.474%** | **+0.735%** | -0.173% | **-** | **+0.192%** | **+1.726%** | **+0.856%** | **+2.245%** | **+1.366%** |
| Kuaishou Double Page | Young People | **+0.311%** | **+0.645%** | **+0.498%** | **-** | **+1.175%** | **+3.244%** | **+1.209%** | **+0.717%** | **+0.882%** |
| Kuaishou Double Page | Total | **+0.169%** | **+1.283%** | **+0.882%** | **+0.945%** | **+0.483%** | **+0.495%** | **+1.678%** | **+0.795%** | **+0.911%** |

**Table 4 からの結果と筆者の考察**:
- **視聴時間指標の大幅改善**: Kuaishou では再生時間（Play-time）の約 0.1% の改善でも統計的に極めて有意とされる中、HoME は全ユーザー（Total）の Average Play-time で **+0.311% / +0.474% / +0.169%**、総 Play-time で **+0.636% / +0.735% / +1.283%**（3シナリオ平均で **+0.954%**）という過去1年で最も顕著な改善を達成した。
- **シーソー現象のない全インタラクション改善**: Click、Like、Comment、Collect、Forward、Follow のすべてのインタラクション指標でも軒並み大幅なプラス改善を記録しており、タスク間のトレードオフ（シーソー現象）を起こさずに均衡状態へ収束したことが実証された。
- **スパースタスクでの顕著な伸び**: 特に Comment・Collect・Forward・Follow といったスパースな行動タスクで改善幅が大きく（例：Kuaishou Lite 若年層の Forward +5.241%、Double Page 若年層の Comment +3.244%）、Feature-gate と Self-gate によりスパースタスクのエキスパートにも適切な勾配が供給され、能力が最大限に引き出されたことが示された。
- HoME はすでに Kuaishou の各種オンラインサービスに広く実運用デプロイされ、毎日4億人のアクティブユーザーを支えている。
