# 抽出されたLaTeXテーブル

以下のテーブル構造をLLMやPandas等でMarkdown化する際の入力基板として利用できます。

## Table 1
```latex
\begin{table}[t]
    \small
    % \renewcommand\arraystretch{1}
    \centering
    \caption{Inference Latency on KuaiRand1K.}
    \resizebox{\linewidth}{!}{
    \begin{tabular}{c|c|c|c|c|c}
    \toprule
\multirow{2}{*}{} & \multirow{2}{*}{Single-Task} & \multirow{2}{*}{MMoE} & \multirow{2}{*}{PLE} & \multicolumn{2}{c}{STEM (ours)} \\
                  &                          &   &                       & \multicolumn{1}{c}{$d$=8}      & $d$=16      \\ \midrule
        Avg.AUC & 0.8433 & 0.8437 & 0.8435 & 0.8464 & 0.8465 \\ 
        $\Delta$AUC & -- & +0.0004 & +0.0002 & +0.0031 & +0.0032 \\\hline
        Latency & 3.14$\times${8} ms & 10.15 ms & 10.99ms & 11.25ms & 11.31ms \\\bottomrule
    \end{tabular}
    }
    \label{tab:latency_tiktok} 
\end{table}
```

## Table 2
```latex
\begin{table}[tp!]
\centering
\caption{The effect of input and stop gradient to gating network.}
\resizebox{0.95\linewidth}{!}{
\begin{tabular}{@{}c|c|cc|cc|c@{}}
\toprule
\multirow{2}{*}{Input} & \multirow{2}{*}{SG} & \multicolumn{2}{c|}{Finish} & \multicolumn{2}{c|}{Like} & \multicolumn{1}{c}{\multirow{2}{*}{\begin{tabular}[c]{@{}c@{}}Average\\ AUC\end{tabular}}} \\
 &  & \multicolumn{1}{c}{AUC} & \multicolumn{1}{c|}{Logloss} & \multicolumn{1}{c}{AUC} & \multicolumn{1}{c|}{Logloss} & \multicolumn{1}{c}{} \\ \midrule
\multirow{3}{*}{$\bm{h}^{t}_{0}$} & \Checkmark & \cellcolor{gray!25}0.7509 & \cellcolor{gray!25}0.5107 & \cellcolor{gray!25}0.9077 & \cellcolor{gray!25}0.0555 & \cellcolor{gray!25}0.8293 \\
 & \XSolidBrush & 0.7511  & 0.5106 & 0.9023  & 0.0560  & 0.8267  \\
 & $\Delta$ & +0.0001 & -0.0001 & -0.0054 & +0.0005 & -0.0026 \\
 \hline
\multirow{3}{*}{$\bm{h}^{S}_{0}$} & \Checkmark & \cellcolor{gray!25}0.7510 & \cellcolor{gray!25}0.5106 & \cellcolor{gray!25}0.9089 & \cellcolor{gray!25}0.0553 & \cellcolor{gray!25}0.8300 \\
 & \XSolidBrush & 0.7511 & 0.5105 & 0.9037  & 0.0558  & 0.8274 \\
 
 & $\Delta$ & +0.0001 & 0.0000  & 0.0052 & +0.0005 & -0.0026  \\ \hline
\multirow{3}{*}{$\bm{h}^{t}_{0}+\bm{h}^{S}_{0}$} & \Checkmark & \cellcolor{gray!25}0.7513 & \cellcolor{gray!25}0.5104 & \cellcolor{gray!25}0.9095 & \cellcolor{gray!25}0.0553 & \cellcolor{gray!25}0.8304 \\
 & \XSolidBrush & 0.7510  & 0.5106 & 0.9008 & 0.0562 & 0.8259 \\ 
  & $\Delta$ & -0.0002 & +0.0003 & -0.0080 & +0.0009 & -0.0045 \\
 \bottomrule
\end{tabular}
}
\label{tab:gate_network}
\end{table}
```

