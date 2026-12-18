MovieLens Catalog Strategy: Exploratory Data Analysis (EDA) in Python
📌 Overview
Using the MovieLens dataset (movies.dat), this project goes beyond basic syntax to tell a Content Strategy & Portfolio Evolution story—demonstrating how raw, unstructured metadata can be engineered into executive-level insights.

📖 The Data Story: Portfolio Growth & Genre Strategy
Even with just three raw fields (movieid, title, and genres), feature engineering reveals how the film catalog evolved from a small, single-genre library into a high-volume, cross-genre content engine:

The Hook — Volume Acceleration: Early decades (1920s–1970s) represent a sparse baseline of releases, followed by an exponential surge during the 1990s (peaking in 1995–1998). Any recommendation engine trained on this catalog is heavily weighted toward 1990s consumer preferences.
The Core Drivers — The "80/20" of Content: Out of 18 unique genres, Drama and Comedy overwhelmingly dominate catalog supply, followed at a distance by Action, Thriller, and Romance. Niche categories (such as Film-Noir, Western, and Documentary) represent a small fraction of total titles.
The Strategic Shift — Cross-Genre Hybridization: While single-genre films form the baseline, nearly half of the catalog blends 2 or more genres (e.g., Comedy|Drama, Action|Adventure|Sci-Fi) to capture overlapping audience segments and reduce commercial risk.
🎯 Executive Conclusion
Exploratory analysis of the MovieLens catalog reveals a portfolio heavily anchored in 1990s releases and driven primarily by Drama and Comedy, which together form the foundation of catalog supply. However, examining genre multiplicity (Genre_Count) demonstrates that modern content strategy relies heavily on cross-genre hybridization (2–3 genres per title) rather than pure single-genre films. For a streaming or recommendation platform, cold-start algorithms cannot treat genres as mutually exclusive buckets—they must account for overlapping genre combinations to accurately match content to viewer intent.

🛠️ Technical Skills Demonstrated
Data Ingestion & Cleaning: Parsed custom-delimited raw data (::), handled latin-1 encoding, and standardized schemas.
Feature Engineering: Extracted release years from unstructured title strings via Regular Expressions (Regex) and computed genre multiplicity per title.
Data Normalization: Exploded pipe-delimited (|) multi-label strings into tabular rows using .explode() for accurate .groupby() aggregation.
Executive Visualization: Built clean, publication-ready matplotlib charts aligned to specific analytical takeaways.
🚀 How to Run
Clone this repository:
git clone https://github.com
Install required libraries:
pip install pandas matplotlib
Ensure movies.dat is in the root directory and run:
python movie_eda.py
