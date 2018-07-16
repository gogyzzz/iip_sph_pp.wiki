이 페이지는 본 프로젝트의 함수들에 대한 호출 방법과 리턴 값 등의 사용법에 대한 설명이 포함되어 있습니다.

***

# BLAS Level 1 Routines and Functions
## asum ()
```C
DTYPE asum(MAT *mat, UINT inc);
```
  [실수형 matrix](용어사전_mat) 1개와 계산할 element들의 index 증가값을 인자로 받습니다. 넘겨받은 mat의 [inc](용어사전_inc)에 따른 모든 인자들의 절대값을 더한 값을 반환합니다.

## casum ()
```C
DTYPE asum(CMAT *mat, UINT inc);
```
  [복소수형 matrix](용어사전_cmat) 1개와 계산할 element들의 index 증가값을 인자로 받습니다. 넘겨받은 mat의 [inc](용어사전_inc)에 따른 모든 인자들의 절대값을 더한 값을 반환합니다. 
Ex) {A + Bi, C + Di} > return : `|A| + |B| + |C| + |D|`

## axpy()
```C
void axpy(DTYPE alpha, MAT *x, MAT *y);
```
  [실수형 matrix](용어사전_mat) 2개와 상수 alpha를 인자로 받습니다. 넘겨받은 x에 상수 alpha를 곱하고, 이를 y에 더하여 저장합니다. y값은 함수의 호출 이후 달라질 수 있으니 주의하십시오.


***
.  
.  
.  
==작성 규칙==
# Field Name
## func_name
```C
function prototype
```
[용어](미지원_blas_함수)  
  설명.