# Mixture of Virtual-Kernel Experts for Multi-Objective User Profile Modeling

論文の背景, 手法, 結果の3項目でまとめます。

---

## 背景

オンライン広告（Tencent Adsなど）や推薦システムにおいて、ユーザーの興味・関心を表現力豊かなタグ集合として付与する「ユーザープロファイリング（User Tagging）」は、Targeting（候補生成）・Scoring・Rankingのすべてを支える基盤技術である。広告主がターゲティングに指定するタグとユーザーの嗜好タグを高速に照合するため、実務では **Two-Towerモデル** が広く採用されてきた。

しかし、従来のTwo-Towerモデルによるタギングには以下の3つの重大な課題が存在した。

1. **C1（大規模スケーラビリティ）**:
   WeChatやQQなどで1日あたり10億人以上のアクティブユーザーに対し、数千〜数百万のタグを低コストかつ高速に推論する必要がある。
2. **C2（トピック次元の多面性・タワー間相互作用の欠如）**:
   ユーザーの嗜好は「スポーツ」「車」など複数トピックに跨る。しかし通常のTwo-TowerモデルではUser Towerが単一の固定埋め込みベクトルしか出力せず、Tag Tower側のトピック情報を参照できないため、トピックごとの細かな嗜好を表現しきれない。
3. **C3（行動次元の多目的性・スパース性）**:
   広告配信では「露出 → クリック（Interest Tagging）→ コンバージョン（Intention Tagging）」という複数行動が存在する。従来は行動ごとに独立したTwo-Towerモデルを構築していたため、データ量が少ないコンバージョン行動に対してクリック行動の相補的な知識を転移できず、計算資源もタスク数倍に膨れ上がっていた。

本論文では、Two-Towerモデルの高速推論特性を維持したまま、「トピック次元」と「行動次元」の2次元多目的モデリングを単一モデルで実現する **MVKE（Mixture of Virtual-Kernel Experts）** を提案している。

---

## 手法

### 1. 基本のTwo-Towerベースライン

従来の単一タスクTwo-Towerモデルでは、User Tower $f_{u}(\cdot)$ とTag Tower $g_{t}(\cdot)$ がそれぞれユーザー特徴量と広告タグ集合 $\mathcal{T}_{a}(a_{i})$ を入力として埋め込みベクトルを生成する。

$$ E_{u_{i}} = f_{u}\left(u_{i}^{1}, u_{i}^{2}, \dots, u_{i}^{m}; \Theta_{u}\right), \quad E_{T_{i}} = E_{a_{i}} = g_{t}\left(\mathcal{T}_{a}(a_{i}); \Theta_{t}\right) $$

予測確率 $p_{i}$ と二値交差エントロピー損失 $\mathcal{L}$ はコサイン類似度を用いて次式で計算される。

$$ p_{i} = \sigma\left(\cos\left(E_{u_{i}}, E_{T_{i}}\right)\right) $$

$$ \mathcal{L} = \mathcal{L}_{\text{BCE}}\left(\boldsymbol{y}, f_{u}(\boldsymbol{u}; \Theta_{u}) \cdot g_{t}(\mathcal{T}; \Theta_{t})\right) = \sum_{i} \left(y_{i} \log(p_{i}) + (1 - y_{i}) \log(1 - p_{i})\right) $$

推論時は単一タグ $t_{j}$ をTag Towerに入力して $E_{t_{j}} = g_{t}(t_{j}; \Theta_{t})$ を計算し、内積/コサイン類似度でマッチングする。

### 2. 単一タスク版MVKE：VKEとVKGによるタワー間架け橋

MVKEはTwo-Tower構造を保ちつつ、User TowerとTag Towerの間に「橋（Bridge）」を架ける2つのコアモジュール **VKE（Virtual-Kernel Experts）** と **VKG（Virtual-Kernel Gate）** を導入する。

- **Virtual-Kernel Expert (VKE)**:
  User Tower内に複数のVKEを配置し、第 $k$ 番目のVKEは学習可能な潜在ベクトル **Virtual Kernel** $W_{\text{VK}}^{k}$ を持つ。VKEは $W_{\text{VK}}^{k}$ をQuery、ユーザー特徴量フィールド埋め込み $E_{uf_{i}}$ をKey・ValueとするAttention機構により、そのVirtual Kernelが担当する特定の嗜好側面（トピック空間）に特化してユーザー特徴を集約する。

