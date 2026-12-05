# 次に読むべき論文リスト（Next to Read）

対象論文『**HoME: Hierarchy of Multi-Gate Experts for Multi-Task Learning at Kuaishou**』（arXiv:2408.05430, OpenAlex ID: `W4409158136`）を実際に引用している後続論文（Cited by：OpenAlex 上で 59 件確認）の中から、HoME の手法を発展させている研究および異なる角度からアプローチしている主要論文を厳選して列挙する。

---

## 1. HoME の課題を直接発展・拡張する研究（MoE マルチタスク学習の高度化）

1. **SMES: Towards Scalable Multi-Task Recommendation via Expert Sparsity**
   - **著者**: Yukun Zhang, Si Dong, Xu Wang, et al.
   - **発表**: ACM SIGKDD 2026 / arXiv:2602.09386 ([DOI](https://doi.org/10.1145/3770855.3818483))
   - **選定理由**: HoME の筆頭著者（Xu Wang）らが関わる直接的な後続研究。HoME が示したスケーリング則をさらに推し進めるにあたり、単純なパラメータ拡張が招くオンライン推論コスト増とスパースタスクでの収穫逓減（ラベル分布の偏りとのミスマッチ）を「エキスパートのスパース化（Expert Sparsity）」によって解決しようとしている。

2. **Dynamic Experts Synergy for Multi-Task Recommendation**
   - **著者**: Haotian Wu, Yingpeng Du, Zhu Sun, et al.
   - **発表**: The Web Conference (WWW) 2026 ([DOI](https://doi.org/10.1145/3774904.3792593))
   - **選定理由**: マルチタスク MoE において、高いゲート重みを持つ「リーダーエキスパート」と低いゲート重みを持つ「補助エキスパート」の役割の違いに着目した研究。HoME がゲート重みの均衡化・崩壊防止に焦点を当てたのに対し、低重みエキスパートに含まれる補完的知識を動的なシナジー機構で引き出す新たな視点を提供する。

3. **SCOPE: Scalable Cross-Task Orthogonal Progressive Experts for Multi-Task Learning in Recommendations**
   - **著者**: Z L Yang, Wei Xu, Li Li, et al.
   - **発表**: ACM SIGIR 2026 ([DOI](https://doi.org/10.1145/3805712.3808413))
   - **選定理由**: 多層プログレッシブエキスパート（PLE・HoME 系）のタスク間表現の重複やスケーラビリティの課題に対し、タスク間の直交性（Orthogonality）を導入したスケーラブルなエキスパート設計を提案している。

4. **MoEFormer: A Unified Mixture-of-Experts and Transformer Architecture for Multi-Domain Recommendation**
   - **著者**: Honghao Li, Zihan Lin, Jiapeng Xu, et al.
   - **発表**: ACM CIKM 2026 ([DOI](https://doi.org/10.1145/3799682.3841007))
   - **選定理由**: マルチドメイン推薦（MDR）における MoE の「Expert Load Collapse（特定エキスパートへの過集中と他エキスパートの学習不足）」という HoME と共通の課題に対し、MoE と Transformer を統合したアーキテクチャで解決を図るアプローチ。

---

## 2. 異なる角度・隣接ステージからのアプローチ

5. **Pantheon: Personalized Multi-objective Ensemble Sort via Iterative Pareto Policy Optimization**
   - **著者**: Jiangxia Cao, Pengbo Xu, Yin Cheng, et al.
   - **発表**: arXiv:2505.13894 ([DOI](https://doi.org/10.48550/arxiv.2505.13894))
   - **選定理由**: HoME の共著者ら（Kuaishou）による、HoME の後段にあたる「複数 XTR の統合（Ensemble Sort / 原著 Eq. (3)）」を扱う研究。人手による重み調整（$\alpha, \beta, \gamma$）から脱却し、ランキングモデルと同時学習するパレート最適ポリシー最適化によってパーソナライズされた多目的統合を実現している。

6. **CSMF: Cascaded Selective Mask Fine-Tuning for Multi-Objective Embedding-Based Retrieval**
   - **著者**: Hao Deng, Haibo Xing, Kanefumi Matsuyama, et al.
   - **発表**: ACM SIGIR 2025 ([DOI](https://doi.org/10.1145/3726302.3729939))
   - **選定理由**: HoME がランキング段階のマルチタスク学習を対象としたのに対し、その前段である候補生成（Embedding-Based Retrieval）段階にカスケード型の選択的マスク（Selective Mask）を導入し、データスパース性と計算コスト増を抑えながら多目的検索を実現する別ステージからのアプローチ。

7. **MTmixAtt: Integrating Mixture-of-Experts with Multi-Mix Attention for Large-Scale Recommendation**
   - **著者**: Xianyang Qi, Yuan Tian, Zhang-Zhi Hu, et al.
   - **発表**: arXiv:2510.15286 ([DOI](https://doi.org/10.48550/arxiv.2510.15286))
   - **選定理由**: HoME が人手の事前知識に基づく階層マスク（視聴系 vs. インタラクション系）を採用したのに対し、MoE と Multi-Mix Attention を統合することで、手動特徴量設計やシナリオ固有設計に依存しない統一的なクロスシナリオ大規模ランキングを目指すアプローチ。

8. **IntHQ: Task-Interactive Hierarchical Query on Dual-Stream Representations for Generative Recommendation**
   - **著者**: Junjie Sun, Longfei Xu, Huimin Yan, et al.
   - **発表**: arXiv:2608.09634 ([DOI](https://doi.org/10.48550/arxiv.2608.09634))
   - **選定理由**: 識別型マルチタスク学習（HoME 等）から生成型推薦（Generative Recommendation）パラダイムへと視点を移し、デュアルストリーム表現上の階層的クエリによって異種マルチタスクを統合的に扱う最新アプローチ。

---

## 3. 分野全体を俯瞰するサーベイ論文

9. **Advances and challenges of multi-task learning method in recommender systems: A survey**
   - **著者**: Mingzhu Zhang, Ruiping Yin, Zhen Yang, et al.
   - **発表**: Neurocomputing, 2025 ([DOI](https://doi.org/10.1016/j.neucom.2025.132510))
   - **選定理由**: 推薦システムにおけるマルチタスク学習の最新動向と課題を体系的に整理したサーベイ論文。HoME を含む最新の産業界 MoE アーキテクチャの位置づけを俯瞰するのに適している。
