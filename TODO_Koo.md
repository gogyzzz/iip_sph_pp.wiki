---

# 던져둔것

submat 이 ITER를 많이 받게되어있는데, 전부다 range 구조체로 변환 아니면 병용?
repmat 은 인자로 받은 mat에다가 새로 할당한걸 돌려 주는데, ㄱㅊ?


+ 가이드 만들기
MKL - 윈도우 함
OpenBLAS  - linux함 

Date | WHAT I DID 
---|---
7.13 |atomic 을 쓰려했으나, double이 안됨, critical section을 쓰면 너 - 무 느림, 교재에 있던것 같은 방법을 사용하거나, 다른 병렬화 sum 방법을 찾아보기로함<br> iip_wav.cu 작성 iip_blas_lv2.cu 작성, atomic을 이용한 cublas 함수구현은 보류.
7.16 |CTYPE -> cuComplex 캐스팅 매크로, blas_lv3. gemm 구현,  CMAKE openMP관련 버그 수정, 윈도우를 위한 cpu clock 독립적인 stopwatch 구현 , matrix transpose,hermitian을 3차원 배열은 2차원 배열의 batch라 보고 c 코드 구현
7.17| gemm native C 구현, OpenMP 관련한 버그 존재, 쓰레딩 데이터 관리에 문제가 있다
7.18|openMP의 문제는 임시변수가 private이 안되서 생긴것, 수정함, aABpbC 들 추가
7.19|일반적인 matmul 추가, blas_lv1 test코드 추가, set Identity matrix 추가, get inverse matrix 추가를 위해 blas_lv1 구현
7.20 | 행, 열 단위 스케일링. add 연산 추가.   memory_pool 에서 돌아가는 matrix 함수들 구현, mem.free,sub, trans,hermit 구현
7.23| 링크드 리스트를 쓰는 메모리풀 한번 만들어봄
7.24| 행렬단위 연산 - sqrt,pow,randu - 구현
7.25| 정규분포 난수 randn, round,ceil,floor,log,pow,exp 행렬연산 구현, 브로드캐스팅 mul,div 2차행렬 구현
7.26| srand(get_micro_sec()); 추가, 마이크로 초 단위 난수생성, clog2 구현(complex.h에 없다), iip_time.h 추가, repmat,reshape,shiftdim 구현, 다만 음수방향은 미구현
7.27|shiftdim, permutate 구현, Matlab bin 파일 IO 구현 , min_mat,max_mat 구현, getbydim,setbydim구현, CMAKE visual studio 호환 fix, gemm & axpy 에 batch 추가
7.30|diagonal, trace, 2X2 ~ 6X6까지 inverse, determinant 구현
7.31| LU decompostion.. wiki에서 가져욘 invert는 작동이 되는걸 확인했으나, LU 자체가 문제, 대부분의 오픈 코드는 divide by zero를 예외처리하지 않은코드고, 있더라도 이차원배열에 메이저가 달라서 다 고쳐야한다. 새로 짜는게 나을지 고치는게 나을지.. 짠 코드에 pivoting만 추가하면 될련지?
8.1| 모든 case에 대해 작동하는 LU decomposition을 만들지도, 찾지도 못함.대부분 작동하는 수준에서 그쳤다. 대부분이란 것은 쓸모가 없다. 문제는 완전함을 위해 가져온 LAPACK 도 특정케이스에 대해 잘못된 결과를 뱉는다는것, 사용의 문제로 보긴 힘들것같다. 넣는것도 몇개없으니까. WORK라는 dgetri의 인자가 걸리긴하는데 좀 알아봐야겠다.
8.2| 복소수 타입의 행렬의 역행렬 함수 추가. 행렬식의 경우 ASSERT 사용 방식에 관한 논의가 필요한거 같아. 예외처리는 하지 않았다.  LAPACK은 오류는 테스트 행렬의 인자 하나가 초기화가 안되서 그랬던것 OPENBLAS와 MKL에 LAPACK이 포함되어있었다. LAPACKE_를 붙여주면 된다. 해당 사항에 대한 필요 코드를 추가함. OpenBLAS LAPACK symbol error 발생, 복소수 역행렬부분 자기자신을 포함한 연산시 임시변수 다 추가해야함
8.3| 복소수 역행렬 오류 해결, OpenBLAS는 git 으로 make,install 하면 해결, 기능 테스트 자동화 코드 구현 중
8.6| 함수이름, 매크로 이름 정리, 위키정리
8.7| 헤더에 설명추가, 위키 영문화, 코드 영문화, 인코딩 문제가 발생하였으므로 소스에 한글은 안쓰는 걸로
8.8| ASSERT 리뉴얼, 예외처리 구문 전반적으로 추가, cmake fix
8.9| 기능 테스트를 위한 MATLAB 스크립트 작성, broadcasting 함수 빠진부분 추가
8.10| 각 테스트 케이스별 MATLAB 스크립트 완성, Doxygen 으로 header dependency graph 생성 
8.13| swap,copy 에 대한 inc연산 추가, matlab script fix, row-col 함수에 대한 batch 연산 추가, 기타사항 fix
8.14| CMake 가 openMP를 안 넣고 있었다. 추가하였으나 윈도우에서 될지는 확인해 봐야함. broadcasting fix, matlab 테스트 용이하게 수정, accumulated sum 추가 - BLAS의 asum과 별개의 기능, openmp temp변수 버그 fix
8.16| CMAKE Renewal, float type error fix, omp가 더 느림, scheduling문제 일단 전부다 dynamic으로 박았는데, gemm으로 테스트 했을때 2배빨라져서 그럼, 하지만 총 연산시간이 더 느려짐.. 깊은 관심 요망
8.17|CHUNK_SIZE는 128로함, 각 case 별 속도 측정함. 다 필요없고 -O3 option 이 최고시다

