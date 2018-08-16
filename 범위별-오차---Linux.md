Linux Intel i7-3770K 3.50GHz

### padding 1.0
+ 13 - exp
+ 14 - pow gemm 
+ 15 - invert div / add scal mul 은 출력상(16자리까지) 값이 같으나, 비교 정확성을 위한 padding 때문인지 fail 
+ 16 - 전부다 : round 같은 것도 fail 나는데, 부동소수점의 한계 수준인듯 

### padding 빼고  
+ 13 - exp
+ 14 - pow div gemm
+ 15 - invert
+ 16 - log 
+ 17 ~ 32 ok 