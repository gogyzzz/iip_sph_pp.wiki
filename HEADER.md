## MATRIX

```C
#ifndef IIP_MATRIX_H
#define IIP_MATRIX_H

//#include "mother.h"
#include "iip_type.h"

/********************
 **** iip_matrix ****
 ********************/

void fill(MAT*, DTYPE);
void cfill(CMAT*, DTYPE, DTYPE);

#if USE_CUDA
__global__ void cu_fill(DTYPE*, UINT, DTYPE, UINT);
__global__ void cu_cfill(CTYPE*, UINT, DTYPE, DTYPE, UINT);
#endif

/*** allocMAT ***/
#define alloc_MAT_load(_x, _3, _2, _1, ...) _1
#define alloc_MAT_load_(args_list) alloc_MAT_load args_list
#define alloc_MAT(...) \
  alloc_MAT_load_(     \
      (__VA_ARGS__, alloc_MAT_3d, alloc_MAT_2d, alloc_MAT_1d)(__VA_ARGS__))

MAT* alloc_MAT_1d(UINT);
MAT* alloc_MAT_2d(UINT, UINT);
MAT* alloc_MAT_3d(UINT, UINT, UINT);

#define alloc_CMAT_load(_x, _3, _2, _1, ...) _1
#define alloc_CMAT_load_(args_list) alloc_CMAT_load args_list
#define alloc_CMAT(...) \
  alloc_CMAT_load_(     \
      (__VA_ARGS__, alloc_CMAT_3d, alloc_CMAT_2d, alloc_CMAT_1d)(__VA_ARGS__))
CMAT* alloc_CMAT_1d(UINT);
CMAT* alloc_CMAT_2d(UINT, UINT);
CMAT* alloc_CMAT_3d(UINT, UINT, UINT);

/**** allocate MAT in memory pool : mem_MAT ***/
#define mem_MAT_load(_x, _3, _2, _1, ...) _1
#define mem_MAT_load_(args_list) mem_MAT_load args_list
#define mem_MAT(...) \
  mem_MAT_load_((__VA_ARGS__, mem_MAT_3d, mem_MAT_2d, mem_MAT_1d)(__VA_ARGS__))
MAT* mem_MAT_1d(UINT d0);
MAT* mem_MAT_2d(UINT d0, UINT d1);
MAT* mem_MAT_3d(UINT d0, UINT d1, UINT d2);

#define mem_CMAT_load(_x, _3, _2, _1, ...) _1
#define mem_CMAT_load_(args_list) mem_CMAT_load args_list
#define mem_CMAT(...) \
  mem_CMAT_load_(     \
      (__VA_ARGS__, mem_CMAT_3d, mem_CMAT_2d, mem_CMAT_1d)(__VA_ARGS__))
CMAT* mem_CMAT_1d(UINT d0);
CMAT* mem_CMAT_2d(UINT d0, UINT d1);
CMAT* mem_CMAT_3d(UINT d0, UINT d1, UINT d2);

/**** zeros  ****/
#define zeros_load(_x, _3, _2, _1, ...) _1
#define zeros_load_(args_list) zeros_load args_list
#define zeros(...) \
  zeros_load_((__VA_ARGS__, zeros_3d, zeros_2d, zeros_1d)(__VA_ARGS__))

MAT* zeros_1d(UINT);
MAT* zeros_2d(UINT, UINT);
MAT* zeros_3d(UINT, UINT, UINT);

#define czeros_load(_x, _3, _2, _1, ...) _1
#define czeros_load_(args_list) czeros_load args_list
#define czeros(...) \
  czeros_load_((__VA_ARGS__, czeros_3d, czeros_2d, czeros_1d)(__VA_ARGS__))
CMAT* czeros_1d(UINT);
CMAT* czeros_2d(UINT, UINT);
CMAT* czeros_3d(UINT, UINT, UINT);

/**** set overloading  ****/
#define set_load(_x, _xx, _xxx, _3, _2, _1, ...) _1
#define set_load_(args_list) set_load args_list
#define set(...) set_load_((__VA_ARGS__, set_3d, set_2d, set_1d)(__VA_ARGS__))
void set_1d(MAT*, UINT, DTYPE);
void set_2d(MAT*, UINT, UINT, DTYPE);
void set_3d(MAT*, UINT, UINT, UINT, DTYPE);

#define cset_load(_x, _xx, _xxx, _xxxx, _3, _2, _1, ...) _1
#define cset_load_(args_list) cset_load args_list
#define cset(...) \
  cset_load_((__VA_ARGS__, cset_3d, cset_2d, cset_1d)(__VA_ARGS__))
void cset_1d(CMAT*, UINT, DTYPE, DTYPE);
void cset_2d(CMAT*, UINT, UINT, DTYPE, DTYPE);
void cset_3d(CMAT*, UINT, UINT, UINT, DTYPE, DTYPE);

#if USE_CUDA
__global__ void cu_set(DTYPE*, UINT, DTYPE);
__global__ void cu_cset(CTYPE*, UINT, DTYPE, DTYPE);
#endif

/****  get overloadnig ****/
#define get_load(_x, _xx, _3, _2, _1, ...) _1
#define get_load_(args_list) get_load args_list
#define get(...) get_load_((__VA_ARGS__, get_3d, get_2d, get_1d)(__VA_ARGS__))
DTYPE get_1d(MAT*, UINT);
DTYPE get_2d(MAT*, UINT, UINT);
DTYPE get_3d(MAT*, UINT, UINT, UINT);

#define cget_load(_x, _xx, _3, _2, _1, ...) _1
#define cget_load_(args_list) cget_load args_list
#define cget(...) \
  cget_load_((__VA_ARGS__, cget_3d, cget_2d, cget_1d)(__VA_ARGS__))
CTYPE cget_1d(CMAT*, UINT);
CTYPE cget_2d(CMAT*, UINT, UINT);
CTYPE cget_3d(CMAT*, UINT, UINT, UINT);

/**** submat overloading ****/

#if USE_CUDA
__global__ void cu_submat(DTYPE*, DTYPE*, ITER, ITER, ITER, ITER, UINT, UINT,
                          UINT, UINT, UINT);
__global__ void cu_csubmat(CTYPE*, CTYPE*, ITER, ITER, ITER, ITER, UINT, UINT,
                           UINT, UINT, UINT);
#endif
// since arg +=2, pend _x for each function
#define submat_load(_x1, _x2, _x3, _x4, _3, _x5, _2, _x6, _1, ...) _1
#define submat_load_(args_list) submat_load args_list
#define submat(...) \
  submat_load_(     \
      (__VA_ARGS__, submat_3d, _, submat_2d, _, submat_1d)(__VA_ARGS__))
void submat_1d(MAT*, MAT*, ITER, ITER);
void submat_2d(MAT*, MAT*, ITER, ITER, ITER, ITER);
void submat_3d(MAT*, MAT*, ITER, ITER, ITER, ITER, ITER, ITER);

#define csubmat_load(_x1, _x2, _x3, _x4, _3, _x5, _2, _x6, _1, ...) _1
#define csubmat_load_(args_list) csubmat_load args_list
#define csubmat(...) \
  csubmat_load_(     \
      (__VA_ARGS__, csubmat_3d, _, csubmat_2d, _, csubmat_1d)(__VA_ARGS__))
void csubmat_1d(CMAT*, CMAT*, ITER, ITER);
void csubmat_2d(CMAT*, CMAT*, ITER, ITER, ITER, ITER);
void csubmat_3d(CMAT*, CMAT*, ITER, ITER, ITER, ITER, ITER, ITER);

/**** mem_submat overloading ****/

#define mem_submat_load(_x2, _x3, _x4, _3, _x5, _2, _x6, _1, ...) _1
#define mem_submat_load_(args_list) mem_submat_load args_list
#define mem_submat(...)                                              \
  mem_submat_load_((__VA_ARGS__, mem_submat_3d, _, mem_submat_2d, _, \
                    mem_submat_1d)(__VA_ARGS__))
MAT* mem_submat_1d(MAT* src, ITER s0, ITER e0);
MAT* mem_submat_2d(MAT* src, ITER s0, ITER e0, ITER s1, ITER e1);
MAT* mem_submat_3d(MAT* src, ITER s0, ITER e0, ITER s1, ITER e1, ITER s2,
                   ITER e2);

#define mem_csubmat_load(_x2, _x3, _x4, _3, _x5, _2, _x6, _1, ...) _1
#define mem_csubmat_load_(args_list) mem_csubmat_load args_list
#define mem_csubmat(...)                                                \
  mem_csubmat_load_((__VA_ARGS__, mem_csubmat_3d, _, mem_csubmat_2d, _, \
                     mem_csubmat_1d)(__VA_ARGS__))
CMAT* mem_csubmat_1d(CMAT* src, ITER s0, ITER e0);
CMAT* mem_csubmat_2d(CMAT* src, ITER s0, ITER e0, ITER s1, ITER e1);
CMAT* mem_csubmat_3d(CMAT* src, ITER s0, ITER e0, ITER s1, ITER e1, ITER s2,
                     ITER e2);

/**** DIM allocator ***/
DIM* new_dim();

/**** element operation by DIM ***/
DTYPE getbydim(MAT* mat, DIM* dim);
CTYPE cgetbydim(CMAT* mat, DIM* dim);

void setbydim(MAT* mat, DIM* dim, DTYPE val);
void csetbydim(CMAT* mat, DIM* dim, CTYPE val);

/**** add elements - broadcasting operation ****/
void add_elements(MAT* A, MAT* B, MAT* C);
void cadd_elements(CMAT* A, CMAT* B, CMAT* C);

/**** multiply elements - broadcasting operation ****/
void mul_elements(MAT* A, MAT* B, MAT* C);
void cmul_elements(CMAT* A, CMAT* B, CMAT* C);

/**** divide elements - broadcasting operation ****/
void div_elements(MAT* A, MAT* B, MAT* C);
void cdiv_elements(CMAT* A, CMAT* B, CMAT* C);

/**** inverse elements ***/
void inv_elements(MAT* mat);
void inv_elements_inc(UINT size, DTYPE* X, ITER incx);

void cinv_elelments(CMAT* mat);
void cinv_elelments_inc(UINT size, CTYPE* X, ITER incx);

/**** repeat matrix****/
void repmat(MAT* mat, DIM* dim);
void crepmat(CMAT* mat, DIM* dim);

/**** reshape matrix ****/
void reshape(MAT* mat, DIM* dim);
void creshape(CMAT* mat, DIM* dim);

/**** shift dimension ****/
void shiftdim(MAT* mat, SINT n);
void cshiftdim(CMAT* mat, SINT n);

/**** permute matrix ****/
void permute(MAT* mat, UINT seq);
void cpermute(CMAT* mat, UINT seq);

/**** transpose  ****/
MAT* create_trans(MAT* mat);
CMAT* create_ctrans(CMAT* mat);

void trans(MAT* mat);  // with memory pool
void ctrans(CMAT* mat);

/**** get Diagonal of Matrix ****/
/* ex
 * mat = | 1 3 |
 *       | 2 4 |
 *
 *       | 5 7 |
 *       | 6 8 |
 * =================
 * dia = | 1 |
 *       | 4 |
 *
 *       | 5 |
 *       | 8 |
 */
void diagonal(MAT* mat, MAT* dia);
void cdiagonal(CMAT* mat, CMAT* dia);

/**** get trace of Matrix ****/
/* ex
 * mat = | 1 3 |
 *       | 2 4 |
 *
 *       | 5 7 |
 *       | 6 8 |
 * =================
 * tr =  | 5  |(= 1 + 4 )
 *
 *       | 13 |(= 5 + 8 )
 */
void trace(MAT* mat, MAT* tr);
void ctrace(CMAT* mat, CMAT* tr);

/**** hermitian ****/
CMAT* create_hermit(CMAT* mat);

void hermit(CMAT* mat);

/**** set Identity Matrix ****/
void id_MAT(MAT* mat);

/**** Inverse Matrix WIP ****/
void invers(MAT* mat);

/****  free memory of MAT ****/
void free_MAT(MAT*);
void free_CMAT(CMAT*);

/****  print MAT ****/
void print_MAT(MAT*);
void print_CMAT(CMAT*);

/**** free_MAT in memory pool****/
void free_mem_MAT(MAT* mat_in_memory_pool);
void free_mem_CMAT(CMAT* mat_in_memory_pool);

#if USE_CUDA
__global__ void cu_print_MAT(DTYPE*, UINT, UINT, UINT);
__global__ void cu_print_CMAT(CTYPE*, UINT, UINT, UINT);
#endif

#endif

```


