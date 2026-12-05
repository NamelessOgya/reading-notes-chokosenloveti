# 抽出されたLaTeXテーブル

以下のテーブル構造をLLMやPandas等でMarkdown化する際の入力基板として利用できます。

## Table 1
```latex
\begin{table}[htbp]
%\def\arraystretch{1.1}
\centering
\caption{\small{Test loss (with standard error) and average number of selected experts on  MovieLens. The parameter $\alpha$ is the weight of Task 1's loss (see text for details). The test loss is  multiplied by $10^4$.}}
\label{table:movielens}
\resizebox{0.9\columnwidth}{!}{
\begin{tabular}{c|l|cc|cc|cc|}
\cline{3-8}
\multicolumn{1}{l}{}                                                                                & \multirow{2}{*}{} & \multicolumn{2}{c|}{$\alpha = 0.1$} & \multicolumn{2}{c|}{$\alpha = 0.5$} & \multicolumn{2}{c|}{$\alpha = 0.9$} \\
\multicolumn{1}{l}{}                                                                                &                         & Loss                & Experts       & Loss                & Experts       & Loss                  & Experts     \\ \hline
\multicolumn{1}{|c|}{\multirow{3}{*}{\begin{tabular}[c]{@{}c@{}}Static\end{tabular}}}      & DSelect-k           & $4015 \pm 5$        & 2.7           & $\bm{3804} \pm 3$        & \bm{$1.5$}           & ${3690} \pm 2$          & \bm{$1.3$}        \\
\multicolumn{1}{|c|}{}                                                                               & Top-k          & $\bm{4012} \pm 4$        & \bm{$2.0$}           & $3818 \pm 2$        & 2.0           & $3693 \pm 6$          & 2.0         \\
\multicolumn{1}{|c|}{}                                                                               & Gumbel Softmax & $4171 \pm 3$        & 2.7           & $3898 \pm 2$        & 2.6           & $\bm{3688} \pm 4$          & 3.6         \\ \hline
\multicolumn{1}{|c|}{\multirow{2}{*}{\begin{tabular}[c]{@{}c@{}}Per-example\end{tabular}}} & DSelect-k      & $\bm{4006} \pm 6$        & \bm{$1.5$}           & $\bm{3823} \pm 3$        & \bm{$1.2$}           & $\bm{3679} \pm 2$          & $\bm{1.1}$         \\
\multicolumn{1}{|c|}{}                                                                               & Top-k     & $4027 \pm 8$        & 2.0           & $3841 \pm 4$        & 2.0           & $3741 \pm 3$          & 2.0         \\ \hline
\multicolumn{1}{|c|}{\multirow{2}{*}{Baselines}}                                                     & Softmax MoE                 & $4090 \pm 1$        & 8.0           & $3960 \pm 3$        & 8.0           & $3847 \pm 10$      & 8.0         \\
\multicolumn{1}{|c|}{}                                                                               & Shared Bottom           & $4037 \pm 2$        & -             & $3868 \pm 2$        & -             & $3687 \pm 1$          & -           \\ \hline
\end{tabular}
}
\vspace{-0.2cm}
\end{table}
```

