# FP-SML-Kelompok4

## Data Source

**Dataset:** Sepsis Survival Minimal Clinical Records, UCI Machine Learning Repository
https://archive.ics.uci.edu/dataset/827/sepsis+survival+minimal+clinical+records
License: CC BY 4.0

**Dataset citation:**
Chicco, D., & Jurman, G. (2020). *Sepsis Survival Minimal Clinical Records* [Dataset].
UCI Machine Learning Repository. https://doi.org/10.24432/C53C8N

**Reference paper:**
Chicco, D., & Jurman, G. (2020). Survival prediction of patients with sepsis from age,
sex, and septic episode number alone. *Scientific Reports, 10*, 17156.
[https://pmc.ncbi.nlm.nih.gov/articles/PMC7555553/pdf/41598_2020_Article_73558.pdf]

**Changes made to the data:** the files in `clean data/` are derived from the original
dataset. We created a stratified 80/20 train/test split (88,272 / 22,069 rows) and a
standardized (scaled) version of each split. No other modifications were made.
