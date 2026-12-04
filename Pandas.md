# Pandas Complete Notes

# Level 1: Pandas Basics

## 1. What is Pandas?

**Pandas** is a Python library used to store, organize, clean, and analyze data easily.

Pandas helps us work with data in the form of **tables**, similar to Excel spreadsheets.

### Simple Definition

> **Pandas is a Python library used to store, clean, analyze, and manipulate structured data.**

---

# 2. Installing Pandas

If Pandas is not installed, use:

```bash
pip install pandas
```

---

# 3. Importing Pandas

We normally import Pandas using the alias `pd`.

```python
import pandas as pd
```

Now we can use:

```python
pd.Series()
pd.DataFrame()
pd.read_csv()
```

---

# 4. Pandas Series

## What is a Series?

A **Series** is a **one-dimensional** data structure.

It stores:

* Values
* Index

### Simple Definition

> **Series → One-dimensional labeled data structure.**

The uploaded notes also summarize it as **one column of data with an index**.

---

# 5. Creating a Series

Use:

```python
pd.Series()
```

Example:

```python
import pandas as pd

s = pd.Series(["Ind", "Aus", "NZ"])

print(s)
```

Output:

```text
0    Ind
1    Aus
2     NZ
dtype: object
```

Here:

```text
0, 1, 2 → Index
Ind, Aus, NZ → Values
```

---

# 6. Series with Custom Index

```python
s = pd.Series(
    ["Ind", "Aus", "NZ"],
    index=["A", "B", "C"]
)

print(s)
```

Output:

```text
A    Ind
B    Aus
C     NZ
```

---

# 7. Pandas DataFrame

## What is a DataFrame?

A **DataFrame** is a **two-dimensional** data structure.

It contains:

* Rows
* Columns
* Index
* Values

It is similar to an Excel spreadsheet or database table.

### Simple Definition

> **DataFrame → Two-dimensional labeled data structure containing rows and columns.**

### Easy Remember

```text
Series    → One column
DataFrame → Multiple rows + columns
```

---

# 8. Creating a DataFrame

Use:

```python
pd.DataFrame()
```

Example:

```python
import pandas as pd

data = {
    "Name": ["Rahul", "Priya", "Amit"],
    "Age": [25, 23, 28],
    "City": ["Kolkata", "Siliguri", "Delhi"]
}

df = pd.DataFrame(data)

print(df)
```

Output:

```text
    Name  Age      City
0  Rahul   25   Kolkata
1  Priya   23  Siliguri
2   Amit   28     Delhi
```

---

# 9. Creating DataFrame from Dictionary

A dictionary is one of the most common ways to create a DataFrame.

```python
data = {
    "Name": ["Rahul", "Priya", "Amit"],
    "Age": [25, 23, 28],
    "City": ["Kolkata", "Siliguri", "Delhi"]
}

df = pd.DataFrame(data)
```

Here:

```text
Dictionary key   → Column name
Dictionary value → Column data
```

The uploaded notes use the same dictionary → DataFrame approach.

---

# 10. Creating DataFrame from List

A list of lists can also be converted into a DataFrame.

```python
data = [
    ["Rahul", 25, "Kolkata"],
    ["Priya", 23, "Siliguri"],
    ["Amit", 28, "Delhi"]
]

df = pd.DataFrame(
    data,
    columns=["Name", "Age", "City"]
)

print(df)
```

Output:

```text
    Name  Age      City
0  Rahul   25   Kolkata
1  Priya   23  Siliguri
2   Amit   28     Delhi
```

---

# 11. Creating DataFrame from NumPy Array

We can create a DataFrame from a NumPy array.

```python
import numpy as np
import pandas as pd

data = np.array([
    [101, "Rahul"],
    [102, "Priya"],
    [103, "Amit"]
])

df = pd.DataFrame(
    data,
    columns=["ID", "Name"]
)

print(df)
```

---

# 12. Index

An **index** identifies the rows of a DataFrame.

Default index:

```text
0
1
2
3
```

Example:

```python
df.index
```

We can also create a custom index:

```python
df = pd.DataFrame(
    data,
    index=["A", "B", "C"]
)
```

---

# 13. Columns

`columns` gives the column names.

```python
df.columns
```

Example output:

```text
Index(['Name', 'Age', 'City'], dtype='object')
```

---

# 14. Shape

`shape` tells us the number of:

```text
rows × columns
```

Example:

```python
df.shape
```

Output:

```text
(3, 3)
```

Meaning:

```text
3 rows
3 columns
```

---

# 15. Size

`size` tells us the **total number of elements**.

```python
df.size
```

If:

```text
3 rows × 3 columns
```

then:

```text
size = 9
```

---

# 16. ndim

`ndim` tells us the number of dimensions.

For a DataFrame:

```python
df.ndim
```

Output:

```text
2
```

For a Series:

```python
s.ndim
```

Output:

```text
1
```

Remember:

```text
Series    → ndim = 1
DataFrame → ndim = 2
```

---

# 17. Data Types

`dtypes` tells us the data type of each column.

```python
df.dtypes
```

Example:

```text
Name    object
Age      int64
```

Common types:

```text
int64
float64
object
bool
```

---

# 18. head()

`head()` displays the first rows.

```python
df.head()
```

By default it shows the first **5 rows**.

We can specify the number:

```python
df.head(3)
```

→ First 3 rows.

---

# 19. tail()

`tail()` displays the last rows.

```python
df.tail()
```

