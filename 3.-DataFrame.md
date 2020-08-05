# IO
For now, numnim only read and write csv files. A csv file will be loaded into memory as a DataFrame, and data types will be automatically guessed with first 100 rows. Missing integer values will be replaced with -2147483648, and missing float values will be replaced with NaN. An integer index ( 0 ..< rows) will be created.

## Read a CSV File.

```nim
when isMainModule:
  import os
  var df : DataFrame
  
  df = read_csv(absolutePath("nim/numnim/tests/sample_data/csv/contacts.csv"))
  echo df.`$`(colWidth=20)
```
```
====================================================================================================================================================================================
index              |id                  location_id         organization_id     service_id          name                title               email               department          
int                |int                 int                 string              string              string              string              string              string              
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
0                  |1                   1                                                           Susan Houston       Director of Older Ad                                        
1                  |2                   1                                                           Christina Gonzalez  Center Director                                             
2                  |3                   2                                                           Brenda Brown        Director, Second Car                                        
3                  |4                   3                                                           Howard Lader, LCSW  Manager, Senior Peer                                        
4                  |5                   4                                                           Kimberly Pesavento  Director of Visitati                                        
...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 
26                 |27                  19                                                          Sharon Petersen     Administrator                                               
27                 |28                  21                                                          Moncef                                                      Office of Innovation
28                 |29                  22                                                          Suzanne Badenhoop   Board President     suzanne@example.com Referrals           
29                 |32                  -2147483648         8                                       Elizabeth Feeney    CEO                 e.feeney@foobar.org Operations          
30                 |36                  -2147483648                             22                  Joe Smith           CalFresh Specialist john.smith@example.oCalFresh Application
====================================================================================================================================================================================
```
## Write a CSV File
```nim
  df = read_csv(absolutePath("nim/numnim/tests/sample_data/csv/olympic-data.csv"))
  echo df
  df.to_csv(absolutePath("nim/numnim/tests/sample_data/csv/olympic-data-output.csv"), index=true)
```
```
======================================================================
index    |Year      UK        USSR      Russia    USA       China     
int      |int       int       int       int       int       int       
----------------------------------------------------------------------
0        |1896      7         0         0         20        0         
1        |1900      78        0         0         55        0         
2        |1904      2         0         0         394       0         
3        |1908      347       0         0         63        0         
4        |1912      160       0         0         101       0         
...       ...       ...       ...       ...       ...       ...       
21       |1992      50        0         0         224       83        
22       |1996      26        0         115       260       110       
23       |2000      55        0         188       248       79        
24       |2004      57        0         192       264       94        
25       |2008      77        0         143       315       184       
======================================================================
```
A csv file with index column is created as follows (index column is created when loading the data).
|index|Year|UK |USSR|Russia|USA|China|
|-----|----|---|----|------|---|-----|
|0    |1896|7  |0   |0     |20 |0    |
|1    |1900|78 |0   |0     |55 |0    |
|2    |1904|2  |0   |0     |394|0    |
|3    |1908|347|0   |0     |63 |0    |
|4    |1912|160|0   |0     |101|0    |
|5    |1920|107|0   |0     |193|0    |

...

## Index
You may set any column or columns as index. A DataFrame's index is characterized by a seq[int] (df.rowIndex) and an index DataFrame (df.indexDF).
```nim
  df = read_csv(absolutePath("nim/numnim/tests/sample_data/csv/contacts.csv"))
  df.set_index(["id","location_id"])
  echo df.`$`(colWidth=20)
```
```
========================================================================================================================================================================================================
index               idx:id              idx:location_id    |organization_id     service_id          name                title               email               department          index               
int                 int                 int                |string              string              string              string              string              string              int                 
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
0                   1                   1                  |                                        Susan Houston       Director of Older Ad                                        0                   
1                   2                   1                  |                                        Christina Gonzalez  Center Director                                             1                   
2                   3                   2                  |                                        Brenda Brown        Director, Second Car                                        2                   
3                   4                   3                  |                                        Howard Lader, LCSW  Manager, Senior Peer                                        3                   
4                   5                   4                  |                                        Kimberly Pesavento  Director of Visitati                                        4                   
...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 
26                  27                  19                 |                                        Sharon Petersen     Administrator                                               26                  
27                  28                  21                 |                                        Moncef                                                      Office of Innovation27                  
28                  29                  22                 |                                        Suzanne Badenhoop   Board President     suzanne@example.com Referrals           28                  
29                  32                  -2147483648        |8                                       Elizabeth Feeney    CEO                 e.feeney@foobar.org Operations          29                  
30                  36                  -2147483648        |                    22                  Joe Smith           CalFresh Specialist john.smith@example.oCalFresh Application30                  
========================================================================================================================================================================================================
(7 columns, 31 rows)
```

