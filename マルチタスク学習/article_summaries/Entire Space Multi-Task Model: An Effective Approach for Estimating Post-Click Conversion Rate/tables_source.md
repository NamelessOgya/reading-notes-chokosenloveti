# 抽出されたLaTeXテーブル

以下のテーブル構造をLLMやPandas等でMarkdown化する際の入力基板として利用できます。

## Table 1
```latex
\begin{table}[!t]
\caption{{\small Statistics of experimental datasets. 1M = $10^6$, 1k=$10^3$.}}
\label{tab:dataset}
\small
\centering{%\footnotesize
 \centerline {\resizebox{0.45\textwidth}{!}{
\begin{tabular}{lcccccc}
\toprule
dataset & \#user & \#item & \#impression & \#click & \#conversion \\
\midrule
Public Dataset & 0.4M & 4.3M & 84M & 3.4M & 18k \\
Product Dataset & 48M &23.5M & 8950M & 324M & 1774k \\
\bottomrule
\end{tabular}}}}
\end{table}
```

## Table 2
```latex
\begin{table}[!t]
\caption{{Statistics of experimental datasets.}}
\label{tab:dataset}
\small
\begin{threeparttable}
\centering{%\footnotesize
 \centerline {\resizebox{0.47\textwidth}{!}{
\begin{tabular}{lcccccc}
\toprule
dataset & \#user & \#item & \#impression & \#click & \#conversion \\
\midrule
%Public Dataset & 0.4M\tnote{$\ast$} & 4.3M & 84M & 3.4M & 18k\tnote{$\ast$} \\
Public Dataset & 0.4M & 4.3M & 84M & 3.4M & 18k \\
Product Dataset & 48M &23.5M & 8950M & 324M & 1774k \\
\bottomrule
\end{tabular}}}}
%\begin{tablenotes}%[para,flushleft]
%\item[$\ast$] 1M = $10^6$, 1k=$10^3$.
%\end{tablenotes}
\end{threeparttable}
\end{table}
```

## Table 3
```latex
\begin{table}[]
%\setlength{\belowcaptionskip}{-1cm}
\caption{Comparison of different models on Public Dataset.}
\label{tab:public}
\small
\centering{%\footnotesize
 \centerline {\resizebox{0.45\textwidth}{!}{
 \begin{tabular}{lcc}
%\begin{tabular}{p{4cm} p{2cm}<{\centering}}
   \toprule
    Model       & AUC(mean \textpm\ std) on CVR task & AUC(mean \textpm\ std) on CTCVR task \\ \midrule
   \uppercase{Base}          & 66.00 \textpm\ 0.37           & 62.07 \textpm\ 0.45  \\
   \uppercase{AMAN}          & 65.21 \textpm\ 0.59           & 63.53 \textpm\ 0.57 \\
   \uppercase{Oversampling}  & 67.18 \textpm\ 0.32           & 63.05 \textpm\ 0.48 \\
   \uppercase{Unbias}        & 66.65 \textpm\ 0.28           & 63.56 \textpm\ 0.70  \\
   \uppercase{Division}      & 67.56 \textpm\ 0.48           & 63.62 \textpm\ 0.09  \\
   \textbf{ESMM-NS}          & \textbf{68.25 \textpm\ 0.44}  & \textbf{64.44 \textpm\ 0.62} \\
   \textbf{ESMM}             & \textbf{68.56 \textpm\ 0.37}  & \textbf{65.32 \textpm\ 0.49} \\
   \bottomrule
\end{tabular}}}}
\end{table}
```

## Table 4
```latex
\begin{table}[!t]
\caption{{Online A/B testing of ESMM}}
\label{tab:abtest}
\centering{%\footnotesize
 \centerline {\resizebox{0.25\textwidth}{!}{
\tiny
\begin{tabular}{lccc}
\toprule
Metric & CTR & CVR & GMV \\
\midrule
\%Improved & 0.7\% & 6.9\% & 4.9\%  \\
\bottomrule
\end{tabular}}}}
\end{table}
```

## Table 5
```latex
\begin{table}[]
%\setlength{\belowcaptionskip}{-1cm}
\caption{Comparison of different models on Public Dataset.}
\small
\centering
\begin{threeparttable}
%\begin{tabular}{p{2cm} p{2cm}}
\begin{tabular}{lcc}
%\begin{tabular}{p{4cm} p{2cm}<{\centering}}
   \toprule
    Model       & AUC\%(mean \textpm\ std) & lift AUC\% \\ \midrule
   \uppercase{Base}          & 66.00 \textpm\ 0.37   & -\\
   \uppercase{AMAN}          & 65.21 \textpm\ 0.59   & -0.77 \\
   \uppercase{Oversampling}  & 67.18 \textpm\ 0.32   & 1.18\\
   \uppercase{Unbias}        & 66.65 \textpm\ 0.28   & 0.65\\
   \uppercase{Division}      & 67.56 \textpm\ 0.48   & 1.56\\
   \textbf{ESMM-NS}          & \textbf{68.25 \textpm\ 0.44} & \textbf{2.25}\\
   \textbf{ESMM}             & \textbf{68.56 \textpm\ 0.37} & \textbf{2.56}\\
   \bottomrule
\end{tabular}
\end{threeparttable}
\label{tab:public}
\end{table}
```

