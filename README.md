# Big Five Personality Analysis

## Project Overview

This project explores a large public Big Five personality dataset using Python.

The goal of the project is to practice beginner-friendly psychological data analysis while following good research habits, including clear research questions, data cleaning, exploratory data analysis, visualization, and discussion of limitations.

This project is not intended to diagnose individuals. It is an exploratory analysis of anonymous online questionnaire responses.

## Research Questions

1. What are the general response patterns for the Big Five personality items?
2. Are there visible differences in average scores across the five personality traits?
3. Which personality traits appear to be more strongly related to each other in this dataset?

## Dataset

The dataset comes from the Open Source Psychometrics Project.

Dataset source: https://openpsychometrics.org/_rawdata/

The analysis uses the IPIP Big Five Factor Markers dataset, which contains responses to 50 Big Five personality questionnaire items.

The original dataset includes 1,015,341 responses and 110 columns. For this project, the analysis focuses on the 50 personality item columns.

## Tools Used

- Python
- Jupyter Notebook
- pandas
- matplotlib
- seaborn

## Methodology

The analysis followed these steps:

1. Loaded the dataset using pandas.
2. Selected the 50 Big Five personality item columns.
3. Removed rows with missing personality responses.
4. Removed rows where any personality item had a value of 0.
5. Created simplified trait scores by averaging the 10 items for each Big Five trait.
6. Calculated descriptive statistics.
7. Created visualizations to explore average scores, score distributions, and correlations.

After cleaning, 874,434 valid responses were included in the analysis.

## Key Findings

- Openness had the highest average score among the five traits.
- Most average trait scores were close to the middle of the 1 to 5 response scale.
- Emotional Stability showed the widest spread in scores.
- Most correlations between traits were weak.
- The strongest observed correlations were still relatively small, around 0.25.

## Visualizations

The project includes the following visualizations:

- Average Big Five trait scores
- Distribution of Openness scores
- Box plot of Big Five trait score distributions
- Correlation heatmap between Big Five traits

## Limitations

This project has several limitations:

- The data comes from an online personality test, so the sample is self-selected.
- The data may not represent the general population.
- Responses are self-reported and may be affected by mood, interpretation of questions, or social desirability.
- This beginner project uses a simplified scoring method.
- The analysis is exploratory and does not prove causal relationships.

## Future Improvements

Future versions of this project could:

- Apply the official scoring key, including reverse-scored items.
- Analyze demographic variables such as country or age if appropriate.
- Compare results across groups.
- Add more advanced statistical testing.
- Improve the visual design of the charts.

## Conclusion

This project demonstrates beginner-level skills in psychological data analysis using Python. It includes data loading, cleaning, descriptive statistics, visualization, and research-style interpretation.

It is suitable as an early portfolio project for a student interested in psychology, research methods, and data analysis.