# Multi-Objective Personalized Product Retrieval in Taobao Search

論文の背景, 手法, 結果の3項目でまとめます。

---

## 背景

Taobao（淘宝）のような数十億商品を抱える大規模EC検索プラットフォームにおいて、埋め込みベースの候補生成（Embedding-Based Retrieval: EBR、Two-Towerモデル）は従来の転置インデックス検索の語彙ギャップを埋める重要な役割を担っている。Taobaoでは先行研究としてTwo-Tower型の **MGDSPR（Multi-Grained Deep Semantic Product Retrieval）** を導入し成果を上げていたが、長期のオンライン運用において以下の2つの課題が明らかになった。

1. **関連性の低さ（Poor Relevance）**:
   大規模な人手アノテーションの結果、MGDSPRが検索する商品の平均関連性は、転置インデックスに基づく語彙マッチング（Lexical Matching）に比べて低かった。
2. **パーソナライズの弱さ（Weak Personalization）**:
   最終的に露出・クリック・購買された商品集合のうち、MGDSPRが候補生成した商品の占有割合が、語彙マッチングや協調フィルタリングより小さかった。

EC検索において商品がユーザーに購入される確率は、**「関連性（Relevance）→ 露出（Exposure）→ クリック（Click）→ 購買（Purchase）」** という階層的な条件付き確率の積として分解できる。

$$ P(\text{Purchase}=1) = P(\text{Rel}=1) \cdot P(\text{Exp}=1 \mid \text{Rel}=1) \cdot P(\text{Click}=1 \mid \text{Exp}=1) \cdot P(\text{Purchase}=1 \mid \text{Click}=1) $$

しかし、従来のEBRモデルは1つの訓練サンプルに1つの正例（クリックまたは購買商品）とランダム負例のみを含む **Single-Positiveサンプル** で学習されており、同一ページビュー（PV）内の「複数の正例・非クリック露出・未露出候補」の間の相対的な関係性を同時に学習できなかった。本論文では、全空間のページビュー単位 **マルチポジティブサンプル** と **4つの階層的多目的損失関数** により、Two-Tower Retrieval段階から関連性とパーソナライズを同時最適化する **MOPPR（Multi-Objective Personalized Product Retrieval）** を提案し、2021年の独身の日（Double-11）よりモバイルTaobao検索で全面展開している。

---

## 手法

### 1. Two-Towerアーキテクチャ（User-Query Tower / Item Tower）

ユーザー $u$ 、クエリ $q$ 、履歴行動 $\mathcal{B} = \mathcal{B}_{r} \cup \mathcal{B}_{s} \cup \mathcal{B}_{l}$ （リアルタイム1日以内 $\mathcal{B}_{r}$ 、短期2〜10日 $\mathcal{B}_{s}$ 、長期11日〜1ヶ月 $\mathcal{B}_{l}$ ）、候補商品 $i$ に対し、Two-Towerモデルの内積スコアで候補生成を行う。

$$ s = \mathcal{F}\left(\phi(u, q, \mathcal{B}), \psi(i)\right) $$

- **User-Query Tower**:
  1. **Query Semantic Unit**: クエリ語列埋め込み $e^{q}$ から、Mean-Pooling表現 $Q_{m}$ 、Self-Attention＋Max-Pooling表現 $Q_{s}$ 、ユーザープロファイル $e^{u}$ をQueryとしたPersonalized Attention表現 $Q_{p}$ の3種類を生成して連結し $Q_{o}$ を得る。
  2. **User Behavior Attention Unit**: クエリの関連カテゴリを事前予測してノイズ行動を除外する **Category Filtering** を適用した上で、クエリ・ユーザー特徴量をQuery、各期間（ $\mathcal{B}_{r}, \mathcal{B}_{s}, \mathcal{B}_{l}$ ）の行動系列をKey/ValueとするQuery Attentionを実行し、3期間の表現 $H_{r}, H_{s}, H_{l}$ を連結して履歴表現 $H_{B}$ を得る（Two-Towerの独立性を保つためTarget-Item Attentionは使わない）。
  3. **Embedding Prediction Unit**: 全特徴表現を連結し、4層MLP（FC + LayerNorm + Leaky ReLU × 3層 + FC）とL2正規化を経て128次元の単位ベクトル $H_{uq}$ を出力する。