## BLAS_LV1

```C
/*********************
**** iip_blas_lv1 ****
**********************/

#define ABS_CTYPE(x) ((DTYPE)fabs((double)x.re) + (DTYPE)fabs((double)x.im))

void mp_axpy(UINT, DTYPE, DTYPE *, UINT, DTYPE *, UINT);
void axpy_inc(UINT size, DTYPE alpha, DTYPE *X, ITER incx, DTYPE *Y, ITER incy);
void axpy(DTYPE alpha, MAT *x, MAT *y);

void mp_caxpy(UINT, CTYPE, CTYPE *, UINT, CTYPE *, UINT);
void caxpy(CTYPE alpha, CMAT *x, CMAT *y);
void caxpy_inc(UINT size, CTYPE alpha, CTYPE *X, ITER incx, CTYPE *Y,
               ITER incy);

void mp_copy(UINT N, DTYPE *src, SINT src_inc, DTYPE *des, SINT des_inc);
void copy(MAT *src, MAT *des);

void mp_ccopy(UINT N, CTYPE *src, SINT src_inc, CTYPE *des, SINT des_inc);
void ccopy(CMAT *src, CMAT *des);


DTYPE mp_asum(UINT N, DTYPE *data, UINT inc);
DTYPE asum(MAT *mat, UINT inc);

DTYPE mp_casum(UINT N, CTYPE *data, UINT inc);
DTYPE casum(CMAT *mat, UINT inc);


DTYPE mp_dot(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc);
DTYPE dot(MAT *src_x, UINT x_increment, MAT *src_y, UINT y_increment);

CTYPE mp_cdot(UINT N, CTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc);
CTYPE cdot(CMAT *src_x, UINT x_increment, MAT *src_y, UINT y_increment);

CTYPE mp_udot(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc);
CTYPE udot(CMAT *src_x, UINT x_increment, CMAT *src_y, UINT y_increment);

void swap(MAT *src_x, MAT *src_y);
void swap_inc(MAT *src_x, UINT x_inc, MAT *src_y, UINT y_inc);
void mp_swap(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc);

void cswap(CMAT *src_x, CMAT *src_y);
void cswap_inc(CMAT *src_x, UINT x_inc, CMAT *src_y, UINT y_inc);
void mp_cswap(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc);

UINT amax(MAT *src);
UINT amax_inc(MAT *src, UINT inc);
UINT mp_amax(UINT N, DTYPE *src, UINT inc);

UINT camax(CMAT *src);
UINT camax_inc(CMAT *src, UINT inc);
UINT mp_camax(UINT N, CTYPE *src, UINT inc);

UINT amin(MAT *src);
UINT amin_inc(MAT *src, UINT inc);
UINT mp_amin(UINT N, DTYPE *src, UINT inc);

UINT camin(CMAT *src);
UINT camin_inc(CMAT *src, UINT inc);
UINT mp_camin(UINT N, CTYPE *src, UINT inc);

DTYPE cabs1(CTYPE val);

DTYPE nrm2(MAT *src);
DTYPE nrm2_inc(MAT *src, UINT inc);
DTYPE mp_nrm2(UINT N, DTYPE *data, UINT inc);

DTYPE cnrm2(CMAT *src);
DTYPE cnrm2_inc(CMAT *src, UINT inc);
DTYPE mp_cnrm2(UINT N, CTYPE *data, UINT inc);

void rot(MAT *src_x, MAT *src_y, DTYPE c, DTYPE s);
void rot_inc(MAT *src_x, UINT x_inc, MAT *src_y, UINT y_inc, DTYPE c, DTYPE s);
void mp_rot(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc, DTYPE c,
            DTYPE s);

void crot(CMAT *src_x, CMAT *src_y, DTYPE c, DTYPE s);
void crot_inc(CMAT *src_x, UINT x_inc, CMAT *src_y, UINT y_inc, DTYPE c,
              DTYPE s);
void mp_crot(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc,
             DTYPE c, DTYPE s);

/** 실수행렬 * 실수**/
void scal(DTYPE alpha, MAT *mat);
void scal_inc(UINT size, DTYPE alpha, DTYPE *X, UINT incx);
void mp_scal(UINT size, DTYPE alpha, DTYPE *X, UINT incx);
/** 복소수행렬 * 실수 **/
void cscal(DTYPE alpha, CMAT *mat);
void cscal_inc(UINT size, DTYPE alpha, CTYPE *X, UINT incx);
void mp_cscal(UINT size, DTYPE alpha, CTYPE *X, UINT incx);
/** 복소수행렬 * 복소수 **/
void uscal(CTYPE alpha, CMAT *mat);
void uscal_inc(UINT size, CTYPE alpha, CTYPE *X, UINT incx);
void mp_uscal(UINT size, CTYPE alpha, CTYPE *X, UINT incx);

/** 열 스케일링 **/
void col_scal(DTYPE alpha, MAT *X, UINT idx);
void col_cscal(DTYPE alpha, CMAT *X, UINT idx);
void col_uscal(CTYPE alpha, CMAT *X, UINT idx);
/** 행 스케일링 **/
void row_scal(DTYPE alpha, MAT *X, UINT idx);
void row_cscal(DTYPE alpha, CMAT *X, UINT idx);
void row_uscal(CTYPE alpha, CMAT *X, UINT idx);

/** 실수행렬 + 실수 **/
void add(DTYPE alpha, MAT *mat);
void add_inc(UINT size, DTYPE alpha, DTYPE *X, UINT incx);
/** 복소수행렬 + 실수 **/
void cadd(DTYPE alpha, CMAT *mat);
void cadd_inc(UINT size, DTYPE alpha, CTYPE *X, UINT incx);

/** 복소수행렬 + 복소수 **/
void uadd(CTYPE alpha, CMAT *mat);
void uadd_inc(UINT size, CTYPE alpha, CTYPE *X, UINT incx);

/** 열 더하기 **/
void col_add(DTYPE alpha, MAT *X, UINT idx);
void col_cadd(DTYPE alpha, CMAT *X, UINT idx);
void col_uadd(CTYPE alpha, CMAT *X, UINT idx);
/** 행 더하기 **/
void row_add(DTYPE alpha, MAT *X, UINT idx);
void row_cadd(DTYPE alpha, CMAT *X, UINT idx);
void row_uadd(CTYPE alpha, CMAT *X, UINT idx);

```

