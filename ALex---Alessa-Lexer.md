## Alessa Lexer (Short name ALex)

Is a lexer using the [Irony](https://www.nuget.org/packages/Irony) parser kit. Its purpose is to add additional functionality to the current T-SQL language, using the string concatenation for adding filters and columns at the end of the SQL string.

We can use as follows:
```
-- ALex string
From(MyTable)
Select(Col1, Col2)
```
It is converted to:
```TSQL
SELECT [Col1], [Col2] FROM [MyTable]
```

### Select
#### String/Non string Alias, Null, harcoded and operations support.

``` TSQL
-- ALex
From(My.Table AS My)
Select(My.Col1 AS ThisColum, My.Col2 AS AnotherColumn, My.Col3 AS 'String.ColumName', NULL as NullColumn, My.Col1 + 1 AS OperationColumn), 125 AS Val1

-- T-SQL
SELECT [My].[Col1] AS [ThisColum], [My].[Col2] AS [AnotherColumn], [My].[Col3] AS [String.ColumName], NULL as [NullColumn], [My].[Col1] + 1 AS [OperationColumn], 125 AS [Val1]
FROM [My].[Table] AS [My]
```

#### Aggregate functions

``` TSQL
-- ALex
From(My.Table)
Select(My.Col1, MAX(My.Col2 + 1) AS Expression)
GroupBy(My.Col1)

-- T-SQL
SELECT [My].[Col1], MAX([My].[Col2] + 1) AS [Expression]
FROM [My].[Table] GROUP BY [My].[Col1]
```

#### RAW Expressions

``` TSQL
-- ALex
From(MyTable)
Select(RAW('CASE WHEN A < B THEN 1 WHEN A = B THEN 2 ELSE 3 END') AS Result)

-- T-SQL
SELECT CASE WHEN A < B THEN 1 WHEN A = B THEN 2 ELSE 3 END AS [Result]
FROM [MyTable]
```