By default it shows the last **5 rows**.

```python
df.tail(3)
```

→ Last 3 rows.

---

# 20. info()

`info()` gives information about the DataFrame.

```python
df.info()
```

It provides information such as:

* Number of rows
* Column names
* Non-null values
* Data types
* Memory usage

---

# 21. describe()

`describe()` gives statistical information about numerical columns.

```python
df.describe()
```

It commonly shows:

* count
* mean
* standard deviation
* minimum
* 25%
* 50%
* 75%
* maximum

---

# Level 1 Quick Revision

| Function     | Meaning               |
| ------------ | --------------------- |
| `head()`     | First rows            |
| `tail()`     | Last rows             |
| `shape`      | Rows × columns        |
| `size`       | Total elements        |
| `ndim`       | Number of dimensions  |
| `columns`    | Column names          |
| `index`      | Row indexes           |
| `dtypes`     | Data types            |
| `info()`     | DataFrame information |
| `describe()` | Statistical summary   |

---

# Level 2: Reading and Saving Data

# 22. Reading CSV

CSV means **Comma-Separated Values**.

Use:

```python
pd.read_csv()
```

Example:

```python
import pandas as pd

df = pd.read_csv("students.csv")

print(df)
```

`read_csv()` reads a CSV file and returns a DataFrame.

---

# 23. Reading CSV from Another Folder

```python
df = pd.read_csv(
    r"C:\Users\YourName\Downloads\students.csv"
)
```

Using `r` before the path helps handle Windows backslashes.

---

# 24. Saving DataFrame to CSV

Use:

```python
df.to_csv("students_new.csv")
```

Usually we don't want Pandas to save the DataFrame index:

```python
df.to_csv(
    "students_new.csv",
    index=False
)
```

### Remember

```text
read_csv() → CSV → DataFrame

to_csv()   → DataFrame → CSV
```

---

# 25. Reading Excel

Use:

```python
pd.read_excel()
```

Example:

```python
df = pd.read_excel("students.xlsx")
```

---

# 26. Saving to Excel

Use:

```python
df.to_excel("students_new.xlsx")
```

Without saving the index:

```python
df.to_excel(
    "students_new.xlsx",
    index=False
)
```

---

# 27. Reading JSON

JSON means **JavaScript Object Notation**.

Use:

```python
df = pd.read_json("students.json")
```

---

# 28. Saving to JSON

Use:

```python
df.to_json("students.json")
```

---

# 29. Important CSV Parameters

## `skiprows`

Skips rows while reading.

```python
df = pd.read_csv(
    "students.csv",
    skiprows=2
)
```

This skips the first 2 rows.

---

## `sep`

Used when the separator is not a comma.

Example:

```text
Name|Age|City
Rahul|20|Kolkata
Priya|21|Delhi
```

Read it using:

```python
df = pd.read_csv(
    "students.csv",
    sep="|"
)
```

For tab-separated data:

```python
df = pd.read_csv(
    "students.csv",
    sep="\t"
)
```

### Remember

```text
,  → comma
|  → pipe
\t → tab
;  → semicolon
```

---

# 30. `usecols`

Reads only selected columns.

```python
df = pd.read_csv(
    "students.csv",
    usecols=["Name", "Age"]
)
```

---

# 31. `nrows`

Reads only a specific number of rows.

```python
df = pd.read_csv(
    "students.csv",
    nrows=100
)
```

→ Reads only the first 100 rows.

---

# 32. `header`

Specifies which row contains column names.

```python
df = pd.read_csv(
    "students.csv",
    header=0
)
```

---

# 33. `dtype`

Specifies data types.

```python
df = pd.read_csv(
    "students.csv",
    dtype={"Age": "int32"}
)
```

---

# 34. Important Excel Parameters

## `sheet_name`

Select a particular sheet.

```python
df = pd.read_excel(
    "students.xlsx",
    sheet_name="Sheet1"
)
```

## `skiprows`

```python
df = pd.read_excel(
    "students.xlsx",
    skiprows=2
)
```

## `usecols`

```python
df = pd.read_excel(
    "students.xlsx",
    usecols=["Name", "Age"]
)
```

## `nrows`

```python
df = pd.read_excel(
    "students.xlsx",
    nrows=10
)
```

## `header`

```python
df = pd.read_excel(
    "students.xlsx",
    header=0
)
```

## `index_col`

Makes a column the index.

```python
df = pd.read_excel(
    "students.xlsx",
    index_col="ID"
)
```

The uploaded notes identify these as important Excel-reading parameters.

---

# 35. Reading Large Datasets

If a dataset is very large, loading the entire file into RAM may use a lot of memory.

## `chunksize`

Reads the dataset in smaller parts.

```python
chunks = pd.read_csv(
    "large_data.csv",
    chunksize=10000
)

for chunk in chunks:
    print(chunk)
```

Meaning:

```text
10000 rows
     ↓
10000 rows
     ↓
10000 rows
     ↓
...
```

`chunksize=10000` means Pandas reads **10,000 rows at a time**.

---

# 36. Large Dataset with usecols

Read only the columns required:

```python
df = pd.read_csv(
    "large_data.csv",
    usecols=["name", "age", "salary"]
)
```

This can reduce memory usage.

---

# 37. Large Dataset with dtype

```python
df = pd.read_csv(
    "large_data.csv",
    dtype={
        "age": "int32",
        "salary": "float32"
    }
)
```

Smaller data types can reduce memory usage.

---