## BLAS_LV3

```C
/**** REAL ****/

void aABpbC(DTYPE alpha, MAT* A, MAT* B, DTYPE beta, MAT* C);
void aABtpbC(DTYPE alpha, MAT* A, MAT* B, DTYPE beta, MAT* C);

void aAtBpbC(DTYPE alpha, MAT* A, MAT* B, DTYPE beta, MAT* C);
void aAtBtpbC(DTYPE alpha, MAT* A, MAT* B, DTYPE beta, MAT* C);

void matmul(MAT* A, MAT* B, MAT* C);

/**** COMPLEX ****/

void caABpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);
void caABtpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);
void caABhpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);

void caAtBpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);
void caAtBtpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);
void caAtBhpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);

void caAhBpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);
void caAhBtpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);
void caAhBhpbC(CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta, CMAT* C);

void cmatmul(CMAT* A, CMAT* B, CMAT* C);

#ifndef USE_CUDA
void gemm(char transA, char transB, DTYPE alpha, MAT* A, MAT* B, DTYPE beta,
          MAT* C);
void mp_gemm(char transA, char transB, UINT m, UINT n, UINT k, DTYPE alpha,
             DTYPE* A, UINT lda, DTYPE* B, UINT ldb, DTYPE beta, DTYPE* C,
             UINT ldc);

void cgemm(char transA, char transB, CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta,
           CMAT* C);
void mp_cgemm(char transA, char transB, UINT m, UINT n, UINT k, CTYPE alpha,
              CTYPE* A, UINT lda, CTYPE* B, UINT ldb, CTYPE beta, CTYPE* C,
              UINT ldc);
#else

void gemm(cublasOperation_t transA, cublasOperation_t transB, DTYPE alpha,
          MAT* A, MAT* B, DTYPE beta, MAT* C);

void cgemm(cublasOperation_t transA, cublasOperation_t transB, CTYPE alpha,
           CMAT* A, CMAT* B, CTYPE beta, CMAT* C);
#endif

#endif
```

