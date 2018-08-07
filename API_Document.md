### 이 페이지는 본 프로젝트의 함수들에 대한 호출 방법과 리턴 값 등의 사용법에 대한 설명이 포함되어 있습니다.

# INDEX<a name = "index"></a>
1. [BLAS Level 1 Routines and Functions](#blas1)
2. [BLAS Level 2 Routines and Functions](#blas2)
3. [BLAS Level 3 Routines and Functions](#blas3)
4. [Matrix Operation](#matrix)
5. [wav File Operation](#wav)

***

<a name = "blas1"></a>
# 1. [BLAS Level 1 Routines and Functions](#index)
## asum ()
```C
DTYPE asum(MAT *mat, UINT inc);
```
  [실수형 matrix][_mat] 1개와 계산할 element들의 index 증가값을 인자로 받습니다. 넘겨받은 mat의 [inc](_inc)에 따른 모든 인자들의 절대값을 더한 값을 반환합니다.

<details><summary>파생형</summary>

## casum ()
```C
DTYPE casum(CMAT *mat, UINT inc);
```
  [복소수형 matrix][_cmat] 1개와 계산할 element들의 index 증가값을 인자로 받습니다. 넘겨받은 mat의 [inc](_inc)에 따른 모든 인자들의 절대값을 더한 값을 반환합니다. 
Ex) {A + Bi, C + Di} > return : `|A| + |B| + |C| + |D|`
***
</details>

## axpy()
```C
void axpy(DTYPE alpha, MAT *x, MAT *y);
```
  [실수형 matrix][_mat] 2개와 [상수(DTYPE)][_dtype] alpha를 인자로 받습니다. 넘겨받은 x에 상수 alpha를 곱하고, 이를 y에 더하여 저장합니다. y값은 함수의 호출 이후 달라질 수 있으니 주의하십시오.

<details><summary>파생형</summary>

## caxpy()
```C
void caxpy(CTYPE alpha, CMAT *x, CMAT *y);
```
  [복소수형 matrix][_cmat] 2개와 [상수(CTYPE)][_ctype] alpha를 인자로 받습니다. 넘겨받은 x에 상수 alpha를 곱하고, 이를 y에 더하여 저장합니다. y값은 함수의 호출 이후 달라질 수 있으니 주의하십시오.

***
</details>

## copy()
```C
void copy(MAT* src, MAT* des);
```
[실수형 matrix][_mat] 2개를 인자로 받습니다. src의 데이터를 des의 데이터로 복사합니다. 함수의 호출 이후 des의 data가 달라질 수 있으니 주의하십시오.

<details><summary>파생형</summary>

## ccopy()
```C
void ccopy(CMAT* src, CMAT* des);
```
  [복소수형 matrix][_cmat] 2개를 인자로 받습니다. src의 데이터를 des의 데이터로 복사합니다. 함수의 호출 이후 des의 data가 달라질 수 있으니 주의하십시오.

***
</details>

## dot()
```C
DTYPE dot(MAT* src_x, UINT x_increment, MAT *src_y, UINT y_increment);
```
[실수형 matrix][_mat] 2개와 각 행렬의 [increment][_inc]를 1개씩 인자로 받습니다. 두 행렬의 각 element들 끼리의 곱을 구하여 이를 모두 더한 값을 반환합니다. [DTYPE][_dtype]을 반환합니다.

<details><summary>파생형</summary>

## cdot()
```C
CTYPE cdot(CMAT* src_x, UINT x_increment, MAT *src_y, UINT y_increment);
```
[복소수형 matrix][_cmat] 1개와 [실수형 matrix][_mat] 1개를 인자로 받습니다. 각 행렬의 [increment][_inc]를 1개씩 인자로 받습니다. 두 행렬의 각 element들 끼리의 곱을 구하여 이를 모두 더한 값을 반환합니다. 허수부의 값에 관계없이 [CTYPE][_ctype]을 반환합니다.

## udot()
```C
CTYPE udot(CMAT *src_x, UINT x_increment, CMAT *src_y, UINT y_increment);
```
[복소수형 matrix][_cmat] 2개를 인자로 받습니다. 각 행렬의 [increment][_inc]를 1개씩 인자로 받습니다. 두 행렬의 각 element들 끼리의 곱을 구하여 이를 모두 더한 값을 반환합니다. 허수부의 값에 관계없이 [CTYPE][_ctype]을 반환합니다.

***
</details>

## swap()
```C
void swap(MAT* src_x, MAT* src_y);
```
[실수형 matrix][_mat] 2개를 인자로 받습니다. 각 행렬의 [increment][_inc]는 1로 가정합니다. 각 행렬의 data를 서로 바꾸어줍니다. 별도로 반환하지 않고 src_x, src_y의 내용을 바로 변경하므로 함수의 호출 이후 src_x, src_y의 data가 달라질 수 있으므로 주의하십시오.

<details><summary>파생형</summary>

## swap_inc()
```C
void swap_inc(MAT* src_x, UINT x_inc, MAT* src_y, UINT y_inc);
```
[실수형 matrix][_mat] 2개와 각 행렬의 [increment][_inc]를 1개씩 인자로 받습니다. 각 행렬의 data를 서로 바꾸어줍니다. 별도로 반환하지 않고 src_x, src_y의 내용을 바로 변경하므로 함수의 호출 이후 src_x, src_y의 data가 달라질 수 있으므로 주의하십시오.

## cswap()
```C
void cswap(CMAT* src_x, CMAT* src_y);
```
[복소수형 matrix][_cmat] 2개를 인자로 받습니다. 각 행렬의 [increment][_inc]는 1로 가정합니다. 각 행렬의 data를 서로 바꾸어줍니다. 별도로 반환하지 않고 src_x, src_y의 내용을 바로 변경하므로 함수의 호출 이후 src_x, src_y의 data가 달라질 수 있으므로 주의하십시오.

## cswap_inc()
```C
void cswap_inc(CMAT* src_x, UINT x_inc, CMAT* src_y, UINT y_inc);
```
[복소수형 matrix][_cmat] 2개와 각 행렬의 [increment][_inc]를 1개씩 인자로 받습니다. 각 행렬의 data를 서로 바꾸어줍니다. 별도로 반환하지 않고 src_x, src_y의 내용을 바로 변경하므로 함수의 호출 이후 src_x, src_y의 data가 달라질 수 있으므로 주의하십시오.

***
</details>

## amax()
```C
UINT amax(MAT *src);
```
[실수형 matrix][_mat] 1개를 인자로 받습니다. 행렬의 각 element들 중 가장 큰 절댓값을 가지는 element를 찾아 해당 원소의 index를 반환합니다. [increment][_inc]는 1로 가정합니다.

<details><summary>파생형</summary>

## amax_inc()
```C
UINT amax_inc(MAT *src, UINT inc);
```
[실수형 matrix][_mat] 1개와 [increment][_inc] 1개를 인자로 받습니다. 행렬의 각 element들 중 가장 큰 절댓값을 가지는 element를 찾아 해당 원소의 index를 반환합니다.

## camax()
```C
UINT camax(CMAT *src);
```
[복소수형 matrix][_cmat] 1개를 인자로 받습니다. 행렬의 각 element들 중 가장 큰 절댓값을 가지는 element를 찾아 해당 원소의 index를 반환합니다. [increment][_inc]는 1로 가정합니다. 

## camax_inc()
```C
UINT camax_inc(CMAT *src, UINT inc);
```
[복소수형 matrix][_cmat] 1개와 각 행렬의 [increment][_inc]를 1개씩 인자로 받습니다. 행렬의 각 element들 중 가장 큰 절댓값을 가지는 element를 찾아 해당 원소의 index를 반환합니다.

***
</details>

## amin()
```C
UINT amin(MAT *src);
```
[실수형 matrix][_mat] 1개를 인자로 받습니다. 행렬의 각 element들 중 가장 작은 절댓값을 가지는 element를 찾아 해당 원소의 index를 반환합니다. [increment][_inc]는 1로 가정합니다.

<details><summary>파생형</summary>

## amin_inc()
```C
UINT amin_inc(MAT *src, UINT inc);
```
[실수형 matrix][_mat] 1개와 [increment][_inc] 1개를 인자로 받습니다. 행렬의 각 element들 중 가장 작은 절댓값을 가지는 element를 찾아 해당 원소의 index를 반환합니다.

## camin()
```C
UINT camin(CMAT *src);
```
[복소수형 matrix][_cmat[ 1개를 인자로 받습니다. 행렬의 각 element들 중 가장 작은 절댓값을 가지는 element를 찾아 해당 원소의 index를 반환합니다. [increment][_inc]는 1로 가정합니다. 

## camin_inc()
```C
UINT camin_inc(CMAT *src, UINT inc);
```
[복소수형 matrix][_cmat] 1개와 각 행렬의 [increment][_inc]를 1개씩 인자로 받습니다. 행렬의 각 element들 중 가장 작은 절댓값을 가지는 element를 찾아 해당 원소의 index를 반환합니다.

***
</details>

## cabs1()
```C
DTYPE cabs1(CTYPE val);
```
[CTYPE][_ctype] 1개를 인자로 받습니다. 해당 복소수의 절대값을 구하여 반환합니다. 이 함수의 연산은 다음과 같습니다 :  
`|A + Bi| => |A| + |B|`

## rot()
```C
void rot(MAT *src_x, MAT *src_y, DTYPE c, DTYPE s);
```
Get plane rotation of real points.
* Input : [Real Matrix][_mat] x2, [DTYPE][_dtype] x2
* Output : Modify input matrices value.

## rotg()
```C
void rotg(DTYPE *a, DTYPE *b, DTYPE *c, DTYPE *s);
```
Computes the parameters for a Givens rotation.
* Input : [DTYPE][_dtype] x4  
(a, b) for input value / (c, s) for output
* Output : Modify input 4 variables.

## nrm2()
```C
DTYPE nrm2(MAT* src);
```
[실수형 matrix][_mat] 1개를 인자로 받습니다. 입력받은 src를 벡터로 두고 Euclidean norm을 구하여 반환합니다. 반환값은 [DTYPE][_dtype]입니다. [increment][_inc]는 1로 가정합니다. 

<details><summary>파생형</summary>

## nrm2_inc()
```C
DTYPE nrm2_inc(MAT* src, UINT inc);
```
[실수형 matrix][_mat] 1개와 [increment](_inc) 1개를 인자로 받습니다. 입력받은 src를 벡터로 두고 Euclidean norm을 구하여 반환합니다. 반환값은 [DTYPE][_dtype]입니다.

## cnrm2()
```C
DTYPE cnrm2(CMAT* src);
```
[복소수형 matrix][_cmat] 1개를 인자로 받습니다. 입력받은 src를 벡터로 두고 Euclidean norm을 구하여 반환합니다. 반환값은 [DTYPE][_dtype]입니다. [increment][_inc]는 1로 가정합니다. 

## cnrm2_inc()
```C
DTYPE cnrm2_inc(CMAT* src, UINT inc);
```
[복소수형 matrix][_cmat] 1개와 [increment](_inc) 1개를 인자로 받습니다. 입력받은 src를 벡터로 두고 Euclidean norm을 구하여 반환합니다. 반환값은 [DTYPE](_dtype)입니다.

***
</details>

## scal()
```C
void scal(DTYPE alpha, MAT*mat);
```
[실수형 matrix][_mat]* mat의 모든 원소에 [실수][_dtype] alpha를 곱합니다. 

<details><summary>파생형</summary>

## scal_inc()
```C
void scal_inc(UINT size,DTPYE alpha, DTYPE*X, UINT incx);
```
[실수배열][_mat]* X의 [increment][_inc] incx 간격의 원소 size개 만큼 [실수][_dtype] alpha를 곱합니다.

아래 두 줄의 코드는 기능이 같습니다
```
scal(alpha,mat);
scal_inc(mat->d0 * mat-> d1 * mat-> d2, alpha, mat->data, 1);
```

## cscal()
```C
void cscal(DTYPE alpha, CMAT*mat);
```
[복소수형 matrix][_cmat]* mat의 모든 원소에 [실수][_dtype] alpha를 곱합니다. 

## cscal_inc()
```C
void cscal_inc(UINT size,DTPYE alpha, CTYPE*X, UINT incx);
```
[복소수배열][_mat]* X의 [increment][_inc] incx 간격의 원소 size개 만큼 [실수][_dtype] alpha를 곱합니다.

아래 두 줄의 코드는 기능이 같습니다
```
cscal(alpha,mat);
cscal_inc(mat->d0 * mat-> d1 * mat-> d2, alpha, mat->data, 1);
```

## uscal()
```C
void uscal(CTYPE alpha, CMAT*mat);
```
[복소수형 matrix][_cmat]* mat의 모든 원소에 [복소수][_ctype] alpha를 곱합니다. 

## uscal_inc()
```C
void uscal_inc(UINT size,CTPYE alpha, CTYPE*X, UINT incx);
```
[복소수배열][_cmat]* X의 [increment][_inc] incx 간격의 원소 size개 만큼 [복소수][_ctype] alpha를 곱합니다.

아래 두 줄의 코드는 기능이 같습니다
```
uscal(alpha,mat);
uscal_inc(mat->d0 * mat-> d1 * mat-> d2, alpha, mat->data, 1);
```

</details>

## col_scal
```C
void col_scal(DTYPE alpha, MAT *X, UINT idx);
```
Column scaling.
* Input : [DTYPE][_dtype] x1, [Real Matrix][_mat] x1, *unsigned int* x1
* Output : Modify input matrix

## row_scal
```C
void row_scal(DTYPE alpha, MAT *X, UINT idx);
```
Row scaling.
* Input : [DTYPE][_dtype] x1, [Real Matrix][_mat] x1, *unsigned int* x1
* Output : Modify input matrix

## add()
```C
void add(DTYPE alpha, MAT*mat);
```
[실수형 matrix][_mat]* mat의 모든 원소에 [실수][_dtype] alpha를 더합. 

<details><summary>파생형</summary>

## add_inc()
```C
void add_inc(UINT size,DTPYE alpha, DTYPE*X, UINT incx);
```
[실수배열][_mat]* X의 [increment][_inc] incx 간격의 원소 size개 만큼 [실수][_dtype] alpha를 더합니다.

아래 두 줄의 코드는 기능이 같습니다
```
add(alpha,mat);
add_inc(mat->d0 * mat-> d1 * mat-> d2, alpha, mat->data, 1);
```

## cadd()
```C
void cadd(DTYPE alpha, CMAT*mat);
```
[복소수형 matrix][_cmat]* mat의 모든 원소에 [실수][_dtype] alpha를 더합니다. 

## cadd_inc()
```C
void cadd_inc(UINT size,DTPYE alpha, CTYPE*X, UINT incx);
```
[복소수배열][_mat]* X의 [increment][_inc] incx 간격의 원소 size개 만큼 [실수][_dtype] alpha를 더합니다.

아래 두 줄의 코드는 기능이 같습니다
```
cadd(alpha,mat);
cadd_inc(mat->d0 * mat-> d1 * mat-> d2, alpha, mat->data, 1);
```


## uadd()
```C
void uadd(CTYPE alpha, CMAT*mat);
```
[복소수형 matrix][_cmat]* mat의 모든 원소에 [복소수][_ctype] alpha를 더합니다. 

## uadd_inc()
```C
void uadd_inc(UINT size,CTPYE alpha, CTYPE*X, UINT incx);
```
[복소수배열][_mat]* X의 [increment][_inc] incx 간격의 원소 size개 만큼 [복소수][_ctype] alpha를 더합니다.

아래 두 줄의 코드는 기능이 같습니다
```
uadd(alpha,mat);
uadd_inc(mat->d0 * mat-> d1 * mat-> d2, alpha, mat->data, 1);
```

</details>

## col_add
```C
void col_add(DTYPE alpha, MAT *X, UINT idx);
```
Column add.
* Input : [DTYPE][_dtype] x1, [Real Matrix][_mat] x1, *unsigned int* x1
* Output : Modify input matrix

## row_add
```C
void row_add(DTYPE alpha, MAT *X, UINT idx);
```
Row add.
* Input : [DTYPE][_dtype] x1, [Real Matrix][_mat] x1, *unsigned int* x1
* Output : Modify input matrix

<a name = "blas2"></a>
# 2. [BLAS Level 2 Routines and Functions](#index)

## gemv() : GEneralized Matrix-Vector multiplication
```C
void gemv(TRANSPOSE transA,DTYPE alpha,MAT* A,MAT* X,DTYPE beta,MAT* Y);
```
아래와 같은 연산을 수행합니다.
```
Y = alpha*A*X + beta*Y
```
인자로는 A에 대한 [TRANSPOSE](_trans)인 transA, [DTYPE][_dtype] alpha, 2차원 [실수형 matrix][_mat]* A, 1차원 [실수형 matrix][_mat]* X, [DTYPE][_dtype] beta, 1차원 [실수형 matrix][_mat]* Y를 받습니다.

<details><summary>파생형</summary>

## cgemv() : Complex - GEneralized Matrix-Vector multiplication
```C
void cgemv(TRANSPOSE transA,CTYPE alpha,CMAT* A,CMAT* X,CTYPE beta,CMAT* Y);
```   
아래와 같은 연산을 수행합니다. 
```
Y = alpha*A*X + beta*Y  
```
인자로는 A에 대한 [TRANSPOSE][_trans]인 transA, [CTYPE][_ctype] alpha, 2차원 [복소수 matrix][_cmat]* A, 1차원 [복소수형 matrix][_cmat]* X, [CTYPE][_ctype] beta, 1차원 [복소수형 matrix][_cmat]* Y를 받습니다.

</details>

<a name = "blas3"></a>
# 3. [BLAS Level 3 Routines and Functions](#index)

## gemm() : GEneral Matrix Multiplication
```C
void gemm(TRANSPOSE transA,TRANSPOSE transB, DTYPE alpha, MAT*A,MAT*B, DTYPE beta, MAT*C);
```
아래와 같은 연산을 수행합니다.
```
C = alpha*A*B + beta*B
```
인자로는 A에 대한 [TRANSPOSE](_trans)인 transA, B에 대한 [TRANSPOSE](_trans)인 transB, [DTYPE][_dtype] alpha, 2차원 [실수형 matrix][_mat]* A, 2차원 [실수형 matrix][_mat]* B, [DTYPE][_dtype] beta, 2차원 [실수형 matrix][_mat]* Y를 받습니다.  
C의 차원은 A * B 의 결과에 맞는 차원이어야 합니다.

<details><summary>파생형</summary>

## cgemm() : Complex - GEneral Matrix Multiplication
```C
void cgemm(TRANSPOSE transA,TRANSPOSE transB, CTYPE alpha, CMAT*A,CMAT*B, CTYPE beta, CMAT*C)
```

아래와 같은 연산을 수행합니다.
```
C = alpha*A*B + beta*B
```
인자로는 A에 대한 [TRANSPOSE](_trans)인 transA, B에 대한 [TRANSPOSE](_trans)인 transB, [CTYPE][_ctype] alpha, 2차원 [복소수형 matrix][_cmat]* A, 2차원 [복소수형 matrix][_cmat]* B, [CTYPE][_ctype] beta, 2차원 [복소수형 matrix][_cmat]* Y를 받습니다.  
C의 차원은 A * B 의 결과에 맞는 차원이어야 합니다.
</details>

## aABpBC()
```C
void aABpbC(DTYPE alpha, MAT*A, MAT*B, DTYPE beta, MAT*C);
```
아래를 수행합니다.
```
gemm(NoTran,NoTran,alpha,A,B,beta,C);
```
<details><summary>파생형</summary>

## aABpBtC()
```C
void aABtpbC(DTYPE alpha, MAT*A, MAT*B, DTYPE beta, MAT*C);
```
아래를 수행합니다.
```
gemm(NoTran,Tran,alpha,A,B,beta,C);
```

## aAtBpBC()
```C
void aAtBpbC(DTYPE alpha, MAT*A, MAT*B, DTYPE beta, MAT*C);
```
아래를 수행합니다.
```
gemm(Tran,NoTran,alpha,A,B,beta,C);
```

## aAtBtpBC
```C
void aAtBtpbC(DTYPE alpha, MAT*A, MAT*B, DTYPE beta, MAT*C);
```
아래를 수행합니다.
```
gemm(Tran,Tran,alpha,A,B,beta,C);
```
## caABpBC()
```C
void caABpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(NoTran,NoTran,alpha,A,B,beta,C);
```
## caABtpBC()
```C
void caABtpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(NoTran,Tran,alpha,A,B,beta,C);
```
## caABhpBC()
```C
void caABhpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(NoTran,CTran,alpha,A,B,beta,C);
```
## caAtBpBC()
```C
void caAtBpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(Tran,NoTran,alpha,A,B,beta,C);
```
## caAtBtpBC()
```C
void caAtBtpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(Tran,Tran,alpha,A,B,beta,C);
```
## caAtBhpBC()
```C
void caAtBhpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(Tran,CTran,alpha,A,B,beta,C);
```
## caAhBpBC()
```C
void caAhBpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(CTran,NoTran,alpha,A,B,beta,C);
```
## caAhBtpBC()
```C
void caAhBtpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(CTran,Tran,alpha,A,B,beta,C);
```
## caAhBhpBC()
```C
void caAhBhpbC(CTYPE alpha, CMAT*A, CMAT*B, CTYPE beta, CMAT*C);
```
아래를 수행합니다.
```
cgemm(CTran,CTran,alpha,A,B,beta,C);
```
</details>

## matmul()
```C
vod matmul(MAT *A, MAT *B,MAT *C);
```
[실수형 matrix][_mat]*A,*B,*C를 받아 다음과 같은 연산을 합니다
```
C = A * B
```
각 [실수형 matrix][_mat]의 차원이 곱연산이 가능하게 되어있어야합니다

<details><summary>파생형(있다면)</summary>

## cmatmul()
```C
vod cmatmul(CMAT *A, CMAT *B,CMAT *C);
```
[복소수형 matrix][_cmat]*A,*B,*C를 받아 다음과 같은 연산을 합니다
```
C = A * B
```
각 [복소수형 matrix][_cmat]의 차원이 곱연산이 가능하게 되어있어야합니다
</details>

<a name = "matrix"></a>
# 4. [Matrix Operation](#index)

<a name = "wav"></a>
# 5. [wav File Operation](#index)

## read_wav()
```C
WAV * read_wav(char* file_path);
```
file_path에서 .wav파일을 읽어와 [구조체 WAV][_wav]* 를 반환합니다. 

## write_wav()
```C
void write_wav(WAV* wav,char* file_path);
```
[구조체 WAV][_wav]* wav 에 담긴 정보로 file_path에 .wav 파일을 저장합니다.
  

## wav2mat()
```C
MAT * wav2mat(WAV* wav);
```
[구조체 WAV][_wav]* wav에 담긴 데이터를 [실수형 matrix][_mat]*로 반환합니다.  
반환되는 행렬은 2차원 행렬이며, d0 는 버퍼수, d1 은 채널 수 입니다. 

## wav_buf2mat()
```C
MAT * wav_buf2mat(WAV_BUF* buf);
```
[구조체 WAV_BUF][_wav_buf]* buf에 담긴 데이터를 [실수형 matrix][_mat]*로 반환합니다.  
반환되는 행렬은 2차원 행렬이며, d0 는 버퍼수, d1 은 채널 수 입니다. 

## mat2wav()
```C
WAV * mat2wav(MAT* mat,UINT sample_rate);
```
2차원 [실수형 matrix][_mat]* mat을 [구조체 WAV][_wav]* 로 반환합니다.  
채널수는 d1의 값이며, 버퍼크기는 d0의 값입니다. 샘플레이트를 인자로 받습니다.  

## free_wav()
```C
void free_wav(WAV* wav);
```
[구조체 WAV][_wav]*를 해제합니다.

## print_wav()
```C
void print_wav(WAV* wav);
```
[구조체 WAV][_wav]*의 헤더정보를 출력합니다.

***
<!--
.  
.  
.  
==작성 규칙==
# Field Name
## func_name
```C
function prototype
```
[용어][용어사전_링크]
  설명.

<details><summary>파생형(있다면)</summary>

</details>
-->

[_mat]: https://github.com/gogyzzz/iip_sph_pp/wiki/용어사전_mat
[_inc]: https://github.com/gogyzzz/iip_sph_pp/wiki/용어사전_inc
[_cmat]: https://github.com/gogyzzz/iip_sph_pp/wiki/용어사전_cmat
[_dtype]: https://github.com/gogyzzz/iip_sph_pp/wiki/용어사전_dtype
[_ctype]: https://github.com/gogyzzz/iip_sph_pp/wiki/용어사전_ctype
[_trans]: https://github.com/gogyzzz/iip_sph_pp/wiki/용어사전_trans
[_wav]: https://github.com/gogyzzz/iip_sph_pp/wiki/용어사전_wav
[_wav_buf]: https://github.com/gogyzzz/iip_sph_pp/wiki/용어사전_wav_buf