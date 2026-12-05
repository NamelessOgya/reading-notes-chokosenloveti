# 抽出されたLaTeXテーブル

以下のテーブル構造をLLMやPandas等でMarkdown化する際の入力基板として利用できます。

## Table 1
```latex
\begin{table*}[t!]
\centering
\caption{Offline results (\%) (AUC and GAUC) on Short-Video services at Kuaishou.}
% \setlength{\tabcolsep}{9.5pt}{
\resizebox{\linewidth}{!}{
\begin{tabular}{l|cccccccccccccccc|c}
\toprule
\multirow{2}{*}{\textbf{Model}} & \multicolumn{2}{c}{\textbf{Effective-view}} & \multicolumn{2}{c}{\textbf{Long-view}} & \multicolumn{2}{c}{\textbf{Click}} & \multicolumn{2}{c}{\textbf{Like}} & \multicolumn{2}{c}{\textbf{Comment}} & \multicolumn{2}{c}{\textbf{Collect}} & \multicolumn{2}{c}{\textbf{Forward}} & \multicolumn{2}{c|}{\textbf{Follow}} & \multirow{2}{*}{\textbf{\#Params}}         
\\  & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC &\\
\midrule
MMoE & 77.56 & 71.90 & 82.91 & 77.04 & 73.43 & 69.38 & 96.94 & 84.85 & 92.44 & 78.55 & 92.85 & 80.12 & 92.44 & 76.75 & 95.42 & 84.30 & 224.70Mil \\
\midrule
MMoE* & 77.66 & 72.03 & 82.98 & 77.15 & 73.66 & 69.62 & 96.96 & 84.97 & 92.49 & 78.68 & 92.91 & 80.27 & 92.53 & 76.93 & 95.50 & 84.51 & 224.85Mil \\
CGC* w/o shared & 77.72 & 72.10 & 83.03 & 77.21 & 73.84 & 69.85 & \underline{97.02} & 85.11 & 92.51 & 78.76 & 93.03 & 80.51 & 92.67 & 77.12 & 95.57 & 84.70 & 279.43Mil \\
CGC* & 77.72 & 72.11 & 83.04 & 77.23 & 73.88 & 69.89 & \underline{97.02} & 85.12 & 92.51 & 78.78 & 93.03 & 80.53 & 92.68 & 77.16 & 95.59 & 84.76 & 325.83Mil  \\
PLE* & 77.74 & 72.14 & 83.04 & 77.24 & \underline{73.92} & \underline{69.92} & \underline{97.02} & \underline{85.15} & \underline{92.54} & \underline{78.82} & \underline{93.05} & \underline{80.57} & \underline{92.70} & \underline{77.22} & \underline{95.61} & \underline{84.80} & 351.29Mil \\
AdaTT* & \underline{77.76} & \underline{72.16} & \underline{83.07} & \underline{77.27} & 73.84 & 69.83 & 97.01 & 85.12 & 92.53 & 78.79 & 92.98 & 80.45 & \underline{92.70} & 77.18 & 95.59 & 84.73 & 305.01Mil \\
HoME & \textbf{77.87} & \textbf{72.34} & \textbf{83.19} & \textbf{77.42} & \textbf{73.95} & \textbf{69.98} & \textbf{97.03} & \textbf{85.23} & \textbf{92.61} & \textbf{79.03} & \textbf{93.12} & \textbf{80.77} & \textbf{92.76} & \textbf{77.42} & \textbf{95.64} & \textbf{84.87} & 292.24Mil \\
\midrule
\textbf{Improve over MMoE} & +0.31 & +0.44 & +0.28 & +0.38 & +0.52 & +0.60 & +0.09 & +0.38 & +0.17 & +0.48 & +0.27 & +0.65 & +0.32 & +0.67 & +0.22 & +0.57 & - \\
%\textbf{Improve over best baseline} & +0.11 & +0.18 & +0.12 & +0.15 & +0.03 & +0.06 & +0.01 & +0.08 & +0.07 & +0.21 & +0.07 & +0.20 & +0.06 & +0.20 & +0.03 & +0.07 & - \\
\midrule
\midrule
HoME w/o fg2 & 77.85 & 72.30 & 83.16 & 77.39 & 73.94 & 69.95 & 97.02 & 85.19 & 92.60 & 78.99 & 93.10 & 80.71 & 92.74 & 77.34 & 95.62 & 84.83 & 268.18Mil \\
HoME w/o fg & 77.78 & 72.22 & 83.11 & 77.32 & 73.89 & 69.89 & 97.01 & 85.15 & 92.58 & 78.91 & 93.06 & 80.62 & 92.70 & 77.24 & 95.60 & 84.77 & 204.51Mil\\
HoME w/o fg-sg & 77.77 & 72.19 & 83.09 & 77.29 & 73.83 & 69.83 & 97.02 & 85.14 & 92.58 & 78.90 & 93.05 & 80.60 & 92.70 & 77.22 & 95.60 & 84.75 & 202.38Mil \\
HoME w/o fg-sg-mask & 77.63 & 72.01 & 82.96 & 77.13 & 73.68 & 69.65 & 96.98 & 84.98 & 92.47 & 78.61 & 92.95 & 80.35 & 92.54 & 76.97 & 95.51 & 84.52 & 202.70Mil \\
\bottomrule
\end{tabular}
}
% }
\small
For a fair comparison, baselines remarked with `*' are equipped with our \texttt{HoME\_Expert} as base Expert network. CGC* w/o shared removes shared experts and all gate networks of CGC*. For HoME, the `w/o fg2' and `w/o fg' variants ignore the second layer feature-gates and all feature-gates respectively; the `w/o sg' variant ignores all self-gates, the `w/o mask' variant keeps HoME architecture but all experts are shared. Best/runner-up results are marked \textbf{bold}/\underline{underlined}.
\label{mainoffline}
\end{table*}
```

## Table 2
```latex
\begin{table*}[t]
\centering
\caption{
Hyper-Parameter Sensitivity discussion of expert networks regarding the number of expert numbers.}
\vspace{-1mm}
% \setlength{\tabcolsep}{9.5pt}{
\resizebox{\linewidth}{!}{
\begin{tabular}{l|c|cccccccccccccccc|c}
\toprule
\multirow{2}{*}{\textbf{Variant}} & \multirow{2}{*}{\makecell{\textbf{Expert}\\\textbf{Number}}} & \multicolumn{2}{c}{\textbf{Effective-view}} & \multicolumn{2}{c}{\textbf{Long-view}} & \multicolumn{2}{c}{\textbf{Click}} & \multicolumn{2}{c}{\textbf{Like}} & \multicolumn{2}{c}{\textbf{Comment}} & \multicolumn{2}{c}{\textbf{Collect}} & \multicolumn{2}{c}{\textbf{Forward}} & \multicolumn{2}{c|}{\textbf{Follow}} & \multirow{2}{*}{\textbf{\#Parameter}} 
\\  & & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC\\
\midrule
\multirow{4}{*}{\makecell{HoME w/o fg}} & 1 & 77.78 & 72.22 & 83.11 & 77.32 & 73.89 & 69.89 & 97.01 & 85.15 & 92.58 & 78.91 & 93.06 & 80.62 & 92.70 & 77.24 & 95.60 & 84.77 & 204.51Mil     \\
\multirow{4}{*}{} & 2 & 77.81 & 72.26 & 83.13 & 77.36 & 73.90 & 69.92 & 97.02 & 85.18 & 92.59 & 78.94 & 93.08 & 80.68 & 92.72 & 77.28 & 95.62 & 84.80 & 243.28Mil      \\
\multirow{4}{*}{} & 3 & 77.83 & 72.29 & 83.15 & 77.37 & 73.94 & 69.93 & \textbf{97.03} & 85.19 & 92.60 & 78.97 & 93.10 & 80.73 & 92.74 & 77.33 & 95.63 & 84.85 & 282.04Mil      \\
\multirow{4}{*}{} & 4 & \textbf{77.85} & \textbf{72.31} & \textbf{83.17} & \textbf{77.40} & \textbf{73.96} & \textbf{69.95} & \textbf{97.03} & \textbf{85.21} & \textbf{92.61} & \textbf{78.99} & \textbf{93.11} & \textbf{80.77} & \textbf{92.76} & \textbf{77.38} & \textbf{95.66} & \textbf{84.89} & 320.81Mil     \\

\bottomrule
\end{tabular}
}
% }
\label{ablationstudyexpert}
\end{table*}
```

## Table 3
```latex
\begin{table*}[t]
\centering
% \caption{Parameter Sensitivity discussion of Feature Gate regarding the number of LoRA.}
\caption{Hyper-Parameter Sensitivity discussion of Feature-Gate regarding the number of LoRA.}
\vspace{-1mm}
% \setlength{\tabcolsep}{9.5pt}{
\resizebox{\linewidth}{!}{
\begin{tabular}{l|c|cccccccccccccccc|c}
\toprule
\multirow{2}{*}{\textbf{Variant}} & \multirow{2}{*}{\makecell{\textbf{LoRA}\\\textbf{Number}}} & \multicolumn{2}{c}{\textbf{Effective-view}} & \multicolumn{2}{c}{\textbf{Long-view}} & \multicolumn{2}{c}{\textbf{Click}} & \multicolumn{2}{c}{\textbf{Like}} & \multicolumn{2}{c}{\textbf{Comment}} & \multicolumn{2}{c}{\textbf{Collect}} & \multicolumn{2}{c}{\textbf{Forward}} & \multicolumn{2}{c|}{\textbf{Follow}} & \multirow{2}{*}{\textbf{\#Parameter}} 
\\  & & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC & AUC & GAUC\\
\midrule
\multirow{4}{*}{\makecell{HoME w/o fg2}} & 1 & 77.83 & 72.27 & 83.14 & 77.36 & 73.89 & 69.92 & 97.00 & 85.17 & 92.58 & 78.95 & 93.09 & 80.69 & 92.72 & 77.31 & 95.61 & 84.80 & 268Mil \\
\multirow{4}{*}{} & 2 & \textbf{77.85} & \textbf{72.30} & \textbf{83.16} & \textbf{77.39} & \textbf{73.94} & \textbf{69.95} & \textbf{97.02} & \textbf{85.19} & \textbf{92.60} & \textbf{78.99} & 93.10 & \textbf{80.71} & \textbf{92.74} & \textbf{77.34} & \textbf{95.62} & \textbf{84.83} & 268Mil   \\
\multirow{4}{*}{} & 4 & 77.84 & 72.29 & \textbf{83.16} & 77.37 & 73.91 & 69.94 & 97.01 & 85.18 & 92.59 & 78.97 & \textbf{93.11} & \textbf{80.71} & 92.73 & \textbf{77.34} & 95.61 & 84.80 & 268Mil      \\
\multirow{4}{*}{} & 6 & 77.84 & 72.28 & 83.15 & \textbf{77.39} & 73.91 & 69.94 & 97.00 & 85.17 & 92.59 & 78.96 & 93.10 & \textbf{80.71} & 92.73 & 77.32 & 95.61 & 84.82 & 268Mil     \\

\bottomrule
\end{tabular}
}
% }
\label{ablationstudylora}
\end{table*}
```

## Table 4
```latex
\begin{table*}[t]
\footnotesize
\centering
\setlength{\tabcolsep}{7pt}{
% \resizebox{\linewidth}{!}{
\caption{Online A/B testing results of Short-Video services at Kuaishou.}
\vspace{-1mm}
\begin{tabular}{l|c|ccccccccc}
\toprule
\multirow{2}{*}{Applications} &\multirow{2}{*}{Groups}                    & \multicolumn{3}{c}{Watching-Time Metrics}                    & \multicolumn{6}{c}{Interaction Metrics}                                                                    \\
\cmidrule(r){3-5}  \cmidrule(r){6-11}
                                     & &Average Play-time & Play-time   & Video View                  & Click                     & Like                   & Comment                  & Collect & Forward    &Follow                 \\
\midrule
\multirow{2}{*}{\makecell{Kuaishou\\Single Page}} & Young People  & \textbf{+0.770\%}        & \textbf{+1.041\%}         & \textbf{+0.547\%}                  & \textbf{-}         & \textbf{+1.036\%}         & \textbf{+2.124\%} & \textbf{+2.048\%}     & \textbf{+2.390\%}  & \textbf{+2.741\%}   \\
\multirow{2}{*}{} & Total    & \textbf{+0.311\%}         & \textbf{+0.636\%}         & \textbf{+0.059\%}                  & \textbf{-}         & \textbf{+0.601\%}         & \textbf{+1.966\%} & \textbf{+0.548\%}  & \textbf{+2.008\%} & \textbf{+1.351\%} \\
\midrule
\multirow{2}{*}{\makecell{Kuaishou Lite\\Single Page}} & Young People  & \textbf{+0.512\%}         & \textbf{+0.729\%}         & -0.215\%                  & \textbf{-}         & \textbf{+0.198\%}         & \textbf{+1.533\%} & \textbf{+1.049\%}    & \textbf{+5.241\%}   & \textbf{+1.910\%}   \\
\multirow{2}{*}{} & Total    & \textbf{+0.474\%}         & \textbf{+0.735\%}         & -0.173\%                  & \textbf{-}         & \textbf{+0.192\%}         & \textbf{+1.726\%} & \textbf{+0.856\%}  & \textbf{+2.245\%} & \textbf{+1.366\%}  \\
\midrule

\multirow{2}{*}{\makecell{Kuaishou\\Double Page}} & Young People  & \textbf{+0.311\%}         & \textbf{+0.645\%}         & \textbf{+0.498\%}     & \textbf{-}         & \textbf{+1.175\%}         & \textbf{+3.244\%} & \textbf{+1.209\%}    & \textbf{+0.717\%}  & \textbf{+0.882\%}    \\
\multirow{2}{*}{} & Total    & \textbf{+0.169\%}         & \textbf{+1.283\%}         & \textbf{+0.882\%}       & \textbf{+0.945\%}         & \textbf{+0.483\%}         & \textbf{+0.495\%} & \textbf{+1.678\%}  & \textbf{+0.795\%}  & \textbf{+0.911\%}   \\


\bottomrule
\end{tabular}
% }
\label{mainonline}
}
\end{table*}
```

