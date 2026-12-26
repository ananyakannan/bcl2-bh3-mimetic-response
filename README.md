# BCL2-family dependency and BH3-mimetic drug response across cancer cell lines

> 🚧 Work in progress (started December 2026)

## Question
<!-- Write this yourself in 2–3 sentences (Day 1 task). What are you asking, and why does it matter? -->

## Why it matters
<!-- Venetoclax (a BCL2 inhibitor) is approved for CLL and AML. Why would BCL2-family expression or
     dependency predict which tumors respond? What does a "BH3 mimetic" do? -->

## Data
<!-- Fill in after the data exploration task. List each source, release version and licence. See docs/data-sources.md -->

## Approach
- [ ] Assemble cell-line metadata, expression, CRISPR dependency and drug response into one SQLite database
- [ ] Exploratory analysis of BCL2-family expression by lineage
- [ ] Association between expression/dependency and drug response, **controlling for lineage**
- [ ] Multiple-testing correction and effect sizes
- [ ] Baseline predictive model with lineage-aware cross-validation
- [ ] Interpretation and limitations

## Results
<!-- Figures and key findings go here, each with one sentence of interpretation. -->

## Reproduce
```bash
conda env create -f environment.yml
conda activate bcl2-bh3
# download and analysis steps will go here
```

## Repository layout
```
data/raw/         downloaded data (not committed)
data/processed/   cleaned tables (not committed)
sql/              schema and queries
src/              reusable Python/R code
notebooks/        exploratory analysis
results/figures/  final figures
docs/             project brief, data notes, decisions log
```

## Author
Ananya Kannan · MS Biotechnology, Northeastern University