# Level 2 Quick Revision

| Task             | Function          |
| ---------------- | ----------------- |
| Read CSV         | `pd.read_csv()`   |
| Save CSV         | `df.to_csv()`     |
| Read Excel       | `pd.read_excel()` |
| Save Excel       | `df.to_excel()`   |
| Read JSON        | `pd.read_json()`  |
| Save JSON        | `df.to_json()`    |
| Large data       | `chunksize`       |
| Selected columns | `usecols`         |
| Selected rows    | `nrows`           |
| Skip rows        | `skiprows`        |
| Separator        | `sep`             |
| Data type        | `dtype`           |

---

# Level 3: Selecting and Filtering Data

# 38. Selecting One Column

Use single square brackets:

```python
df["Name"]
```

This returns a **Series**.

```text
[] → one column → Series
```

---

# 39. Selecting Multiple Columns

Use double square brackets:

```python
df[["Name", "Age", "City"]]
```

This returns a **DataFrame**.

```text
[[]] → multiple columns → DataFrame
```

This distinction is emphasized in the uploaded notes.

---

# 40. Selecting Rows

We can filter rows using a condition.

```python
df[df["Age"] > 25]
```

This selects rows where:

```text
Age > 25
```

---

# 41. Selecting Rows and Specific Columns

```python
df[
    df["Age"] > 25
][
    ["Name", "City"]
]
```

This means:

```text
First → filter rows
Second → select columns
```

---

# 42. `loc`

`loc` is used to select rows and columns using **labels or conditions**.

### Syntax

```python
df.loc[row_condition, columns]
```

Example:

```python
df.loc[
    df["Age"] > 25,
    ["Name", "City"]
]
```

Meaning:

```text
Age > 25
+
Name and City columns
```

The source notes distinguish `df[condition]` as simple row filtering and `df.loc[condition, columns]` as row filtering plus column selection.

---

# 43. `iloc`

`iloc` means **Integer Location**.

It selects rows and columns using **integer positions**.

### Syntax

```python
df.iloc[row_position, column_position]
```

---

## Select One Row

```python
df.iloc[2]
```

Selects the **3rd row** because indexing starts from `0`.

```text
0 → 1st row
1 → 2nd row
2 → 3rd row
```

---

## Select Multiple Rows

```python
df.iloc[1:4]
```

Selects:

```text
2nd
3rd
4th
```

---

## Select One Column

```python
df.iloc[:, 2]
```

Meaning:

```text
: → all rows
2 → 3rd column
```

---

## Select Multiple Columns

```python
df.iloc[:, 1:4]
```

Selects columns 2, 3 and 4.

---

## Select One Row and One Column

```python
df.iloc[2, 3]
```

Means:

```text
3rd row
4th column
```

---

## Select Specific Rows

```python
df.iloc[[0, 2, 4]]
```

Selects:

```text
1st
3rd
5th
```

---

## Select Specific Columns

```python
df.iloc[:, [0, 2, 4]]
```

Selects:

```text
1st
3rd
5th
```

---

## Select Specific Rows and Columns

```python
df.iloc[[0, 2, 4], [1, 3]]
```

Means:

```text
Rows    → 1st, 3rd, 5th
Columns → 2nd, 4th
```

---

# 44. `loc` vs `iloc`

| Feature          | `loc`                | `iloc`   |
| ---------------- | -------------------- | -------- |
| Based on         | Label/condition      | Position |
| Integer position | Not its main purpose | Yes      |
| Condition        | Yes                  | No       |
| Select rows      | Yes                  | Yes      |
| Select columns   | Yes                  | Yes      |

### Easy Remember

```text
loc  → Label / condition
iloc → Integer position
```

The uploaded notes use this same distinction.

---

# 45. Boolean Indexing

Boolean indexing filters rows using conditions.

Example:

```python
df[df["Age"] > 25]
```

Only rows where the condition is `True` are selected.

---

# 46. Single Condition

Example:

```python
df[df["Age"] > 25]
```

Other examples:

```python
df[df["Salary"] >= 30000]

df[df["City"] == "Kolkata"]

df[df["Age"] != 25]
```

---

# 47. Multiple Conditions

## AND `&`

Both conditions must be true.

```python
df[
    (df["Age"] > 25) &
    (df["City"] == "Kolkata")
]
```

## OR `|`

At least one condition must be true.

```python
df[
    (df["Age"] > 25) |
    (df["City"] == "Kolkata")
]
```

## NOT `~`

Reverses the condition.

```python
df[
    ~(df["City"] == "Kolkata")
]
```

### Important

Always use parentheses:

```python
df[
    (condition1) &
    (condition2)
]
```

This matches the Boolean-indexing pattern in the source notes.

---

# 48. `isin()`

`isin()` checks whether a column contains any value from a given list.

### Syntax

```python
df[df["column"].isin([value1, value2])]
```

Example:

```python
df[
    df["payment_mode"].isin(["UPI", "EMI"])
]
```

This means:

```text
UPI OR EMI
```

The uploaded notes explicitly use `payment_mode` for this example.

### Easy Remember

```python
isin(["UPI", "EMI"])
```

→ Match **UPI OR EMI**

---

# 49. `between()`

`between()` checks whether values are inside a range.

### Syntax

```python
df["Age"].between(20, 30)
```

By default:

```text
20 ≤ Age ≤ 30
```

Both endpoints are included.

### Filter Rows

```python
df[
    df["Age"].between(20, 30)
]
```