- **Item Tower**:
  商品ID・サイド情報・タイトル語列のMean-Pooling埋め込みを連結し、4層MLPとL2正規化を経て128次元の商品ベクトル $H_{i}$ を出力する。

### 2. 全空間マルチポジティブ・サンプル構築（Page-View粒度）

従来のSingle-Positiveサンプルを廃し、検索エンジンの1ページビュー（PV）単位で以下の3種類の商品群を統合した **Entire-Space Multi-Positive Sample** を構築する。

- **Impressions（ $N=10$ 件）**: カスケードランキングを経て実際にユーザーに表示された商品群（クリック・購買商品を含む）。
- **Under-Impressions（ $M=10$ 件）**: マルチチャネルRetrievalで取得されたが、カスケードランキングで150位以下となり非表示だったハード負例候補。
- **In-batch Random Negatives（ $L=20,480$ 件）**: コーパス全体からランダム抽出してミニバッチ内（バッチサイズ $B=1024$ ）で共有する負例。**他サンプル（別PV）の正例を使い回す一般的なIn-batch Negativesではなく、各サンプルごとにコーパス全体からランダムに20件抽出した負例をバッチ内で共有（ $20 \times 1024 = 20,480$ 件）している**点に注意（なおSection 7.1.1の検証では、他PVの正例を負例として混ぜる手法は対象クエリと無関係で簡単すぎるため改善効果がないことが確認されている）。

各商品に対し、4つの階層的二値ラベル（**Relevance**: AUC 0.915の本番関連性モデルの予測を二値化、**Exposure**: 表示なら1、**Click**: クリックなら1、**Purchase**: 購買なら1）を付与する。

同一クエリ（1ページビュー）に対して「購買・クリック未購買・非クリック露出・未露出（Under-Impressions）・ランダム負例」といった **複数進捗（ファネル段階）の例を1つのサンプル内に同居させること** により、同じSoftmax分母上で各段階の商品同士を直接比較させる役割を果たしている（ある浅い目的の正例が、より深い目的ではハード負例として機能する）。なお、購買が発生しなかったPV（ $|o^{+}| = 0$ ）では該当目的の損失のみを0としてスキップし、残りの目的で学習を行う。

### 3. 改良型マルチ目的Softmax損失関数

4つの目的集合 $O = \{\text{Relevance}, \text{Exposure}, \text{Click}, \text{Purchase}\}$ の各目的 $o \in O$ に対し、候補集合 $I = \{i_{1}, \dots, i_{N+M+L}\}$ における正例数 $|o^{+}|$ と温度パラメータ $\tau$ （最適値0.02）を用いて、以下の改良Softmax損失を計算する。

$$ \hat{y}(i_{k} \mid u, q, \mathcal{B}) = \frac{\exp\left(\mathcal{F}(\phi(u, q, \mathcal{B}), \psi(i_{k})) / \tau\right)}{\sum_{i_{j} \in I} \exp\left(\mathcal{F}(\phi(u, q, \mathcal{B}), \psi(i_{j})) / \tau\right)} $$

$$ \hat{y}_{k} = \min\left(\hat{y}(i_{k} \mid u, q, \mathcal{B}) \cdot |o^{+}|, 1\right) $$

$$ L_{o}(\Theta) = -\sum_{i_{k} \in I} y_{k}^{o} \log(\hat{y}_{k}) \quad (\text{when } |o^{+}| > 0; \text{ otherwise } 0) $$

Softmax確率に正例数 $|o^{+}|$ を掛けて上限1でクリップする操作により、(1) 損失の下限が0になり、(2) 同一PV内に複数の正例がある場合にスコアが突出した1つの正例だけで勾配が飽和するのを防ぎ、複数正例間のバランスを自動的に調整できる。全体の損失は各目的の正例数バイアスを打ち消す重み $w_{o} = 1 / |o^{+}|$ を用いた加重和とする。

$$ L(\Theta) = \sum_{o \in O} w_{o} L_{o}(\Theta) $$

この階層的最適化により、モデルは自然に「**購買 > クリック未購買 > 非クリック露出 > 関連あり未露出 > 無関連商品**」の順序でスコアを学習する。

### 4. 発展的拡張：GMV最大化Retrieval

