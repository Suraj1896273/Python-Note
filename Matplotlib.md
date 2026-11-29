# 1. What is Data Visualization?

## Definition

Data Visualization is the process of representing data in a visual form, such as charts, graphs, maps, and diagrams.

It helps us understand data easily and find useful information from large datasets.

## Example

Suppose we have the sales data of a shop:

| Product | Sales |
|---------|-------|
| Mobile | 50000 |
| Laptop | 80000 |
| Headphones | 20000 |
| Tablet | 40000 |

We can represent this data using a **Bar Chart**.

Instead of reading all the numbers, we can easily understand which product has the highest sales.

## Advantages of Data Visualization

1. Makes complex data easy to understand.
2. Helps identify patterns and trends.
3. Makes comparison easier.
4. Saves time in data analysis.
5. Helps in better decision-making.

## Common Types of Data Visualization

1. Bar Chart
2. Line Chart
3. Pie Chart
4. Histogram
5. Scatter Plot
6. Box Plot

# Matplotlib

## 1. Definition
Matplotlib is a Python library used to create graphs, charts, and plots for data visualization.

## 2. Importance of Matplotlib
- Helps to understand data easily.
- Makes large datasets easier to understand.
- Helps identify patterns and trends.
- Helps compare different data values.
- Useful in Data Analysis and Data Science.
- Helps to find outliers.

## 3. Features
- Easy to learn and use.
- Supports different types of charts.
- Allows customization of graphs.
- Works with NumPy and Pandas.
- Supports 2D and 3D visualization.



## 6. Types of Charts
1. **Line Chart:** Shows trends over time.
2. **Bar Chart:** Compares different categories.
3. **Pie Chart:** Shows percentages.
4. **Histogram:** Shows data distribution.
5. **Scatter Plot:** Shows the relationship between two variables.
6. **Box Plot:** Shows data spread and outliers.

## 7. Important Functions

| Function | Description |
|---|---|
| `plt.plot()` | Creates a line chart |
| `plt.bar()` | Creates a bar chart |
| `plt.pie()` | Creates a pie chart |
| `plt.hist()` | Creates a histogram |
| `plt.scatter()` | Creates a scatter plot |
| `plt.title()` | Adds a title |
| `plt.xlabel()` | Adds X-axis label |
| `plt.ylabel()` | Adds Y-axis label |
| `plt.legend()` | Displays legend |
| `plt.show()` | Displays the chart |
| `plt.savefig()` | Saves the chart |


# Matplotlib – Bar Plot

## 1. Definition
A Bar Plot is a type of graph used to compare different categories of data using rectangular bars.

**Example:** Comparing the ratings of Python, C, C++, and Java.

## 2. Importance
- Compares different categories.
- Identifies the highest and lowest values.
- Makes data easy to understand.
- Useful in sales and data analysis.

## 3. Basic Syntax

```python
plt.bar(x, height)
```

## 4. Important Functions and Parameters

| Function / Parameter | Description |
|---|---|
| `plt.bar()` | Creates a vertical bar plot. |
| `plt.barh()` | Creates a horizontal bar plot. |
| `plt.xlabel()` | Sets X-axis label. |
| `plt.ylabel()` | Sets Y-axis label. |
| `plt.title()` | Sets chart title. |
| `plt.show()` | Displays the chart. |
| `plt.legend()` | Displays the legend. |
| `plt.xticks()` | Sets X-axis tick labels. |
| `plt.yticks()` | Sets Y-axis tick labels. |
| `width` | Controls bar width. |
| `color` | Changes bar color. |
| `edgecolor` | Changes border color. |
| `linewidth` | Controls border thickness. |
| `alpha` | Controls transparency. |
| `label` | Gives a name to the data series. |

## 5. Legend (`plt.legend()`)

**Definition:** Legend identifies different data series in a graph.

```python
plt.bar(x, y, label='Python')
plt.legend(loc='upper right')
```