The source notes describe `between()` as returning `True`/`False` for values within the given range.

---

# 50. `query()`

`query()` filters rows using a condition.

### Syntax

```python
df.query("condition")
```

Example:

```python
df.query("Age > 25")
```

Multiple conditions:

```python
df.query(
    "Age > 25 and City == 'Kolkata'"
)
```

### Remember

```text
query() = Find with condition
```

---

# 51. Selecting Specific Rows and Columns

Using `loc`:

```python
df.loc[
    [0, 2],
    ["Name", "Age"]
]
```

Using `iloc`:

```python
df.iloc[
    [0, 2],
    [0, 1]
]
```

Using a condition with `loc`:

```python
df.loc[
    df["Age"] > 25,
    ["Name", "City"]
]
```

---

# Level 3 Quick Revision

| Method               | Main Use                        |
| -------------------- | ------------------------------- |
| `df["Name"]`         | One column                      |
| `df[["Name","Age"]]` | Multiple columns                |
| `df[condition]`      | Filter rows                     |
| `loc`                | Label/condition based selection |
| `iloc`               | Position based selection        |
| Boolean indexing     | Filter using conditions         |
| `isin()`             | Match multiple values           |
| `between()`          | Filter a range                  |
| `query()`            | Filter using a query condition  |

---

## Level 4: Modifying Data

# 52. Adding a New Column

The easiest way to add a column is:

```python
df["Pass"] = df["Marks"] >= 40
```

This creates a new `Pass` column.

# `assign()` and `insert()` in Pandas

## 1. `assign()`

`assign()` is used to **add a new column** to a DataFrame.

### Syntax

```python
df = df.assign(column_name=values)
```

### Example

```python
df = df.assign(
    bonus=df["salary"] * 0.10
)
```

### Important

* Adds a new column.
* Normally adds it at the **end**.
* Returns a **new DataFrame**.

---

## 2. `insert()`

`insert()` is used to **add a column at a specific position**.

### Syntax

```python
df.insert(position, "column_name", values)
```

### Example

```python
df.insert(
    1,
    "bonus",
    df["salary"] * 0.10
)
```

Here, `1` means the column is inserted at **position 1**.

### Important

* Adds a new column.
* Allows us to choose the **position**.
* Directly modifies the original DataFrame.

---

## `assign()` vs `insert()`

| `assign()`            | `insert()`                   |
| --------------------- | ---------------------------- |
| Adds a column         | Adds a column                |
| Normally at the end   | At a specific position       |
| Returns new DataFrame | Modifies original DataFrame  |
| Easy for calculations | Useful when position matters |

### Easy Remember

```text
assign() → Add column
insert() → Add column at specific position
```


# 53. Creating a Column with Values

```python
df["Gender"] = ["M", "F", "M", "F"]
```

Example:

```python
df["Bonus"] = [1000, 2000, 1500, 2500]
```

---

# 54. Creating a Column Using Calculation

Suppose:

```python
df["Salary"]
```

We want to create a bonus equal to 10% of salary:

```python
df["Bonus"] = df["Salary"] * 0.10
```

We can also calculate total salary:

```python
df["Total"] = df["Salary"] + df["Bonus"]
```

---

# 55. Updating a Column

Suppose we want to increase every salary by 5%:

```python
df["Salary"] = df["Salary"] * 1.05
```

Or add 500:

```python
df["Salary"] = df["Salary"] + 500
```

The uploaded notes show the same direct column modification pattern.

---

# 56. Modifying a Specific Value

Use `loc`.

```python
df.loc[0, "Marks"] = 90
```

This changes the value of:

```text
Row → 0
Column → Marks
```

---

# 57. `assign()`

`assign()` is used to add new columns.

```python
df = df.assign(
    bonus=df["salary"] * 0.10
)
```

It returns a **new DataFrame**.

Multiple columns can be added:

```python
df = df.assign(
    bonus=df["salary"] * 0.10,
    total=df["salary"] + df["salary"] * 0.10
)
```

---

# 58. `insert()`

`insert()` adds a new column at a **specific position**.

### Syntax

```python
df.insert(
    position,
    "column_name",
    values
)
```

Example:

```python
df.insert(
    1,
    "Age",
    [20, 21, 22]
)
```

The new column is inserted at position `1`.

Unlike `assign()`, `insert()` directly modifies the original DataFrame.

---

# 59. `assign()` vs `insert()`

| Feature                    | `assign()` | `insert()`    |
| -------------------------- | ---------- | ------------- |
| Add column                 | Yes        | Yes           |
| Specific position          | No         | Yes           |
| Returns new DataFrame      | Yes        | No            |
| Modifies original directly | No         | Yes           |
| Multiple columns           | Yes        | One at a time |

### Easy Remember

```text
assign() → Add column
insert() → Add column at a position
```

---

# 60. Creating Columns Using Multiple Calculations

Example:

```python
df["Profit"] = (
    df["Units_Sold"] *
    df["Unit_Price"]
)
```

Another example:

```python
df["Total"] = (
    df["Salary"] +
    df["Bonus"]
)
```
# Removing Columns in Pandas

Removing a column means **deleting an existing column** from a DataFrame.

## 1. Using `drop()`

The most common method.

```python
df = df.drop("Age", axis=1)
```

* `axis=1` means column.
* Removes the `Age` column.

### Remove multiple columns

```python
df = df.drop(["Age", "Salary"], axis=1)
```

---

## 2. Using `columns=`