Two-Towerの内積構造を崩さずにGMV（期待売上 $\widehat{\text{GMV}} = \tilde{p} \cdot \text{Price}$ ）を最大化するため、購買確率のPoint-wise近似 $\tilde{p} = \sigma(\alpha s) \approx e^{\alpha s}$ （購買率が約0.04と極めて小さいため）を用いて対数変換すると、次式が得られる。

$$ \ln(\widehat{\text{GMV}}) \approx \alpha \langle \vec{\phi}(u, q, \mathcal{B}), \vec{\psi}(i) \rangle + \ln(\text{Price}) = \left\langle (\vec{\phi}(u, q, \mathcal{B}), \alpha), \; (\vec{\psi}(i), \ln(\text{Price})) \right\rangle $$

ユーザー側ベクトルに定数 $\alpha$ 、商品側ベクトルに $\ln(\text{Price})$ を1次元連結するだけで、既存のANN内積検索インフラのままGMV最大化Retrievalを実現できる。

---

## 結果

### 1. システム構成・MOPPRアーキテクチャ・サンプル構築比較（Figure 1〜3）

![Figure 1: The architecture of Taobao search engine with MOPPR](./images/figure_1.png)

![Figure 2: The architecture of Multi-Objective Personalized Product Retrieval model (MOPPR)](./images/figure_2.png)

![Figure 3: Differences between single-positive and multi-objective retrieval models](./images/figure_3.png)

#### Figure 1〜3 に関する考察
- Figure 1はTaobao検索のマルチチャネルRetrieval（転置インデックス、知識グラフ、協調フィルタリング、EBR）とカスケードランキングの全体像を示しており、MOPPRのItem埋め込みはFLOAT32からINT8へ量子化して階層クラスタリングインデックスに格納され、オンラインでTop-6,000件をANN検索する。
- Figure 2はQuery Semantic Unitと3期間のUser Behavior Attention Unitを備えたUser-Query TowerおよびItem Towerの全体構造、Figure 3は従来のSingle-Positive学習とMOPPRのページ単位Multi-Positive＋4目的損失の決定的な違いを明示している。

---

### 2. オフライン比較実験およびアブレーション研究（Table 1・Table 2・Figure 4）

約1億件のアクティブ商品コーパスに対し、検索クリックログ50万件・検索購買ログ50万件・他チャネル購買関連ログ50万件の計150万リクエストで $K=6,000$ における $\text{recall@}K$ 、 $\text{ndcg@}K$ 、購買特化の $\text{recall}_{p}\text{@}K$ ・ $\text{ndcg}_{p}\text{@}K$ 、関連性指標 $P_{\text{good}}$ を評価した。

#### Table 1: Model performance in the ablation study (where $K$ is 6,000)

| Model | $\text{recall@}K$ | $\text{ndcg@}K$ | $\text{recall}_{p}\text{@}K$ | $\text{ndcg}_{p}\text{@}K$ | $P_{\text{good}}$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| MOPPR | 0.936 | 0.254 | 0.977 | 0.334 | **0.456** |
| without relevance loss | 0.938 (+0.2%) | **0.265 (+1.2%)** | **0.977 (+0.1%)** | **0.346 (+1.2%)** | 0.404 (-5.2%) |
| without exposure loss | 0.921 (-1.5%) | 0.252 (-0.2%) | 0.961 (-1.6%) | 0.333 (-0.1%) | 0.455 (-0.1%) |
| without click loss | 0.921 (-1.5%) | 0.234 (-1.9%) | 0.967 (-1.0%) | 0.310 (-2.4%) | 0.450 (-0.6%) |
| without purchase loss | 0.924 (-1.2%) | 0.217 (-3.6%) | 0.965 (-1.2%) | 0.271 (-6.2%) | 0.455 (-0.1%) |
| without non-clicked impressions (NCI) | **0.940 (+0.4%)** | 0.259 (+0.5%) | 0.977 (-0.1%) | 0.332 (-0.2%) | 0.449 (-0.7%) |
| without under-impressions (UI) | 0.925 (-1.1%) | 0.235 (-1.9%) | 0.968 (-0.9%) | 0.306 (-2.7%) | 0.423 (-3.3%) |
| without NCI and UI | 0.936 (-0.4%) | 0.223 (-3.1%) | 0.976 (-0.3%) | 0.273 (-6.1%) | 0.424 (-3.2%) |

