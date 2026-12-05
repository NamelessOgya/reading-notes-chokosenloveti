# 抽出されたLaTeXテーブル

以下のテーブル構造をLLMやPandas等でMarkdown化する際の入力基板として利用できます。

## Table 1
```latex
\begin{table*}
  \caption{Performance on the consumption task in consumption + engagement task group}
  \label{tab:consum_eng1}
  \begin{tabular}{ccccc}
    \toprule
    Models&NE diff @10B examples&NE diff @30B examples&NE diff @70B examples& Test NE diff\\
    \midrule
    Shared-bottom & - & - & - & -\\
    MMoE & -0.334\% & -0.421\% & -0.498\% &-0.481\%\\
    ML-MMoE & -0.307\% & -0.400\% & -0.480\% &-0.463\%\\
    PLE & -0.162\% & -0.385\% & -0.482\% & -0.448\%\\
    AdaTT & \textbf{-0.391\%} & \textbf{-0.464\%} & \textbf{-0.526\%} & \textbf{-0.508\%}\\
    \midrule
    Cross-stitch & -0.024\% &-0.133\% &-0.166\% & -0.140\% \\
    AdaTT-sp (single task expert) & \textbf{-0.259\%} & \textbf{-0.261\%} & \textbf{-0.277\%} &\textbf{-0.231\%}\\
  \bottomrule
\end{tabular}
\end{table*}
```

## Table 2
```latex
\begin{table*}
  \caption{Performance on the engagement task in consumption + engagement task group}
  \label{tab:consum_eng2}
  \begin{tabular}{ccccc}
    \toprule
    Models&NE diff @10B examples&NE diff @30B examples&NE diff @70B examples& Test NE diff\\
    \midrule
    Shared-bottom & - & - & - & -\\
    MMoE & -0.370\% & -0.436\% &-0.542\% &-0.532\% \\
    ML-MMoE & -0.260\% & -0.386\% & -0.496\% &-0.494\%\\
    PLE & -0.360\% & -0.627\% & -0.698\% & -0.691\%\\
    AdaTT & \textbf{-0.677\%} & \textbf{-0.795\%} & \textbf{-0.845\%} & \textbf{-0.863\%}\\
    \midrule
    Cross-stitch & -0.046\% &-0.197\% &-0.232\% & -0.225\% \\
    AdaTT-sp (single task expert) & \textbf{-0.393\%} & \textbf{-0.367\%} & \textbf{-0.397\%} &\textbf{-0.362\%}\\
  \bottomrule
\end{tabular}
\end{table*}
```

## Table 3
```latex
\begin{table}
  \caption{Performance on the consumption task group}
  \label{tab:taskGroup2}
  \begin{tabular}{ccc}
    \toprule
    Models & task 1 NE diff & task 2 NE diff\\
    \midrule
    Shared-bottom & - & -\\
    MMoE & -0.343\% & -0.372\% \\
    ML-MMoE & -0.415\% & -0.372\% \\
    PLE & -0.446\% & -0.368\% \\
    AdaTT & \textbf{-0.487}\% & \textbf{-0.443}\% \\
    \toprule
    Cross-stitch & -0.170\% & -0.136\% \\
    AdaTT-sp (single task expert) & \textbf{-0.233\%} & \textbf{-0.194\%} \\
  \bottomrule
\end{tabular}
\end{table}
```

## Table 4
```latex
\begin{table*}
  \caption{Model performance on the group of 5 tasks}
  \label{tab:freq}
  \begin{tabular}{ccccc}
    \toprule
    Models&Consumption task 1&Consumption task 2 &Consumption task 3 &Engagement task 1\\
    ~&MSE diff & NE diff & NE diff &NE diff\\
    \midrule
    Shared-bottom & - & - & - & -\\
    MMoE & -0.770\% & -0.632\% &-0.708\% &-1.182\% \\
    ML-MMoE & -0.697\% & -0.608\% & -0.685\% &-1.013\%\\
    PLE & -0.697\% & -0.599\% & -0.698\% & -1.221\%\\
    AdaTT & \textbf{-0.873\%} & \textbf{-0.738\%} & \textbf{-0.815\%} & \textbf{-1.346\%}\\
    \midrule
    Cross-stitch & -0.520\% &-0.454\% &-0.486\% & -0.818\% \\
    AdaTT-sp (single task expert) & \textbf{-0.613\%} & \textbf{-0.543\%} & \textbf{-0.589\%} &\textbf{-0.930\%}\\
  \bottomrule
\end{tabular}
\end{table*}
```

