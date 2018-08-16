Linux with Intel i7-3770K 3.50GHz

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

### padding 0 
+ 13 - exp
+ 14 - pow div gemm
+ 15 - invert
+ 16 - log 
+ 17 ~ 32 그대로 