<details><summary>links</summary>

정규 분포 난수 생성
https://stackoverflow.com/questions/2325472/generate-random-numbers-following-a-normal-distribution-in-c-c

현대적인 CMAKE compile option
https://stackoverflow.com/questions/23995019/what-is-the-modern-method-for-setting-general-compile-flags-in-cmake

CMAKE PRIVATE PUBLIC INTERFACE
https://stackoverflow.com/questions/31981602/what-interface-public-private-mean-in-cmake-target-compilation-setting


</details>

```
ffe@FRIST-FROM-ENTRANCE:~/git/iip_sph_pp/build$ cmake ..
-- The C compiler identification is GNU 5.4.0
-- The CXX compiler identification is GNU 5.4.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Looking for sgemm_
-- Looking for sgemm_ - found
-- A library with BLAS API found.
-- Found OpenBLAS : /usr/lib/libopenblas.so
-- Found OpenMP_C: -fopenmp (found version "4.0") 
-- Found OpenMP_CXX: -fopenmp (found version "4.0") 
-- Found OpenMP: TRUE (found version "4.0")  
-- OpenMP found
-- USE_CUDA   : OFF
-- USE_OPEN  : ON
-- USE_MKL   : OFF
-- USE_OPENMP : ON
-- /usr/lib/libopenblas.so
[ MAIN SOURCE ]
-- test/test_matlab.c
[ LIBRARY SOURCE ]
-- source/iip_matrix.c
-- source/iip_wav.c
-- source/iip_blas_lv1.c
-- source/iip_blas_lv2.c
-- source/iip_blas_lv3.c
-- source/iip_math.c
-- source/iip_memory.c
-- source/iip_time.c
-- source/iip_io.c
-- source/iip_invert.c
-- source/iip_test.c
[ Compile Flags ]
-- -fopenmp
-- -g
-- -O3
-- -Wextra
-- -Wall
[ Linker Flags ]
-- m
-- openblas
-- -fopenmp
[ Compile Defines ]
-- OS_UNIX=1
-- USE_CBLAS=1
-- USE_OPEN=1
-- USE_OMP=1
-- CMAKE_GENERATOR : Unix Makefiles
-- Configuring done
-- Generating done
-- Build files have been written to: /home/ffe/git/iip_sph_pp/build
ffe@FRIST-FROM-ENTRANCE:~/git/iip_sph_pp/build$ make
Scanning dependencies of target iip_sph_pp
[  7%] Building C object CMakeFiles/iip_sph_pp.dir/test/test_matlab.c.o
/home/ffe/git/iip_sph_pp/test/test_matlab.c: In function ‘main’:
/home/ffe/git/iip_sph_pp/test/test_matlab.c:36:18: warning: implicit declaration of function ‘ask_preheat’ [-Wimplicit-function-declaration]
         run_test(ask_preheat(), 1);
                  ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_blas_lv1.h:16:0,
                 from /home/ffe/git/iip_sph_pp/header/mother.h:15,
                 from /home/ffe/git/iip_sph_pp/test/test_matlab.c:13:
/home/ffe/git/iip_sph_pp/test/test_matlab.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
/home/ffe/git/iip_sph_pp/test/test_matlab.c: In function ‘main’:
/home/ffe/git/iip_sph_pp/test/test_matlab.c:32:5: warning: ignoring return value of ‘scanf’, declared with attribute warn_unused_result [-Wunused-result]
     scanf("%d", &selection);
     ^
[ 15%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_matrix.c.o
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘get_3d’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:379:51: warning: unused parameter ‘idx2’ [-Wunused-parameter]
 DTYPE get_3d(MAT *mat, UINT idx0, UINT idx1, UINT idx2) {
                                                   ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘cget_3d’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:399:53: warning: unused parameter ‘idx2’ [-Wunused-parameter]
 CTYPE cget_3d(CMAT *mat, UINT idx0, UINT idx1, UINT idx2) {
                                                     ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘mpsubmat_3d’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:551:5: warning: ‘return’ with no value, in function returning non-void
     return;
     ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘mem_csubmat_3d’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:601:5: warning: ‘return’ with no value, in function returning non-void
     return;
     ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘repmat’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:1751:14: warning: unused variable ‘b’ [-Wunused-variable]
   UINT v, h, b;  // vertical, horizontal, blockal
              ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:1751:11: warning: unused variable ‘h’ [-Wunused-variable]
   UINT v, h, b;  // vertical, horizontal, blockal
           ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:1751:8: warning: unused variable ‘v’ [-Wunused-variable]
   UINT v, h, b;  // vertical, horizontal, blockal
        ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘crepmat’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:1783:14: warning: unused variable ‘b’ [-Wunused-variable]
   UINT v, h, b;  // vertical, horizontal, blockal
              ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:1783:11: warning: unused variable ‘h’ [-Wunused-variable]
   UINT v, h, b;  // vertical, horizontal, blockal
           ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:1783:8: warning: unused variable ‘v’ [-Wunused-variable]
   UINT v, h, b;  // vertical, horizontal, blockal
        ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘transpose’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:2120:14: warning: unused variable ‘k’ [-Wunused-variable]
   ITER i, j, k;
              ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘ctranspose’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:2162:14: warning: unused variable ‘k’ [-Wunused-variable]
   ITER i, j, k;
              ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘diagonal’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:2224:11: warning: unused variable ‘j’ [-Wunused-variable]
   ITER i, j, k;
           ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘cdiagonal’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:2242:11: warning: unused variable ‘j’ [-Wunused-variable]
   ITER i, j, k;
           ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘trace’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:2275:11: warning: unused variable ‘j’ [-Wunused-variable]
   ITER i, j, k;
           ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘ctrace’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:2295:11: warning: unused variable ‘j’ [-Wunused-variable]
   ITER i, j, k;
           ^
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: In function ‘hermit’:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c:2357:14: warning: unused variable ‘k’ [-Wunused-variable]
   ITER i, j, k;
              ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16:0,
                 from /home/ffe/git/iip_sph_pp/source/iip_matrix.c:13:
/home/ffe/git/iip_sph_pp/source/iip_matrix.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
[ 23%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_wav.c.o
/home/ffe/git/iip_sph_pp/source/iip_wav.c: In function ‘read_wav’:
/home/ffe/git/iip_sph_pp/source/iip_wav.c:17:12: warning: unused variable ‘read’ [-Wunused-variable]
   uint32_t read = 0;
            ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_wav.h:12:0,
                 from /home/ffe/git/iip_sph_pp/source/iip_wav.c:12:
/home/ffe/git/iip_sph_pp/source/iip_wav.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c: In function ‘read_wav’:
/home/ffe/git/iip_sph_pp/source/iip_wav.c:35:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(wav->riff_id, sizeof(wav->riff_id), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:37:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer4, sizeof(buffer4), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:43:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(wav->wave_id, sizeof(wav->wave_id), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:45:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(wav->fmt_id, sizeof(wav->fmt_id), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:47:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer4, sizeof(buffer4), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:52:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer2, sizeof(buffer2), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:56:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer2, sizeof(buffer2), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:60:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer4, sizeof(buffer4), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:65:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer4, sizeof(buffer4), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:70:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer2, sizeof(buffer2), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:74:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer2, sizeof(buffer2), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:78:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(wav->data_id, sizeof(wav->data_id), 1, f);
   ^
/home/ffe/git/iip_sph_pp/source/iip_wav.c:80:3: warning: ignoring return value of ‘fread’, declared with attribute warn_unused_result [-Wunused-result]
   fread(buffer4, sizeof(buffer4), 1, f);
   ^
[ 30%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_blas_lv1.c.o
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘amax_inc’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:623:5: warning: ‘return’ with no value, in function returning non-void
     return;
     ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:635:3: warning: ‘return’ with no value, in function returning non-void
   return;
   ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘camax_inc’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:668:5: warning: ‘return’ with no value, in function returning non-void
     return;
     ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:680:3: warning: ‘return’ with no value, in function returning non-void
   return;
   ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘omp_camax’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:687:41: warning: unused parameter ‘inc’ [-Wunused-parameter]
 UINT omp_camax(UINT N, CTYPE *src, UINT inc) {
                                         ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘amin_inc’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:713:5: warning: ‘return’ with no value, in function returning non-void
     return;
     ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘camin_inc’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:760:5: warning: ‘return’ with no value, in function returning non-void
     return;
     ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘omp_camin’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:782:41: warning: unused parameter ‘inc’ [-Wunused-parameter]
 UINT omp_camin(UINT N, CTYPE *src, UINT inc) {
                                         ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘nrm2_inc’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:810:5: warning: ‘return’ with no value, in function returning non-void
     return;
     ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:822:3: warning: ‘return’ with no value, in function returning non-void
   return;
   ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘omp_nrm2’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:830:42: warning: unused parameter ‘inc’ [-Wunused-parameter]
 DTYPE omp_nrm2(UINT N, DTYPE *data, UINT inc) {
                                          ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘cnrm2_inc’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:850:5: warning: ‘return’ with no value, in function returning non-void
     return;
     ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:861:25: warning: passing argument 2 of ‘cblas_dnrm2’ from incompatible pointer type [-Wincompatible-pointer-types]
   cblas_dnrm2(mat_size, src->data, inc);
                         ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:79:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_blas_lv1.h:16,
                 from /home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:12:
/usr/include/cblas.h:76:8: note: expected ‘const double *’ but argument is of type ‘CTYPE * {aka struct CTYPE *}’
 double cblas_dnrm2 (OPENBLAS_CONST blasint N, OPENBLAS_CONST double *X, OPENBLA
        ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:862:3: warning: ‘return’ with no value, in function returning non-void
   return;
   ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘omp_cnrm2’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:870:43: warning: unused parameter ‘inc’ [-Wunused-parameter]
 DTYPE omp_cnrm2(UINT N, CTYPE *data, UINT inc) {
                                           ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘crot_inc’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:955:49: warning: passing argument 4 of ‘omp_crot’ from incompatible pointer type [-Wincompatible-pointer-types]
   return omp_crot(mat_size, src_x->data, x_inc, src_y, y_inc, c, s);
                                                 ^
In file included from /home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:12:0:
/home/ffe/git/iip_sph_pp/header/iip_blas_lv1.h:187:6: note: expected ‘CTYPE * {aka struct CTYPE *}’ but argument is of type ‘CMAT * {aka struct CMAT *}’
 void omp_crot(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc,
      ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: In function ‘omp_crotg’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:1257:9: warning: unused variable ‘factor’ [-Wunused-variable]
   DTYPE factor = 0;
         ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_blas_lv1.h:16:0,
                 from /home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c:12:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv1.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
[ 38%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_blas_lv2.c.o
In file included from /home/ffe/git/iip_sph_pp/header/iip_blas_lv2.h:14:0,
                 from /home/ffe/git/iip_sph_pp/source/iip_blas_lv2.c:12:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
[ 46%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_blas_lv3.c.o
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c: In function ‘omp_gemm’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:150:30: warning: unused parameter ‘lda’ [-Wunused-parameter]
               DTYPE* A, UINT lda, DTYPE* B, UINT ldb, DTYPE beta, DTYPE* C,
                              ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:150:50: warning: unused parameter ‘ldb’ [-Wunused-parameter]
               DTYPE* A, UINT lda, DTYPE* B, UINT ldb, DTYPE beta, DTYPE* C,
                                                  ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:151:20: warning: unused parameter ‘ldc’ [-Wunused-parameter]
               UINT ldc) {
                    ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c: In function ‘omp_cgemm’:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:328:14: warning: unused variable ‘t_i’ [-Wunused-variable]
   DTYPE t_r, t_i;
              ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:328:9: warning: unused variable ‘t_r’ [-Wunused-variable]
   DTYPE t_r, t_i;
         ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:327:13: warning: unused variable ‘o2’ [-Wunused-variable]
   DTYPE o1, o2;
             ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:327:9: warning: unused variable ‘o1’ [-Wunused-variable]
   DTYPE o1, o2;
         ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:321:31: warning: unused parameter ‘lda’ [-Wunused-parameter]
                CTYPE* A, UINT lda, CTYPE* B, UINT ldb, CTYPE beta, CTYPE* C,
                               ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:321:51: warning: unused parameter ‘ldb’ [-Wunused-parameter]
                CTYPE* A, UINT lda, CTYPE* B, UINT ldb, CTYPE beta, CTYPE* C,
                                                   ^
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:322:21: warning: unused parameter ‘ldc’ [-Wunused-parameter]
                UINT ldc) {
                     ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_blas_lv3.h:14:0,
                 from /home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c:12:
/home/ffe/git/iip_sph_pp/source/iip_blas_lv3.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
[ 53%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_math.c.o
/home/ffe/git/iip_sph_pp/source/iip_math.c: In function ‘pow_cmat_inc’:
/home/ffe/git/iip_sph_pp/source/iip_math.c:110:9: warning: dereferencing type-punned pointer will break strict-aliasing rules [-Wstrict-aliasing]
         cpow(*(complex double*)(&X[i]), *(complex double*)(&temp));
         ^
/home/ffe/git/iip_sph_pp/source/iip_math.c: In function ‘cpow_cmat_inc’:
/home/ffe/git/iip_sph_pp/source/iip_math.c:140:9: warning: dereferencing type-punned pointer will break strict-aliasing rules [-Wstrict-aliasing]
         cpow(*(complex double*)(&X[i]), *(complex double*)(&n));
         ^
/home/ffe/git/iip_sph_pp/source/iip_math.c: In function ‘log10_cmat_inc’:
/home/ffe/git/iip_sph_pp/source/iip_math.c:486:17: warning: implicit declaration of function ‘clog10’ [-Wimplicit-function-declaration]
     CXD(X[i]) = clog10(CXD(X[i]));
                 ^
/home/ffe/git/iip_sph_pp/source/iip_math.c:486:17: warning: incompatible implicit declaration of built-in function ‘clog10’
In file included from /home/ffe/git/iip_sph_pp/header/iip_time.h:15:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_math.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_math.c:12:
/home/ffe/git/iip_sph_pp/source/iip_math.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
[ 61%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_memory.c.o
/home/ffe/git/iip_sph_pp/source/iip_memory.c: In function ‘init’:
/home/ffe/git/iip_sph_pp/source/iip_memory.c:90:10: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 2 has type ‘long long unsigned int’ [-Wformat=]
   printf("%lu", page_size);
          ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:95:12: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 2 has type ‘long long unsigned int’ [-Wformat=]
     printf(",%03lu", page_size);
            ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c: In function ‘finit’:
/home/ffe/git/iip_sph_pp/source/iip_memory.c:119:17: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
   for (i = 0; i < pool_cnt; i++) {
                 ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:143:15: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 3 has type ‘long long unsigned int’ [-Wformat=]
   fprintf(fp, "%lu", page_size);
               ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:144:10: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 2 has type ‘long long unsigned int’ [-Wformat=]
   printf("%lu", page_size);
          ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:149:17: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 3 has type ‘long long unsigned int’ [-Wformat=]
     fprintf(fp, ",%03lu", page_size);
                 ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:150:12: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 2 has type ‘long long unsigned int’ [-Wformat=]
     printf(",%03lu", page_size);
            ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c: In function ‘mpalloc’:
/home/ffe/git/iip_sph_pp/source/iip_memory.c:164:17: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
   for (i = 0; i < pool_cnt; i++) {
                 ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:168:12: warning: format ‘%d’ expects argument of type ‘int’, but argument 2 has type ‘long long unsigned int’ [-Wformat=]
     printf("alloc_idx(%d) = page_alloc_isable(%lu,%lu)\n", alloc_idx, i, size);
            ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:168:12: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 3 has type ‘int’ [-Wformat=]
/home/ffe/git/iip_sph_pp/source/iip_memory.c:168:12: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 4 has type ‘long long unsigned int’ [-Wformat=]
/home/ffe/git/iip_sph_pp/source/iip_memory.c:171:19: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
     if (alloc_idx != -1) {
                   ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:176:14: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 3 has type ‘long long unsigned int’ [-Wformat=]
       printf("memory_log[%d][%lu=log_cnt[%d]]\n", i, log_cnt[i], i);
              ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:177:14: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 2 has type ‘long long unsigned int’ [-Wformat=]
       printf("return %lu[%lu] + %ld\n", (unsigned long long int)memory_pool[i],
              ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:177:14: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 3 has type ‘int’ [-Wformat=]
/home/ffe/git/iip_sph_pp/source/iip_memory.c:177:14: warning: format ‘%ld’ expects argument of type ‘long int’, but argument 4 has type ‘long long unsigned int’ [-Wformat=]
/home/ffe/git/iip_sph_pp/source/iip_memory.c:180:14: warning: return makes pointer from integer without a cast [-Wint-conversion]
       return (unsigned long long int)memory_pool[i] + alloc_idx;
              ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:188:19: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
     for (i = 0; i < pool_cnt; i++) {
                   ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:205:12: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 2 has type ‘long long unsigned int’ [-Wformat=]
     printf("return %lu[%lu]\n",
            ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:205:12: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 3 has type ‘unsigned int’ [-Wformat=]
/home/ffe/git/iip_sph_pp/source/iip_memory.c:212:10: warning: format ‘%lu’ expects argument of type ‘long unsigned int’, but argument 2 has type ‘long long unsigned int’ [-Wformat=]
   printf(" Allocation Size : %lu\n", size);
          ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c: In function ‘mpfree’:
/home/ffe/git/iip_sph_pp/source/iip_memory.c:221:17: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
   for (i = 0; i < pool_cnt; i++) {
                 ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:222:19: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
     for (j = 0; j < log_cnt[i]; j++) {
                   ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:224:15: warning: comparison between pointer and integer
       if (ptr ==
               ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:228:24: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
         if (log_cnt[i] != j + 1) {
                        ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:229:25: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
           for (k = j; k < log_cnt[i] - 1; k++) {
                         ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c: In function ‘page_alloc_isable’:
/home/ffe/git/iip_sph_pp/source/iip_memory.c:248:26: warning: unused variable ‘max_remain_start_addr’ [-Wunused-variable]
   unsigned long long int max_remain_start_addr = 0;
                          ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c: In function ‘init’:
/home/ffe/git/iip_sph_pp/source/iip_memory.c:50:5: warning: ignoring return value of ‘fgets’, declared with attribute warn_unused_result [-Wunused-result]
     fgets(teomp_str, 255, fp);
     ^
/home/ffe/git/iip_sph_pp/source/iip_memory.c:51:5: warning: ignoring return value of ‘fscanf’, declared with attribute warn_unused_result [-Wunused-result]
     fscanf(fp, "%d", &size_before);
     ^
[ 69%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_time.c.o
/home/ffe/git/iip_sph_pp/source/iip_time.c: In function ‘stopwatch’:
/home/ffe/git/iip_sph_pp/source/iip_time.c:16:51: warning: variable ‘unit’ set but not used [-Wunused-but-set-variable]
   enum clock_unit { nano = 0, micro, milli, sec } unit;
                                                   ^
/home/ffe/git/iip_sph_pp/source/iip_time.c: In function ‘get_micro_sec’:
/home/ffe/git/iip_sph_pp/source/iip_time.c:136:34: warning: passing argument 2 of ‘clock_gettime’ from incompatible pointer type [-Wincompatible-pointer-types]
   clock_gettime(CLOCK_MONOTONIC, &utime);
                                  ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:23:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_time.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_time.c:12:
/usr/include/time.h:342:12: note: expected ‘struct timespec *’ but argument is of type ‘struct timeval *’
 extern int clock_gettime (clockid_t __clock_id, struct timespec *__tp) __THROW;
            ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_time.h:15:0,
                 from /home/ffe/git/iip_sph_pp/source/iip_time.c:12:
/home/ffe/git/iip_sph_pp/source/iip_time.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
[ 76%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_io.c.o
In file included from /home/ffe/git/iip_sph_pp/header/iip_io.h:15:0,
                 from /home/ffe/git/iip_sph_pp/source/iip_io.c:12:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
[ 84%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_invert.c.o
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘cinvert_2by2’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:100:3: warning: dereferencing type-punned pointer will break strict-aliasing rules [-Wstrict-aliasing]
   if (cabs(CXD(det)) < FZERO) ASSERT(0, "This matrix is singural.\n")
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘cinvert_3by3’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:180:3: warning: dereferencing type-punned pointer will break strict-aliasing rules [-Wstrict-aliasing]
   if (cabs(CXD(det)) < FZERO) ASSERT(0, "This matrix is singural.\n")
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘cinvert_4by4’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:423:3: warning: dereferencing type-punned pointer will break strict-aliasing rules [-Wstrict-aliasing]
   if (cabs(CXD(det)) < FZERO) ASSERT(0, "This matrix is singural.\n")
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:328:8: warning: unused variable ‘i’ [-Wunused-variable]
   ITER i;
        ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘cinvert_5by5’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:954:3: warning: dereferencing type-punned pointer will break strict-aliasing rules [-Wstrict-aliasing]
   if (cabs(CXD(det)) < FZERO) ASSERT(0, "This matrix is singural.\n")
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘cinvert_6by6’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:2180:3: warning: dereferencing type-punned pointer will break strict-aliasing rules [-Wstrict-aliasing]
   if (cabs(CXD(det)) < FZERO) ASSERT(0, "This matrix is singural.\n")
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘det’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:3228:21: warning: passing argument 1 of ‘det_nbyn’ from incompatible pointer type [-Wincompatible-pointer-types]
     return det_nbyn(mat->data);
                     ^
In file included from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:0:
/home/ffe/git/iip_sph_pp/header/iip_invert.h:60:7: note: expected ‘MAT * {aka struct MAT *}’ but argument is of type ‘double *’
 DTYPE det_nbyn(MAT* mat);
       ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘cdet’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:3245:22: warning: passing argument 1 of ‘cdet_nbyn’ from incompatible pointer type [-Wincompatible-pointer-types]
     return cdet_nbyn(mat->data);
                      ^
In file included from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:0:
/home/ffe/git/iip_sph_pp/header/iip_invert.h:61:7: note: expected ‘CMAT * {aka struct CMAT *}’ but argument is of type ‘CTYPE * {aka struct CTYPE *}’
 CTYPE cdet_nbyn(CMAT* mat);
       ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘det_5by5’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:3451:3: warning: statement with no effect [-Wunused-value]
   X[15] * t13 + X[20] * t14;
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:3453:3: warning: statement with no effect [-Wunused-value]
   X[15] * t16 - X[20] * t17;
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:3460:3: warning: statement with no effect [-Wunused-value]
   X[15] * t18 + X[20] * t19;
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:3462:3: warning: statement with no effect [-Wunused-value]
   X[20] * t20;
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:3464:3: warning: statement with no effect [-Wunused-value]
   X[10] * t19 + X[15] * t20;
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘invert_nbyn’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4199:48: warning: pointer targets in passing argument 6 of ‘LAPACKE_dgetrf’ differ in signedness [-Wpointer-sign]
   LAPACKE_dgetrf(LAPACK_COL_MAJOR, n, n, Y, n, idx);
                                                ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1133:12: note: expected ‘int *’ but argument is of type ‘uint32_t * {aka unsigned int *}’
 lapack_int LAPACKE_dgetrf( int matrix_layout, lapack_int m, lapack_int n,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4200:45: warning: pointer targets in passing argument 5 of ‘LAPACKE_dgetri’ differ in signedness [-Wpointer-sign]
   LAPACKE_dgetri(LAPACK_COL_MAJOR, n, Y, n, idx);
                                             ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1155:12: note: expected ‘const int *’ but argument is of type ‘uint32_t * {aka unsigned int *}’
 lapack_int LAPACKE_dgetri( int matrix_layout, lapack_int n, double* a,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘cinvert_nbyn’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4227:42: warning: passing argument 4 of ‘LAPACKE_zgetrf’ from incompatible pointer type [-Wincompatible-pointer-types]
   LAPACKE_zgetrf(LAPACK_COL_MAJOR, n, n, Y, n, idx);
                                          ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1138:12: note: expected ‘_Complex double *’ but argument is of type ‘CTYPE * {aka struct CTYPE *}’
 lapack_int LAPACKE_zgetrf( int matrix_layout, lapack_int m, lapack_int n,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4227:48: warning: pointer targets in passing argument 6 of ‘LAPACKE_zgetrf’ differ in signedness [-Wpointer-sign]
   LAPACKE_zgetrf(LAPACK_COL_MAJOR, n, n, Y, n, idx);
                                                ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1138:12: note: expected ‘int *’ but argument is of type ‘uint32_t * {aka unsigned int *}’
 lapack_int LAPACKE_zgetrf( int matrix_layout, lapack_int m, lapack_int n,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4228:39: warning: passing argument 3 of ‘LAPACKE_zgetri’ from incompatible pointer type [-Wincompatible-pointer-types]
   LAPACKE_zgetri(LAPACK_COL_MAJOR, n, Y, n, idx);
                                       ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1160:12: note: expected ‘_Complex double *’ but argument is of type ‘CTYPE * {aka struct CTYPE *}’
 lapack_int LAPACKE_zgetri( int matrix_layout, lapack_int n,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4228:45: warning: pointer targets in passing argument 5 of ‘LAPACKE_zgetri’ differ in signedness [-Wpointer-sign]
   LAPACKE_zgetri(LAPACK_COL_MAJOR, n, Y, n, idx);
                                             ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1160:12: note: expected ‘const int *’ but argument is of type ‘uint32_t * {aka unsigned int *}’
 lapack_int LAPACKE_zgetri( int matrix_layout, lapack_int n,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘det_nbyn’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4251:3: warning: implicit declaration of function ‘copy_mat’ [-Wimplicit-function-declaration]
   copy_mat(mat, tmat);
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4255:56: warning: pointer targets in passing argument 6 of ‘LAPACKE_dgetrf’ differ in signedness [-Wpointer-sign]
   LAPACKE_dgetrf(LAPACK_COL_MAJOR, n, n, mat->data, n, idx);
                                                        ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1133:12: note: expected ‘int *’ but argument is of type ‘uint32_t * {aka unsigned int *}’
 lapack_int LAPACKE_dgetrf( int matrix_layout, lapack_int m, lapack_int n,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘cdet_nbyn’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4289:3: warning: implicit declaration of function ‘ccopy_mat’ [-Wimplicit-function-declaration]
   ccopy_mat(mat, tmat);
   ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4293:42: warning: passing argument 4 of ‘LAPACKE_zgetrf’ from incompatible pointer type [-Wincompatible-pointer-types]
   LAPACKE_zgetrf(LAPACK_COL_MAJOR, n, n, mat->data, n, idx);
                                          ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1138:12: note: expected ‘_Complex double *’ but argument is of type ‘CTYPE * {aka struct CTYPE *}’
 lapack_int LAPACKE_zgetrf( int matrix_layout, lapack_int m, lapack_int n,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4293:56: warning: pointer targets in passing argument 6 of ‘LAPACKE_zgetrf’ differ in signedness [-Wpointer-sign]
   LAPACKE_zgetrf(LAPACK_COL_MAJOR, n, n, mat->data, n, idx);
                                                        ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_type.h:80:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/usr/include/lapacke.h:1138:12: note: expected ‘int *’ but argument is of type ‘uint32_t * {aka unsigned int *}’
 lapack_int LAPACKE_zgetrf( int matrix_layout, lapack_int m, lapack_int n,
            ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘my_invert’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4388:11: warning: unused variable ‘t’ [-Wunused-variable]
   UINT n, t = 0;
           ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4387:14: warning: unused variable ‘k’ [-Wunused-variable]
   ITER i, j, k;
              ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4387:11: warning: unused variable ‘j’ [-Wunused-variable]
   ITER i, j, k;
           ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_invert.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_invert.c:12:
/home/ffe/git/iip_sph_pp/source/iip_invert.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;
                     ^
/home/ffe/git/iip_sph_pp/source/iip_invert.c: In function ‘my_dcmp’:
/home/ffe/git/iip_sph_pp/source/iip_invert.c:4342:9: warning: ‘t’ may be used uninitialized in this function [-Wmaybe-uninitialized]
   DTYPE t;
         ^
[ 92%] Building C object CMakeFiles/iip_sph_pp.dir/source/iip_test.c.o
/home/ffe/git/iip_sph_pp/source/iip_test.c: In function ‘compare_mat’:
/home/ffe/git/iip_sph_pp/source/iip_test.c:42:24: warning: format ‘%d’ expects argument of type ‘int’, but argument 4 has type ‘long int’ [-Wformat=]
    sprintf(output_str, "%sindex : %d\n", output_str, i);
                        ^
/home/ffe/git/iip_sph_pp/source/iip_test.c: In function ‘compare_cmat’:
/home/ffe/git/iip_sph_pp/source/iip_test.c:55:24: warning: format ‘%d’ expects argument of type ‘int’, but argument 4 has type ‘long int’ [-Wformat=]
    sprintf(output_str, "%sindex : %d\n", output_str, i);
                        ^
/home/ffe/git/iip_sph_pp/source/iip_test.c:64:24: warning: format ‘%d’ expects argument of type ‘int’, but argument 4 has type ‘long int’ [-Wformat=]
    sprintf(output_str, "%sindex : %d\n", output_str, i);
                        ^
/home/ffe/git/iip_sph_pp/source/iip_test.c: In function ‘run_test’:
/home/ffe/git/iip_sph_pp/source/iip_test.c:117:62: warning: variable ‘pA_sum_1’ set but not used [-Wunused-but-set-variable]
  void *pA_, *pB_, *pC_, *pA_diagonal, *pA_trace, *pA_sum_0, *pA_sum_1, *pA_mul,
                                                              ^
/home/ffe/git/iip_sph_pp/source/iip_test.c: In function ‘init_list’:
/home/ffe/git/iip_sph_pp/source/iip_test.c:963:19: warning: assignment from incompatible pointer type [-Wincompatible-pointer-types]
  func_list[28].fp = gemm;
                   ^
/home/ffe/git/iip_sph_pp/source/iip_test.c:966:19: warning: assignment from incompatible pointer type [-Wincompatible-pointer-types]
  func_list[29].fp = cgemm;
                   ^
/home/ffe/git/iip_sph_pp/source/iip_test.c: In function ‘progressbar’:
/home/ffe/git/iip_sph_pp/source/iip_test.c:1100:2: warning: statement with no effect [-Wunused-value]
  for (i == 0; i < size; i++) {
  ^
In file included from /home/ffe/git/iip_sph_pp/header/iip_matrix.h:16:0,
                 from /home/ffe/git/iip_sph_pp/header/iip_test.h:15,
                 from /home/ffe/git/iip_sph_pp/source/iip_test.c:12:
/home/ffe/git/iip_sph_pp/source/iip_test.c: At top level:
/home/ffe/git/iip_sph_pp/header/iip_type.h:329:14: warning: ‘memory_pool’ defined but not used [-Wunused-variable]
 static void* memory_pool[MAX_MEM_PAGE];
              ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:330:18: warning: ‘memory_log’ defined but not used [-Wunused-variable]
 static USED_MEM* memory_log[MAX_MEM_PAGE];
                  ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:332:31: warning: ‘log_cnt’ defined but not used [-Wunused-variable]
 static unsigned long long int log_cnt[MAX_MEM_PAGE];
                               ^
/home/ffe/git/iip_sph_pp/header/iip_type.h:333:21: warning: ‘pool_cnt’ defined but not used [-Wunused-variable]
 static unsigned int pool_cnt;

```