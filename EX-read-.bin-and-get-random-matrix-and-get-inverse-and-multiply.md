+ What This Code does
1. allocate 3 matrixes with dimension(10,10,10)
2. read d_10_10_10.bin file into A
3. get random numbers with mean= 0, std = 100 to B
4. multiply A,B into C
5. get inverse of C and put into A
6. multiply C,A into B
7. print C
and get elapsed time of each process

```C
#include "mother.h"

#define d0 10
#define d1 10
#define d2 10

int main()
{
  MAT*A,*B,*C;

  A = alloc_mat(d0,d1,d2);
  B = alloc_mat(d0,d1,d2);
  C = alloc_mat(d0,d1,d2);

  read_mat("../test/d_10_10_10.bin",A);
  stopwatch(0);
  randn(B,0,100);
  printf("elapsed time : %lld miscor second\n",stopwatch(1));

  stopwatch(0);
  matmul(A,B,C);
  printf("elapsed time : %lld miscor second\n",stopwatch(1));

  stopwatch(0);
  invert(C,A);
  printf("elapsed time : %lld miscor second\n",stopwatch(1));

  stopwatch(0);
  matmul(A,C,B);
  printf("elapsed time : %lld miscor second\n",stopwatch(1));

  print_mat(B);
  free_mat(A);
  free_mat(B);
  free_mat(C);
  return 0;
}
```