## IO

```C
#ifndef IIP_IO_H
#define IIP_IO_H

#include "iip_type.h"

/*** READ MATLAB .bin FILE ****/
void read_mat(const char* filename, MAT* mat);
void read_cmat(const char* filename, CMAT* mat);

/*** WRTIE MATLAB .bin FILE ****/
void write_mat(const char* filename, MAT* mat);
void write_cmat(const char* filename, CMAT* mat);
#endif
```

## WAV

```C
#include "iip_type.h"

typedef struct WAV_BUF {
  UINT buf_size;
  short channels;
  // buf[buf_size * channels]
  short* buf;

} WAV_BUF;

typedef struct WAV {
  // 4bytes fixed size header infomation -> uint32_t

  char riff_id[4];     // riff string
  uint32_t riff_size;  // overall size of file in bytes
  char wave_id[4];     // wave string
  char fmt_id[4];      // fmt string with trailing null char
  uint32_t fmt_size;   // length of the format data;
  short
      fmt_type;  // format type 1-PCM 3-IEEE float 6- 8bit A law, 7- 8bit ,u law
  short channels;        // no of channel
  uint32_t sample_rate;  // SampleRate(blocks per second)
  uint32_t byte_rate;  // ByteRate = SampleRate * NumChannels * BitsPerSample/8
  short block_align;   // NumChannels * BitsPerSample/8
  short bit_per_sample;  // bits per sample, 8 - 8bits, 16-16bits etc
  char data_id[4];       // DATA string or FLLR string
  uint32_t data_size;    // NumSamples * NumChannels * BitsPerSample/8 - size of
                         // the nex chunk that will be read

  WAV_BUF buffer;

} WAV;

WAV* read_WAV(char* file_path);

void write_WAV(WAV* wav, char* file_path);

MAT* WAV2MAT(WAV* wav);

MAT* WAV_BUF2MAT(WAV_BUF* buf);
WAV* MAT2WAV(MAT* mat, UINT sample_rate);

void free_WAV(WAV* wav);

// Display header of WAV
void print_WAV(WAV* wav);
```

