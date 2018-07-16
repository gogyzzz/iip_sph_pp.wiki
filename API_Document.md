이 페이지는 본 프로젝트의 함수들에 대한 호출 방법과 리턴 값 등의 사용법에 대한 설명이 포함되어 있습니다.

***

# BLAS Level 1 Routines and Functions
## asum ()
```
DTYPE asum(MAT *mat, UINT inc);
```
  실수형 matrix mat과, 계산할 element들의 index 증가값을 인자로 넘겨줍니다. 넘겨받은 mat의 [inc](용어사전_inc)에 따른 모든 인자들의 절대값을 더한 값을 반환합니다.

## casum ()
```
DTYPE asum(CMAT *mat, UINT inc);
```
  복소수형 matrix mat과, 계산할 element들의 index 증가값을 인자로 넘겨줍니다. 넘겨받은 mat의 [inc](용어사전_inc)에 따른 모든 인자들의 절대값을 더한 값을 반환합니다. 
Ex) {A + Bi, C + Di} > return : `|A| + |B| + |C| + |D|`


***
.  
.  
.  
==작성 규칙==
# Field Name
## func_name
```
function prototype
```
[용어](미지원_blas_함수)  
  설명.