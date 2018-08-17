+ Precision : 1e-\<number\>

# Ubuntu 16.04 x64 with Intel i7-3770K 3.50GHz

## double
### padding 100
+ 13 - exp
+ 14 - div mul gemm invert
+ 15 - 전부다

### padding 1.0
+ 13 - exp
+ 14 - pow gemm 
+ 15 - invert div / add scal mul 은 출력상(16자리까지) 값이 같으나, 비교 정확성을 위한 padding 때문인지 fail 
+ 16 - 전부다 

### no padding
+ 13 - exp
+ 14 - pow div gemm
+ 15 - invert
+ 16 - log 
+ 17 ~ 32 그대로 

# Windows 10 x64 with i7-3520M 2.90GHz

### no padding
+ 10 - cgemm(cgemm만 )
+ 11 - 
+ 12 - exp
+ 13 - pow div 
+ 14 - invert 

### padding 1.0
+ 10 - cgemm(cgemm만 )
+ 11 - 
+ 12 - exp
+ 13 - pow div 
+ 14 - mul invert