#### Table 2: Comparison with baselines (where $K$ is 6,000, all improvements statistically significant with $p < 0.01$)

| Model | $\text{recall@}K$ | $\text{ndcg@}K$ | $\text{recall}_{p}\text{@}K$ | $\text{ndcg}_{p}\text{@}K$ | $P_{\text{good}}$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| $U$-DNN | 0.858 | 0.188 | 0.920 | 0.230 | 0.327 |
| MGDSPR | 0.929 | 0.230 | 0.967 | 0.286 | 0.399 |
| MOPPR | **0.936** | **0.254** | **0.977** | **0.334** | **0.456** |

![Figure 4: The effect of the number of in-batch shared random negatives](./images/figure_4.png)

#### Table 1・Table 2・Figure 4 に関する考察
- **ベースラインとの比較（Table 2）**: MOPPRは2年以上増分学習された本番最強ベースラインMGDSPRを全5指標で有意に上回った。特に購買向けランキング指標 $\text{ndcg}_{p}\text{@}6000$ が0.286→0.334、関連性 $P_{\text{good}}$ が0.399→0.456（+5.7%pt）と劇的に改善した。
- **4目的損失のアブレーション（Table 1）**:
  - Relevance損失を除くとRecall/NDCGは微増するが関連性 $P_{\text{good}}$ が-5.2%急落する。
  - Exposure・Click・Purchase損失のいずれを除いても各指標が悪化し、特にPurchase損失除去では $\text{ndcg}_{p}\text{@}K$ が-6.2%と大きく低下した。Exposure損失は下流カスケードランキングの選好パターンをRetrieval段へ蒸留する役割を果たしている。
- **サンプル構築のアブレーション（Table 1）**: Under-Impressions（UI）を除くと全指標が大幅に悪化する。また非クリック露出（NCI）はオフライン指標だけでは差が見えにくいが、オンラインA/BテストではNCI除去によりクリック・取引数が0.5%以上急落した（クリック目的におけるハード負例かつ露出目的の正例として不可欠）。
- **ランダム負例数 $L$ の影響（Figure 4）**: $L$ が20,480（20B）〜40,960（40B）でピークとなり、増やしすぎると過去の関連・インタラクション済み商品がノイズ負例として混入する確率（0.04%）が増え、かえって性能が低下することが判明した。

---

### 3. 28日間オンラインA/Bテスト結果（Table 3）

2021年9月にモバイルTaobao検索で28日間のオンラインA/Bテストを実施し、MGDSPRと比較した。

#### Table 3: Average improvements of MOPPR over the baseline MGDSPR per day in the 28-day online A/B test ($p < 0.01$)

| #Transactions | GMV | $P_{\text{good}}$ | $P_{h\_\text{good}}$ |
| :---: | :---: | :---: | :---: |
| +0.96% | +1.29% | +0.87% | +0.13% |

| $P_{\text{exposure}}$ | $P_{\text{click}}$ | $P_{\text{purchase}}$ | $P_{\text{GMV}}$ |
| :---: | :---: | :---: | :---: |
| +11.5% | +9.9% | +6.1% | +5.7% |

#### Table 3 に関する考察
- オーガニック検索全体で **取引数（#Transactions）+0.96%、GMV +1.29%** という大規模ECプラットフォームにおいて極めて高いビジネス成果を達成した。
- 関連性でもモデル評価 $P_{\text{good}}$ +0.87%、人手評価 $P_{h\_\text{good}}$ +0.13%と向上し、転置インデックス検索に肉薄する水準へ到達した。
- さらに露出・クリック・購買・GMVに占めるEBR由来の占有率（ $P_{\text{exposure}}, P_{\text{click}}, P_{\text{purchase}}, P_{\text{GMV}}$ ）が **+5.7%〜+11.5%pt** 大幅に上昇し、EBRがTaobao検索における最重要のRetrievalチャネルとなった。また、同手法を後段の粗ランキング（Coarse-Grained Ranking: CGR）へカスケード展開した検証や、Under-Impressionsを10→30件へ増やすオフラインハード負例マイニングでもさらなる改善が確認されている。
