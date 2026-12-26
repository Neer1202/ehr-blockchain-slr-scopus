# Scopus rebuild of the Sadhana review

Files
- main paper (20 pages), supplementary material (20 pages), and the two merged.
- screening_log_scopus.csv: every unique record (691) with its decision and reason.
- included_studies_scopus_coding.csv: the 374 included studies; columns ending _a are the abstract-level (keyword rule) coding; the columns without suffix hold the manual coding for the 71 studies marked M.
- scripts/code.py: the keyword rules used for the abstract-level coding. scripts/stats.py, figs.py: statistics and figures.
- source/: LaTeX source and figures (compile main_sadhana.tex three times, then supplement.tex three times).

Search: Scopus Advanced search, nine strings A1-A7, B1-B2 (see Table 1 in the paper), exported as CSV in December 2026. Scopus exports are not redistributed.
Screening: keyword screen on title+abstract+keywords, then manual reading of title and abstract sentences; decisions in the log. No full texts were retrieved.
