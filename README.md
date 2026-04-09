# U.S. Business Formation Analysis (BFS)

## Motivation

Entrepreneurship activity is a leading signal for economic dynamism. This project uses U.S. Census Business Formation Statistics (BFS) monthly data to understand:

- long-term business application trends,
- sector and state growth patterns,
- and whether short-term momentum acceleration can be predicted.

## Libraries Used

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `jupyter`

## Repository Files

- `bfs_monthly.csv`: Source data used for analysis.
- `scope.md`: Project scope and deliverables guidance.
- `requirements.md`: Rubric requirements for notebook/blog/readability.
- `business_formation_analysis.ipynb`: Main CRISP-DM notebook with EDA, feature engineering, modeling, evaluation, and scenario prediction.
- `blog.md`: Non-technical blog post for stakeholders.
- `images/`: Notebook-generated visual assets used in analysis and blog.

## Summary of Results

- U.S. total seasonally adjusted business applications increased by **213.3%** from July 2004 to February 2026.
- Retail and professional services are major drivers of recent application volume.
- State growth differs by lens: smaller states lead in percentage growth, while large states lead in absolute gains.
- A logistic regression model predicting momentum acceleration outperformed a naive baseline on the 2024+ holdout period:
  - Accuracy: `0.7101`
  - Precision: `0.6680`
  - Recall: `0.8596`
  - F1: `0.7518`

## Acknowledgements

- U.S. Census Bureau, Business Formation Statistics (BFS).
- Udacity Data Science project framework and CRISP-DM guidance.
- Open-source Python ecosystem contributors.
