[[Python]]

## Reading from Various Formats
```python
pd.read_csv() opens a csv file
pd.read.xlsx()
```
1. 
## DF in general:
```python
- **shape**: Returns the dimensions (number of rows and columns) of the DataFrame.
- **info()**: Provides a summary of the DataFrame, including data types and non-null counts.
- **describe()**: Generates summary statistics for numerical columns.
- **head(), tail()**: Displays the first or last n rows of the DataFrame.
- **mean(), sum(), min(), max()**: Calculate summary statistics for columns.
- **sort_values()**: Sort the DataFrame by one or more columns.
- **groupby()**: Group data based on specific columns for aggregation.
- **fillna(), drop(), rename()**: Handle missing values, drop columns, or rename columns.
- **apply()**: Apply a function to each element, row, or column of the DataFrame.
- **transform(callable)**: Apply a function to each element, row, or column of the DataFrame.
```
## Dataframe With Dict
```python
   pd.DataFrame({'songs':['song1'.....], 
					   'year': ['yearOfSong1'.....]})
					   
   
```
   ![[Pasted image 20260213203415.png]]
### crating a df of a column
```python
	   x=df [[colname]] #<-expecting a list of columns so always returns a dataframe, not a Series, getting rid of the brackets returns a series
```
```python
	#multiple
	x=df[[colname1,colname2,colname3,colname4 ]
```

## Using Iloc
   ```python
   iloc[row_index, col_index]: -> df.iloc[0,0]: #firtst-row first-col
	# or access by name
	iloc[row_index, col_index]: -> df.iloc[0,'artist']: #firtst-row first-col
   ```
### replace index of the df:
```python
		   df_new = df
		   df_new.index = ['a','b','c','d']
		   
		   #so accessing with iloc by row would now be
		   df_new.iloc['a', 'artist'] = 'Michael Jackson'
```
   ![[Pasted image 20260213201514.png]]
### iloc permits for python like slicing
```python
   df_new.iloc[0:2,0:3]
```
![[Pasted image 20260213201827.png]]
#### or by tag name with loc
```python
   z=df.loc[0:2, 'artist':'released']
   we can also set artist as the index to retrieve with loc's tag retrieval
   df = df.set_index('Artist')
```
   1. ![[Pasted image 20260213202022.png]]
### Extracting [Unique]:
```python
   df['released'].unique()
```
### boolean expression using entire column
```python
df['released']>1979
```
   1. ![[Pasted image 20260213203637.png]]
##### using the output above we can get the dataframe of the matching values
```python
	  df1=df[df['Released']>1979]
	 filtered_df = df[(df["age"] > 30) & (df["salary"] < 50000)`
```
  ## output of the above expression 
  ![[Pasted image 20260213203917.png]]

# SAVING TO FILE
1. [CSV]:
	1. ```python
	   2. `dataframe_name.to_csv("output.csv", index=False)`
	   ```
## Series
```python
s = pd.Series([1,2,3,4,5,6])

0    1
1    2
2    3
3    4
4    5
5    6
dtype: int64

access by label s[2]
access by position s.iloc[3]
attributes:
- **values**: Returns the Series data as a NumPy array.
- **index**: Returns the index (labels) of the Series.
- **shape**: Returns a tuple representing the dimensions of the Series.
- **size**: Returns the number of elements in the Series.
- **mean(), sum(), min(), max()**: Calculate summary statistics of the data.
- **unique(), nunique()**: Get unique values or the number of unique values.
- **sort_values(), sort_index()**: Sort the Series by values or index labels.
- **isnull(), notnull()**: Check for missing (NaN) or non-missing values.
- **apply()**: Apply a custom function to each element of the Series.
- **info()**: Provides information about the DataFrame, including data types and memory usage.

1. `dataframe_name.describe()` -> Generates statistics summary of numeric columns in the DataFrame.
   
AXIS = 0  INDICATES ROWS, 1 for COLUMNS
-----DROP-----
1. `df.drop(["age", "salary"], axis=1, inplace=True) # Will drop columns`
2. `df.drop(index=[5, 10], axis=0, inplace=True) # Will drop rows`
   
------dropna()--------
1. `dataframe_name.dropna(axis=0, inplace=True)`
   
-------DUPLICATED---------
1. `duplicate_rows = df[df.duplicated()]`
   
   
------- GROUPED---------
1. `grouped = dataframe_name.groupby(by, axis=0, level=None, as_index=True,`
2. `sort=True, group_keys=True, squeeze=False, observed=False, dropna=True)`
3. `grouped = df.groupby(["category", "region"]).agg({"sales": "sum"})`
   
------MERGE------
1. `merged_df = pd.merge(df1, df2, on=["column1", "column2"])`
   merge on common columns
---------REPLACE-------------
2. `df["status"].replace("In Progress", "Active", inplace=True)`
```
