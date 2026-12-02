# 抽出されたLaTeXテーブル

以下のテーブル構造をLLMやPandas等でMarkdown化する際の入力基板として利用できます。

## Table 1
```latex
\begin{table}[!htbp]
\caption{Inference cost comparison among Single Tower, Two-Tower and MVKE model.}
\label{tab-complexity}
\vspace{-12pt}
\centering
\small
\setlength\tabcolsep{3.5pt}
\begin{tabular}{c|ccc}\toprule
\textbf{Method} & \textbf{Time Compl.} & \textbf{Space Compl.}  & \textbf{Actual Time} \\ \hline
Single Tower & $O(|\mathcal{U}|*|\mathcal{T}|)$ & $O(1)$ & 60+ days\\
Two-Tower & $O(|\mathcal{U}|)$ & $O(|\mathcal{U}|)$ & 3-4 hours\\ 
MVKE & $O(|\mathcal{U}|)$ & $O(k*|\mathcal{U}|)$ & 3-4 hours\\  \bottomrule
\end{tabular}
\vspace{-13pt}
\end{table}
```

## Table 2
```latex
\begin{table}%[!htbp]
\vspace{-10pt}
\caption{Statistics of datasets. }
\vspace{-10pt}
% Note the statistics of the Online dataset are on one day.
\label{tab-data}
\centering
\small
\begin{tabular}{l|ccc}\toprule
\textbf{Statistic} & \textbf{Offline-small} & \textbf{Offline-large} & \textbf{Online}\\ \hline
\#Tag & \multicolumn{3}{c}{1,780}\\
\#Field & \multicolumn{3}{c}{User: 26, Tag: 1} \\
\#User & 100M & 500M & 1,000M\\
\#Impression & 18M & 90M & 3,600M \\
\#Click & 7M & 35M & 1,400M \\
\#Conversion & 2.2M & 11M & 440M \\ \bottomrule
\end{tabular}
\vspace{-12pt}
\end{table}
```

## Table 3
```latex
\begin{table}[!htbp]
    \centering
\small
\vspace{-5pt}
    \setlength\tabcolsep{3.5pt}
    \caption{Online performances of A/B test. The metrics lift compared with the control strategy is reported (higher is better), and the top results in different proportion groups are marked \textbf{bold}. All of the metrics reported here have passed the statistical significance test after running enough days in the experimental system.}
    \vspace{-10pt}
    \label{tab:online}
    \begin{tabular}{c|c|ccc}
    \toprule
    \textbf{Proportion} & \textbf{Treatment} & \textbf{GMV Lift}  & \textbf{Adjust Cost Lift} \\
    % \midrule
    \hline
    \multirow{3}*{1\%} & MVKE-interest & +0.11\% & +0.14\% \\
    ~ & MVKE-intention & +0.33\% & +0.19\% \\
    ~ & MVKE-both & \textbf{+0.48\%} & \textbf{+0.55}\% \\
    \hline
    \multirow{2}*{10\%} & MVKE-intention & +0.49\% & +0.24\% \\ 
    ~ & MVKE-both & \textbf{+0.92\%} & \textbf{+0.38\%} \\
    \hline
    50\% & MVKE-both & \textbf{+0.79\%} & \textbf{+0.51\%} \\ 
    \bottomrule
    \end{tabular}
    \vspace{-10pt}
\end{table}
```

## Table 4
```latex
\begin{table*}[!htbp]
    \centering
    \small
    \caption{Taxonomy examples of level-1 caegory "Real estate".}
 \vspace{-10pt}
    \begin{tabular}{c|c|c|c}
    \toprule
    Category ID & Name & Father Node & Level  \\
    \midrule
    5 & Real estate & 0 & 1 \\
    \hline
    500 & Real estate - other properties & 5 & 2 \\
    \hline
    504 & Real estate -- real estate transaction & 5 & 2 \\
    50400 & Real estate -- real estate transaction -- real estate transaction others & 504 & 3 \\
    50401 & Real estate -- real estate transaction -- ordinary residential transaction & 504 & 3 \\
    50402 & Real estate -- real estate transaction -- villa luxury transaction & 504 & 3 \\
    50403 & Real estate -- real estate transaction -- commercial housing transaction & 504 & 3 \\
    5040300 & Real estate -- real estate transaction -- commercial housing transaction -- others & 50403 & 4 \\ 
    5040301 & Real estate -- real estate transaction -- commercial housing transaction -- office building & 50403 & 4 \\
    5040302 & Real estate -- real estate transaction -- commercial housing transaction -- bottom merchant & 50403 & 4 \\
    \hline
    505 & Real estate -- house lease & 5 & 2 \\
    50500 & Real estate -- house lease -- others & 505 & 3 \\
    50501 & Real estate -- house leasing -- ordinary residential leasing & 505 & 3 \\
    5050100 & Real estate -- house leasing -- ordinary residential leasing -- others & 50501 & 4 \\
    5050101 & Real estate -- house lease -- ordinary residential lease -- whole lease & 50501 & 4 \\
    5050102 & Real estate -- house lease -- ordinary residential lease -- joint lease & 50501 & 4 \\
    5050103 & Real estate -- house lease -- ordinary residential lease -- monthly rent & 50501 & 4 \\
    50502 & Real estate -- house lease -- villa luxury house lease & 505 & 3 \\
    50503 & Real estate -- house leasing -- commercial housing leasing & 505 & 3 \\
    5050300 & Real estate -- house leasing -- commercial housing leasing -- others & 50503 & 4 \\
    5050301 & Real estate -- house leasing -- commercial housing leasing -- shared office & 50503 & 4 \\
    \hline
    506 & Real estate - real estate developers & 5 & 2 \\
    \hline
    507 & Real estate - online real estate platform & 5 & 2\\
    \bottomrule
    \end{tabular}
    \label{tab:taxonomy}
\end{table*}
```

## Table 5
```latex
\begin{table}[!hbtp]
    \centering
    \small
    \caption{Pre-training hyperparameter settings.}
 \vspace{-10pt}
    \begin{tabular}{lc}
       \toprule
       \textbf{Hyperparameter} & \textbf{Training Value} \\
       \hline
       Learning rate & 3e-5 \\
       Adam $(\beta1, \beta2)$ & (0.9, 0.999) \\
       Batch size & 2048 \\
       Offline epoch & 2 \\
       Online epoch & 1 \\
       Feature embedding dimension & 30 \\
       Feature intersection & DeepFM \\
       DeepFM units & [512,256,128] \\
       Output embedding dimension & 30 \\
       Top layer units & [256,128,30] \\
       \bottomrule
    \end{tabular}
    \label{tab:detail}
\end{table}
```

## Table 6
```latex
\begin{table}[!htbp]
    \centering
    \caption{The online performance on C-Sets, the treatment is MVKE-both.}
    \begin{tabular}{c|c|c}
    \toprule
    C-Set & GMV Lift & Adjust Cost Lift \\
    \hline
        Interest Tagging & 4.68\% & 1.96\% \\
        Intention Tagging & 24\% & 13.41\% \\
        Whole Tagging & 4.19\% & 1.82\%\\
    \bottomrule
    \end{tabular}
    \label{tab:cset}
\end{table}
```