$$ Q = \sigma\left(W_{Q}^{\top} W_{\text{VK}}^{k} + \boldsymbol{b}_{Q}\right), \quad K = \sigma\left(W_{K}^{\top} E_{uf_{i}} + \boldsymbol{b}_{K}\right), \quad V = \sigma\left(W_{V}^{\top} E_{uf_{i}} + \boldsymbol{b}_{V}\right) $$

$$ C_{\text{VKE}}^{k} = \text{softmax}\left(\frac{Q K^{\top}}{\sqrt{d_{K}}}\right) \ast V $$

  さらにその上にDeepFMなどの特徴量相互作用層 $f_{u}^{k}(\cdot)$ を重ね、第 $k$ 番目のユーザー表現ベクトル $E_{u_{i}}^{k} = f_{u}^{k}(C_{\text{VKE}}^{k})$ を得る。

- **Virtual-Kernel Gate (VKG)**:
  VKGは、Tag Towerが出力したタグ埋め込み $E_{T_{i}}$ をQuery、全Virtual Kernel群 $W_{\text{VK}}$ をKey、全VKE出力群 $E_{u_{i}}^{k}$ をValueとするAttentionベースのソフトゲートである。これにより、対象タグに応じて最適なVKE出力を選択的に合成した **タグ固有のユーザー表現** $E_{u_{i}}$ を生成する。

$$ E_{u_{i}} = \sum_{k} \text{softmax}\left(\frac{Q K^{\top}}{\sqrt{d_{K}}}\right) \ast V $$

  Virtual Kernel $W_{\text{VK}}$ がVKE（ユーザー側）とVKG（タグ側）の双方と相互作用することで、Two-Tower間の情報融合ブリッジとして機能する。

### 3. マルチタスク版MVKEと設計指針

複数行動（Interest Tagging: pCTR と Intention Tagging: pCVR）へ拡張する際は、タスクごとにVKGを1つ配置し、VKE群の一部をタスク共有（ $K_{s}$ ）、一部をタスク固有（ $K_{\text{ctr}}, K_{\text{cvr}}$ ）として割り当てる。特に「露出 → クリック → コンバージョン」のような順序行動では、深いタスク（CVR）が浅いタスク（CTR）のVKEの多くを包含する構成（例：全5つのVKEのうち、1〜3番をCTR、2〜5番をCVRに割り当て、2・3番を共有）を採用する。

マルチタスク損失関数は次式で定義される。

$$ \mathcal{L}_{\text{MTL}} = \mathcal{L}_{\text{ctr}} + \mathcal{L}_{\text{cvr}} $$

$$ \mathcal{L}_{\text{ctr}} = \mathcal{L}\left(\boldsymbol{y}_{\text{ctr}}, m\left(\{f_{u}^{k}(\boldsymbol{u}; \Theta_{u}^{k})\}_{k \in K_{s} \cup K_{\text{ctr}}}\right) \cdot g_{t}^{\text{ctr}}(\mathcal{T}; \Theta_{t}^{\text{ctr}})\right) $$

$$ \mathcal{L}_{\text{cvr}} = \mathcal{L}\left(\boldsymbol{y}_{\text{cvr}}, m\left(\{f_{u}^{k}(\boldsymbol{u}; \Theta_{u}^{k})\}_{k \in K_{s} \cup K_{\text{cvr}}}\right) \cdot g_{t}^{\text{cvr}}(\mathcal{T}; \Theta_{t}^{\text{cvr}})\right) $$

ここで $m(\cdot)$ はVKGによる複数VKEの結合射影を表す。

### 4. 高速推論（Fast Prediction）の仕組み

MVKEの最終ユーザー埋め込みはタグ依存だが、各VKE出力 $E_{u_{i}}^{k}$ はユーザーのみに依存し、VKGのAttention重みはVirtual Kernelとタグ埋め込みのみに依存する。そのため、推論時は「全ユーザーの $k$ 個のVKE出力」と「全タグの埋め込みおよびタグ別VKG重み」を事前計算・保存しておけば、オンライン/バッチのスコア計算は軽量な線形結合と内積のみで完了する。これにより、推論の時間計算量は通常のTwo-Towerと同じ $O(|\mathcal{U}|)$ を維持できる（空間計算量のみ $O(k \cdot |\mathcal{U}|)$ ）。

---

## 結果

### 1. システム構成・アーキテクチャおよび計算量比較（Figure 1〜5・Table 1）

![Figure 1: Tencent online advertising algorithm architecture](./images/tms-archs.png)

![Figure 2: Two-dimensional modeling objectives](./images/two-dim.png)

