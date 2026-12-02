# 次に読むべき論文 (Next to Read)

本論文『**Modeling Task Relationships in Multi-task Learning with Multi-gate Mixture-of-Experts (MMoE)**』(Ma et al., KDD 2018) を引用・発展させた重要な後続論文（Cited by）の一覧です。

---

## 1. MMoEの産業界での大規模展開とバイアス除去

### 📄 Recommending What Video to Watch Next: A Multitask Ranking System
- **著者**: Zhe Zhao, Lichan Hong, Li Wei, Jilin Chen, Aniruddh Nath, Shawn Andrews, Aditee Kumthekar, Maheswaran Sathiamoorthy, Xinyang Yi, Ed Chi (Google / YouTube)
- **発表**: ACM RecSys 2019 (DOI: 10.1145/3298689.3346997)
- **概要**:
  YouTubeの次視聴動画ランキングにMMoEを大規模導入した実用論文。MMoEの入力に共有層の出力を渡す設計や、クリック・視聴時間・満足度など複数タスクの同時最適化に加え、ポジションバイアスをShallow Towerで分離する手法を詳述している。
- **読む理由**: MMoEをそのまま本番の大規模推薦ランキングへ適用する際のエンジニアリング上の工夫と、選択バイアス対策を学ぶため。

---

## 2. シーソー現象（負の転移）とルーティング構造の抜本的改善

### 📄 Progressive Layered Extraction (PLE): A Novel Multi-Task Learning (MTL) Model for Personalized Recommendations
- **著者**: Hongyan Tang, Junning Liu, Ming Zhao, Xudong Gong (Tencent)
- **発表**: ACM RecSys 2020 (Best Long Paper Award, DOI: 10.1145/3383313.3412236)
- **概要**:
  MMoEでは全Expertが全タスクに共有されるため、依然として「シーソー現象（片方のタスク性能が上がると他方が下がる現象）」が生じることを指摘。タスク固有Expertと共有Expertを明示的に分離し、多層にプログレッシブ抽出する構造（CGC / PLE）を提案。
- **読む理由**: MMoEの直接的な後継モデルであり、現在のマルチタスク推薦における最重要ベースラインを理解するため。

### 📄 SNR: Sub-Network Routing for Flexible Parameter Sharing in Multi-Task Learning
- **著者**: Jiaqi Ma, Zhe Zhao, Jilin Chen, Ang Li, Lichan Hong, Ed H. Chi (Google)
- **発表**: AAAI 2019
- **概要**:
  MMoEの同一著者グループによる後続研究。Expert間の接続を階層的なサブネットワークとして捉え、潜在変数（確率的ルーティング）により層を跨いだ柔軟なパラメータ共有構造を自動学習する。
- **読む理由**: MMoEの「1層のExpert選択」から「多層サブネットワークのルーティング」への発展を辿るため。

### 📄 DSelect-k: Differentiable Selection in the Mixture of Experts with Applications to Multi-Task Learning
- **著者**: Hussein Hazimeh, Zhe Zhao, Aakanksha Chowdhery, Maheswaran Sathiamoorthy, Yihua Chen, Rahul Mazumder, Lichan Hong, Ed Chi (Google / MIT)
- **発表**: NeurIPS 2021 (arXiv:2106.03760)
- **概要**:
  MMoEのDenseなSoftmaxゲートや従来の不連続なTop-kゲートに代わり、微分可能かつ連続的なバイナリエンコーディングを用いて上位 $k$ 個のExpertをスパース選択する手法を提案。計算効率とタスク分離性能を両立する。
- **読む理由**: MMoEのゲート機構をスパース化・高速化しつつ学習安定性を高める数理アプローチを学ぶため。

---

## 3. Two-Towerモデル・大規模マルチタスク推薦への拡張

### 📄 Mixture of Virtual-Kernel Experts for Multi-Objective User Profile Modeling (MVKE)
- **著者**: Zhenhui Xu, Meng Zhao, Liqun Liu, Lei Xiao, Xiaopeng Zhang, Bifeng Zhang (Tencent)
- **発表**: ACM SIGKDD 2022 (arXiv:2106.07356)
- **概要**:
  MMoEのアイデアをTwo-Tower型のユーザープロファイルモデリングへ拡張し、Virtual-Kernel Expert（VKE）とゲート融合によって、複数目的のユーザー表現学習とタワー間情報連携を単一モデルで実現。
- **読む理由**: Ranking段で発展したMMoEをTwo-Tower（Retrieval）アーキテクチャへ統合する具体設計を学ぶため。
