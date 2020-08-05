## Is numnim efficient?

I try to use BLAS/LAPACK as much as I can. I'm mostly using openBLAS, which can be found here "https://github.com/xianyi/OpenBLAS/wiki/Installation-Guide". You may choose to use MKL/CBLAS/CuBLAS, whichever is more suitable for your CPU. github page for nimblas and nimlapack, has some descriptions about the compiling options.
For example, when assigning a sub matrix block (or sub-ndarray block). I search for the equal length memory blocks, and use BLAS copy routine to assign values. Also, when doing matrix decompositions, such as SVD, QR, CHOLOSKY, INV, I use LAPACK apis.
I haven't look input MKL/Cuda yet, and may support it in the future.

## Broadcasting?

Not supported yet. I may support forward and backward broadcasting in the future. By forward broadcasting, I mean broadcast shape [a1,a2,a3] to be compatible with shape such as [a1,a2,a3,a4,a5], and backward broadcasting is similarly defined. I rarely explicitly use broadcasting in python, because I'm always afraid of wrong broadcasting happening in the background,  and I can't even notice.  

## Stride tricks
I use some stride tricks to avoid copying too much data. A n-dimention array stride is a sequence (list in python) of integer numbers, such as [60,12,5,1], which means along axis0, 1st and 2nd element are 60 elements apart, and along axis1, 1st and 2nd are 12 elements apart. 

One example to use stride is transposing a ndarray. The underlying data buffer is not modified, only the stride sequence and shape sequence are modified. Consider a matrix, transposing is basically to transform a C-continuous (row major) matrix to a F-continuous (col major) representation. Memory is still continuous.


## Static typing in data frame
Since nim is a static typing language, we won't be able to enjoy equivalent flexibility in python. So when using src/core/io/io_csv to read a csv file. The function will guess data type of each column (int/float/bool/string), and store them into a data container, which is called DataFrame and is consist of 4 sub data containers, which are called TypedDataFrame (intDF,floatDF,boolDF, and stringDF). 

For example,
```nim
var
  df = read_csv("/home/someName/workspace/nim/numnim/src/core/io/data.csv")
echo df
```
```nim
==================================================================================================================================================================================================================
A1        A2        A3        A4        A5        A6        Ay        A7        A8        Ax        ...       A25       A26       A27       A28       A29       A30       A31       A32       A33       A34       
float     int       int       int       int       int       float     int       int       bool      ...       int       int       int       int       int       int       int       int       int       string    
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
1.5       1         1         1         1         1         nan       1         1         true      ...       1         1         1         1         1         1         1         1         1         a         
2.0       2         2         2         2         2         0.5       2         2         false     ...       2         2         2         2         2         2         2         2         2         b         
3.0       3         3         3         3         3         0.7       3         3         true      ...       3         3         3         3         3         3         3         3         3         c         
4.0       4         4         4         4         4         nan       4         4         false     ...       4         4         4         4         4         4         4         4         4         d         
5.0       5         5         5         5         5         nan       5         5         true      ...       5         5         5         5         5         5         5         5         5         e         
...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       
7.0       7         7         7         7         7         nan       7         7         true      ...       7         7         7         7         7         7         7         7         7         g         
8.0       8         8         8         8         8         nan       8         8         false     ...       8         8         8         8         8         8         8         8         8                   
9.0       9         9         9         9         9         nan       9         9         true      ...       9         9         9         9         9         9         9         9         9                   
10.0      10        10        10        10        10        nan       10        10        false     ...       10        10        10        10        10        10        10        10        10                  
11.0      11        11        11        11        11        nan       11        11        true      ...       11        11        11        11        11        11        11        11        11                  
==================================================================================================================================================================================================================
(36 columns, 11 rows)
```
, which can guess data types, and deal with empty values. You may also pass "dtypes" to tell the read_csv files what type those columns are.

Now when accessing a column, we cannot do something like in python df["A1"], because to compile your code, the compiler has to know  what data type A1 is. Instead, you may use df.intDF["A2"]
```nim
echo df.intDF["A2"]

[1, 2, 3, 4, 5, ..., 7, 8, 9, 10, 11], shape = [11]

echo df.intDF

Typed DataFrame : [int]
==================================================================================================================================================================================================================
A2        A3        A4        A5        A6        A7        A8        A9        A10       A11       ...       A24       A25       A26       A27       A28       A29       A30       A31       A32       A33       
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
1         1         1         1         1         1         1         1         1         1         ...       1         1         1         1         1         1         1         1         1         1         
2         2         2         2         2         2         2         2         2         2         ...       2         2         2         2         2         2         2         2         2         2         
3         3         3         3         3         3         3         3         3         3         ...       3         3         3         3         3         3         3         3         3         3         
4         4         4         4         4         4         4         4         4         4         ...       4         4         4         4         4         4         4         4         4         4         
5         5         5         5         5         5         5         5         5         5         ...       5         5         5         5         5         5         5         5         5         5         
...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       ...       
7         7         7         7         7         7         7         7         7         7         ...       7         7         7         7         7         7         7         7         7         7         
8         8         8         8         8         8         8         8         8         8         ...       8         8         8         8         8         8         8         8         8         8         
9         9         9         9         9         9         9         9         9         9         ...       9         9         9         9         9         9         9         9         9         9         
10        10        10        10        10        10        10        10        10        10        ...       10        10        10        10        10        10        10        10        10        10        
11        11        11        11        11        11        11        11        11        11        ...       11        11        11        11        11        11        11        11        11        11        
==================================================================================================================================================================================================================
(32 columns, 11 rows)
```
I would say this is the best workaround I can think of. 