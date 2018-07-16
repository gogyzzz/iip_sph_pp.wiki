
**참고** 사용하는 OpenBLAS는 OpenMP를 코어수에 맞게 적용한 상태. 
OpenMP와의 성능차이가 OpenBLAS와 직접 짠 함수의 성능차이  

### BLAS_LV2

<details><summary>blas_lv2_big</summary>

```C
#include "mother.h"
#include "header_for_test.h"

int main()
{

MAT*A,*X,*Y;
MAT*TA,*TX,*TY;

stopwatch(0);

A = zeros(5000,4000);
X = alloc_MAT(5000);
Y = alloc_MAT(4000);

fill(A,2);
fill(X,1);
fill(Y,-1);

gemv(NoTran,10,A,X,3,Y);

free_MAT(A);
free_MAT(X);
free_MAT(Y);

/**** TRANSPOSE  ****/

TA = alloc_MAT(4000,5000);
TX = alloc_MAT(5000);
TY = alloc_MAT(4000);

fill(TA,2);
fill(TX,1);
fill(TY,-1);

gemv(Tran,10,TA,TX,3,TY);

free_MAT(TA);
free_MAT(TX);
free_MAT(TY);


stopwatch(1);
return 0;
}

```

</details>

<details><summary>openBLAS_blas_lv2_big.log</summary>

```bash
elapsed time :  213025 micro sec
elapsed time :  215592 micro sec
elapsed time :  217542 micro sec
elapsed time :  214987 micro sec
elapsed time :  216217 micro sec
elapsed time :  217456 micro sec
elapsed time :  212720 micro sec
elapsed time :  209513 micro sec
elapsed time :  213604 micro sec
elapsed time :  216346 micro sec
elapsed time :  212604 micro sec
elapsed time :  209685 micro sec
elapsed time :  217306 micro sec
elapsed time :  217316 micro sec
elapsed time :  216782 micro sec
elapsed time :  209861 micro sec
elapsed time :  210938 micro sec
elapsed time :  217118 micro sec
elapsed time :  215205 micro sec
elapsed time :  216685 micro sec
elapsed time :  210578 micro sec
elapsed time :  212175 micro sec
elapsed time :  214643 micro sec
elapsed time :  214666 micro sec
elapsed time :  215801 micro sec
elapsed time :  214573 micro sec
elapsed time :  211181 micro sec
elapsed time :  216437 micro sec

```

</details>

<details><summary>openMP_blas_lv2_big.log</summary>

```bash
elapsed time :  265120 micro sec
elapsed time :  267559 micro sec
elapsed time :  265331 micro sec
elapsed time :  268225 micro sec
elapsed time :  267332 micro sec
elapsed time :  273712 micro sec
elapsed time :  263119 micro sec
elapsed time :  267698 micro sec
elapsed time :  268234 micro sec
elapsed time :  262686 micro sec
elapsed time :  265158 micro sec
elapsed time :  268326 micro sec
elapsed time :  268805 micro sec
elapsed time :  268599 micro sec
elapsed time :  266844 micro sec
elapsed time :  265442 micro sec
elapsed time :  271813 micro sec
elapsed time :  265492 micro sec
elapsed time :  267793 micro sec
elapsed time :  261490 micro sec
elapsed time :  262888 micro sec
elapsed time :  267429 micro sec
elapsed time :  266008 micro sec
elapsed time :  268677 micro sec
elapsed time :  264131 micro sec
elapsed time :  268099 micro sec
elapsed time :  268055 micro sec
elapsed time :  264729 micro sec

```

</details>
&nbsp;  

(ColMajor)  alpha *[5000 X 4000] * [5000] + beta *[4000] 연산 2번 수행시  
OpenBLAS가 대략 23% 빠르다 

**참고** 이때는 OpenMP 코어 수 조절이 안된 상태 
  

## BLAS_LV3  

300 X 400 * 400 X 500 행렬곱

Method | time(micro second)
---|---
c | 160,000
openBLAS | 3,000 ~ 6,000
openMP | 60,000