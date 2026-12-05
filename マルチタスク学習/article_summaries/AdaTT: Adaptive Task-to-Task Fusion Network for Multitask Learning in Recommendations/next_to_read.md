# 次に読むべき論文 (Next to Read)

本リストは、OpenAlex API により実在が確認された **`AdaTT: Adaptive Task-to-Task Fusion Network for Multitask Learning in Recommendations` (KDD 2023, 被引用数 52 件)** を引用している後続論文（Cited by）の中から、AdaTT のアーキテクチャを発展させた研究や、異なる角度からマルチタスク推薦の課題に取り組んだ重要論文を厳選したものである。

## 1. AdaTT 以降の MoE / 階層型マルチタスク推薦アーキテクチャの発展

1. **HoME: Hierarchy of Multi-Gate Experts for Multi-Task Learning at Kuaishou**
   - **著者**: Xu Wang, Jiangxia Cao, Zhiyi Fu, Kun Gai, Guorui Zhou
   - **発表**: ACM SIGKDD 2025 (DOI: `10.1145/3690624.3709416`)
   - **選定理由**: Kuaishou の大規模ショート動画推薦システムにおいて、MMoE / PLE / AdaTT などの MoE 系マルチタスク学習モデルを実運用する中で観測された「Expert Collapse（エキスパートの出力分布の偏り・機能停止）」などの異常現象を分析し、階層型マルチゲートエキスパート構造によってこれを解決する実践的発展研究。AdaTT と同じショート動画推薦領域での大規模産業知見が得られる。

2. **M3oE: Multi-Domain Multi-Task Mixture-of-Experts Recommendation Framework**
   - **著者**: Zijian Zhang, Shuchang Liu, Jiaao Yu, Qingpeng Cai, Xiangyu Zhao, et al.
   - **発表**: ACM SIGIR 2024 (DOI: `10.1145/3626772.3657686`)
   - **選定理由**: AdaTT が単一ドメイン内の複数タスク間の適応的融合に焦点を当てたのに対し、実世界の推薦システムで直面する「マルチドメイン × マルチタスク」の同時最適化へ MoE フレームワークを拡張した代表作。ドメイン間・タスク間の知識マッピングと適応的融合の設計を比較する上で重要。

3. **SMES: Towards Scalable Multi-Task Recommendation via Expert Sparsity**
   - **著者**: Yukun Zhang, Si Dong, Xu Wang, Bo Chen, et al.
   - **発表**: arXiv 2026 (`2602.09386`, DOI: `10.48550/arxiv.2602.09386`)
   - **選定理由**: AdaTT のハイパーパラメータ解析でも示されたモデルスケーリング（エキスパート数や層数の増加）に伴うオンライン推論コストの増大や、疎なラベル分布を持つタスクでの収穫逓減という課題に対し、エキスパートのスパース化（Expert Sparsity）によってスケーラブルなマルチタスク推薦を実現する最新アプローチ。

## 2. 異なる角度からのアプローチ（タスク依存構造・情報分離・NAS・勾配最適化）

4. **Touch the Core: Exploring Task Dependence Among Hybrid Targets for Recommendation**
   - **著者**: Xing Jia Tang, Yang Qiao, Fuyuan Lyu, Dugang Liu, Xiuqiang He
   - **発表**: ACM RecSys 2024 (DOI: `10.1145/3640457.3688101`)
   - **選定理由**: AdaTT の実験でも扱われた「離散的な分類タスク（クリック等）」と「連続的な回帰タスク（視聴時間・収益などのコア指標）」が混在するハイブリッドターゲット設定において、タスク間の依存構造をより明示的にモデル化するアプローチ。

5. **Multi-Task Recommendation with Task Information Decoupling**
   - **著者**: Ruiran Yan, Rui Fan, Defu Lian
   - **発表**: ACM CIKM 2024 (DOI: `10.1145/3627673.3679621`)
   - **選定理由**: MoE ベースの暗黙的なルーティングが引き起こす負の転移や共有パラメータ上の勾配衝突に対し、AdaTT のような残差ゲート融合とは異なる角度から「タスク情報の明示的なデカップリング（分離）」によって汎化性能を高める手法。

6. **Automatic Multi-Task Learning Framework with Neural Architecture Search in Recommendations**
   - **著者**: Shen Jiang, Guanghui Zhu, Yue Wang, Chunfeng Yuan, Yihua Huang
   - **発表**: ACM SIGKDD 2024 (DOI: `10.1145/3637528.3671715`)
   - **選定理由**: AdaTT は均質な MLP エキスパートと固定の接続トポロジを前提に重みを動的調整するが、本研究はタスク相関の複雑さや異種エキスパート構造の必要性に着目し、Neural Architecture Search (NAS) によってエキスパート共有モードと異種エキスパート構造自体を自動探索する。

7. **GradCraft: Elevating Multi-task Recommendations through Holistic Gradient Crafting**
   - **著者**: Yimeng Bai, Yang Zhang, Fuli Feng, Jing Lu, Xiaoxue Zang, Chenyi Lei, Yang Song
   - **発表**: ACM SIGKDD 2024 (DOI: `10.1145/3637528.3671585`)
   - **選定理由**: AdaTT がアーキテクチャ設計（モデル構造）側からタスク競合を解決するのに対し、推薦システム特有のタスク特性を踏まえて勾配の大きさ（magnitude）と大域的方向（global direction）のバランスを動的に調整する最適化手法からのアプローチ。AdaTT と直交・併用可能な技術として理解する価値が高い。

## 3. 分野全体の俯瞰サーベイ

8. **Multi-Task Deep Recommender Systems: A Survey**
   - **著者**: Yuhao Wang, Ha Tsz Lam, Yi Wong, Ziru Liu, Wanyu Wang, et al.
   - **発表**: ACM Computing Surveys (DOI: `10.1145/3846376`)
   - **選定理由**: AdaTT を含む深層マルチタスク推薦システム（MTDRS）のアーキテクチャ、最適化手法、タスク関係モデリングを体系的に整理した包括的サーベイ。AdaTT の学術的位置づけと最新動向を俯瞰するのに最適。
