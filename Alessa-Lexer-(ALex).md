## Alessa Lexer (Short name ALex)

Similar to the T-SQL syntax, ALex is a lexer that uses the [Irony](https://www.nuget.org/packages/Irony) parser kit. Its purpose is to add additional functionality to the current T-SQL language, using the string concatenation for adding filters at the end of the SQL string.

Actually ALex **does not** support:
* Nested/Sub queries.
* INSERT with SELECT statements.
* UPDATE with JOIN statements.


### Sample
```
-- ALex string
From(MyTable)
Select(Col1, Col2)
Distinct()
```
It is converted to:
```TSQL
SELECT DISTINCT [Col1], [Col2]
FROM [MyTable]
```

### Select
#### String/Non string Alias, Null, harcoded and operations support.

``` TSQL
-- ALex
From(My.Table AS My)
Select(My.Col1 AS ThisColum, My.Col2 AS AnotherColumn, My.Col3 AS 'String.ColumName', NULL as NullColumn, My.Col1 + 1 AS OperationColumn, 125 AS Val1)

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

### Filtering

#### Simple filtering

``` TSQL
-- ALex
From(MyTable)
Select(MyCol1, MyCol2)
Filter((MyCol1 > 0 OR MyCol2 < 1) AND (MyCol1 = 2 OR MyCol2 <> 3) AND (MyCol1 >= 4 OR MyCol2 <= 5) AND (MyCol1 != 6))

-- T-SQL
SELECT [MyCol1], [MyCol2]
FROM [MyTable]
WHERE (([MyCol1] >  0 OR [MyCol2] <  1) AND ([MyCol1] =  2 OR [MyCol2] <>  3) AND ([MyCol1] >=  4 OR [MyCol2] <=  5) AND ([MyCol1] <>  6))
```
#### Multiple filter statements.

``` TSQL
-- ALex
From(My.Table)
Select(My.Col1, My.Col2)
Filter((My.Col1 IS NOT NULL OR My.Col < 0) )
Filter ((RAW('CONVERT(DATE, My.Col3) <= GETDATE()') OR R <> 4) AND (R > 345 OR My.Col7 IS NOT NULL))
Filter ((RAW('CONVERT(DATE, My.Col3) <= GETDATE()') AND R <> 4) OR (R > 345 AND My.Col7 IS NOT NULL))

-- T-SQL
SELECT [My].[Col1], [My].[Col2]
FROM [My].[Table]
WHERE (([My].[Col1] IS NOT NULL OR [My].[Col] <  0)) AND ((CONVERT(DATE, My.Col3) <= GETDATE() OR [R] <>  4) AND ([R] >  345 OR [My].[Col7] IS NOT NULL)) AND ((CONVERT(DATE, My.Col3) <= GETDATE() AND [R] <>  4) OR ([R] >  345 AND [My].[Col7] IS NOT NULL))
```

### Order By, Group By, Top/Limit

``` TSQL
-- ALex
From(My.Table)
Select(My.Col1, My.Col2)
Filter(My.Col1 IS NOT NULL)
OrderBY(My.Col1 DESC, My.Col2 ASC)

-- T-SQL
SELECT [My].[Col1], [My].[Col2] FROM [My].[Table]
WHERE ([My].[Col1] IS NOT NULL)
ORDER BY [My].[Col1] DESC, [My].[Col2]
```

``` TSQL
-- ALex
From(My.Table)
Select(My.Col1, My.Col2)
Filter(My.Col1 IS NOT NULL)
OrderBY(My.Col1 DESC, My.Col2 ASC)
Page(2) -- Paging starts from 1
Limit(10)

-- T-SQL
SELECT *
FROM (SELECT [My].[Col1], [My].[Col2], ROW_NUMBER() OVER (ORDER BY [My].[Col1] DESC, [My].[Col2]) AS [row_num]
      FROM [My].[Table] WHERE ([My].[Col1] IS NOT NULL)) AS [results_wrapper]
WHERE [row_num] BETWEEN 11 AND 20
```
### Join

``` TSQL
-- ALex
From(My.Table AS My)
Select(My.Col1, A1.Col2, A2.Col1, A3.Col2)
Join(Inner, A1.OtherTable AS A1, My.Col1 = A1.Col1 AND (A1.Col2 + 1 <= My.Col2 OR A1.Col2 +1 >= My.Col2))
Join(Right, A2.OtherTable AS A2, My.Col1 = A2.Col1)
Join(Left, A3.OtherTable AS A3, My.Col1 = A3.Col1 AND A3.Col2 < My.Col2)
Join(Inner, OtherTable AS A4, My.Col1 = A1.Col1 AND (A1.Col2 + 1 <= My.Col2 OR A1.Col2 +1 >= My.Col2))
Join(Right, OtherTable AS A5, My.Col1 = A2.Col1)
Join(Left, OtherTable, My.Col1 = A3.Col1 AND A3.Col2 < My.Col2)

-- T-SQL
SELECT [My].[Col1], [A1].[Col2], [A2].[Col1], [A3].[Col2] FROM [My].[Table] AS [My] 
INNER JOIN [A1].[OtherTable] AS [A1] ON ([My].[Col1] = [A1].[Col1] AND ([A1].[Col2] + 1 <= [My].[Col2] OR [A1].[Col2] + 1 >= [My].[Col2]))
RIGHT JOIN [A2].[OtherTable] AS [A2] ON ([My].[Col1] = [A2].[Col1])
LEFT JOIN [A3].[OtherTable] AS [A3] ON ([My].[Col1] = [A3].[Col1] AND [A3].[Col2] < [My].[Col2])
INNER JOIN [OtherTable] AS [A4] ON ([My].[Col1] = [A1].[Col1] AND ([A1].[Col2] + 1 <= [My].[Col2] OR [A1].[Col2] + 1 >= [My].[Col2]))
RIGHT JOIN [OtherTable] AS [A5] ON ([My].[Col1] = [A2].[Col1])
LEFT JOIN [OtherTable] ON ([My].[Col1] = [A3].[Col1] AND [A3].[Col2] < [My].[Col2])
```

You can look at the [ALex.Test](https://github.com/DanielMaestro/Alessa/tree/master/Tests/ALex.Test) project for a full list of samples.