A simpler way to use `drop()`.

```python
df = df.drop(columns="Age")
```

For multiple columns:

```python
df = df.drop(columns=["Age", "Salary"])
```

---

## 3. Using `del`

`del` directly removes a column.

```python
del df["Age"]
```

It changes the original DataFrame.

---

## 4. Using `pop()`

`pop()` removes a column **and returns the removed column**.

```python
age = df.pop("Age")
```

Now:

```python
print(age)
```

shows the removed `Age` column.

---

## 5. Using `inplace=True`

It removes the column directly from the original DataFrame.

```python
df.drop("Age", axis=1, inplace=True)
```

No need to write:

```python
df = df.drop(...)
```

## Easy Remember

```text
drop()       → remove column
del          → directly delete column
pop()        → remove + return column
inplace=True → modify original DataFrame
```

### Most Important

```python
df.drop(columns="Age")
```

Use `drop()` most of the time because it is clear and flexible.

# Removing Rows in Pandas

Removing rows means **deleting unwanted rows** from a DataFrame.

## 1. Using `drop()`

Used to remove rows by their index.

```python
df = df.drop(2)
```

Removes the row with index `2`.

### Remove Multiple Rows

```python
df = df.drop([1, 3, 5])
```

Removes rows with indexes `1`, `3`, and `5`.

### Using `axis=0`

```python
df = df.drop(2, axis=0)
```

`axis=0` means **row**.

---

## 2. Using `inplace=True`

Used when you want to modify the original DataFrame directly.

```python
df.drop(2, inplace=True)
```

No need to write `df =`.

---

## 3. Using `loc[]`

Used to remove rows based on a condition.

```python
df = df.loc[df["Age"] >= 20]
```

Only rows where `Age >= 20` will remain.

---

## 4. Using `query()`

Used to filter rows using a condition.

```python
df = df.query("Age >= 20")
```

Rows where `Age < 20` will be removed.

---

## 5. Using `dropna()`

Used to remove rows containing missing values (`NaN`).

```python
df = df.dropna()
```

### For a Specific Column

```python
df = df.dropna(subset=["Age"])
```

Removes rows where `Age` is `NaN`.

---

## 6. Using `drop_duplicates()`

Used to remove duplicate rows.

```python
df = df.drop_duplicates()
```

### Based on a Specific Column

```python
df = df.drop_duplicates(subset=["Name"])
```

---

## 7. Using `iloc[]`

`iloc[]` is mainly used to **select rows by position**.

For example:

```python
df = df.iloc[1:]
```

This removes the first row by keeping rows from position `1`.

---

# Which Method to Use?

| Method              | Use                             |
| ------------------- | ------------------------------- |
| `drop()`            | Remove specific rows by index   |
| `loc[]`             | Remove rows using a condition   |
| `query()`           | Filter rows using a condition   |
| `dropna()`          | Remove rows with missing values |
| `drop_duplicates()` | Remove duplicate rows           |
| `iloc[]`            | Select rows by position         |
| `inplace=True`      | Modify the original DataFrame   |

## Easy Remember

```text
Specific index  → drop()
Condition       → loc() / query()
Missing values  → dropna()
Duplicates      → drop_duplicates()
Position        → iloc[]
Original change → inplace=True
```

### Most Important

```python
df.drop(2)
df.loc[df["]()]()
```
# Rename in Pandas

`rename()` is used to **change column or index names**.

## Rename Column

```python
df = df.rename(columns={"Name": "Student_Name"})
```

## Rename Multiple Columns

```python
df = df.rename(columns={
    "Name": "Student_Name",
    "Age": "Student_Age"
})
```

# Data Cleaning in Pandas

## 1. What is Data Cleaning?

**Data Cleaning** means finding and handling **missing, incorrect, duplicate, or unwanted data** in a dataset.

Data cleaning is important because dirty data can give **wrong analysis results**.

### Example

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["Rahul", "Priya", "Amit", "Rahul"],
    "Age": [20, None, 22, 20],
    "Salary": [30000, 35000, None, 30000]
})

print(df)
```

Output:

```text
    Name   Age   Salary
0  Rahul  20.0  30000.0
1  Priya   NaN  35000.0
2   Amit  22.0      NaN
3  Rahul  20.0  30000.0
```

Here:

* `NaN` → Missing value
* Row 3 is a duplicate of Row 0

---

# 2. What is a Missing Value?

A **missing value** means there is **no value/data** in a particular cell.

In Pandas, a missing value is commonly shown as `NaN`.

### Example

```python
df["Age"]
```

Output:

```text
0    20.0
1     NaN
2    22.0
3    20.0
```

Here, `Age` of Priya is missing.

---

# 3. `isna()`

`isna()` checks whether a value is **missing**.

### Example

```python
df["Age"].isna()
```

Output:

```text
0    False
1     True
2    False
3    False
```

### Meaning

```text
True  → Value is missing
False → Value is present
```

---

# 4. `isnull()`

`isnull()` also checks for **missing values**.

```python
df["Age"].isnull()
```

Output:

```text
0    False
1     True
2    False
3    False
```

`isnull()` and `isna()` do the **same job**.

```text
isna() = isnull()
```

---

# 5. `notna()`

`notna()` is the opposite of `isna()`.

It checks whether a value is **not missing**.

```python
df["Age"].notna()
```

Output:

```text
0     True
1    False
2     True
3     True
```

### Meaning

```text
True  → Value is present / not missing
False → Value is missing
```

---

# 6. `notnull()`

`notnull()` is the opposite of `isnull()`.

```python
df["Age"].notnull()
```

Output:

```text
0     True
1    False
2     True
3     True
```

`notnull()` and `notna()` do the **same job**.

```text
notna() = notnull()
```

---


# 7. Comparison Table

| Function    | `True` means | `False` means |
| ----------- | ------------ | ------------- |
| `isna()`    | Missing      | Present       |
| `isnull()`  | Missing      | Present       |
| `notna()`   | Present      | Missing       |
| `notnull()` | Present      | Missing       |

---

# 8. Easy Remember

```text
isna()     → True = Missing
isnull()   → True = Missing
notna()    → True = Present
notnull()  → True = Present
```

```text
isna()    = isnull()
notna()   = notnull()
```
# `dropna()` in Pandas

`dropna()` is used to **remove rows or columns that contain missing values (`NaN`)**.

---

## 1. Basic `dropna()`

```python
df = df.dropna()
```

By default, it removes **rows** that contain at least one missing value.

### Example

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["Rahul", "Priya", "Amit"],
    "Age": [20, None, 22],
    "Salary": [30000, 35000, None]
})

print(df)
```

