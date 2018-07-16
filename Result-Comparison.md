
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

## BATCH GEMM : OpenBLAS with OpenMP

<details><summary>BLAS_and_openMP.c</summary>

```C
#include "mother.h"
#include "header_for_test.h"

#define MAT_SIZE 500
#define BATCH_SIZE 50
int main()
{

	MAT **A,**B,**C;
  ITER i;

A = (MAT**)malloc(sizeof(MAT*)*BATCH_SIZE);
B = (MAT**)malloc(sizeof(MAT*)*BATCH_SIZE);
C = (MAT**)malloc(sizeof(MAT*)*BATCH_SIZE);

for(i=0;i<BATCH_SIZE;i++)
{
	A[i] = zeros(MAT_SIZE,MAT_SIZE);
	B[i] = zeros(MAT_SIZE,MAT_SIZE);
	C[i] = zeros(MAT_SIZE,MAT_SIZE);
}	
for(i=0;i<BATCH_SIZE;i++)
{	
	fill(A[i],10.10);
	fill(B[i],-10.10);
	fill(C[i],0);
}
	printf("JUST %d batch gemm (%d,%d) : ",BATCH_SIZE,MAT_SIZE,MAT_SIZE);
	stopwatch(0);
	for(i=0;i<BATCH_SIZE;i++)
		gemm(NoTran,NoTran,1,A[i],B[i],0,C[i]);
	stopwatch(1);

for(i=0;i<BATCH_SIZE;i++)
{	
	fill(A[i],10.10);
	fill(B[i],-10.10);
	fill(C[i],0);
}

	printf("OMP  %d batch gemm (%d,%d) : ",BATCH_SIZE,MAT_SIZE,MAT_SIZE);
	stopwatch(0);
#pragma omp parallel for shared(A,B,C) private(i)
	for(i=0;i<BATCH_SIZE;i++)
		gemm(NoTran,NoTran,1,A[i],B[i],0,C[i]);
	stopwatch(1);

	for(i=0;i<BATCH_SIZE;i++)
{
	free_MAT(A[i]);
	free_MAT(B[i]);
	free_MAT(C[i]);
}
	free(A);
	free(B);
	free(C);
	return 0;
}
```

</details>

OpenBLAS에 openMP가 적용되어 있기 때문에 OpenBLAS에 openMP를 쓰면 더 느려진다 

<details><summary>openBLAS_with_openMP.log</summary>

```
JUST 50 batch gemm (500,500) : elapsed time :  173004 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  256408 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  172787 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  259216 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  175595 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  257423 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  172726 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  261234 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  172637 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  266746 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  172815 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  253170 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  172986 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  250336 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  176781 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  259882 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  172888 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  193890 micro sec
JUST 50 batch gemm (500,500) : elapsed time :  173842 micro sec
OMP  50 batch gemm (500,500) : elapsed time :  249389 micro sec
```
</details>

## BATCH GEMM : MKL with OpenMP


병렬 연산을 하지 않는 mkl과의 비교.
당연히 OMP가 빠르다

<details><summary>mkl-sequential_and_omp</summary>

```
JUST 50 batch gemm (500,500) : elapsed time : 1096401 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 361926 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 556663 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 321089 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 566566 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 310426 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 551133 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 318899 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 545953 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 310128 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 549988 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 311603 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 544119 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 324978 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 535748 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 315855 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 543300 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 316789 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 536204 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 327760 micro seconds
```
</details>
&nbsp;  
  
병렬 연산을 체크(parallel) 한 mkl 과 비교  
mkl은 openMP를 잘 활용하지 못하는 것 같다. TBB 옵션을 켜도 결과는 같다

<details><summary>mkl-parallel_and_omp</summary>

```
JUST 50 batch gemm (500,500) : elapsed time : 639567 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 530488 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 489927 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 357863 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 494863 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 321330 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 428567 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 316952 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 405219 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 328239 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 435396 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 310789 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 385401 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 318993 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 430063 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 317191 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 407515 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 307326 micro seconds
JUST 50 batch gemm (500,500) : elapsed time : 428411 micro seconds
OMP  50 batch gemm (500,500) : elapsed time : 312638 micro seconds
```

</details>