## Table 2
```latex
\begin{table*}[htbp]
\centering
\caption{\small{Test accuracy (with standard error) and number of selected experts on Multi-MNIST/Fashion.}}
\label{table:mnist}
\resizebox{0.94\columnwidth}{!}{
\begin{tabular}{cl|ccc|ccc|}
\cline{3-8}
\multicolumn{1}{l}{}                                                                                 &                & \multicolumn{3}{c|}{Multi-MNIST}              & \multicolumn{3}{c|}{Multi-Fashion MNIST}      \\
\multicolumn{1}{l}{}                                                                                 &                & Accuracy 1       & Accuracy 2       & Experts & Accuracy 1       & Accuracy 2       & Experts \\ \hline
\multicolumn{1}{|c|}{\multirow{3}{*}{\begin{tabular}[c]{@{}c@{}}Static\end{tabular}}}      & DSelect-k           & $\bm{92.56} \pm 0.03$ & $\bm{90.98} \pm 0.04$ & $\bm{1.7}$     & $\bm{83.78} \pm 0.05$ & $\bm{83.34} \pm 0.05$ & ${1.8}$     \\
\multicolumn{1}{|c|}{}                                                                               & Top-k          & $91.93 \pm 0.06$ & $90.03 \pm 0.08$ & 4       & $83.44 \pm 0.07$ & $82.66 \pm 0.08$ & 4       \\
\multicolumn{1}{|c|}{}                                                                               & Gumbel Softmax & $92.3 \pm 0.05$  & $90.63 \pm 0.05$ & 1.8     & $83.66 \pm 0.07$ & $83.28 \pm 0.05$ & $\bm{1.5}$     \\ \hline
\multicolumn{1}{|c|}{\multirow{2}{*}{\begin{tabular}[c]{@{}c@{}}Per-example\end{tabular}}} & DSelect-k           & $\bm{92.42}\pm 0.03$ & $\bm{90.7} \pm 0.03$  & $\bm{1.5}$     & $\bm{83.69} \pm 0.04$ & ${83.13} \pm 0.04$ & $\bm{1.5}$     \\
\multicolumn{1}{|c|}{}                                                                               & Top-k          & $92.27 \pm 0.03$ & $90.45 \pm 0.03$ & 4       & $83.66 \pm 0.04$ & $\bm{83.15} \pm 0.04$ & 4       \\ \hline
\multicolumn{1}{|c|}{\multirow{2}{*}{Baselines}}                                                     & Softmax MoE        & $92.61 \pm 0.03$ & $91.0 \pm 0.03$  & 8       & $83.48 \pm 0.04$ & $82.81 \pm 0.04$ & 8       \\
\multicolumn{1}{|c|}{}                                                                               & Shared Bottom  & $91.3 \pm 0.04$  & $89.47 \pm 0.04$ & -       & $82.05 \pm 0.05$ & $81.37 \pm 0.06$ & -       \\ \hline
\end{tabular}
}
\vspace{-0.2cm}
\end{table*}
```

## Table 3
```latex
\begin{table}[]
% \caption{Percentage of epochs required for the DSelect-k gates to converge on the MovieLens, Multi-MNIST, and Multi-Fashion MNIST datasets. }
% \centering
% \begin{tabular}{l|ccc|c|c|}
% \cline{2-6}
%                              & \multicolumn{3}{c|}{MovieLens}             & \multirow{2}{*}{Multi-MNIST} & \multirow{2}{*}{Multi-Fashion MNIST} \\
%                              & $\alpha=0.1$ & $\alpha=0.5$ & $\alpha=0.9$ &                              &                                      \\ \hline
% \multicolumn{1}{|l|}{Gate 1} & 0.02         & 0.02         & 0.01         & 41.9                         & 80.6                                 \\
% \multicolumn{1}{|l|}{Gate 2} & 22.7         & 18.8         & 0.07         & 42.8                         & 79.4                                 \\ \hline
% \end{tabular}
% \end{table}
```

## Table 4
```latex
\begin{table}[htbp]
\caption{\small{We report two statistics: (i) Percentage of training steps required for the DSelect-k gate to converge to a binary matrix, and (ii) the number of FLOPS needed by the DSelect-k based MoE during training relative to that of Top-k. The parameter $\alpha$ controls the weight assigned to task 1's loss in the MovieLens dataset---see Section 4.1 of the paper for more details.}}
\label{table:convergence}
\centering
\resizebox{0.85\columnwidth}{!}{
\begin{tabular}{l|ccc|c|c|}
\cline{2-6}
                             & \multicolumn{3}{c|}{MovieLens}             & \multirow{2}{*}{Multi-MNIST} & \multirow{2}{*}{Multi-Fashion} \\
                             & $\alpha=0.1$ & $\alpha=0.5$ & $\alpha=0.9$ &                              &                                      \\ \hline
\multicolumn{1}{|l|}{\% Training Steps until Binary $S(Z)$} & 11.37 &	9.39 & 0.04 & 42.33 & 80.02  \\
\multicolumn{1}{|l|}{FLOPS(DSelect-k)/FLOPS(Top-k)} & 1.5	& 1.2 &	0.6 & 0.8 &	1.2          \\ \hline
\end{tabular}
}
\end{table}
```

