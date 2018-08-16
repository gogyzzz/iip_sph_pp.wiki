+ 13 - exp
+ 14 - pow gemm 
+ 15 - invert div / add scal mul 은 출력상(16자리까지) 값이 같으나, 비교 정확성을 위한 padding 때문인지 fail 
+ 16 - 전부다 : round 같은 것도 fail 나는데, 부동소수점의 한계 수준인듯 