# 抽出されたLaTeXテーブル

以下のテーブル構造をLLMやPandas等でMarkdown化する際の入力基板として利用できます。

## Table 1
```latex
\begin{table}[htbp!]
    \caption{Statistics of datasets used in experiments. \#Pvs and \#Items denote the number of requests and items, respectively, while \#Exposures, \#Clicks, and \#Conversions indicate the number of exposure, click, and conversion events in the dataset.}
    \centering
    \vspace{-10pt}  % 减少标题和表格之间的间距
    \resizebox{\linewidth}{!}{  % 缩放表格以适应双栏中的一栏宽度
        \begin{tabular}{c|c|c|c|c|c}
            \toprule
            Dataset & \#Items & \#Pvs & \#Exposures & \#Clicks & \#Conversions \\
            \midrule
            Industrial Dataset & 0.11B & 109M & 2.1B & 19M & 0.3M \\
            AliExpress Dataset  & 16.7M & 8.7M & 130M  & 3.6M & 61.8K \\
            \bottomrule
        \end{tabular}
    }
    \label{table:dataset}
\end{table}
```

## Table 2
```latex
\begin{table*}[htbp]
\caption{Comparison of Methods on Industrial and AliExpress Datasets. We use the nDCG@50 and the Recall@50 metrics to evaluate the efficiency of the click objective on the click dataset and the conversion objective on the conversion dataset. The last row reports the relative improvement of our proposed method compared to the best baseline result.} 
\label{table:results} % 标签放在标题之后
\resizebox{0.9\textwidth}{!}{ 
% \resizebox{\linewidth}{!}{
    \begin{tabular}{c|cc|cc|cc|cc}
    \toprule
    \multirow{3}{*}{\textbf{Method}} 
    & \multicolumn{4}{c|}{\textbf{\#Industrial Dataset}} 
    & \multicolumn{4}{c}{\textbf{\#AliExpress Dataset}} \\
    \cline{2-9}
    & \multicolumn{2}{c|}{\textbf{Click}} 
    & \multicolumn{2}{c|}{\textbf{Conversion}} 
    & \multicolumn{2}{c|}{\textbf{Click}} 
    & \multicolumn{2}{c}{\textbf{Conversion}}  \\
    & nDCG@50 & Recall@50  
    & nDCG@50 & Recall@50   
    & nDCG@50 & Recall@50  
    & nDCG@50 & Recall@50  \\ 
    \midrule
    YouTubeDNN-Sep &0.0998&0.2715&0.0698&0.2990&0.0453&0.1502&0.0328&0.0514\\ 
    YouTubeDNN-Mix &0.0978&0.2692&0.0715&0.3089&0.0451&0.1497&0.0332&0.0525\\ 
    DTML &0.1098&0.2824&0.0845&0.3283&0.0471&0.1567&0.0442&0.1179\\ 
    MVKE &0.1118&0.2957&0.0885&0.3338&\underline{0.0543}&0.1741&0.0477&0.1367\\ 
DMMP &\underline{0.1138}&\underline{0.2980}&0.0878&0.3319&0.0542&\underline{0.1746}&\underline{0.0481}&\underline{0.1378}\\ 
    MOPPR &0.1128&0.2946&\underline{0.0895}&\underline{0.3436}&0.0531&0.1738&0.0472&0.1329 \\ 
    \midrule
    CSMF (Ours) &\textbf{0.1178}&\textbf{0.3177}&\textbf{0.0915}&\textbf{0.3694}&\textbf{0.0551}&\textbf{0.1777}&\textbf{0.0492}&\textbf{0.1397}\\
    % w/o CPP &0.1158&0.3160&0.0885&0.3529&0.0521&0.1737&0.0470&0.1379\\
    % w/o AML &0.1148&0.3197&0.0895&0.3574&0.0538&0.1757&0.0474&0.1369\\  
    % w/o AR &0.1134&0.3002&0.0912&0.3690&0.0528&0.1740&0.0481&0.1392\\  
    \midrule
    Improvement &+3.51\%&+6.61\%&+2.23\%&+7.51\%&+1.47\%&+1.78\%&+2.29\%&+1.38\%\\    \bottomrule
    \end{tabular}
}
\end{table*}
```

## Table 3
```latex
\begin{table}[htbp]
\caption{Ablation Study of CSMF.} 
\vspace{-10pt}  % 减少标题和表格之间的间距
\label{table:ablation_results} % 标签放在标题之后
\resizebox{\linewidth}{!}{
    \begin{tabular}{c|cc|cc}
    \toprule
    \multirow{2}{*}{\textbf{Method}} 
    & \multicolumn{2}{c|}{\textbf{Click}} 
    & \multicolumn{2}{c}{\textbf{Conversion}}  \\
    % & nDCG@50 & Recall@50  
    % & nDCG@50 & Recall@50   
    & nDCG@50 & Recall@50  
    & nDCG@50 & Recall@50  \\ 
    \midrule
    CSMF (Ours) &\textbf{0.1178}&\textbf{0.3177}&\textbf{0.0915}&\textbf{0.3694}\\
    w/o CPP &0.1158&0.3060&0.0885&0.3529\\
    w/o AML &0.1148&0.3097&0.0895&0.3574\\  
    w/o AR &0.1134&0.3002&0.0912&0.3690\\  
    \bottomrule
    \end{tabular}
}
\end{table}
```

## Table 4
```latex
\begin{table}[htbp!]
    \caption{System performance of different methods during serving. The performance differences compared to the baseline model MOPPR are highlighted in bold.}
    \centering
    \vspace{-10pt}  % 减少标题和表格之间的间距
    \resizebox{\linewidth}{!}{  % 缩放表格以适应双栏中的一栏宽度
        \begin{tabular}{c|c|c}
            \toprule
            \multirow{2}{*}{\textbf{Method}} 
            & \textbf{storage size of vectors}   & \textbf{ANN indexing time} \\
            &  (MB)  & (ms/request) \\
            \midrule
            MOPPR  & 1020.11 & 1.21 \\
            MVKE  & 4077.52 (\textbf{+299\%}) & 3.96 (\textbf{+227\%}) \\
            DMMP  & 1022.15 (\textbf{+0.20\%}) & 2.15 (\textbf{+77\%}) \\
            CSMF(Ours)  & 1019.95 (\textbf{-0.02\%}) & 1.22 (\textbf{+0.83\%}) \\
            \bottomrule
        \end{tabular}
    }
    \label{table:storage}
\end{table}
```

## Table 5
```latex
\begin{table}[htbp!]
%     \caption{Results of the online A/B experiment, with all performance gains being statistically significant at $p < 0.05$.}
%     \centering
%     \vspace{-10pt}  % 减少标题和表格之间的间距
%     \resizebox{0.7\linewidth}{!}{  % 缩放表格以适应双栏中的一栏宽度
%         \begin{tabular}{c|c|c|c}
%             \toprule
%             Online Metric & RPM & CTR & CVR   \\
%             \midrule
%             CSMF & +0.42\% & +0.57\% & +0.67\% \\
%             \bottomrule
%         \end{tabular}
%     }
%     \label{table:onlineab}
% \end{table}
```

