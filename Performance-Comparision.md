## INDEX<a name ="index"></a>
1. [Notation](#Notaion)
2. [Overall Comparision](#Overall_Comparision)
3. [Matrix Multiplication](#Matrix_Multiplication)
4. [Matrix inversion](#Matrix_inversion)
5. [simple operation per matrix](#simple_operation_per_matrix)
6. [Conclusion](#Conclusion) 

## [Notation](#index)<a name ="Notaion"></a>
+ BLAS의 경우는 행렬곱, 역행렬 과 간단한 벡터연산의 응용에 사용, 나머지는 OMP로 작동
+ In BLAS case, matrix multiplication, inverting and basic vector operations uses BLAS. the others are worked with OMP.
+ C 코드의 경우는 병렬연산이 되지만, MATLAB의 경우 몇몇 병렬화가 내장된 함수를 제외하고는 병렬연산이 되지 않음
+ C code works in parallelism. but in MATLAB, a few function work with internal parallism and the others are seqeuntial. 
+ NATIVE는 병렬화가 없는 C 코드
+ NATIVE means C code with no parallelism
+ 단위는 밀리초
+ Unit is milliseconds
+ linux 의 경우 gcc 컴파일 옵션으로 -O3 사용
+ In case of Linux, used gcc comfile option -O3

## Environment : LINUX, Intel i7-3770K 3.50GHz

## [Overall Comparision](#index)<a name ="Overall_Comparision"></a>
<details><summary>operations</summary>

```
    invert
    transpose
    pow
    sqrt
    round
    floor
    ceil
    log
    log2
    log10
    exp
    abs
    repeat
    permute : every case 
    reshape
    gemm : (1 X N X 4) * (N X N X 4)
    diagonal
    trace
    scal - cscal -uscal
    add - cadd - uadd
    sum
    asum

Broadcast_0_add.bin : 1x1x4 + 1xNx4 = 1xNx4
Broadcast_1_add.bin : 1x1x4 + Nx1x4 = Nx1x4
Broadcast_2_add.bin : 1xNx4 + 1x1x4 = 1xNx4
Broadcast_3_add.bin : Nx1x4 + 1x1x1 = Nx1x4
Broadcast_4_mul.bin : 1x1x4 * NxNx1 = NxNx4
Broadcast_5_mul.bin : NxNx4 * 1x1x1 = NxNx4
Broadcast_6_mul.bin : 1xNx1 * Nx1x4 = NxNx4
Broadcast_7_mul.bin : Nx1x1 * 1xNx4 = NxNx4
Broadcast_8_mul.bin : 1xNx1 * NxNx4 = NxNx4
Broadcast_9_div.bin : Nx1x1 / NxNx1 = NxNx1
Broadcast_10_div.bin : NxNx1 / 1xNx1 = NxNx1
Broadcast_11_div.bin : NxNx1 / Nx1x1 = NxNx1
Broadcast_12_div.bin : NxNx1 / NxNx1 = NxNx1
```

</details>
{Without inversion - requires BLAS}

N|MATLAB|BLAS|OMP|NATIVE
---|---|---|---|---
1024 | 3300 {2300} | **3050** |  {1800} | {8100} 
512 | 750 | **640**{610} |  {451} | {2000}   
128 |**55** {52} |  150 | {30}   |   {120}  

## [Matrix Multiplication](#index)<a name="Matrix_Multiplication"></a>-NxNx4 * NxNx4  - Average of 50 operations

N|MATLAB|BLAS|OMP|NATIVE
---|---|---|---|---
1024 | 174 |**103** | 8514 | 28316
512 | 37 | **16.4** | 359.5 | 854.42
128 | 1.5 | **0.4** | 10.6 | 7.718

+ CHUNK_SIZE : 128

## [Matrix inversion](#index)<a name ="Matrix_inversion"></a> -NxNx4  - Average of 50 operations

N|MATLAB|BLAS | NATIVE
---|---|---|---
1024| **198.9182**| 241.6966|
512| **29.964** | 88.797|
256| **6.6355**| 55.485|
128|**1.8347**| 29.240|
8| 0.0870 |**0.00432**|
7|0.0744 |**0.004**|
6| 0.0881  | 1.652| **0.002160**
5|0.0735 |1.532| **0.000000**
4|0.0695 |1.618|**0.000000**

+ BLAS made strange result, but it does..

#### OpenMP : CHUNK_SIZE comparision | multiplication -NxNx4 * NxNx4

N |NoOMP| 512 | 256 | 128 | 64 | 32 | 16 | 1
---|---|---|---|---|---|---|---|---
1024 |  28316 | 16197.52 | 9876.64 | 8039.60 | 7624.81 | **7539.08** | 8891.78 |
512 | 815.41 | 836.17 | 457.73 | **369.17** | 880.21 | 880.89 | 880.53 | 872.58
128 | 7.71| 10.80 | 10.85 | 10.63 |6.11 |3.80 | **2.50** |2.55

## Environment : Windows 10 x64 with i7-3520M 2.90GHz

## [simple operation per matrix](#index)<a name ="simple_operation_per_matrix"></a>

### sqrt_mat - average of 100 operations

N |NoOMP| 512 | 256 | 128 | 64 | 32 | 16 | 1
---|---|---|---|---|---|---|---|---
1024x1024x4 | 32.42 | 15.75 | 15.80 | **15.53** | 18.00 |21.58 | 27.51 | 27.46
512x512x4  | 7.907 | **3.401** | 5.116 | 5.182 | 5.824 | 6.861 | 9.464 | 31.075
128x128x4 | **0.568** | 0.605 | 0.740 | 0.732 | 0.519 | 0.836 | 0.808 | 1.943


## Environment : Windows 10
### Specification
OS : Windows 10 HOME x64 Ver1803 (Build 17134.228)  
CPU : Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz  
RAM : 16.0GB  

DATA SIZE : 1024\*1024\*4	  
OpenMP : ON  
	
CHUNK_SIZE | Average Time(ms)
---|---
1	| 13055.7974
16	| 4942.68
32	| 4367.8756
64	| 4106.1758
128	| 3971.737
256	| 3941.6412
512	| 4004.7618

<details><summary>Measured Data</summary>

CHUNK_SIZE | Time(ms)
---|---
1	| 13251.755
| | 12986.517
| | 13042.305
| | 12967.067
| | 13031.343
16	| 4928.685
|| 4967.279
|| 4978.507
|| 4921.775
|| 4917.154
32	| 4350.269
|| 4373.542
|| 4368.379
|| 4329.444
|| 4417.744
64	| 4114.704
|| 4096.730
|| 4102.234
|| 4106.180
|| 4111.031
128	| 3959.869
|| 3981.802
|| 3975.041
|| 3967.442
|| 3974.531
256	| 3946.344
|| 3938.889
|| 3941.323
|| 3943.792
|| 3937.858
512	| 4014.372
|| 3998.658
|| 4007.248
|| 4005.241
|| 3998.290
</details>


### add(1) - average of 100 operations
#### ubuntu 16.04 x64, Intel i7-3770K 3.50GHz == 8 cores(4-core hyper threading) -> 8 threads

N |NoOMP| 1024 |512 | 256 | 128 | 64 | 32 | 16 | 1
---|---|---|---|---|---|---|---|---|---
3000x3000 | **14.21** | 15.59|15.51| 15.15 | 16.64 | 14.52 | 14.21 | 14.37 | 14.43
1024x1024 | 0.68 | 0.58| **0.41** | 0.47  | 0.60 | 0.8| | |

+ 3000x3000에서 -O3(최적화)를 끄고 하면 NoOMP : 21.25  |  128 : 14.59
+ 1024x1024 에선 2.4(NoOMP) -> 0.8(128)

#### Windows 10 x64 with i7-3520M 2.90GHz == 4 cores -> 4 threads

N |NoOMP|1024| 512 | 256 | 128 | 64 | 32 | 16 | 1
---|---|---|---|---|---|---|---|---|---
3000x3000 | 22.15|12.15| **10.46** |11.85 | 14.12 | 22.31 | 28.09 | 42.21
1024x1024 | 2.57 |1.320| **1.265** | 1.398 | 1.715 | 2.281 | 3.275
256X256   |0.191|0.128|**0.124** |0.148 | 0.156 |0.164 |0.211 |0.232 

## [Conclusion](#index)<a name ="Conclusion"></a>
  - Reason of ineffective openMP in linux is "-O3" option, which is also the reason of effective openMP in Windows(No O3 option). but overall performance is not bad   
  - Optimal number of CHUNK_SIZE depends on CPU