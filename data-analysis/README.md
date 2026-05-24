# Statistical Data Analysis

Univariate and multivariate statistical analysis with visualization using Python.

## Projects Overview

Two complementary analysis approaches:
1. Univariate Analysis - Single variable exploration
2. Multivariate Analysis - Multiple variable relationships

## Notebooks

### univariate_analysis.ipynb

**Purpose**: Analyze individual variables in isolation

**Techniques**:
- Descriptive statistics
- Distribution analysis
- Central tendency measures
- Dispersion measures
- Visualization of single variables

**Methods Covered**:

**Measures of Central Tendency**:
- Mean: Average value
- Median: Middle value
- Mode: Most frequent value

**Measures of Dispersion**:
- Range: Max - Min
- Variance: Spread from mean
- Standard Deviation: Square root of variance
- Quartiles: 25th, 50th, 75th percentiles
- IQR: Interquartile range (Q3 - Q1)

**Visualizations**:
- Histograms: Distribution shape
- Box plots: Outlier detection
- Density plots: Smooth distribution
- Bar charts: Categorical data

---

### multivariate_analysis.ipynb

**Purpose**: Explore relationships between multiple variables

**Techniques**:
- Correlation analysis
- Scatter plots
- Heatmaps
- Pair plots
- Multiple variable interactions

**Methods Covered**:

**Correlation Analysis**:
- Pearson correlation coefficient
- Correlation matrix
- Positive/negative relationships
- Strength of association

**Visualizations**:
- Scatter plots: Two-variable relationships
- Correlation heatmaps: All relationships at once
- Pair plots: Multiple scatter plots
- Grouped bar charts: Category comparisons

## Datasets

### student_performance.csv
- Academic performance metrics
- Multiple subjects and scores
- Student demographic information
- 171 KB, comprehensive dataset

### student_insomnia.csv
- Sleep patterns data
- 1000+ student records
- Educational outcomes
- Health and performance correlations
- 182 KB dataset

## Technical Details

### Univariate Analysis Workflow

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load data
df = pd.read_csv('data.csv')

# Descriptive statistics
print(df.describe())

# Central tendency
mean = df['column'].mean()
median = df['column'].median()
mode = df['column'].mode()[0]

# Dispersion
std = df['column'].std()
variance = df['column'].var()
range_val = df['column'].max() - df['column'].min()

# Visualization
plt.hist(df['column'], bins=20)
plt.show()

sns.boxplot(data=df, y='column')
plt.show()
```

### Multivariate Analysis Workflow

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load data
df = pd.read_csv('data.csv')

# Correlation matrix
corr_matrix = df.corr()
print(corr_matrix)

# Heatmap
sns.heatmap(corr_matrix, annot=True, cmap='coolwarm')
plt.show()

# Scatter plot
plt.scatter(df['var1'], df['var2'])
plt.xlabel('Variable 1')
plt.ylabel('Variable 2')
plt.show()

# Pair plot
sns.pairplot(df)
plt.show()
```

## Key Statistical Concepts

### Univariate Statistics

**Mean**:
- Sum of values / Count
- Affected by outliers
- Best for normally distributed data

**Median**:
- Middle value when sorted
- Robust to outliers
- Better for skewed distributions

**Mode**:
- Most frequent value
- Can have multiple modes
- Useful for categorical data

**Standard Deviation**:
- Average distance from mean
- Low: Data clustered near mean
- High: Data spread out
- Units same as original data

**Variance**:
- Squared standard deviation
- Measures spread
- Units are squared

### Multivariate Statistics

**Correlation Coefficient (r)**:
- Range: -1 to +1
- +1: Perfect positive correlation
- -1: Perfect negative correlation
- 0: No linear correlation

**Interpreting r**:
- 0.0 to 0.3: Weak correlation
- 0.3 to 0.7: Moderate correlation
- 0.7 to 1.0: Strong correlation

**Correlation vs Causation**:
- Correlation does NOT imply causation
- Third variables may explain relationship
- Always consider context

## Visualization Guide

### Histogram
**When to use**: Show distribution of numerical data
**What it shows**: Frequency of values in bins
**Good for**: Finding normal/skewed distributions