## Table 6
```latex
\begin{table}[]
%\setlength{\belowcaptionskip}{-1cm}
\caption{Comparison of different models on Public Dataset.}
\small
\centering
\begin{threeparttable}
%\begin{tabular}{p{2cm} p{2cm}}
\begin{tabular}{lcc}
%\begin{tabular}{p{4cm} p{2cm}<{\centering}}
   \toprule
    Model       & CVR AUC(mean \textpm\ std) & CTCVR AUC(mean \textpm\ std) \\ \midrule
   \uppercase{Base}          & 66.00 \textpm\ 0.37   & 62.07 \textpm\ 0.45  \\
   \uppercase{AMAN}          & 65.21 \textpm\ 0.59 (-1.16\%)   &63.53 \textpm\ 0.57 (+2.35\%) \\
   \uppercase{Oversampling}  & 67.18 \textpm\ 0.32 (+1.78\%)   &63.05 \textpm\ 0.48 (+1.57\%)\\
   \uppercase{Unbias}        & 66.65 \textpm\ 0.28 (+0.98\%) &63.56 \textpm\ 0.70 (+2.40\%) \\
   \uppercase{Division}      & 67.56 \textpm\ 0.48 (+2.36\%)   & 63.62 \textpm\ 0.09 (+2.49\%) \\
   \textbf{ESMM-NS}          & \textbf{68.25 \textpm\ 0.44 (+3.40\%)} & \textbf{64.44 \textpm\ 0.62 (+3.81\%) }\\
   \textbf{ESMM}             & \textbf{68.56 \textpm\ 0.37 (+3.87\%)} & \textbf{65.32 \textpm\ 0.49 (+5.23\%)}\\
   \bottomrule
\end{tabular}
\end{threeparttable}
\label{tab:public}
\end{table}
```

## Table 7
```latex
\begin{table}[!t]
\caption{{\small Statistics of \textsl{\textbf{Public Dataset}} and \textsl{\textbf{Productive Dataset}}.}}
\label{tab:dataset}
\centering{\footnotesize
 \centerline {\begin{tabular}{lcccc}
 \toprule
dataset & feature dimension & \#sample & \#click & \#conversion \\
\midrule
\textsl{\textbf{Public Dataset}} & 4.9M & 42M & 1.7M & 9k \\
\textsl{\textbf{Productive Dataset}} & 54M & 4400M & 162M & 887k \\
\bottomrule
\end{tabular}}}
\end{table}
```

## Table 8
```latex
\begin{table}[!t]
  \caption{{\small performance on the public dataset }}
  \label{tab:public}
\centering{\footnotesize
 \centerline {\begin{tabular}{lccc}
 \toprule
model & CTR-AUC & CVR-AUC & CCR-AUC \\
\midrule
Base-CVR & 0.6206 & 0.6699 & 0.6366 \\
Division-CVR & - & 0.6496 & 0.6107 \\
AMAN-CVR & - & 0.6670 & 0.6257 \\
Oversampling-CVR & - & 0.6745 & 0.6415 \\
Unbiased-CVR & - & 0.6568 & 0.6332 \\
\textbf{ESMM} & \textbf{0.6209} & \textbf{0.6922} & \textbf{0.6580} \\
\bottomrule
\end{tabular}}}
\end{table}
```

## Table 9
```latex
\begin{table}[!t]
  \caption{{\small Performance comparison on Public Dataset. }} %ESMM outperforms all the competitors significantly.}}
  \label{tab:public}
\centering{\footnotesize
 \centerline {\begin{tabular}{lcc}
 \toprule
model & AUC on CVR task & AUC on CTCVR task \\
\midrule
\uppercase{Base}     & 0.6600 & 0.6207 \\
\uppercase{AMAN}         & 0.6521 & 0.6353 \\
\uppercase{Over} & 0.6718 & 0.6305 \\
\uppercase{Unb}     & 0.6665 & 0.6356 \\
\uppercase{Div}   & 0.6772 & 0.6365 \\
\uppercase{ESMM-NS} & 0.6825 & 0.6444 \\
\textbf{ESMM}            & \textbf{0.6856} & \textbf{0.6532} \\
\bottomrule
\end{tabular}}}
\end{table}
```

## Table 10
```latex
\begin{table}[!t]
  \caption{{\small Different prediction models}}
  \label{tab:hint}
\centering{\footnotesize
 \centerline {\begin{tabular}{lcc}
 \toprule
model & meaning & formula\\
\midrule
CTR & post-view click-through rate & $\textit{pCTR} = p(click|impression)$ \\
CVR & post-click conversion rate & $\textit{pCVR} = p(conversion|click,impression)$ \\
CCR & post-view click and conversion rate & $\textit{pCVR} = p(click,conversion|impression)$ \\
\bottomrule
\end{tabular}}}
\end{table}
```