## Table 5
```latex
\begin{table*}[htbp]
%\def\arraystretch{1.1}
\centering
\caption{\small{Mean test loss for task 2 (T2) and accuracy for task 1 (T1) on MovieLens (standard error is shown next to each mean). The parameter $\alpha$ determines the weight of Task 1's loss (see text for details). The test loss is  multiplied by $10^4$.}}
\label{table:movie_lens_extra_table}
\resizebox{0.85\columnwidth}{!}{
\begin{tabular}{c|l|cc|cc|cc|}
\cline{3-8}
\multicolumn{1}{l}{}                                                                                & \multirow{2}{*}{} & \multicolumn{2}{c|}{$\alpha = 0.1$} & \multicolumn{2}{c|}{$\alpha = 0.5$} & \multicolumn{2}{c|}{$\alpha = 0.9$} \\
\multicolumn{1}{l}{}                                                                                &                         & T2 Loss                & T1 Accuracy       & T2 Loss                 & T1 Accuracy       & T2 Loss                   & T1 Accuracy     \\ \hline
\multicolumn{1}{|c|}{\multirow{3}{*}{\begin{tabular}[c]{@{}c@{}}Static\end{tabular}}}      & DSelect-k           & $4038 \pm 5$	&	$83.03 \pm 0.07$	&	$3926 \pm 6$	&	$83.86 \pm 0.02$	&	$3943 \pm 5$	&	$84.04 \pm 0.01$	\\
\multicolumn{1}{|c|}{}                                                                               & Top-k       &   $4056 \pm 4$	&	$84.09 \pm 0.05$	&	$4002 \pm 4$	&	$84.21 \pm 0.02$	&	$3884 \pm 4$	&	$84.17 \pm 0.02$	\\
\multicolumn{1}{|c|}{}                                                                               & Gumbel Softmax & $4172 \pm 2$	&	$80.76 \pm 0.04$	&	$4085 \pm 3$	&	$83.71 \pm 0.01$	&	$3878 \pm 4$	&	$84.17 \pm 0.02$	\\ \hline
\multicolumn{1}{|c|}{\multirow{2}{*}{\begin{tabular}[c]{@{}c@{}}Per-example\end{tabular}}} & DSelect-k      & $4030 \pm 7$	&	$83.03 \pm 0.12$	&	$3981 \pm 7$	&	$83.92 \pm 0.03$	&	$3932 \pm 1$	&	$84.07 \pm 0.02$	\\
\multicolumn{1}{|c|}{}                                                                               & Top-k     & $4057 \pm 9$	&	$83.28 \pm 0.1$	&	$3995 \pm 8$	&	$83.91 \pm 0.03$	&	$3914 \pm 4$	&	$84.05 \pm 0.01$	\\ \hline
\multicolumn{1}{|c|}{\multirow{2}{*}{Baselines}}                                                     & Softmax MoE                 & $4047 \pm 1$	&	$78.73 \pm 0.01$	&	$4028 \pm 3$	&	$83.56 \pm 0.01$	&	$3970 \pm 3$	&	$83.86 \pm 0.02$	\\
\multicolumn{1}{|c|}{}                                                                               & Shared Bottom           & $3993 \pm 2$	&	$79.06 \pm 0.02$	&	$3875 \pm 2$	&	$82.65 \pm 0.02$	&	$3991 \pm 2$	&	$84.01 \pm 0.01$	\\ \hline
\end{tabular}
}
\end{table*}
```