You may reset_index, and columns including the seq[int] (df.rowIdx) will be moved into the DataFrame as new columns, a new seq[int] index will be created.
```nim
  df = read_csv(absolutePath("nim/numnim/tests/sample_data/csv/contacts.csv"))
  df.set_index(["id","location_id"])
  df.reset_index()
  echo df.`$`(colWidth=20)
```
```
============================================================================================================================================================================================================================
index              |organization_id     service_id          name                title               email               department          index               id                  location_id         index_              
int                |string              string              string              string              string              string              int                 int                 int                 int                 
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
0                  |                                        Susan Houston       Director of Older Ad                                        0                   1                   1                   0                   
1                  |                                        Christina Gonzalez  Center Director                                             1                   2                   1                   1                   
2                  |                                        Brenda Brown        Director, Second Car                                        2                   3                   2                   2                   
3                  |                                        Howard Lader, LCSW  Manager, Senior Peer                                        3                   4                   3                   3                   
4                  |                                        Kimberly Pesavento  Director of Visitati                                        4                   5                   4                   4                   
...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 ...                 
26                 |                                        Sharon Petersen     Administrator                                               26                  27                  19                  26                  
27                 |                                        Moncef                                                      Office of Innovation27                  28                  21                  27                  
28                 |                                        Suzanne Badenhoop   Board President     suzanne@example.com Referrals           28                  29                  22                  28                  
29                 |8                                       Elizabeth Feeney    CEO                 e.feeney@foobar.org Operations          29                  32                  -2147483648         29                  
30                 |                    22                  Joe Smith           CalFresh Specialist john.smith@example.oCalFresh Application30                  36                  -2147483648         30                  
============================================================================================================================================================================================================================
(10 columns, 31 rows)
```

## Slice by Columns
You may slice a DataFrame with a column name of a sequence of column names. Returned values are stored in a new DataFrame that shares memory with the original DataFrame.
```nim
  df = read_csv(absolutePath("nim/numnim/tests/sample_data/csv/contacts.csv"))
  echo df[["id","location_id"]]
```
```
=================================
index     |id         location_id
int       |int        int        
---------------------------------
0         |1          1          
1         |2          1          
2         |3          2          
3         |4          3          
4         |5          4          
...        ...        ...        
26        |27         19         
27        |28         21         
28        |29         22         
29        |32         -2147483648
30        |36         -2147483648
=================================
(2 columns, 31 rows)
```
When you know the data type (say int/float), it's recommended to slice columns using the TypedDataFrame (i.e. df.intDF/df.floatDF/df.boolDF/df.stringDF) for further manipulations of data.
```nim
  df = read_csv(absolutePath("nim/numnim/tests/sample_data/csv/contacts.csv"))
  echo df.intdf
  echo df.intDF["id"]
```
```
_________________________________
Typed DataFrame : [int]
=================================
index     |id         location_id
---------------------------------
0          1          1          
1          2          1          
2          3          2          
3          4          3          
4          5          4          
...        ...        ...        
26         27         19         
27         28         21         
28         29         22         
29         32         -2147483648
30         36         -2147483648
=================================
(2 columns, 31 rows)
[1, 2, 3, 4, 5, ..., 27, 28, 29, 32, 36], shape = [31]
```