Before `dropna()`:

```text
    Name   Age   Salary
0  Rahul  20.0  30000.0
1  Priya   NaN  35000.0
2   Amit  22.0      NaN
```

Now:

```python
df = df.dropna()
```

Output:

```text
    Name   Age   Salary
0  Rahul  20.0  30000.0
```

### Why?

* Priya → `Age` is missing ❌
* Amit → `Salary` is missing ❌
* Rahul → No missing value ✅

---

# 2. `axis=0` — Remove Rows

`axis=0` means **rows**.

```python
df = df.dropna(axis=0)
```

This is the default behavior.

So:

```python
df.dropna()
```

and

```python
df.dropna(axis=0)
```

do the same thing.

---

# 3. `axis=1` — Remove Columns

`axis=1` means **columns**.

```python
df = df.dropna(axis=1)
```

It removes columns that contain missing values.

### Example

```text
    Name   Age   Salary
0  Rahul  20.0  30000
1  Priya   NaN  35000
2  Amit   22.0  NaN
```

After:

```python
df = df.dropna(axis=1)
```

Output:

```text
    Name
0  Rahul
1  Priya
2  Amit
```

Because both `Age` and `Salary` contain missing values.

---

# 4. `how="any"`

```python
df = df.dropna(how="any")
```

`how="any"` means:

> If **any one value** in a row is missing, remove that row.

This is the default.

```python
df.dropna()
```

is the same as:

```python
df.dropna(how="any")
```

---

# 5. `how="all"`

```python
df = df.dropna(how="all")
```

`how="all"` means:

> Remove the row only when **all values are missing**.

### Example

```text
Name    Age    Salary
Rahul   20     30000
NaN     NaN    NaN
Amit    22     40000
```

After:

```python
df.dropna(how="all")
```

The completely empty row will be removed.

---

# 6. `subset`

`subset` is used when you want to check missing values in **specific columns**.

```python
df = df.dropna(subset=["Age"])
```

Meaning:

> Remove rows where `Age` is missing.

### Example

```text
Name    Age    Salary
Rahul   20     30000
Priya   NaN    35000
Amit    22     NaN
```

```python
df.dropna(subset=["Age"])
```

Output:

```text
Name    Age    Salary
Rahul   20     30000
Amit    22     NaN
```

Priya is removed because her `Age` is missing.

Notice that Amit stays because we are checking only `Age`.

---

# 7. Multiple Columns with `subset`

```python
df = df.dropna(subset=["Age", "Salary"])
```

Now Pandas checks both `Age` and `Salary`.

A row with a missing value in either of these columns will be removed.

---

# 8. `inplace=True`

Normally:

```python
df = df.dropna()
```

creates the changed DataFrame and stores it back in `df`.

You can also use:

```python
df.dropna(inplace=True)
```

This directly changes the original DataFrame.

So you do not need:

```python
df = 
```

---

# 9. `dropna()` on a Specific Column

You can also use:

```python
df["Age"] = df["Age"].dropna()
```

But this is **not the usual way to remove rows** from a DataFrame.

For removing rows based on `Age`, prefer:

```python
df = df.dropna(subset=["Age"])
```

---

# 10. Important Parameters

| Parameter      | Meaning                               |
| -------------- | ------------------------------------- |
| `axis=0`       | Remove rows                           |
| `axis=1`       | Remove columns                        |
| `how="any"`    | Remove if any value is missing        |
| `how="all"`    | Remove only if all values are missing |
| `subset`       | Check specific columns                |
| `inplace=True` | Modify original DataFrame             |

# Pandas `fillna()`

## 1. Definition

`fillna()` is used to replace missing values (`NaN` or `None`) in a Pandas Series or DataFrame.

## 2. Syntax

```python
df.fillna(value)
```

## 3. Fill Missing Values with a Fixed Value

```python
df.fillna(0)       # Replace missing values with 0
df.fillna(1000)    # Replace missing values with 1000
```

## 4. Example

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["Rahul", "Priya", "Amit"],
    "Age": [20, None, 22],
    "Salary": [30000, 35000, None]
})

df = df.fillna(1000)
print(df)
```

**Output:**

```text
    Name     Age   Salary
