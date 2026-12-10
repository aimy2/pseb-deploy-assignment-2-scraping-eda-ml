# Assignment 2: Scraping, EDA, and Machine Learning

This assignment uses Python to collect and analyze data, then applies machine-learning models to two datasets.

## What’s included

- **Steam game reviews:** Collects up to 1,000 English reviews for *Stronghold: Definitive Edition*. The notebook explores review sentiment, player playtime, review length, and common words, then compares Naive Bayes sentiment models.
- **Hockey team statistics:** Scrapes team-season statistics from [Scrape This Site](https://www.scrapethissite.com/pages/forms/). The notebook explores scoring and winning seasons, then compares a decision tree with a support vector machine (SVM).

## Files

| File | Description |
|---|---|
| `SyedaAiman_MumtazSherazi_Assignment2.ipynb` | Notebook containing the scraping, analysis, visualizations, and models |
| `reviews_raw.csv` | Collected Steam review data used by the notebook |
| `hockey_teams.csv` | Scraped hockey team data used by the notebook |
| `Assignment_2_Scraping_EDA_ML.pdf` | Assignment PDF |

## Run the notebook

1. Install Python and Jupyter Notebook, or use Visual Studio Code with its Jupyter extension.
2. Install the required packages:

   ```bash
   pip install requests beautifulsoup4 pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Open `SyedaAiman_MumtazSherazi_Assignment2.ipynb` and run the cells from top to bottom. The scraping cells access the internet and create or replace `reviews_raw.csv` and `hockey_teams.csv` in the current working directory.

The notebook also reads those CSV files for its analysis, so keep them alongside the notebook when running it.