## MATH

```C
#ifndef IIP_MATH_H
#define IIP_MATH_H

#include "iip_time.h"
#include "iip_type.h"

/**** SQUARE ROOT ****/
void sqrt_mat(MAT* mat);
void sqrt_mat_inc(UINT size, DTYPE* X, ITER incx);

void sqrt_cmat(CMAT* mat);
void sqrt_cmat_inc(UINT size, CTYPE* X, ITER incx);

/**** POWER ****/
void pow_mat(MAT* mat, DTYPE n);
void pow_mat_inc(UINT size, DTYPE* X, DTYPE n, ITER incx);

void pow_cmat(CMAT* mat, DTYPE n);
void pow_cmat_inc(UINT size, CTYPE* X, DTYPE n, ITER incx);

void cpow_cmat(CMAT* mat, CTYPE n);
void cpow_cmat_inc(UINT size, CTYPE* X, CTYPE n, ITER incx);

// Uniform distribution of random number
void randu(MAT* mat, DTYPE a, DTYPE b);
void randu_inc(UINT size, DTYPE* X, DTYPE a, DTYPE b, ITER incx);

void crandu(CMAT* mat, DTYPE ra, DTYPE rb, DTYPE ia, DTYPE ib);
void crandu_inc(UINT size, CTYPE* X, DTYPE ra, DTYPE rb, DTYPE ia, DTYPE ib,
                ITER incx);

// Generate Normal Distribution Matrix Using Box-Muller Transform
void randn(MAT* mat, DTYPE mean, DTYPE std);
void randn_inc(UINT size, DTYPE* X, DTYPE mean, DTYPE std, ITER incx);

void crandn(CMAT* mat, CTYPE mean, CTYPE var);
void crandn_inc(UINT size, CTYPE* X, CTYPE mean, CTYPE std, ITER incx);

/**** round ****/
void round_mat(MAT* mat);
void round_mat_inc(UINT size, DTYPE* X, ITER incx);

void round_cmat(CMAT* mat);
void round_cmat_inc(UINT size, CTYPE* X, ITER incx);

/**** floor ****/
void floor_mat(MAT* mat);
void floor_mat_inc(UINT size, DTYPE* X, ITER incx);

void floor_cmat(CMAT* mat);
void floor_cmat_inc(UINT size, CTYPE* X, ITER incx);

/**** ceil ****/
void ceil_mat(MAT* mat);
void ceil_mat_inc(UINT size, DTYPE* X, ITER incx);

void ceil_cmat(CMAT* mat);
void ceil_cmat_inc(UINT size, CTYPE* X, ITER incx);

/**** log ****/
void log_mat(MAT* mat);
void log_mat_inc(UINT size, DTYPE* X, ITER incx);

void log_cmat(CMAT* mat);
void log_cmat_inc(UINT size, CTYPE* X, ITER incx);

void log10_mat(MAT* mat);
void log10_mat_inc(UINT size, DTYPE* X, ITER incx);

void log10_cmat(CMAT* mat);
void log10_cmat_inc(UINT size, CTYPE* X, ITER incx);

void log2_mat(MAT* mat);
void log2_mat_inc(UINT size, DTYPE* X, ITER incx);

void log2_cmat(CMAT* mat);
void log2_cmat_inc(UINT size, CTYPE* X, ITER incx);

/**** exp ****/
void exp_mat(MAT* mat);
void exp_mat_inc(UINT size, DTYPE* X, ITER incx);

void exp_cmat(CMAT* mat);
void exp_cmat_inc(UINT size, CTYPE* X, ITER incx);

/**** abs ****/
void abs_mat(MAT* mat);
void abs_mat_inc(UINT size, DTYPE* X, ITER incx);

void abs_cmat(CMAT* mat);
void abs_cmat_inc(UINT size, CTYPE* X, ITER incx);

/**** max ****/
DTYPE max_mat(MAT* mat, DIM* dim);
CTYPE max_cmat(CMAT* mat, DIM* dim);

DTYPE amax_mat(MAT* mat, DIM* dim);
DTYPE amax_cmat(CMAT* mat, DIM* dim);
/**** min ****/
DTYPE min_mat(MAT* mat, DIM* dim);
CTYPE min_cmat(CMAT* mat, DIM* dim);

DTYPE amin_mat(MAT* mat, DIM* dim);
DTYPE amin_cmat(CMAT* mat, DIM* dim);

#endif

```