0  Rahul    20.0  30000.0
1  Priya  1000.0  35000.0
2   Amit    22.0   1000.0
```

## 5. Fill Different Columns with Different Values

```python
df.fillna({
    "Age": 0,
    "Salary": 1000
})
```

## 6. Fill Missing Values Using Mean

```python
df["Age"] = df["Age"].fillna(df["Age"].mean())
```

Mean is the average of the available numeric values.

## 7. Fill Missing Values Using Median

```python
df["Age"] = df["Age"].fillna(df["Age"].median())
```

Median is the middle value of sorted data.

## 8. Fill Missing Values Using Mode

```python
df["Name"] = df["Name"].fillna(df["Name"].mode()[0])
```

Mode is the most frequently occurring value.

## 9. Forward Fill and Backward Fill

```python
df.ffill()  # Fill using the previous valid value
df.bfill()  # Fill using the next valid value
```

Example:

```python
s = pd.Series([10, None, 30])

print(s.ffill().tolist())  # [10, 10, 30]
print(s.bfill().tolist())  # [10, 30, 30]
```

## 10. Important Notes

- `fillna()` replaces missing values; it does not delete rows.
- Use `df = df.fillna(0)` to save the result.
- Mean and median are useful for numerical data.
- Mode is useful for categorical data.
- Choose replacement values carefully because they can affect data analysis.

# Pandas `duplicated()` Function

## 1. What is `duplicated()`?

- `duplicated()` is a Pandas function.
- It is used to find duplicate (repeated) rows in a DataFrame.
- It returns `True` for duplicate rows and `False` for unique rows.

## 2. Syntax

```python
df.duplicated()
```

## 3. Example

```python
import pandas as pd

data = {
    'Name': ['Rahul', 'Amit', 'Rahul', 'Riya'],
    'Age': [20, 21, 20, 22],
    'Marks': [80, 75, 80, 90]
}

df = pd.DataFrame(data)

print(df.duplicated())
```

**Output:**

```text
0    False
1    False
2     True
3    False
dtype: bool
```

**Explanation:**

- Row 0: Unique row → `False`
- Row 1: Unique row → `False`
- Row 2: Same as row 0 → `True`
- Row 3: Unique row → `False`

## 7. Difference Between `duplicated()` and `drop_duplicates()`

| Function | Use |
|---|---|
| `duplicated()` | Finds duplicate rows |
| `drop_duplicates()` | Removes duplicate rows |

## Level 6

# Pandas `sort_values()` Function

## 1. What is `sort_values()`?

- `sort_values()` is a Pandas function.
- It is used to sort data in a DataFrame.
- We can sort data in ascending or descending order.
- We can sort data using one column or multiple columns.

**Example:**

- Ascending Order: Small to Large (10, 20, 30, 40)
- Descending Order: Large to Small (40, 30, 20, 10)

---

## 2. Syntax

```python
df.sort_values(
    by,
    axis=0,
    ascending=True,
    inplace=False,
    na_position='last'
)
```

### Important Parameters

| Parameter | Description |
|---|---|
| `by` | Column name used for sorting |
| `axis=0` | Sort rows (default) |
| `axis=1` | Sort columns |
| `ascending=True` | Sort from small to large (default) |
| `ascending=False` | Sort from large to small |
| `inplace=True` | Modify the original DataFrame |
| `inplace=False` | Return a new sorted DataFrame (default) |
| `na_position='first'` | Put missing values first |
| `na_position='last'` | Put missing values last (default) |

---

## 3. Example DataFrame

```python
import pandas as pd

data = {
    'Name': ['Rahul', 'Amit', 'Riya', 'Suman'],
    'Age': [22, 20, 21, 23],
    'Marks': [75, 90, 65, 85]
}

df = pd.DataFrame(data)

print(df)
```

**Output:**

| | Name | Age | Marks |
|---|---|---:|---:|
| 0 | Rahul | 22 | 75 |
| 1 | Amit | 20 | 90 |
| 2 | Riya | 21 | 65 |
| 3 | Suman | 23 | 85 |

---

## 4. Ascending Order

Ascending means sorting values from small to large.

**Example:**

```python
df.sort_values(by='Marks')
```

**Output:**

| | Name | Age | Marks |
|---|---|---:|---:|
| 2 | Riya | 21 | 65 |
| 0 | Rahul | 22 | 75 |
| 3 | Suman | 23 | 85 |
| 1 | Amit | 20 | 90 |

**Explanation:**

- First: 65
- Second: 75
- Third: 85
- Fourth: 90


### Difference Between `sort_values()` and `sort_index()`

| Function | Purpose |
|---|---|
| `sort_values()` | Sorts data using column values |
| `sort_index()` | Sorts data using index labels |

## 11. Important Points to Remember

1. `sort_values()` is used to sort DataFrame values.
2. `by` specifies the column name.
3. `ascending=True` means Small to Large.
4. `ascending=False` means Large to Small.
5. We can sort using multiple columns.
6. `inplace=True` modifies the original DataFrame.
7. `na_position` controls the position of missing values.
8. `sort_values()` does not change the original DataFrame by default.
9. `sort_index()` sorts data using index labels.

---

## 12. Quick Revision

| Code | Meaning |
|---|---|
| `df.sort_values(by='Marks')` | Sort Marks in ascending order |
| `df.sort_values(by='Marks', ascending=False)` | Sort Marks in descending order |
| `df.sort_values(by=['Age', 'Marks'])` | Sort using multiple columns |
| `df.sort_values(by='Marks', inplace=True)` | Modify the original DataFrame |
| `df.sort_values(by='Marks', na_position='first')` | Put missing values first |
| `df.sort_index()` | Sort using index labels |


# Pandas `rank()` Function

## 1. What is `rank()`?

- `rank()` is a Pandas function.
- It is used to assign a rank to each value in a Series or DataFrame.
- It helps us find the 1st, 2nd, 3rd position, etc.
- It is useful for ranking students, products, employees, sales, and more.

## 2. Syntax

```python
df['column'].rank(
    ascending=True,
    method='average'
)
```

## 3. Example DataFrame

```python
import pandas as pd

