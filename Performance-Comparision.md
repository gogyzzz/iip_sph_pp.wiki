## INDEX<a name ="index"></a>
1. [Notation](#Notaion)
2. [Overall Comparision](#Overall_Comparision)
3. [Matrix Multiplication](#Matrix_Multiplication)
4. [Matrix inversion](#Matrix_inversion)
5. [simple operation per matrix](#simple_operation_per_matrix)
6. [Fast Fourier Transform](#FFT)
7. [Conclusion](#Conclusion) 

## [Notation](#index)<a name ="Notaion"></a>
+ BLAS의 경우는 행렬곱, 역행렬 과 간단한 벡터연산의 응용에 사용, 나머지는 OMP로 작동
+ In BLAS case, matrix multiplication, inverting and basic vector operations uses BLAS. the others are worked with OMP.
+ C 코드의 경우는 OMP에서 병렬연산이 되지만, MATLAB의 경우 몇몇 병렬화가 내장된 함수를 제외하고는 병렬연산을 하지 않음.
+ C code with OMP works in parallelism. but in MATLAB, a few functions work with internal parallism and the others are seqeuntial. 
+ NATIVE는 병렬화가 없는 C 코드.
+ NATIVE means C code with no parallelism.
+ 단위는 밀리초.
+ Unit is milliseconds.
+ linux 의 경우 gcc 컴파일 옵션으로 -O3 사용을 기본으로함. Windows는 /O2.
+ In case of Linux, used gcc comfile option -O3 as default. /O2 in Windows.
+ OMP 에서의 CHUNK_SIZE의 기본값은 128.
+ Default CHUNK_SIZE in OMP is 128. 
+ Linux uses OpenBLAS, Windows uses Intel MKL with Parallel option.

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
    gemm : (N X N X 4) * (N X N X 4)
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

### LINUX, Intel i7-3770K 3.50GHz
+ {} : Without inversion - requires BLAS
+ BLAS is OpenBLAS

N|MATLAB|BLAS|OMP|NATIVE
---|---|---|---|---
1024 |  4135{2,983} | **3678**{**2,578**} |  {29,046} | {87,913} 
512 |  861{638}|  **759**{**559**} |  {1,854} | {6,136}   
256 |   **187**{**136**} |  304 {147}  |  {285}   |  {801}
128 | **107**{**40**} | 263 {108} | {67}   |   {154}  

### Windows 10 x64 with i7-3520M 2.90GHz
+ built in release mode
+ {} : Without inversion - requires BLAS
+ BLAS is Intel MKL

N|MATLAB|BLAS|OMP|NATIVE
---|---|---|---|---
1024|6,974 {5,370} |**5,779**{**3,711**}|{52,948}|{92,762}
512| 1,356{1,062} | **1,096**{**864**} |{4,784}|{6,887}
256|346 {256}|**223**{**190**} |{484} | {656}
128|  81{55} |  **60**{**41**} | {122} |{124}



### LINUX, Intel i7-3770K 3.50GHz
+ Multiplications of below cases are 1x1024 * 1024x1024 -> takes 4 ms(except it)
+ N=1024, CHUNK_SIZE=128, BLAS=ON,OMP=ON

&nbsp;|NONE | -O1 | -O2 | -O3
---|---|---|---|---
TIME|3438.600 | 3042.757| 2957.030| 2932.725
SIZE|0.6M | 1.1M| 0.99M| 1.2M

+ N=1024, CHUNK_SIZE=128, BLAS=ON,OMP=OFF

&nbsp;|NONE | -O1 | -O2 | -O3
---|---|---|---|---
TIME|7561.600 | 5692.427| 5677.723| 5598.238

+ CHUNK_SIZE comparision

N	|NoOMP	|512	|256	|128	|64	|32	|16	|1
---|---|---|---|---|---|---|---|---
1024	|28316	|16197.52	|9876.64	|8039.60	|7624.81	|**7539.08** |	8891.78	
512	|815.41	|836.17	|457.73	|**369.17**	|880.21	|880.89	|880.53|	872.58|
128	|7.71	|10.80|	10.85	|10.63|	6.11	|3.80	|**2.50**|	2.55


### Windows 10 x64 i7-6700HQ CPU @ 2.60GHz  
1024x1024x4

CHUNK_SIZE | Average Time(ms)
---|---
1	| 13055.7974
16	| 4942.68
32	| 4367.8756
64	| 4106.1758
128	| 3971.737
256	| **3941.6412**
512	| 4004.7618



## [Matrix Multiplication](#index)<a name="Matrix_Multiplication"></a>-NxNx4 * NxNx4  - Average of 50 operations

### LINUX, Intel i7-3770K 3.50GHz

N|MATLAB|BLAS|OMP|NATIVE
---|---|---|---|---
1024 | 174 |**103** | 8514 | 28316
512 | 37 | **16.4** | 359.5 | 854.42
128 | 1.5 | **0.4** | 10.6 | 7.718

## [Matrix inversion](#index)<a name ="Matrix_inversion"></a> -NxNx4  - Average of 50 operations

+ BLAS uses LU decomposition for Inversion

### LINUX, Intel i7-3770K 3.50GHz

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
  
[MATLAB inv](https://www.mathworks.com/help/matlab/ref/inv.html)  
[MATLAB parallel](https://www.mathworks.com/company/newsletters/articles/parallel-matlab-multiple-processors-and-multiple-cores.html)  
=> It seems matlab has quite good parallelism in LU

### Windows 10 x64 with i7-3520M 2.90GHz
+ built in release mode
+ BLAS is Intel MKL

N|MATLAB|BLAS | NATIVE
---|---|---|---
1024|**439** | 459 | 
512| 61 |**55**|
256|**9**|**9**|
128|**2**|**2**|

+ Intel BLAS with Intel CPU --> high optimization!! 

## [simple operation per matrix](#index)<a name ="simple_operation_per_matrix"></a>

### add(1) - average of 100 operations
#### ubuntu 16.04 x64, Intel i7-3770K 3.50GHz
#### CHUNK_SIZE comparision

N |NoOMP| 1024 |512 | 256 | 128 | 64 | 32 | 16 | 1
---|---|---|---|---|---|---|---|---|---
3000x3000 | **14.21** | 15.59|15.51| 15.15 | 16.64 | 14.52 | 14.21 | 14.37 | 14.43
1024x1024 | 0.68 | 0.58| **0.41** | 0.47  | 0.60 | 0.8| | |

+ 3000x3000에서 -O3(최적화)를 끄고 하면 NoOMP : 21.25  |  128 : 14.59
+ 1024x1024 에선 2.4(NoOMP) -> 0.8(128)

#### Windows 10 x64 with i7-3520M 2.90GHz
#### CHUNK_SIZE comparision

N |NoOMP|1024| 512 | 256 | 128 | 64 | 32 | 16 | 1
---|---|---|---|---|---|---|---|---|---
3000x3000 | 22.15|12.15| **10.46** |11.85 | 14.12 | 22.31 | 28.09 | 42.21
1024x1024 | 2.57 |1.320| **1.265** | 1.398 | 1.715 | 2.281 | 3.275
256X256   |0.191|0.128|**0.124** |0.148 | 0.156 |0.164 |0.211 |0.232 

## [Fast Fourier Transform](#index)<a name ="FFT"></a>

#### ubuntu 16.04 x64, Intel i7-3770K 3.50GHz
+ FFT is Native C code
+ Average of 50 operations 

N | Matlab| THIS
---|---|---
8192|**0.0488**|0.0935
4096|**0.0226**|0.0425
2048|**0.0166**|0.0203
1024|**0.0094**|0.0174
512|**0.0062**| 0.091
256|0.0053|**0.0040**
128|**0.004**|0.0010
64|0.0045|**0.0000**
32|0.0035|**0.0000**
16|0.0021|**0.0000**

+ Result of lower 3 cases are might be Delay of MATLAB tic toc 



## [Conclusion](#index)<a name ="Conclusion"></a>
  - Reason of ineffective openMP in gcc is "-O3" option, which is also the reason of effective openMP in MSVC(No O3 option). but overall performance is not bad   
  - Optimal number of CHUNK_SIZE depends on CPU
  - Using Intel CPU and Intel MKL together is best.