## 6. Multiple Bar Graph

**Definition:** A Multiple Bar Graph compares two or more datasets across the same categories.

- `np.arange()` – Creates numerical positions.
- `width` – Controls bar width.
- `p - width/2` – Moves bars left.
- `p + width/2` – Moves bars right.
- `plt.xticks()` – Sets category names.

# Matplotlib – Scatter Plot

## 1. Definition

A Scatter Plot is a type of graph used to show the relationship between two numerical variables using dots (points).

Each dot represents one data point.

**Example:** Showing the relationship between students' study hours and their exam marks.

## 2. Importance

- Shows the relationship between two variables.
- Helps identify positive and negative correlations.
- Helps identify patterns and trends.
- Helps detect outliers.
- Useful in Data Analysis and Data Science.
- Helps understand numerical data easily.

## 3. Basic Syntax

```python
plt.scatter(x, y)
```

**Example:**

```python
import matplotlib.pyplot as plt

x = [1, 2, 3, 4, 5]
y = [10, 20, 30, 40, 50]

plt.scatter(x, y)

plt.xlabel("X Values")
plt.ylabel("Y Values")
plt.title("Scatter Plot")

plt.show()
```

## 4. Important Functions and Parameters

| Function / Parameter | Description |
|---|---|
| `plt.scatter()` | Creates a scatter plot. |
| `plt.xlabel()` | Sets X-axis label. |
| `plt.ylabel()` | Sets Y-axis label. |
| `plt.title()` | Sets chart title. |
| `plt.show()` | Displays the chart. |
| `plt.legend()` | Displays the legend. |
| `plt.xticks()` | Sets X-axis tick labels. |
| `plt.yticks()` | Sets Y-axis tick labels. |
| `plt.grid()` | Displays grid lines. |
| `plt.xlim()` | Sets X-axis limits. |
| `plt.ylim()` | Sets Y-axis limits. |
| `s` | Controls the size of dots. |
| `c` | Changes the color of dots. |
| `marker` | Changes the shape of dots. |
| `alpha` | Controls dot transparency. |
| `cmap` | Applies a color map to numerical values. |
| `edgecolors` | Changes the border color of dots. |
| `linewidths` | Controls the border thickness. |
| `label` | Gives a name to the data series. |


**Important Marker Symbols:**

| Marker | Shape |
|---|---|
| `'o'` | Circle |
| `'*'` | Star |
| `'+'` | Plus |
| `'x'` | Cross |
| `'s'` | Square |
| `'^'` | Triangle |
| `'D'` | Diamond |
| `'v'` | Down Triangle |
| `'p'` | Pentagon |
| `'h'` | Hexagon |

## 9. Color Map (`cmap`)

**Definition:** The `cmap` parameter is used to apply different colors to dots based on numerical values.

```python
colors = [10, 20, 30, 40, 50]

plt.scatter(x, y, c=colors, cmap='viridis')

plt.colorbar()

plt.show()
```

**Important Color Maps:**

| Color Map | Description |
|---|---|
| `viridis` | Purple to yellow |
| `plasma` | Purple to yellow |
| `inferno` | Dark to bright |
| `cool` | Cyan to magenta |
| `hot` | Black to red to yellow |
| `jet` | Blue to red |
| `rainbow` | Multiple colors |
| `gray` | Black and white |

## 18. Types of Correlation in Scatter Plot

1. **Positive Correlation:** When one variable increases, the other variable also increases.

2. **Negative Correlation:** When one variable increases, the other variable decreases.

3. **No Correlation:** When there is no clear relationship between two variables.

## 19. When to Use Scatter Plot?

- To compare study hours and exam marks.
- To analyze product price and sales.
- To find the relationship between height and weight.
- To analyze advertising cost and profit.
- To identify outliers in datasets.
- To understand relationships between numerical columns.


# Matplotlib – Histogram Plot

