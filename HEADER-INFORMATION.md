## INDEX<a name="index"></a>
1. [type](#type)
1. [math](#math)
1. [matrix](#matrix)
1. [blas_lv1](#blas1)
1. [blas_lv2](#blas2)
1. [blas_lv3](#blas3)
1. [invert](#invert)
1. [wav](#wav)
1. [io](#io)
1. [time](#time)
1. [fft](#fft)

## Naming rule

Most functions are named with {verb(,verb)}_{(noun(,noun)}

prefix | meaning
---|---
c | output type is complex. 
u | input/output types are complex.

postfix | meaning
---|---
_inc | submatrix operation with increment (see openblas function's usage)

 + If there is {func} about two diffrent type matrix  
 c{func} : {func} with complex matrix and real matrix
 u{func} : {func} with complex matrix and complex matrix
 
 + {func}_inc  
 size : how many elements?  
 increment(inc) : stride of array  
   
 ex)   
 MAT A(4,3)  
 {func}_inc(UINT size,DTYPE*X,ITER incx)  

 usage  | operation
  ---|---
 {func}_inc(12,A->data,1) | for all elements, equal to {func}(A)  
 {func}_inc(4,A->data,1) |for first column  
 {func}_inc(4,&(A->data[4]),1)| for second column  
 {func}_inc(3,A,4) | for first row  
 {func}_inc(3,&(A->data[1]),4) | for second row  

 By adjusting argument, row or column operation is available.  


## [type](#index)<a name = "type"></a>
```C
/*If set by 1, every function call with print its name*/
#define DEBUG 0

/***********************************
* Set This Section Manually
*********************************** */
#define DTYPE double
/*
* If DTYPE = float  ->  set NTYPE = 0
* If DTYPE = double ->  set NTYPE = 1
* */
#define NTYPE 1
/************************************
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
#define CXMUL(Y, X, T)                \
  {                                   \
    T = Y.re;                         \
    Y.re = Y.re * X.re - Y.im * X.im; \
    Y.im = T * X.im + Y.im * X.re;    \
  }
// Y+=X
#define CXADD(Y, X)     \
  {                     \
    Y.re = Y.re + X.re; \
    Y.im = Y.im + X.im; \
  }
// Y+=A*B
#define CXADD_mul(Y, A, B)                               \
  {                                                      \
    (Y.re) = (Y.re) + (A.re) * (B.re) - (A.im) * (B.im); \
    (Y.im) = (Y.im) + (A.re) * (B.im) + (A.im) * (B.re); \
  }
// Y = A*B
#define CXEMUL(Y, A, B)                       \
  {                                           \
    Y.re = (A.re) * (B.re) - (A.im) * (B.im); \
    Y.im = (A.re) * (B.im) + (A.im) + (B.re); \
  }

// Y = A/B
#define CXEDIV(Y, A, B)                             \
  {                                                 \
    Y.re = ((A.re) * (B.re) + (A.im) * (B.im)) /    \
           (((B.re) * (B.re)) + ((B.im) * (B.im))); \
    Y.im = ((A.im) * (B.re) - (A.re) * (B.im)) /    \
           (((B.re) * (B.re)) + ((B.im) * (B.im))); \
  }

#define CXEADD(Y, A, B) \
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

```

## [matrix](#index)<a name = "matrix"></a>
```C

/*** allocate MAT ***/
MAT* alloc_mat(UINT d0, ...);

CMAT* alloc_cmat(UINT d0, ...);

/**** allocate MAT in memory pool : mpalloc_mat ***/
MAT* mpalloc_mat(UINT d0, ...);
CMAT* mpalloc_cmat(UINT d0, ...);

/**** allocate matrix and set all elements as 0  ****/
MAT* zeros(UINT d0, ...);
CMAT* czeros(UINT d0, ...);

/**** set an element of a matrix as v ****/
void set(MAT* mat, UINT d0, ... ,DTYPE v);

void cset(CMAT* mat, UINT d0, ...,  DTYPE vr, DTYPE vi);

/****  get an element of a matrix ****/
DTYPE get(MAT* mat, UINT d0, ...);

CTYPE cget(CMAT* mat, UINT d0,...);

/*fill every elements of matrix as v*/
void fill(MAT* mat, DTYPE v);
void fill_inc(UINT N, DTYPE*X, ITER incx, DTYPE v);

void cfill(CMAT* mat, CTYPE v);
void cfill_inc(UINT N, CTYPE*X, ITER incx, CTYPE v);



/* Extract sub-matrix elements from mat by given range
 * This function doesn't allocated submat
 * 'submat' must be allocated 
 *
 * extracted ranged is d?_st ~ (d?_ed-1)
 * if d?_st is '-1' then d?_st is 0
 * if d?_ed is '-1' then d?_ed is mat->d?
 * ex) 
 * MAT A = | 1 2 3 |
 *         | 4 5 6 |
 *
 * MAT B = | 0 0 |
 *
 * submat(A,B,0,1,1,3)
 *
 * => B = | 2 3 |
 *
 * */
void submat(MAT* mat, MAT* submat, ITER d0_st, ITER d0_ed, ...);
))
void csubmat(CMAT* mat, CMAT* submat, ITER d0_st, ITER d0_ed, ...);

/**** submat using memory pool ****/
MAT* mpsubmat(MAT* src, ITER s0, ITER e0, ...);
CMAT* mem_csubmat(CMAT* src, ITER s0, ITER e0, ...);

/**** allocate DIM  
 * currently DIM is only used for repmat, reshape */
DIM* alloc_dim(...);

/**** element operation by DIM ***/
DTYPE get_by_dim(MAT* mat, DIM* dim);
CTYPE cget_by_dim(CMAT* mat, DIM* dim);

void set_by_dim(MAT* mat, DIM* dim, DTYPE val);
void cset_by_dim(CMAT* mat, DIM* dim, CTYPE val);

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

void cinv_elements(CMAT* mat);
void cinv_elements_inc(UINT size, CTYPE* X, ITER incx);

/**** repeat mat
 * mat's dimensions are multipied dim's dimension
 * ex) MAT A(4,3,2), DIM D(1,2,3)
 * repmat(A,D)
 * ==> A(4,6,6)
 *
 * ****/
void repmat(MAT* mat, DIM* dim);
void crepmat(CMAT* mat, DIM* dim);

/**** reshape mat
 * mat's dimesnsions become dim's dimension
 * dimension of mat and dim must be matched
 * This funcion doesn't change memory structure
 *ex)MAT A(4,3,2), DIM D(12,2,1)  : same amount of elements
 * reshape(A,D)
 * => A(12,2,1)
 * *
 * !!) this operation is not equal to permute
 * *******************/
void reshape(MAT* mat, DIM* dim);
void creshape(CMAT* mat, DIM* dim);

/**** shift dimension ****/
void shiftdim(MAT* mat, SINT n);
void cshiftdim(CMAT* mat, SINT n);

/**** permute mat
 * permutate dimension of mat by seq
 * seq is sequence of dimesnion
 * original mat's seq is 123
 * if seq is 231, it means first dimension becomes third dimension,
 * second dimension becomes first dimension,
 * third dimension becomes second dimension
 * 
 * ex)
 * MAT A = (4,3,2)
 * permute(A, 231)
 * ==> A(3,2,4)
 *
 * !!) this operation is not eqaul to reshape
 * ***************/
void permute(MAT* mat, UINT seq);
void cpermute(CMAT* mat, UINT seq);

/**** transpose  ****/
MAT* create_trans(MAT* mat);
CMAT* create_ctrans(CMAT* mat);

void transpose  (MAT* mat);  // with memory pool
void ctranspose  (CMAT* mat);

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
void ident_mat(MAT* mat);

/****  free memory of MAT ****/
void free_mat(MAT* mat);
void free_cmat(CMAT* mat);

/****  print MAT ****/
void print_mat(MAT* mat);
void print_cmat(CMAT* mat);

/**** free_mat in memory pool****/
void mpfree_mat(MAT* mat_in_memory_pool);
void mpfree_cmat(CMAT* mat_in_memory_pool);

```


## blas_lv1<a name="blas1"></a>

```C

/* Y = AX + Y */
void axpy_mat(DTYPE alpha, MAT *x, MAT *y);
void axpy_inc(UINT size, DTYPE alpha, DTYPE *X, ITER incx, DTYPE *Y, ITER incy);
void omp_axpy(UINT N, DTYPE alpha, DTYPE *X, UINT INCX, DTYPE *Y, UINT INCY);

/* axpy about complex number. */
void axpy_cmat(CTYPE alpha, CMAT *x, CMAT *y);
void caxpy_inc(UINT size, CTYPE alpha, CTYPE *X, ITER incx, CTYPE *Y,
               ITER incy);
void omp_caxpy(UINT, CTYPE, CTYPE *, UINT, CTYPE *, UINT);


/* Copy MAT from src to des */

void copy_mat(MAT *src, MAT *des);
void copy_mat_inc(UINT size,DTYPE*X,ITER incx, DTYPE *Y, ITER incy);
void omp_copy_mat(UINT N, DTYPE *src, SINT src_inc, DTYPE *des, SINT des_inc);

/* Copy CMAT from src to des */
void ccopy_mat(CMAT *src, CMAT *des);
void ccopy_mat_inc(UINT size, CTYPE  *X, ITER incx, CTYPE *Y,ITER incxy);
void omp_ccopy_mat(UINT N, CTYPE *src, SINT src_inc, CTYPE *des, SINT des_inc);


/* Sum magnitude of the MAT elements */
DTYPE asum_mat(MAT *mat, UINT inc);
DTYPE omp_asum(UINT N, DTYPE *data, UINT inc);

/* Sum magnitude of the MAT elements *
 * (a + bi)'s magnitude = |a| + |b|  */
DTYPE asum_cmat(CMAT *mat, UINT inc);
DTYPE omp_casum(UINT N, CTYPE *data, UINT inc);


/* (real vector)-(real vector) dot product. */
DTYPE dot_mat(MAT *src_x, MAT *src_y);
DTYPE dot_inc(UINT N, DTYPE *X,ITER incx,DTYPE *Y,ITER incy);
DTYPE omp_dot(UINT N, DTYPE *src_x, ITER x_inc, DTYPE *src_y, ITER y_inc);

/* (complex vector)-(real vector) dot product. */

CTYPE dot_cmat(CMAT *src_x, MAT *src_y);
CTYPE cdot_inc(UINT N, CTYPE *X,ITER incx,DTYPE *Y,ITER incy);
CTYPE omp_cdot(UINT N, CTYPE *src_x, ITER x_inc, DTYPE *src_y, ITER y_inc);

/* (complex vector)-(complex vector) dot product. */

CTYPE cdot_cmat(CMAT *src_x, CMAT *src_y);
CTYPE udot_inc(UINT N, CTYPE *X,ITER incx,CTYPE *Y,ITER incy);
CTYPE omp_udot(UINT N, CTYPE *src_x, ITER x_inc, CTYPE *src_y, ITER y_inc);


/* Swaps a real vector with another real vector. */
void swap_mat(MAT *src_x, MAT *src_y);
void swap_inc(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc);
void omp_swap(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc);

/* Swaps a complex vector with another complex vector. */
void swap_cmat(CMAT *src_x, CMAT *src_y);
void cswap_inc(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc);
void omp_cswap(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc);

/* column swap*/
void col_swap(MAT *mat, UINT a, UINT b);
void col_cswap(CMAT *mat, UINT a, UINT b);

/* row swap*/
void row_swap(MAT *mat, UINT a, UINT b);
void row_cswap(CMAT *mat, UINT a, UINT b);
/* Index of the maximum absolute value element of a real vector */
UINT temp_amax_mat(MAT *src);
UINT amax_inc(MAT *src, UINT inc);
UINT omp_amax(UINT N, DTYPE *src, UINT inc);

/* Index of the maximum absolute value element of a complex vector */
UINT temp_amax_cmat(CMAT *src);
UINT camax_inc(CMAT *src, UINT inc);
UINT omp_camax(UINT N, CTYPE *src, UINT inc);

/* Index of the minimum absolute value element of a real vector */
UINT temp_amin_mat(MAT *src);
UINT amin_inc(MAT *src, UINT inc);
UINT omp_amin(UINT N, DTYPE *src, UINT inc);

/* Index of the minimum absolute value element of a complex vector */
UINT temp_amin_cmat(CMAT *src);
UINT camin_inc(CMAT *src, UINT inc);
UINT omp_camin(UINT N, CTYPE *src, UINT inc);

/* Compute the absolute value of a complex number */
DTYPE cabs1(CTYPE val);

/* Generate Givens rotation of real points */
void rotg_mat(DTYPE *a, DTYPE *b, DTYPE *c, DTYPE *s);
void omp_rotg(DTYPE *a, DTYPE *b, DTYPE *c, DTYPE *s);

/* Generate Givens rotation of complex points */
void rotg_cmat(CTYPE *a, CTYPE *b, DTYPE *c, CTYPE *s);
void omp_crotg(CTYPE *a, CTYPE *b, DTYPE *c, CTYPE *s);

/* Vector 2-norm (Euclidean norm)(Real Vector) */
DTYPE nrm2_mat(MAT *src);
DTYPE nrm2_inc(MAT *src, UINT inc);
DTYPE omp_nrm2(UINT N, DTYPE *data, UINT inc);

/* Vector 2-norm (Euclidean norm)(Complex Vector) */
DTYPE nrm2_cmat(CMAT *src);
DTYPE cnrm2_inc(CMAT *src, UINT inc);
DTYPE omp_cnrm2(UINT N, CTYPE *data, UINT inc);

/* Plane rotation of real points */
void rot_mat(MAT *src_x, MAT *src_y, DTYPE c, DTYPE s);
void rot_inc(MAT *src_x, UINT x_inc, MAT *src_y, UINT y_inc, DTYPE c, DTYPE s);
void omp_rot(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc,
             DTYPE c, DTYPE s);

/* Plane rotation of complex points */
void rot_cmat(CMAT *src_x, CMAT *src_y, DTYPE c, DTYPE s);
void crot_inc(CMAT *src_x, UINT x_inc, CMAT *src_y, UINT y_inc, DTYPE c,
              DTYPE s);
void omp_crot(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc,
              DTYPE c, DTYPE s);

/* (real MAT) * (real number) */
void scal_mat(DTYPE alpha, MAT *mat);
void scal_inc(UINT size, DTYPE alpha, DTYPE *X, UINT incx);
void omp_scal(UINT size, DTYPE alpha, DTYPE *X, UINT incx);

/* (complex MAT) * (real number) */
void scal_cmat(DTYPE alpha, CMAT *mat);
void cscal_inc(UINT size, DTYPE alpha, CTYPE *X, UINT incx);
void omp_cscal(UINT size, DTYPE alpha, CTYPE *X, UINT incx);

/* (complex MAT) * (complex number) */
void cscal_cmat(CTYPE alpha, CMAT *mat);
void uscal_inc(UINT size, CTYPE alpha, CTYPE *X, UINT incx);
void omp_uscal(UINT size, CTYPE alpha, CTYPE *X, UINT incx);

/* column scaling */
void col_scal(DTYPE alpha, MAT *X, UINT idx);
void col_cscal(DTYPE alpha, CMAT *X, UINT idx);
void col_uscal(CTYPE alpha, CMAT *X, UINT idx);

/* row scaling */
void row_scal(DTYPE alpha, MAT *X, UINT idx);
void row_cscal(DTYPE alpha, CMAT *X, UINT idx);
void row_uscal(CTYPE alpha, CMAT *X, UINT idx);

/* (real MAT) + (real number) */
void add_mat(DTYPE alpha, MAT *mat);
void add_inc(UINT size, DTYPE alpha, DTYPE *X, UINT incx);

/* (complex MAT) + (real number) */
void add_cmat(DTYPE alpha, CMAT *mat);
void cadd_inc(UINT size, DTYPE alpha, CTYPE *X, UINT incx);

/* (complex MAT) + (complex number) */
void cadd_cmat(CTYPE alpha, CMAT *mat);
void uadd_inc(UINT size, CTYPE alpha, CTYPE *X, UINT incx);

/* column add */
void col_add(DTYPE alpha, MAT *X, UINT idx);
void col_cadd(DTYPE alpha, CMAT *X, UINT idx);
void col_uadd(CTYPE alpha, CMAT *X, UINT idx);

/* row add */
void row_add(DTYPE alpha, MAT *X, UINT idx);
void row_cadd(DTYPE alpha, CMAT *X, UINT idx);
void row_uadd(CTYPE alpha, CMAT *X, UINT idx);


```

## [blas_lv2](#index)<a name = "blas2"></a>
```C
/*  matrix * vector operation
 *  Since we don't have vector type
 *  we recommed to use gemm of blas_lv3.
 *
 *
 *  */
void gemv_mat(char transA, DTYPE alpha, MAT* A, MAT* X, DTYPE beta, MAT* Y);
void omp_gemv(char transA, UINT m, UINT n, DTYPE alpha, DTYPE* A, UINT lda,
              DTYPE* X, SINT incx, DTYPE beta, DTYPE* Y, SINT incy);

void gemv_cmat(char transA, CTYPE alpha, CMAT* A, CMAT* X, CTYPE beta, CMAT* Y);
void omp_cgemv(char transA, UINT m, UINT n, CTYPE alpha, CTYPE* A, UINT lda,
               CTYPE* X, SINT incx, CTYPE beta, CTYPE* Y, SINT incy);


```

## [blas_lv3](#index)<a name = "blas3"></a>
```C

/**** REAL ****/
/* C = alpha * A * B + beta * C   and its derivations
 * t is transposed
 * h is hermitian transposed
 * */
void aABpbC(DTYPE alpha, MAT* A, MAT* B, DTYPE beta, MAT* C);
void aABtpbC(DTYPE alpha, MAT* A, MAT* B, DTYPE beta, MAT* C);

void aAtBpbC(DTYPE alpha, MAT* A, MAT* B, DTYPE beta, MAT* C);
void aAtBtpbC(DTYPE alpha, MAT* A, MAT* B, DTYPE beta, MAT* C);

/* C = A*B   */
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

/* C = alhpa * op(A) * op(B) + beta * C
 * trans options :
 * NoTran : No transposed
 * Tran   : Trasposed
 * CTran  : Hermitian transposed
 *
 * ex) gemm(NoTran,NoTran,1,A,B,0,C)
 *     is equal to matmul(A,B,C)
 *
 *     cgemm(CTran,Tran,alpha,A,B,beta,C)
 *     is equal to caAhBtpbC(alpha,A,B,beta,C)
 *
 *
 * */
void gemm_mat(char transA, char transB, DTYPE alpha, MAT* A, MAT* B, DTYPE beta,
          MAT* C);
void omp_gemm(char transA, char transB, UINT m, UINT n, UINT k, DTYPE alpha,
              DTYPE* A, UINT lda, DTYPE* B, UINT ldb, DTYPE beta, DTYPE* C,
              UINT ldc);

void gemm_cmat(char transA, char transB, CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta,
           CMAT* C);
void omp_cgemm(char transA, char transB, UINT m, UINT n, UINT k, CTYPE alpha,
               CTYPE* A, UINT lda, CTYPE* B, UINT ldb, CTYPE beta, CTYPE* C,
               UINT ldc);
```

## [invert](#index)<a name = "invert"></a>
```C
/**** get inverse matrix of mat  ****/
void invert(MAT* mat, MAT* inv);
void cinvert(CMAT* mat, CMAT* inv);

void invert_2by2(DTYPE* X, DTYPE* Y);
void cinvert_2by2(CTYPE* X, CTYPE* Y);

void invert_3by3(DTYPE* X, DTYPE* Y);
void cinvert_3by3(CTYPE* X, CTYPE* Y);

void invert_4by4(DTYPE* X, DTYPE* Y);
void cinvert_4by4(CTYPE* X, CTYPE* Y);

void invert_5by5(DTYPE* X, DTYPE* Y);
void cinvert_5by5(CTYPE* X, CTYPE* Y);

void invert_6by6(DTYPE* X, DTYPE* Y);
void cinvert_6by6(CTYPE* X, CTYPE* Y);

/**** get determinant of mat ****/
DTYPE det(MAT* mat);
CTYPE cdet(CMAT* mat);

DTYPE det_2by2(DTYPE* X);
CTYPE cdet_2by2(CTYPE* X);

DTYPE det_3by3(DTYPE* X);
CTYPE cdet_3by3(CTYPE* X);

DTYPE det_4by4(DTYPE* X);
CTYPE cdet_4by4(CTYPE* X);

DTYPE det_5by5(DTYPE* X);
CTYPE cdet_5by5(CTYPE* X);

DTYPE det_6by6(DTYPE* X);
CTYPE cdet_6by6(CTYPE* X);

/**** inversion by LAPACK ****/
void invert_nbyn(DTYPE* X, DTYPE* Y, UINT n);
void cinvert_nbyn(CTYPE* X, CTYPE* Y, UINT n);

DTYPE det_nbyn(MAT* mat);
CTYPE cdet_nbyn(CMAT* mat);
```

## [math](#index)<a name = "math"></a>
```C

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

/* Uniform distribution of random number */
void randu(MAT* mat, DTYPE a, DTYPE b);
void randu_inc(UINT size, DTYPE* X, DTYPE a, DTYPE b, ITER incx);

void crandu(CMAT* mat, DTYPE ra, DTYPE rb, DTYPE ia, DTYPE ib);
void crandu_inc(UINT size, CTYPE* X, DTYPE ra, DTYPE rb, DTYPE ia, DTYPE ib,
                ITER incx);

/* Generate Normal Distribution Matrix Using Box-Muller Transform */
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

/**** log with base ****/
void logb_mat(MAT*mat, UINT base);
void logb_mat_inc(UINT size, DTYPE*X, UINT base,ITER incx);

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

/**** absolute max ****/
DTYPE amax_mat(MAT* mat, DIM* dim);
DTYPE amax_cmat(CMAT* mat, DIM* dim);

/**** min ****/
DTYPE min_mat(MAT* mat, DIM* dim);
CTYPE min_cmat(CMAT* mat, DIM* dim);

/**** absolute min ****/
DTYPE amin_mat(MAT* mat, DIM* dim);
DTYPE amin_cmat(CMAT* mat, DIM* dim);

/**** accumulated sum ****/
void sum_mat(MAT*src, MAT*des, UINT axis); // des :  1 d1 d2 
void sum_cmat(CMAT*src, CMAT*des, UINT axis); // des : d0 1 d2

/**** return complex type : r + ii ****/
CTYPE CX(DTYPE r, DTYPE i);

```

## [wav](#index)<a name = "wav"></a>
```C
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

/*read wav from file_path and return allocated WAV struct*/
WAV* read_wav(char* file_path);

/*write wav file from WAV struct into file_path */
void write_wav(WAV* wav, char* file_path);

/*return MAT struct with wav's buffer*/
MAT* wav2mat(WAV* wav);

/*return MAT struct with wav_buf*/
MAT* wav_buf2MAT(WAV_BUF* buf);

/*return WAV struct mat as wav_buf with given sample_rate*/
WAV* mat2wav(MAT* mat, UINT sample_rate);

/*free WAV strcut*/
void free_wav(WAV* wav);

/* Display header info of WAV struct */
void print_wav(WAV* wav);
```
## [io](#index)<a name = "io"></a>
```C
/*** READ MATLAB .bin FILE ****/
void read_mat(const char* filename, MAT* mat);
/*
 * Default Binary Complex format of MAtlab is
 * < Real Real Real ... Imag Imag Imag ... >
 *
 * But Data structure of CTYPE is
 * < Real Imag Real Imag ... >
 * 
 * So binary file this function read 
 * must be in form of
 * < Real Imag Real Imag ...>
 *
 * Check 'write_cmat.m' and 'read_cmat.m' in
 * matlab/functions
 * */
void read_cmat(const char* filename, CMAT* mat);

/*** WRTIE MATLAB .bin FILE ****/
void write_mat(const char* filename, MAT* mat);
void write_cmat(const char* filename, CMAT* mat);
```
## [time](#index)<a name = "time"></a>
```C
/* Usage of stopwatch()
 ****************************
 * stopwatch(0);
 *
 *  do something you want to test
 *
 * printf("elapsed time : %lld\n",stopwatch(1));
 ****************************
 *
 * stopwatch() function
 * return long long type of elapsed time between
 * stopwatch(0) and stopwatch(1)
 *
 * */
#if OS_UNIX
void stopwatch(int flag);
#elif OS_WIN
LARGE_INTEGER get_filetime_offset();
int clock_gettime(struct timeval *tv);
void stopwatch(int flag);
#endif

/* return micro sec of currnet time, used for srand()*/
long long get_micro_sec();
```
## [fft](#index)<a name ="fft"></a>

```C

/**** MKL HFFT ****/
/* N = in->d0
 * out->d0 = N/2 + 1
 */
/* example)
 * mkl_handle* my_handle;
 * MAT*A;
 * CMAT*C;
 * A = alloc_mat(1024);
 * C = alloc_cmat(1024/2 + 1);
 * read_mat("some_file",A);
 * my_handle = fft_handle(1024);
 * mkl_hfft(A,C); 
 * free_handle(my_handle);
 * */
/* Note)
 * If you want to parallelize mkl_fft.
 * you need to create multiple handles.
 * use each handle for each mkl_fft.
 * */
mkl_handle* fft_handle(UINT N);
void mkl_hfft(mkl_handle*handle,MAT*in,CMAT*out);
void mkl_hfft_col(mkl_handle*handle,DTYPE*in,CTYPE*out);

/**** MKL HIFFT ****/
/* N : out->d0
 * in ->d0 = N/2 + 1
 * */
mkl_handle* ifft_handle(UINT N);
void mkl_hifft(mkl_handle*handle,CMAT*in,MAT*out);
void mkl_hifft_col(mkl_handle*handle,CTYPE*in,DTYPE*out);

/**** MKL FFT & IFFT   ****/
/* use same handle with hfft.
 * */
/* example)
 * mkl_handle* my_handle;
 * MAT*A;
 * CMAT*C;
 * A = alloc_mat(1024);
 * C = alloc_cmat(1024);
 * read_mat("some_file",A);
 * my_handle = fft_handle(1024);
 * mkl_fft(A,C); 
 * free_handle(my_handle);
 * */

void mkl_fft(mkl_handle*handle,MAT*in,CMAT*out);
void mkl_ifft(mkl_handle*handle,CMAT*in,MAT*out);

void free_handle(mkl_handle*handle);


/* Fast Fourier Transform
 * perform fft on first dimension(d0).
 * d0 must be power of 2
 * Every fft function uses memory pool.
 * Be sure to initialize memory pool by init(<size>);
 * */
void fft(MAT*in,CMAT*out);
/*
 * increment in column for further application.
 * */
void ooura_fft_col(UINT N,DTYPE*in,CTYPE*out);

/* Inverse FFT */
void ifft(CMAT*in, MAT*out);
void ooura_ifft_col(UINT N,CTYPE*in,DTYPE*out);

/* Complex FFT */
void cfft(CMAT*in,MAT*out);
void ooura_cfft_col(UINT N,CTYPE*in,DTYPE*out);

/* Inverse Complex FFT */
void cifft(MAT*in,CMAT*out);
void ooura_cifft_col(UINT N,DTYPE*in,CTYPE*out);

/* Half FFT 
 *    | in    out
 * d0 | N     N/ 2 + 1
 *
 * */
void hfft(MAT*in, CMAT*out);
void ooura_hfft_col(UINT N,DTYPE*in, CTYPE*out);

/* Inverse Half FFT 
 *    | in    out
 * d0 | N     2*(N-1)
 * */
void hifft(CMAT*in, MAT*out);
void ooura_hifft_col(UINT N,CTYPE*in,DTYPE*out);


```