![Figure 3: Basic Two-Tower model architecture on single tagging task](./images/basic-model.png)

![Figure 4: MVKE model architecture on single tagging task](./images/mvke-single.png)

![Figure 5: MVKE model architecture on multiple tagging tasks](./images/mvke-multi.png)

#### Table 1: Inference cost comparison among Single Tower, Two-Tower and MVKE model

| Method | Time Compl. | Space Compl. | Actual Time |
| :--- | :---: | :---: | :---: |
| Single Tower | $O(\|\mathcal{U}\| \ast \|\mathcal{T}\|)$ | $O(1)$ | 60+ days |
| Two-Tower | $O(\|\mathcal{U}\|)$ | $O(\|\mathcal{U}\|)$ | 3-4 hours |
| MVKE | $O(\|\mathcal{U}\|)$ | $O(k \ast \|\mathcal{U}\|)$ | 3-4 hours |

#### Figure 1〜5・Table 1 に関する考察
- Figure 1〜2はTencent Adsの3段階配信アーキテクチャと「トピック × 行動」の2次元多目的課題を示している。
- Figure 3〜5は通常のTwo-Tower（Figure 3）から単一タスクMVKE（Figure 4）、さらに共有・固有VKEを組み合わせたマルチタスクMVKE（Figure 5）への構造発展を明快に示している。
- Table 1（GPU 4基・約80,000 QPSでの実測）より、Single Towerでは60日以上かかる全ユーザー・全タグの推論が、MVKEでは通常のTwo-Towerと同じ **3〜4時間（時間計算量 $O(|\mathcal{U}|)$ ）** で完了し、さらに $N$ タスクを統合することでモデル数分の計算資源も削減できることが実証された。

---

### 2. データセット統計とオフライン評価結果（Table 2・Figure 6）

#### Table 2: Statistics of datasets

| Statistic | Offline-small | Offline-large | Online |
| :--- | :---: | :---: | :---: |
| #Tag | 1,780 | 1,780 | 1,780 |
| #Field | User: 26, Tag: 1 | User: 26, Tag: 1 | User: 26, Tag: 1 |
| #User | 100M | 500M | 1,000M |
| #Impression | 18M | 90M | 3,600M |
| #Click | 7M | 35M | 1,400M |
| #Conversion | 2.2M | 11M | 440M |

![Figure 6: Offline performance comparison](./images/offline-res.png)

#### Table 2・Figure 6 に関する考察
- Offline-small（1億ユーザー）およびOffline-large（5億ユーザー）の両データセットにおいて、**MVKE-mtとMVKE-stが全ベースライン（noMTL、Hard Sharing、MoE、MMoE、CGC）を抑えて上位2位を独占**した。
- 単一タスク版のMVKE-stですらnoMTLを0.1%〜0.7%上回り、既存のすべてのMTLモデル（MMoEやCGC）をも凌駕した。これはVirtual Kernelによる「トピック次元の多面性表現（C2）」とタワー間情報融合の強力な効果を示している。
- マルチタスク版のMVKE-mtはnoMTLを0.2%〜0.9%上回り、計算資源を半分に抑えながらMVKE-stと同等以上の精度を達成した（唯一Offline-largeのCVR-AUCのみMVKE-stをわずかに下回る程度）。

---

### 3. オンラインA/Bテスト結果（Table 3）

Tencent Ads本番環境で1ヶ月間のオンラインA/Bテストを実施し、トラフィック比率を1% → 10% → 50%（最終的に100%）へと段階的に拡大して検証した。

#### Table 3: Online performances of A/B test

| Proportion | Treatment | GMV Lift | Adjust Cost Lift |
| :--- | :--- | :---: | :---: |
| 1% | MVKE-interest | +0.11% | +0.14% |
| 1% | MVKE-intention | +0.33% | +0.19% |
| 1% | MVKE-both | **+0.48%** | **+0.55%** |
| 10% | MVKE-intention | +0.49% | +0.24% |
| 10% | MVKE-both | **+0.92%** | **+0.38%** |
| 50% | MVKE-both | **+0.79%** | **+0.51%** |

#### Table 3 に関する考察
- Interestタグ・Intentionタグのいずれも単独で既存本番モデル（Control）を有意に上回り、両方を用いる **MVKE-both** が全フェーズで最高のリフトを達成した。50%トラフィック時で **GMV +0.79%、Adjust Cost +0.51%** を記録し、日次で数百万人民元規模の収益増をもたらした。
- MVKE-intentionの方がMVKE-interestより大きなリフトを示しており、データスパース性の高いpCVR（Intention Tagging）タスクほどMVKEによるマルチタスク知識転移の恩恵が大きいことが裏付けられた。