## Table 5
```latex
\begin{table*}
  \caption{Performance on 3 tasks of UCI Census income dataset. We compare PLE, ML-MMoE and AdaTT using 2-level fusion. Expert and task tower networks are single-layer MLPs and their hidden dimensions are listed. The AdaTT-sp setup, which solely utilizes task-specific experts, enables AdaTT to achieve its optimal results.}
  \label{tab:census}
  \begin{tabular}{cccccccc}
    \toprule
    Model& total experts&expert hidden dimensions&task tower hidden dimension& task 1 AUC&task 2 AUC&task 3 AUC\\
    \midrule
    ML-MMoE & 6& 128, 64& 32&0.8729 & 0.9178 & 0.9731\\
    PLE & 6& 128, 64& 32&0.8683 & 0.9164 & 0.9697\\
    AdaTT &6& 128, 64&32&\textbf{0.8766} & \textbf{0.9202} & \textbf{0.9783}\\
    \midrule
    ML-MMoE &9& 96, 48& 32&0.8688 & 0.9139 & 0.9730\\
    PLE &9& 96, 48& 32&0.8645 & 0.9134 & 0.9680\\
    AdaTT &9& 96, 48&32& \textbf{0.8744} & \textbf{0.9174} & \textbf{0.9786}\\
  \bottomrule
\end{tabular}
\end{table*}
```

## Table 6
```latex
\begin{table*}
  \caption{Ablation study on the $NativeExpertLF$ module. The performance degradation on every task demonstrates the importance of residual mechanism with separate fusion.}
  \label{tab:ResAblation}
  \begin{tabular}{ccccc}
    \toprule
    Models&Consumption task 1 MSE diff&Consumption task 2 NE diff&Consumption task 3 NE diff&Engagement task 1 NE diff\\
    \midrule
    AdaTT & - & - & - & -\\
    AdaTT (ablated) & +0.158\% & +0.107\% & +0.107\% & +0.222\% \\
   \bottomrule
\end{tabular}
\end{table*}
```

## Table 7
```latex
\begin{table*}
  \caption{AdaTT's performance with different number of experts per task.}
  \label{tab:hyperExp}
  \begin{tabular}{ccccc}
    \toprule
    Number of experts &Consumption task 1 &Consumption task 2 &Consumption task 3 &Engagement task 1\\
    ~ per task & MSE diff&NE diff&NE diff&NE diff\\
    \midrule
    1 & - & - & - & -\\
    2 & -0.171\%&-0.150\% &-0.159\%&-0.075\%\\
    3 & -0.248\%&-0.203\%&-0.239\%&-0.296\%\\
    4 & -0.260\%& -0.230\% & -0.273\% &-0.398\%\\
  \bottomrule
\end{tabular}
\end{table*}
```

## Table 8
```latex
\begin{table*}
  \caption{Results of AdaTT's performance as the fusion level increases. We denote each fusion level's expert hidden dimensions in the first column.}
  \label{tab:FusionLevel}
  \begin{tabular}{ccccc}
    \toprule
    expert &Consumption task 1 &Consumption task 2 &Consumption task 3 &Engagement task 1\\
    hidden dimensions  & MSE diff&NE diff&NE diff&NE diff\\
    \midrule
    256, 128&-&-&- & -\\
    512, 256, 128 & -0.225\%&-0.242\% &-0.284\%&-0.409\%\\
    1024, 512, 256, 128 & -0.503\%&-0.448\%&-0.522\%&-0.619\%\\
    2048, 1024, 512, 256, 128 & -0.664\% &-0.587\% &-0.655\%& -0.766\%\\
  \bottomrule
\end{tabular}
\end{table*}
```