## Table 3
```latex
\begin{table*}[]
\centering
\caption{Statistics of processed datasets.}
\resizebox{0.88\linewidth}{!}{
\begin{tabular}{c|c|c|c|c|c|c}
% \hline 
\toprule
Dataset  & \#User & \#Items & \#Samples   & \#Fields   & \#Tasks & Positive Ratio (\%)           \\ \hline
TikTok & 560K & 1800K  & 223.4M/24.8M/27.6M  &  8  & 2        & 28.31/1.60    \\ \hline
QK-Video & 970K & 760K  & 95.9M/12.0M/12.5M  &  16   & 2        & 24.01/2.03    \\ \hline
KuaiRand1K & 1K & 189K & 10.9M/0.39M/0.42M   &  32  & 8       & \begin{tabular}[c]{@{}l@{}}37.76/1.54/0.10/0.26/0.08/0.10/26.17/1.78\end{tabular} \\

\bottomrule 

\end{tabular}
}
\label{tab:datasets}
\end{table*}
```

## Table 4
```latex
\begin{table}[]
\caption{Performance of STEM-Net variants where only selected feature fields deploy task-specific. 
}
\centering
\resizebox{\linewidth}{!}{
\begin{tabular}{l|cccc}
\toprule
\multicolumn{1}{c}{\multirow{2}{*}{Variants}} & \multicolumn{2}{c}{Tiktok} & \multicolumn{2}{c}{KuaiRand1K} \\
\multicolumn{1}{c}{} & AUC & \#Param & AUC & \#Param \\ \hline
STEM-Net-$\varnothing$ & 0.8261 & 1.00x & 0.8382 & 1.00x \\
STEM-Net-(user id, item id) & 0.8302  & 1.95x & 0.8448 & 1.36x \\
STEM-Net-(user side) & 0.8301 & 1.23x & 0.8437 & 1.00x \\
STEM-Net-(item side) & 0.8260 & 2.62x & 0.8193 & 2.05x \\
STEM-Net-(all features) & 0.8304  & 2.85x & 0.8480  & 2.06x \\ \bottomrule
\end{tabular}
}
\label{tab:sharing_degrees}
\end{table}
```

## Table 5
```latex
\begin{table*}[t!]
\caption{Overall performance on KuaiRand1K.}
\centering
\resizebox{0.88\textwidth}{!}{
\begin{tabular}{lcccccccccc}
\toprule
Model & Task \texttt{A} & Task \texttt{B} & Task \texttt{C} & Task \texttt{D} & Task \texttt{E} & Task \texttt{F} & Task \texttt{G} & Task \texttt{H} & Avg. AUC & MTL Gain \\ \hline
Single-Task & 0.7534 & 0.9293 & 0.8294 & 0.8943 & 0.8572 & 0.8821 & 0.7650 & 0.8358 & 0.8433 & - \\ \hline
Shared-Bottom & 0.7535 & 0.9261 & 0.8162 & 0.8881 & 0.8228 & 0.7820 & 0.7642 & 0.8340 & 0.8234 & -0.0199 \\
OMoE & 0.7549 & 0.9273 & 0.8404 & 0.8923 & 0.8352 & 0.8750 & 0.7655 & 0.8349 & 0.8407 & -0.0026 \\
MMoE & 0.7541 & 0.9278 & 0.8268 & 0.8901 & 0.8591 & 0.8908 & 0.7647 & 0.8360 & 0.8437 & +0.0003 \\
PLE & 0.7537 & 0.9290 & 0.8362 & 0.8885 & 0.8449 & 0.8940 & 0.7643 & 0.8374 & 0.8435 & +0.0002 \\ \hline
ME-MMoE & \textbf{0.7555} & 0.9288 & 0.8310 & 0.8912 & 0.8500 & 0.8668 & \textbf{0.7658} & \textbf{0.8385} & 0.8410 & -0.0024 \\
ME-PLE & 0.7536 & \textbf{0.9294} & 0.8353 & \textbf{0.8970} & 0.8521 & 0.8871 & 0.7637 & 0.8381 & 0.8445 & +0.0012 \\ \hline
STEM-Net & 0.7523 & 0.9282 & \textbf{0.8420} & 0.8910 & \textbf{0.8635} & \textbf{0.9070} & 0.7637 & 0.8359  & \textbf{0.8480 } & \textbf{+0.0047} \\ \bottomrule
\end{tabular}

}
\label{tab:kuairand1k_performance}
\end{table*}
```

## Table 6
```latex
\begin{table}[]
\caption{The effect of experts on Tiktok}
\begin{tabular}{c|c|c|c|c}
\hline
Type & \#Specific Expert & Finish & Like & Average \\ \hline
\multirow{4}{*}{Linear} & 1 &  &  &  \\
 & 2 &  &  &  \\
 & 4 &  &  &  \\
 & 8 &  &  &  \\ \hline
\multirow{4}{*}{MLPs} & 1 &  &  &  \\
 & 2 &  &  &  \\
 & 4 &  &  &  \\
 & 8 &  &  &  \\ \hline
\end{tabular}
\end{table}
```