data = {
    'Name': ['Rahul', 'Amit', 'Riya', 'Suman', 'Raj'],
    'Marks': [75, 90, 65, 85, 80]
}

df = pd.DataFrame(data)

print(df)
```

**Output:**

| | Name | Marks |
|---|---|---:|
| 0 | Rahul | 75 |
| 1 | Amit | 90 |
| 2 | Riya | 65 |
| 3 | Suman | 85 |
| 4 | Raj | 80 |

---

## 4. Basic `rank()`

```python
df['Rank'] = df['Marks'].rank()

print(df)
```

**Output:**

| | Name | Marks | Rank |
|---|---|---:|---:|
| 0 | Rahul | 75 | 2.0 |
| 1 | Amit | 90 | 5.0 |
| 2 | Riya | 65 | 1.0 |
| 3 | Suman | 85 | 4.0 |
| 4 | Raj | 80 | 3.0 |

**Explanation:**

- By default, `ascending=True`.
- The smallest value gets Rank 1.
- The largest value gets the last rank.

---

## 5. Descending Rank

If we want the highest value to get Rank 1, use `ascending=False`.

```python
df['Rank'] = df['Marks'].rank(ascending=False)

print(df)
```

**Output:**

| | Name | Marks | Rank |
|---|---|---:|---:|
| 0 | Rahul | 75 | 3.0 |
| 1 | Amit | 90 | 1.0 |
| 2 | Riya | 65 | 5.0 |
| 3 | Suman | 85 | 2.0 |
| 4 | Raj | 80 | 4.0 |

**Remember:**

- `ascending=True` = Smallest value gets Rank 1.
- `ascending=False` = Largest value gets Rank 1.

---

## 6. `method` Parameter

The `method` parameter decides how to assign ranks when two or more values are equal (tied).

Example:

```python
marks = pd.Series([90, 80, 80, 70])
```

### A. `method='average'` (Default)

Gives the average rank to equal values.

```python
marks.rank(method='average', ascending=False)
```

**Output:**

```text
0    1.0
1    2.5
2    2.5
3    4.0
```

Explanation:

- 90 gets Rank 1.
- Both 80 values get the average of Rank 2 and 3 = 2.5.
- 70 gets Rank 4.

### B. `method='min'`

Gives the smallest rank to equal values.

```python
marks.rank(method='min', ascending=False)
```

**Output:**

```text
0    1.0
1    2.0
2    2.0
3    4.0
```

### C. `method='max'`

Gives the largest rank to equal values.

```python
marks.rank(method='max', ascending=False)
```

**Output:**

```text
0    1.0
1    3.0
2    3.0
3    4.0
```

### D. `method='first'`

Gives ranks according to the original order of the values.

```python
marks.rank(method='first', ascending=False)
```

**Output:**

```text
0    1.0
1    2.0
2    3.0
3    4.0
```

### E. `method='dense'`

Gives equal ranks to equal values without leaving gaps in the next rank.

```python
marks.rank(method='dense', ascending=False)
```

**Output:**

```text
0    1.0
1    2.0
2    2.0
3    3.0
```

### Difference Between Ranking Methods

| Method | Output |
|---|---|
| `average` | 1, 2.5, 2.5, 4 |
| `min` | 1, 2, 2, 4 |
| `max` | 1, 3, 3, 4 |
| `first` | 1, 2, 3, 4 |
| `dense` | 1, 2, 2, 3 |

---

## 7. Important Parameters

| Parameter | Description |
|---|---|
| `ascending=True` | Smallest value gets Rank 1 |
| `ascending=False` | Largest value gets Rank 1 |
| `method='average'` | Gives average rank to tied values |
| `method='min'` | Gives the smallest rank to tied values |
| `method='max'` | Gives the largest rank to tied values |
| `method='first'` | Ranks according to original order |
| `method='dense'` | Gives consecutive ranks without gaps |
| `na_option='keep'` | Keeps missing values as NaN (default) |
---

## 11. Important Points to Remember

1. `rank()` assigns a rank to each value.
2. By default, `ascending=True`.
3. `ascending=False` gives Rank 1 to the highest value.
4. `method` controls how equal values are ranked.
5. `dense` does not leave gaps in ranks.
6. `sort_values()` sorts DataFrame rows.
7. We can use `rank()` and `sort_values()` together.
8. By default, `rank()` returns floating-point ranks.

---

## 12. Quick Revision

| Code | Meaning |
|---|---|
| `df['Marks'].rank()` | Rank in ascending order |
| `df['Marks'].rank(ascending=False)` | Rank in descending order |
| `df['Marks'].rank(method='dense')` | Dense ranking |
| `df['Marks'].rank(method='min')` | Minimum rank for tied values |
| `df.sort_values(by='Marks')` | Sort Marks in ascending order |
| `df.sort_values(by='Marks', ascending=False)` | Sort Marks in descending order |

---