### Box Plot
**When to use**: Compare distributions, find outliers
**What it shows**: Median, quartiles, outliers
**Good for**: Quick distribution comparison

### Scatter Plot
**When to use**: Explore two-variable relationship
**What it shows**: Individual data points
**Good for**: Finding patterns, trends, clusters

### Heatmap
**When to use**: Show correlation matrix
**What it shows**: Strength of all pairwise correlations
**Good for**: Quick overview of relationships

### Pair Plot
**When to use**: Explore all variable pairs
**What it shows**: Multiple scatter plots + histograms
**Good for**: Comprehensive multivariate view

## Example Analysis: Student Data

### Univariate Questions

**Sleep Hours**:
- What's the average sleep duration?
- How much variability in sleep patterns?
- Are there outliers (very high/low sleep)?
- Is the distribution normal or skewed?

**Academic Performance**:
- What's the typical grade range?
- How spread out are the scores?
- Are there distinct performance groups?

### Multivariate Questions

**Sleep vs Performance**:
- Does more sleep correlate with better grades?
- What's the strength of this relationship?
- Are there optimal sleep hours?

**Multiple Factors**:
- Which factors most influence performance?
- Are sleep and stress related?
- Do demographics matter?

## Common Patterns to Look For

**Univariate**:
- Normal distribution (bell curve)
- Skewed distribution (left/right tail)
- Bimodal (two peaks)
- Outliers (extreme values)
- Uniform distribution

**Multivariate**:
- Positive correlation (both increase)
- Negative correlation (one increases, other decreases)
- Non-linear relationships
- Clusters or groups
- No correlation (random scatter)

## Statistical Insights

### From Univariate Analysis

**Skewness**:
- Right skew: Mean > Median (outliers pull mean right)
- Left skew: Mean < Median (outliers pull mean left)
- Symmetric: Mean = Median

**Kurtosis**:
- High kurtosis: Heavy tails, outliers common
- Low kurtosis: Light tails, fewer outliers

### From Multivariate Analysis

**Identifying Relationships**:
1. Look at correlation coefficients
2. Visualize with scatter plots
3. Check for non-linear patterns
4. Consider confounding variables

**Making Decisions**:
- Use multiple perspectives
- Combine quantitative and visual
- Consider domain knowledge
- Be cautious about causation

## Use Cases

**Education**:
- Student performance analysis
- Intervention effectiveness
- Resource allocation
- Policy decisions

**Health**:
- Sleep pattern impact
- Lifestyle factor correlations
- Risk assessment
- Treatment outcomes

**Business**:
- Sales analysis
- Customer segmentation
- Product performance
- Market trends

## Best Practices

1. Always visualize data first
2. Check for outliers
3. Understand data context
4. Use appropriate measures for data type
5. Don't over-interpret correlations
6. Report uncertainty
7. Validate findings

## Common Mistakes to Avoid

- Ignoring outliers
- Assuming causation from correlation
- Using mean for skewed data
- Not checking data quality
- Over-relying on single metric
- Cherry-picking results

## Tools and Libraries

```python
# Data manipulation
import pandas as pd
import numpy as np

# Visualization
import matplotlib.pyplot as plt
import seaborn as sns

# Statistics
from scipy import stats
```

## Expected Outputs

**Univariate**:
- Summary statistics table
- Distribution plots
- Outlier identification
- Statistical descriptions

**Multivariate**:
- Correlation matrix
- Heatmap visualizations
- Scatter plot arrays
- Relationship insights

## Dependencies

```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
scipy>=1.7.0  # Optional for advanced stats
```

## Resources

- Pandas Statistics: https://pandas.pydata.org/docs/user_guide/computation.html
- Seaborn Tutorial: https://seaborn.pydata.org/tutorial.html
- Statistical Thinking: https://www.openintro.org/book/os/

## Next Steps

After basic analysis:
- Hypothesis testing
- ANOVA for group comparisons
- Regression analysis
- Time series analysis
- Predictive modeling

---

These notebooks provide foundation for statistical data exploration and analysis.