## 1. Definition

A Histogram is a type of graph used to show the frequency distribution of numerical data using rectangular bars.

It helps us understand how numerical data is distributed across different ranges or intervals.

**Example:** Showing the distribution of students' exam marks.

## 2. Importance

- Helps understand the distribution of numerical data.
- Shows how frequently values occur within different ranges.
- Helps identify data concentration.
- Helps identify the spread of data.
- Helps identify skewness in data.
- Helps detect unusual data patterns.
- Useful in Data Analysis and Data Science.
- Helps understand whether data is normally distributed.

## 3. Basic Syntax

```python
plt.hist(x, bins=None)
```

**Explanation:**

- `x` – Numerical dataset.
- `bins` – Divides numerical data into different groups or intervals.

**Example:**

```python
import matplotlib.pyplot as plt

marks = [10, 20, 25, 30, 35, 40, 45, 50, 55, 60,
         65, 70, 75, 80, 90]

plt.hist(marks)

plt.xlabel("Marks")
plt.ylabel("Frequency")
plt.title("Students Marks Distribution")

plt.show()
```

## 4. All Important Functions and Parameters

| Function / Parameter | Description |
|---|---|
| `plt.hist()` | Creates a histogram. |
| `plt.xlabel()` | Sets X-axis label. |
| `plt.ylabel()` | Sets Y-axis label. |
| `plt.title()` | Sets chart title. |
| `plt.show()` | Displays the histogram. |
| `plt.legend()` | Displays the legend. |
| `plt.xticks()` | Sets X-axis tick positions and labels. |
| `plt.yticks()` | Sets Y-axis tick positions and labels. |
| `plt.grid()` | Displays grid lines. |
| `plt.xlim()` | Sets X-axis limits. |
| `plt.ylim()` | Sets Y-axis limits. |
| `bins` | Controls the number or boundaries of intervals. |
| `range` | Sets the minimum and maximum data range. |
| `density` | Displays probability density instead of frequency. |
| `weights` | Assigns weights to individual data values. |
| `cumulative` | Creates a cumulative histogram. |
| `bottom` | Sets the bottom position of histogram bars. |
| `histtype` | Changes the histogram style. |
| `align` | Controls the alignment of bars. |
| `orientation` | Changes vertical or horizontal orientation. |
| `rwidth` | Controls the relative width of bars. |
| `log` | Uses a logarithmic scale for the frequency axis. |
| `color` | Changes the bar color. |
| `edgecolor` | Changes the border color. |
| `linewidth` | Controls border thickness. |
| `linestyle` | Changes the border line style. |
| `alpha` | Controls transparency. |
| `label` | Gives a name to the histogram. |
| `stacked` | Stacks multiple histograms on top of each other. |
| `facecolor` | Sets the face color of histogram patches. |

## Difference Between Bar Plot And Histogram Plot

| Bar Plot | Histogram |
|---|---|
| Used for categorical data. | Used for numerical data. |
| Bars usually have gaps. | Bars usually have no gaps. |
| Compares different categories. | Shows frequency distribution. |
| Order of categories can be changed. | Numerical intervals follow numerical order. |
| Example: Sales of products. | Example: Distribution of marks. |

## 25. Types of Distribution in Histogram

### 1. Normal Distribution

Data is distributed symmetrically around the center. It looks like a bell-shaped curve.

### 2. Right-Skewed Distribution (Positive Skewness)

Most values are concentrated on the left side, with a long tail on the right side.

### 3. Left-Skewed Distribution (Negative Skewness)

Most values are concentrated on the right side, with a long tail on the left side.

## 26. When to Use Histogram?

- To understand the distribution of numerical data.
- To analyze students' marks distribution.
- To analyze employees' salary distribution.
- To understand the age distribution of people.
- To analyze product price distribution.
- To identify data concentration and spread.
- To detect skewness and unusual patterns.

