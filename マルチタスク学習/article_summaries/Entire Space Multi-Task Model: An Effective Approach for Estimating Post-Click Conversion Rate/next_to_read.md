# 次に読むべき論文 (Next to Read)

本論文『**Entire Space Multi-Task Model: An Effective Approach for Estimating Post-Click Conversion Rate (ESMM)**』(Ma et al., SIGIR 2018) を引用・発展させた重要な後続論文（Cited by）の一覧です。

---

## 1. クリック後の中間行動・多段階ファネルへの拡張

### 📄 Entire Space Multi-Task Modeling via Post-Click Behavior Decomposition for Conversion Rate Prediction (ESM²)
- **著者**: Hong Wen, Jing Zhang, Yuan Wang, Fuyu Lv, Wentian Bao, Quan Lin, Keping Yang (Alibaba)
- **発表**: ACM SIGIR 2020 (arXiv:2004.07157)
- **概要**:
  ESMMが「露出→クリック→購買」の2段階のみを扱っていたのに対し、クリックから購買の間にある多様な中間行動（カート追加・お気に入り登録・商品詳細閲覧など）を条件付き確率グラフとして分解し、全空間でマルチタスク学習する手法を提案。
- **読む理由**: ESMMの確率連鎖を実務の複雑なECファネルへ一般化する王道のアプローチを学ぶため。

### 📄 Modeling the Sequential Dependence among Audience Multi-step Conversions with Multi-task Learning in Targeted Display Advertising (AITM)
- **著者**: Dongbo Xi, Zhen Chen, Peng Yan, Yinger Zhang, Yongchun Zhu, Fuzhen Zhuang, Yu Chen (Meituan / CAS)
- **発表**: ACM SIGKDD 2021 (arXiv:2105.08489)
- **概要**:
  ESMMの固定的な確率乗算だけでなく、多段階コンバージョン（例：露出→クリック→申請→承認）の間で「何をどれだけ転移するか」を動的に学習する **Adaptive Information Transfer (AIT)** モジュールと、確率の単調性を保証するキャリブレーション損失を提案。
- **読む理由**: 順序依存タスク間でEmbedding共有以上の情報伝達を行う手法を学ぶため。

---

## 2. ESMMの理論的バイアス（IEB・PIP）の解明と反実仮想学習

### 📄 ESCM²: Entire Space Counterfactual Multi-Task Model for Post-Click Conversion Rate Estimation
- **著者**: Hao Wang, Tai-Wei Chang, Tianqiao Liu, Jianmin Huang, Zhichao Chen, Chao Yu, Ruopeng Li, Wei Chu (Ant Group)
- **発表**: ACM SIGIR 2022 (arXiv:2204.05125)
- **概要**:
  ESMMには依然として **Inherent Estimation Bias (IEB：CVR推定値の固有バイアス)** と **Potential Independence Priority (PIP：CTCVR分解時の独立性仮定によるバイアス)** が残存することを理論的に証明し、IPS（逆傾向スコア）やDR（二重頑健推定量）に基づく反実仮想正則化を導入した $\text{ESCM}^{2}$ を提案。
- **読む理由**: ESMMの理論的限界を正確に理解し、不偏CVR推定の最前線を押さえるため。

---

## 3. Two-Tower（Retrieval）段階への全空間マルチタスク展開

### 📄 Multi-Objective Personalized Product Retrieval in Taobao Search (MOPPR)
- **著者**: Yukun Zheng, Jiang Bian, Guanghao Meng, Chao Zhang, Honggang Wang, Zhixuan Zhang, Sen Li, Tao Zhuang, Qingwen Liu, Xiaoyi Zeng (Alibaba)
- **発表**: arXiv:2210.04170 (2022)
- **概要**:
  ESMMが対象としたRanking段の「全空間・多段階ファネル」の思想を、Taobao検索の **Two-Tower Retrieval（候補生成）段** へ持ち込み、関連性・露出・クリック・購買を単一のRetrievalモデルで同時最適化した論文。
- **読む理由**: ESMMの考え方がTwo-Towerモデルのマルチタスク学習へどう応用されるかを直接確認するため。