---

### 4. Appendix：タクソノミ・ハイパーパラメータ・感度分析・Attention可視化・C-Set詳細（Table 4〜6・Figure 7〜8）

#### Table 4: Taxonomy examples of level-1 category "Real estate"

| Category ID | Name | Father Node | Level |
| :--- | :--- | :---: | :---: |
| 5 | Real estate | 0 | 1 |
| 500 | Real estate - other properties | 5 | 2 |
| 504 | Real estate -- real estate transaction | 5 | 2 |
| 50400 | Real estate -- real estate transaction -- real estate transaction others | 504 | 3 |
| 50401 | Real estate -- real estate transaction -- ordinary residential transaction | 504 | 3 |
| 50402 | Real estate -- real estate transaction -- villa luxury transaction | 504 | 3 |
| 50403 | Real estate -- real estate transaction -- commercial housing transaction | 504 | 3 |
| 5040300 | Real estate -- real estate transaction -- commercial housing transaction -- others | 50403 | 4 |
| 5040301 | Real estate -- real estate transaction -- commercial housing transaction -- office building | 50403 | 4 |
| 5040302 | Real estate -- real estate transaction -- commercial housing transaction -- bottom merchant | 50403 | 4 |
| 505 | Real estate -- house lease | 5 | 2 |
| 50500 | Real estate -- house lease -- others | 505 | 3 |
| 50501 | Real estate -- house leasing -- ordinary residential leasing | 505 | 3 |
| 5050100 | Real estate -- house leasing -- ordinary residential leasing -- others | 50501 | 4 |
| 5050101 | Real estate -- house lease -- ordinary residential lease -- whole lease | 50501 | 4 |
| 5050102 | Real estate -- house lease -- ordinary residential lease -- joint lease | 50501 | 4 |
| 5050103 | Real estate -- house lease -- ordinary residential lease -- monthly rent | 50501 | 4 |
| 50502 | Real estate -- house lease -- villa luxury house lease | 505 | 3 |
| 50503 | Real estate -- house leasing -- commercial housing leasing | 505 | 3 |
| 5050300 | Real estate -- house leasing -- commercial housing leasing -- others | 50503 | 4 |
| 5050301 | Real estate -- house leasing -- commercial housing leasing -- shared office | 50503 | 4 |
| 506 | Real estate - real estate developers | 5 | 2 |
| 507 | Real estate - online real estate platform | 5 | 2 |

#### Table 5: Pre-training hyperparameter settings

| Hyperparameter | Training Value |
| :--- | :---: |
| Learning rate | 3e-5 |
| Adam $(\beta_{1}, \beta_{2})$ | (0.9, 0.999) |
| Batch size | 2048 |
| Offline epoch | 2 |
| Online epoch | 1 |
| Feature embedding dimension | 30 |
| Feature intersection | DeepFM |
| DeepFM units | [512, 256, 128] |
| Output embedding dimension | 30 |
| Top layer units | [256, 128, 30] |

![Figure 7: AUC of MVKE on different VKE number settings](./images/sensitive.png)

![Figure 8: The weights visualization for VKE outputs combination in VKG](./images/atten-vis.png)

#### Table 6: The online performance on C-Sets (the treatment is MVKE-both, 10% proportion)

| C-Set | GMV Lift | Adjust Cost Lift |
| :--- | :---: | :---: |
| Interest Tagging | 4.68% | 1.96% |
| Intention Tagging | 24% | 13.41% |
| Whole Tagging | 4.19% | 1.82% |

#### Figure 7・Figure 8・Table 4〜6 に関する考察
- **VKE数の感度分析（Figure 7）**: VKE数を4から10まで変化させても全設定でベースラインを上回り、7付近でピークを迎えつつ変動幅は0.1%以内とハイパーパラメータに対して頑健である。
- **VKGのAttention重み可視化（Figure 8）**: 学習後のVKG重みがタグごとに明確に異なる分布を示しており、各Virtual Kernelが意図通り異なる嗜好側面を分担学習し、タグに応じて動的に結合されていることが確認された。
- **C-Setでの直接インパクト（Table 6）**: ユーザープロファイルが直接影響を与える収益集合（C-Set）に限定すると、特にIntention Taggingで **GMV +24%、Adjust Cost +13.41%** という圧倒的な効果が得られている。