## Table 7
```latex
\begin{table*}[t!]
\centering
\begin{minipage}{\textwidth}
\begin{minipage}[t]{0.49\textwidth}
\makeatletter\def\@captype{table}
\caption{Overall performance on TikTok.}
\resizebox{0.98\linewidth}{!}{
\begin{tabular}{l|cc|cc|c}
\toprule
\multirow{2}{*}{Model} & \multicolumn{2}{c|}{\texttt{Finish}} & \multicolumn{2}{c|}{\texttt{Like}} & \multirow{2}{*}{\begin{tabular}[c]{@{}c@{}}Average\\ AUC $\uparrow$\end{tabular}} \\ \cline{2-5}
                       & Logloss$\downarrow$     & AUC $\uparrow$        & Logloss$\downarrow$      & AUC$\uparrow$         &                                                                        \\ \hline
Single-Task & 0.5111 & 0.7505 & 0.0558 & 0.9058 & 0.8281 \\ \hline
Shared-Bottom & 0.5112 & 0.7504 & 0.0560 & 0.9022 & 0.8263 \\
OMoE & \textbf{0.5103} & \textbf{0.7516} & 0.0559 & 0.9029 & 0.8273 \\
MMoE & 0.5105 & 0.7511 & 0.0560 & 0.9018 & 0.8265 \\
PLE & 0.5105 & 0.7511 & 0.0560 & 0.9016 & 0.8264 \\ 
ESMM & 0.5111 & 0.7503 & 0.0564 & 0.9012 & 0.8258 \\ 
AITM & 0.5109 & 0.7506  & 0.0560  & 0.9026  & 0.8266  \\ 

\hline
ME-MMoE & 0.5114 & 0.7502 & 0.0557 & 0.9045 & 0.8274 \\
ME-PLE & 0.5120 & 0.7492 & 0.0560 & 0.9058 & 0.8275

\\
\hline

STEM-Net & {0.5104}  & 0.7513    & \textbf{0.0553}   & \textbf{0.9095} & \textbf{0.8304}    \\

\bottomrule
\end{tabular}
}
\label{tab:tiktok_performance}


\end{minipage}
\begin{minipage}[t]{0.49\textwidth}
\makeatletter\def\@captype{table}
\caption{Overall performance on QK-Video.}
\resizebox{0.98\linewidth}{!}{
\begin{tabular}{l|cc|cc|c}
\toprule

\multirow{2}{*}{Model} & \multicolumn{2}{c|}{\texttt{Click}} & \multicolumn{2}{c|}{\texttt{Like}} & \multirow{2}{*}{\begin{tabular}[c]{@{}c@{}}Average\\ AUC $\uparrow$\end{tabular}} \\ \cline{2-5}
                       & Logloss$\downarrow$     & AUC $\uparrow$        & Logloss$\downarrow$      & AUC$\uparrow$         &                                                                        \\ \hline
Single-Task & 0.2826  & 0.9234  & 0.0378  & 0.9400  & 0.9317  \\ \hline
Shared-Bottom & 0.2857  & 0.9235  & 0.0380  & 0.9389  & 0.9312  \\
OMoE & 0.2826  & 0.9238  & \textbf{0.0373}  & 0.9394  & 0.9316  \\
MMoE & 0.2813  & 0.9238  & 0.0379  & 0.9401  & 0.9319  \\
PLE & 0.2832  & 0.9238  & 0.0375  & 0.9399  & 0.9318  \\ 
ESMM & 0.2847  & 0.9208  & 0.0378  & 0.9368  & 0.9288  \\ 
AITM & 0.2836  & 0.9237  & 0.0386  & 0.9398  & 0.9318  \\ 

\hline
ME-MMoE& 0.2815  & \textbf{0.9239}  & 0.0375  & 0.9407  & 0.9323  \\
ME-PLE & 0.2818  & 0.9238  & 0.0374  & 0.9410  & 0.9324 


\\
\hline
STEM-Net & 0.2816  & 0.9237  & 0.0381  & \textbf{0.9426}  & \textbf{0.9331}     \\


\bottomrule
\end{tabular}
}
\label{tab:qkvideo_performance}
\end{minipage}
\end{minipage}\

\end{table*}
```