## TIME

```C
#ifndef IIP_TIME_H
#define IIP_TIME_H

#include "iip_type.h"

#if OS_UNIX
void stopwatch(int flag);
#else

LARGE_INTEGER getFILETIMEoffset();
int clock_gettime(struct timeval *tv);
void stopwatch(int flag);

#endif

long long get_micro_sec();
#endif

```

## INVERT

```C
#ifndef IIP_INVERT_H
#define IIP_INVERT_H

#include "iip_type.h"

/**** get inverse of matrix ****/
void invert_2by2(MAT* mat, MAT* inv);
void invert_3by3(MAT* mat, MAT* inv);
void invert_4by4(MAT* mat, MAT* inv);
void invert_5by5(MAT* mat, MAT* inv);
void invert_6by6(MAT* mat, MAT* inv);

/**** get determinant of matrix ****/
DTYPE det_2by2(MAT*mat);
DTYPE det_3by3(MAT*mat);
DTYPE det_4by4(MAT*mat);
DTYPE det_5by5(MAT*mat);
DTYPE det_6by6(MAT*mat);

#endif
```

## TYPE - HIGHEST HEADER

```C
#ifndef IIP_TYPE_H
#define IIP_TYPE_H

#include <complex.h>
#include <math.h>
#include <memory.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
// random
#include <time.h>
// DBL_MAX, FLT_MAX
#include <float.h>

#if USE_CUDA
#include "cuda_runtime.h"
#include "device_launch_parameters.h"
#endif

#if OS_WIN
#include <windows.h>
#define __func__ __FUNCTION__
#endif
#define DEBUG 0

/***********************************
* 이 부분은 직접 해주세요
*********************************** */
#define DTYPE double
/*
* If DTYPE = float  ->  set NTYPE = 0
* If DTYPE = double ->  set NTYPE = 1
* */
#define NTYPE 1
/************************************
*여기까지 설정해주세요
*********************************** */

#define MAX_CHAR 256
#define FZERO 1e-10

#if NTYPE == 0
#define INF FLT_MAX
#elif NTYPE == 1
#define INF DBL_MAX
#endif

#define UINT uint32_t
#define SINT int32_t
#define ITER long

#if USE_CUDA
#define NoTran CUBLAS_OP_N
#define Tran CUBLAS_OP_T
#define CTran CUBLAS_OP_C
#else
#define NoTran 111
#define Tran 112
#define CTran 113
#endif

/*
* #define AA BB
* str(AA) -> 'AA'
* xstr(AA) -> 'BB'
* */
#define str(x) #x
#define xstr(x) str(x)

/**** STRUCT ****/
typedef struct MAT {
  DTYPE* data;
  UINT ndim;
  UINT d0;
  UINT d1;
  UINT d2;
} MAT;

typedef struct CTYPE {
  DTYPE re;
  DTYPE im;
} CTYPE;

typedef struct CMAT {
  CTYPE* data;
  UINT ndim;
  UINT d0;
  UINT d1;
  UINT d2;
} CMAT;

typedef struct RANGE {
  UINT s0, e0;  // d0 range
  UINT s1, e1;  // d1 range
  UINT s2, e2;  // d2 range
} RANGE;

typedef struct DIM {
  UINT d0;
  UINT d1;
  UINT d2;
} DIM;

/*
오버로딩
#define 오버로딩매크로(_x(함수중 가장 인자가 적은수의 인자수만큼), 함수 수만큼,
...)맨 오른쪽 것
#define 오버로딩할함수(...) 오버로딩매크로(__VA_ARGS__, 함수들)(__VA_ARGS__)

__VA_ARGS__는 함수의 인자의 매크로

EX)

void f1(arg1,arg2)
void f2(arg1,arg2,arg3)

인자가 가장적은 함수의 인자가 2개이기 때문에
_x,_xx
함수가 2개니까
_2,_1

#define o_f(_x,_xx, _2, _1) _1
#define f(...) o_f(__VA_ARGS__, f2, f1)(__VA_ARGS__)

*/

/**** LIBRARY SETTING ****/

#if USE_OPEN
#include "cblas.h"
#endif

#if USE_MKL
#include "mkl.h"
#endif

#if USE_CUDA
#include "cublas_v2.h"
extern cublasHandle_t handle;
extern UINT max_thread;
extern UINT max_block;

// CAST CTYPE POINTER TO CUDA_COMPLEX TYPE POINTER
#if NTYPE == 0
#define CU_CX(x) (cuComplex*)(void*)(x)

#elif NTYPE == 1
#define CU_CX(x) (cuDoubleComplex*)(void*)(x)

#endif
#endif

/*******************************
**** MACRO FOR TPYE CASITNG*****
********************************/
#if OS_UNIX
#define CXF(X) (*(complex float*)(&X))
#define CXD(X) (*(complex double*)(&X))
#elif OS_WIN
#define CXF(X) (*(_Fcomplex*)(&X))
#define CXD(X) (*(_Dcomplex*)(&X))
#endif

/*************************************
 **** MACRO FUNCTIONS ****
 *************************************/
// Y*=X
#define cxmul(Y, X, T)                \
  {                                   \
    T = Y.re;                         \
    Y.re = Y.re * X.re - Y.im * X.im; \
    Y.im = T * X.im + Y.im * X.re;    \
  }
// Y+=X
#define cxadd(Y, X)     \
  {                     \
    Y.re = Y.re + X.re; \
    Y.im = Y.im + X.im; \
  }
// Y+=A*B
#define cxadd_mul(Y, A, B)                               \
  {                                                      \
    (Y.re) = (Y.re) + (A.re) * (B.re) - (A.im) * (B.im); \
    (Y.im) = (Y.im) + (A.re) * (B.im) + (A.im) * (B.re); \
  }
// Y = A*B
#define cxemul(Y, A, B)                       \
  {                                           \
    Y.re = (A.re) * (B.re) - (A.im) * (B.im); \
    Y.im = (A.re) * (B.im) + (A.im) + (B.re); \
  }

// Y = A/B
#define cxediv(Y, A, B)                             \
  {                                                 \
    Y.re = ((A.re) * (B.re) + (A.im) * (B.im)) /    \
           (((B.re) * (B.re)) + ((B.im) * (B.im))); \
    Y.im = ((A.im) * (B.re) - (A.re) * (B.im)) /    \
           (((B.re) * (B.re)) + ((B.im) * (B.im))); \
  }

#define cxeadd(Y, A, B) \
  {                     \
    Y.re = A.re + B.re; \
    Y.im = A.im + B.im; \
  }

#define SWAP(x, y, t) \
  {                   \
    t = y;            \
    y = x;            \
    x = t;            \
  }

/**** ASSERT MACRO ****/
#define DIM_INVAL 1
#define ARG_INVAL 2
#define NO_FILE 3
#define NOT_SQUARE 4
#define DET_FAIL 5

/**** ASSERT FUNCTION ****/
#define ASSERT(x)                                                             \
  {                                                                           \
    if (x == 1) {                                                             \
      printf("WARNING(%s) : invalid dimension\n", __func__);                  \
      return;                                                                 \
    } else if (x == 2) {                                                      \
      printf("WARNING(%s) : invalid argument\n", __func__);                   \
      return;                                                                 \
    } else if (x == 3) {                                                      \
      printf("ERROR(%s)   : no such file exits \n", __func__);                \
      exit(-1);                                                               \
    } else if (x == 4) {                                                      \
      printf("WARNING(%s) : This function requires SQAURE MATRIX \n",         \
             __func__);                                                       \
      return;                                                                 \
    } else if (x == 5) {                                                      \
      printf("WARNING(%s) : Matrix is singular, |det| < FEZRO \n", __func__); \
      return;                                                                 \
    }                                                                         \
  }

/*****************************
 **** MEMORY MANAGER *********
 *****************************/
#define MAX_MEM_PAGE 20
#define MEM_PAGE_BASIC_SIZE 256
#define LOG_ALLOC_UNIT 8  // 4 for float, 8 for double

typedef struct USED_MEM {
  unsigned long int frag_idx;
  unsigned long int size;
} USED_MEM;

//메모리풀
static void* memory_pool[MAX_MEM_PAGE];
//
static USED_MEM* memory_log[MAX_MEM_PAGE];


```

