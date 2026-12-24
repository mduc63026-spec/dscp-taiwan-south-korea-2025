# Population Comparison Between Taiwan and South Korea (2015–2025)

**Course:** Data Science and Programming (DSCP)  
**Project type:** Exploratory Data Analysis (EDA)  
**Period:** 2015–2025  
**Tools:** Python, Pandas, Matplotlib, Jupyter Notebook, GitHub Pages

## Abstract

This project compares the population trends of Taiwan and South Korea from 2015 to 2025. It uses annual mid-year population figures for Taiwan published by Taiwan's Ministry of the Interior and World Bank population estimates for the Republic of Korea. Python is used to organize the data, calculate changes, and create visualizations. The data show that Taiwan's mid-year population decreased by 113,238 people (-0.48%) between 2015 and 2025, while South Korea's population increased by 669,617 people (1.31%) over the same endpoints. South Korea's population was approximately 2.21 times Taiwan's in 2025. These results describe total population only; they do not, by themselves, establish the causes of population change or prove population aging.

## 1. Introduction

Population change is an important demographic issue in East Asia. Taiwan and South Korea are both highly developed societies that have experienced slower population growth in recent years. This project compares their population sizes and trends over the eleven-year period from 2015 to 2025.

The topic was selected because comparing two nearby East Asian societies provides an opportunity to explore similarities and differences in demographic development. The project uses numerical data and visualizations rather than relying only on general impressions.

## 2. Project Objectives

The objectives are:
1. To collect and organize annual population data for Taiwan and South Korea from 2015 to 2025.
2. To read and process the data with Python and Pandas.
3. To visualize the population trends using line charts.
4. To calculate the absolute and percentage population changes between 2015 and 2025.
5. To compare the two trends and explain the limitations of the data.

## 3. Data and Methodology

### 3.1 Data sources

- **Taiwan:** Population at mid-year point, from Taiwan's Ministry of the Interior Statistical Yearbook, reproduced in the Ministry of Agriculture's *Food Supply and Demand Annual Report*, table “Population at Mid-year Point and Days of Year”: https://agrstat.moa.gov.tw/MOASDWeb/book/Book_File.ashx?chapter_id=1446_17_2
- **South Korea:** World Bank indicator **SP.POP.TOTL (Population, total), Korea, Rep.**: https://data.worldbank.org/indicator/SP.POP.TOTL?locations=KR

The World Bank defines this indicator as a mid-year population estimate. The two series are therefore broadly aligned by reference period, but their national statistical methods and revisions may not be identical. Cross-country comparisons should be interpreted with this limitation in mind.

### 3.2 Dataset

The accompanying `population_data.csv` file contains the year and population values in persons. The notebook also creates population values in millions and an index where 2015 = 100.

### 3.3 Pseudocode

1. Import Pandas and Matplotlib.
2. Load the population dataset.
3. Check the first rows and data types.
4. Calculate the 2015–2025 population changes and percentage changes.
5. Draw a line chart of total population.
6. Convert each series to an index (2015 = 100) and draw a second chart.
7. Interpret the trends and state the limitations.

### 3.4 Calculations

Absolute change:

`Population change = Population in 2025 - Population in 2015`

Percentage change:

`Percentage change = (Population change / Population in 2015) × 100`

Population index:

`Population index = (Population in selected year / Population in 2015) × 100`

## 4. Results and Interpretation

### 4.1 Total population

In 2015, Taiwan's mid-year population was 23,462,914; by 2025 it was 23,349,676. This represents a decrease of 113,238 people, or -0.48%.

South Korea's population was 51,014,947 in 2015 and 51,684,564 in 2025. This represents an increase of 669,617 people, or 1.31%, across the endpoints. However, the series reached a high point in 2020 and was lower in 2025, showing that the overall decade-long increase does not mean continuous annual growth.

### 4.2 Comparing the trends

South Korea had a substantially larger population than Taiwan throughout the period. In 2025, South Korea's population was approximately 2.21 times Taiwan's.

The total-population chart is useful for comparing scale, but the difference in scale makes Taiwan's smaller fluctuations harder to see. The population-index chart addresses this by setting each region's 2015 population to 100. It allows the relative changes to be compared more clearly.

### 4.3 Interpretation and limitations

The data suggest different endpoint outcomes: Taiwan's population was lower in 2025 than in 2015, while South Korea's was higher. Nevertheless, both series show that population growth slowed and that recent-year movement was not uniformly upward.

Total population alone cannot prove that a society is aging, explain why births or deaths changed, or separate natural change from migration. Further analysis would require age-structure data, births, deaths, and net migration. The data sources may also differ in estimation procedures and later revisions. These limitations should be acknowledged rather than treating the comparison as perfectly identical measurement.

## 5. Conclusion

This project used Python to compare the population trends of Taiwan and South Korea from 2015 to 2025. Taiwan's population decreased by 113,238 people (-0.48%) between the two endpoints, while South Korea's population increased by 669,617 people (1.31%). South Korea remained much more populous, but its population series also declined from its 2020 high point by 2025.

The project demonstrates how CSV data can be loaded, processed, analyzed, and visualized with Python. It also shows why careful interpretation and clear data-source documentation are essential in comparative data analysis.

## References

1. Ministry of the Interior, Taiwan. *Statistical Yearbook of Interior* (population at mid-year point; reproduced in the Ministry of Agriculture annual report). https://agrstat.moa.gov.tw/MOASDWeb/book/Book_File.ashx?chapter_id=1446_17_2
2. World Bank. *Population, total – Korea, Rep. (SP.POP.TOTL).* https://data.worldbank.org/indicator/SP.POP.TOTL?locations=KR
3. World Bank. *Population, total indicator metadata.* https://data.worldbank.org/indicator/SP.POP.TOTL

