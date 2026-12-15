\# Statistical Analysis Final Project



Re-analysis of three datasets from Kersten et al. (2022), \*Spatiotemporal co-dependency between macrophages and exhausted CD8+ T cells in cancer\*, Cancer Cell 40(6):624-638. doi:10.1016/j.ccell.2022.05.004



\## What this project does

\- \*\*Fig 3G:\*\* effect of CD4 or CD8 T cell depletion on macrophage (TAM) markers. Kruskal-Wallis, then Mann-Whitney U vs control with Holm correction.

\- \*\*Fig 5A:\*\* induction of CD44, IRF4, PD-1 and TOX on T cells by TAM or CD103+ DC, relative to BMDC. Welch's t-test on log2 values with Holm correction.

\- \*\*Fig 5C:\*\* effect of hypoxia (1.5% O2) vs normoxia (21% O2) on PD-1 expression. Welch's t-test per condition with Holm correction.



\## Files

\- `Statistical-Analysis-Final-Project-Code.ipynb`: data loading, assumption checks, statistics and plots

\- `P1\_figure\_3G.xlsx`, `P1\_figure\_5A.xlsx`, `P1\_figure\_5C.xlsx`: data from the course assignment



\## How to run

1\. Install the requirements:

&#x20;  `pip install pandas numpy matplotlib seaborn scipy openpyxl jupyter`

2\. Keep the notebook and the three `.xlsx` files in the same folder.

3\. Open the notebook in Jupyter and choose Kernel > Restart \& Run All.



\## Notes

\- Author: Sathmayi Sridhar

