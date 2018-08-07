## INDEX<a name="index"></a>
1. [matrix](#matrix)
1. [blas_lv1](#blas1)
1. [blas_lv2](#blas2)
1. [blas_lv3](#blas3)
1. [invert](#invert)
1. [math](#math)
1. [wav](#wav)
1. [io](#io)
1. [time](#time)
1. [type](#type)

## [matrix](#index)<a name = "matrix"></a>
```C
/* GENERAL RULE
 *
 * {func} :  DTYPE matrix MAT operation
 * c{func} : {func} with CTYPE matrix CMAT 
 * {func}_inc : {func} with DTYPE array with increment and size
 * c{func}_inc : c{func} with CTYPE array 
 * 
 * + {func}(UINT d0, ...);
 *   this function has overloading by number of arguments
 *   {func}(d0);
 *   {func}(d0,d1);
 *   {func}(d0,d1,d2);
 *   all work
 *
 * + in {func}_inc
 * size : how many elements?
 * increment(inc) : interval of array
 * ex)
 * MAT A(4,3)
 * {func}_inc(UINT size,DTYPE*X,ITER incx)
 * 
 * {func}_inc(12,A->data,1) : for all elements, equal to {func}(A)
 * {func}_inc(4,A->data,1) : for first column
 * {func}_inc(4,&(A->data[4]),1) : for second column
 * {func}_inc(3,A,4) : for first row
 * {func}_inc(3,&(A->data[1]),4) : for second row
 *
 * By adjusting argument, row or column operation is available.
 * */

/*fill every elements of matrix as v*/
void fill(MAT* mat, DTYPE v);
void cfill(CMAT* mat, DTYPE vr, DTYPE vi);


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
/* GENERAL RULE
 * {func} :  DTYPE matrix MAT operation
 * c{func} : {func} with CTYPE matrix CMAT 
 * {func}_inc : {func} with DTYPE array with increment and size
 * c{func}_inc : c{func} with CTYPE array 
 *
 * + If there is {func} about two mat
 * c{func} : {func} with CMAT and MAT
 * u{func} : {func} with CMAT and CMAT
 *
 * + in {func}_inc
 * size : how many elements?
 * increment(inc) : interval of array
 * ex)
 * MAT A(4,3)
 * {func}_inc(UINT size,DTYPE*X,ITER incx)
 * 
 * {func}_inc(12,A->data,1) : for all elements, equal to {func}(A)
 * {func}_inc(4,A->data,1) : for first column
 * {func}_inc(4,&(A->data[4]),1) : for second column
 * {func}_inc(3,A,4) : for first row
 * {func}_inc(3,&(A->data[1]),4) : for second row
 *
 * By adjusting argument, row or column operation is available.
 * */

/* Y = AX + Y */
void axpy(DTYPE alpha, MAT *x, MAT *y);
void axpy_inc(UINT size, DTYPE alpha, DTYPE *X, ITER incx, DTYPE *Y, ITER incy);
void omp_axpy(UINT N, DTYPE alpha, DTYPE *X, UINT INCX, DTYPE *Y, UINT INCY);

/* axpy about complex number. */
void caxpy(CTYPE alpha, CMAT *x, CMAT *y);
void caxpy_inc(UINT size, CTYPE alpha, CTYPE *X, ITER incx, CTYPE *Y, ITER incy);
void omp_caxpy(UINT, CTYPE, CTYPE *, UINT, CTYPE *, UINT);

/* Copy MAT from src to des */
void copy(MAT *src, MAT *des);
void omp_copy(UINT N, DTYPE *src, SINT src_inc, DTYPE *des, SINT des_inc);

/* Copy CMAT from src to des */
void ccopy(CMAT *src, CMAT *des);
void omp_ccopy(UINT N, CTYPE *src, SINT src_inc, CTYPE *des, SINT des_inc);

/* Sum magnitude of the MAT elements */
DTYPE asum(MAT *mat, UINT inc);
DTYPE omp_asum(UINT N, DTYPE *data, UINT inc);

/* Sum magnitude of the MAT elements *
 * (a + bi)'s magnitude = |a| + |b|  */
DTYPE casum(CMAT *mat, UINT inc);
DTYPE omp_casum(UINT N, CTYPE *data, UINT inc);

/* (real vector)-(real vector) dot product. */
DTYPE dot(MAT *src_x, UINT x_increment, MAT *src_y, UINT y_increment);
DTYPE omp_dot(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc);

/* (complex vector)-(real vector) dot product. */
CTYPE cdot(CMAT *src_x, UINT x_increment, MAT *src_y, UINT y_increment);
CTYPE omp_cdot(UINT N, CTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc);

/* (complex vector)-(complex vector) dot product. */
CTYPE udot(CMAT *src_x, UINT x_increment, CMAT *src_y, UINT y_increment);
CTYPE omp_udot(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc);

/* Swaps a real vector with another real vector. */
void swap(MAT *src_x, MAT *src_y);
void swap_inc(MAT *src_x, UINT x_inc, MAT *src_y, UINT y_inc);
void omp_swap(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc);

/* Swaps a complex vector with another complex vector. */
void cswap(CMAT *src_x, CMAT *src_y);
void cswap_inc(CMAT *src_x, UINT x_inc, CMAT *src_y, UINT y_inc);
void omp_cswap(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc);

/* Index of the maximum absolute value element of a real vector */
UINT amax(MAT *src);
UINT amax_inc(MAT *src, UINT inc);
UINT omp_amax(UINT N, DTYPE *src, UINT inc);

/* Index of the maximum absolute value element of a complex vector */
UINT camax(CMAT *src);
UINT camax_inc(CMAT *src, UINT inc);
UINT omp_camax(UINT N, CTYPE *src, UINT inc);

/* Index of the minimum absolute value element of a real vector */
UINT amin(MAT *src);
UINT amin_inc(MAT *src, UINT inc);
UINT omp_amin(UINT N, DTYPE *src, UINT inc);

/* Index of the minimum absolute value element of a complex vector */
UINT camin(CMAT *src);
UINT camin_inc(CMAT *src, UINT inc);
UINT omp_camin(UINT N, CTYPE *src, UINT inc);

/* Compute the absolute value of a complex number */
DTYPE cabs1(CTYPE val);

/* Generate Givens rotation of real points */
void rotg(DTYPE *a, DTYPE *b, DTYPE *c, DTYPE *s);
void omp_rotg(DTYPE *a, DTYPE *b, DTYPE *c, DTYPE *s);

/* Generate Givens rotation of complex points */
void crotg(CTYPE *a, CTYPE *b, DTYPE *c, CTYPE *s);
void omp_crotg(CTYPE *a, CTYPE *b, DTYPE *c, CTYPE *s);

/* Vector 2-norm (Euclidean norm)(Real Vector) */
DTYPE nrm2(MAT *src);
DTYPE nrm2_inc(MAT *src, UINT inc);
DTYPE omp_nrm2(UINT N, DTYPE *data, UINT inc);

/* Vector 2-norm (Euclidean norm)(Complex Vector) */
DTYPE cnrm2(CMAT *src);
DTYPE cnrm2_inc(CMAT *src, UINT inc);
DTYPE omp_cnrm2(UINT N, CTYPE *data, UINT inc);

/* Plane rotation of real points */
void rot(MAT *src_x, MAT *src_y, DTYPE c, DTYPE s);
void rot_inc(MAT *src_x, UINT x_inc, MAT *src_y, UINT y_inc, DTYPE c, DTYPE s);
void omp_rot(UINT N, DTYPE *src_x, UINT x_inc, DTYPE *src_y, UINT y_inc, DTYPE c,
            DTYPE s);

/* Plane rotation of complex points */
void crot(CMAT *src_x, CMAT *src_y, DTYPE c, DTYPE s);
void crot_inc(CMAT *src_x, UINT x_inc, CMAT *src_y, UINT y_inc, DTYPE c,
              DTYPE s);
void omp_crot(UINT N, CTYPE *src_x, UINT x_inc, CTYPE *src_y, UINT y_inc,
             DTYPE c, DTYPE s);

/* (real MAT) * (real number) */
void scal(DTYPE alpha, MAT *mat);
void scal_inc(UINT size, DTYPE alpha, DTYPE *X, UINT incx);
void omp_scal(UINT size, DTYPE alpha, DTYPE *X, UINT incx);

/* (complex MAT) * (real number) */
void cscal(DTYPE alpha, CMAT *mat);
void cscal_inc(UINT size, DTYPE alpha, CTYPE *X, UINT incx);
void omp_cscal(UINT size, DTYPE alpha, CTYPE *X, UINT incx);

/* (complex MAT) * (complex number) */
void uscal(CTYPE alpha, CMAT *mat);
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
void add(DTYPE alpha, MAT *mat);
void add_inc(UINT size, DTYPE alpha, DTYPE *X, UINT incx);

/* (complex MAT) + (real number) */
void cadd(DTYPE alpha, CMAT *mat);
void cadd_inc(UINT size, DTYPE alpha, CTYPE *X, UINT incx);

/* (complex MAT) + (complex number) */
void uadd(CTYPE alpha, CMAT *mat);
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
void gemv(char transA, DTYPE alpha, MAT* A, MAT* X, DTYPE beta, MAT* Y);
void omp_gemv(char transA, UINT m, UINT n, DTYPE alpha, DTYPE* A, UINT lda,
             DTYPE* X, SINT incx, DTYPE beta, DTYPE* Y, SINT incy);

void cgemv(char transA, CTYPE alpha, CMAT* A, CMAT* X, CTYPE beta, CMAT* Y);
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
void gemm(char transA, char transB, DTYPE alpha, MAT* A, MAT* B, DTYPE beta,
          MAT* C);
void omp_gemm(char transA, char transB, UINT m, UINT n, UINT k, DTYPE alpha,
             DTYPE* A, UINT lda, DTYPE* B, UINT ldb, DTYPE beta, DTYPE* C,
             UINT ldc);

void cgemm(char transA, char transB, CTYPE alpha, CMAT* A, CMAT* B, CTYPE beta,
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
/* GENERAL RULE
 * {func} :  DTYPE matrix MAT operation
 * c{func} : {func} with CTYPE matrix CMAT 
 * {func}_inc : {func} with DTYPE array with increment and size
 * c{func}_inc : c{func} with CTYPE array 
 *
 * + in {func}_inc
 * size : how many elements?
 * increment(inc) : interval of array
 * ex)
 * MAT A(4,3)
 * {func}_inc(UINT size,DTYPE*X,ITER incx)
 * 
 * {func}_inc(12,A->data,1) : for all elements, equal to {func}(A)
 * {func}_inc(4,A->data,1) : for first column
 * {func}_inc(4,&(A->data[4]),1) : for second column
 * {func}_inc(3,A,4) : for first row
 * {func}_inc(3,&(A->data[1]),4) : for second row
 *
 * By adjusting argument, row or column operation is available.
 * */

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
 * stopwatch(1);
 ****************************
 * 
 * stopwatch() function
 * print elapsed time between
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


## [type](#index)<a name = "type"></a>
```C
/*
 * ===========================================================
 *           Copyright (c) 2018, __IIPLAB__
 *                All rights reserved.
 * 
 * This Source Code Form is subject to the terms of
 * the Mozilla Public License, v. 2.0. 
 * If a copy of the MPL was not distributed with this file,
 *  You can obtain one at http://mozilla.org/MPL/2.0/.
 * ===========================================================
 */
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

/**** LIBRARY SETTING ****/

#if USE_CUDA
#include "cuda_runtime.h"
#include "device_launch_parameters.h"
#endif

#if OS_WIN
#include <windows.h>
#endif

#if USE_OPEN
#include "cblas.h"
#endif

#if USE_MKL
#include "mkl.h"
#endif

#if USE_CBLAS
#include "lapacke.h"
#endif

#if USE_CUDA
#include "cublas_v2.h"
extern cublasHandle_t handle;
extern UINT max_thread;
extern UINT max_block;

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

/**** MACRO FOR MACRO ****/
#if OS_WIN
#define __func__ __FUNCTION__
#endif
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

// CAST CTYPE POINTER TO CUDA_COMPLEX TYPE POINTER
#if NTYPE == 0
#define CU_CX(x) (cuComplex*)(void*)(x)

#elif NTYPE == 1
#define CU_CX(x) (cuDoubleComplex*)(void*)(x)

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

/****************
**** ASSERT *****
*****************/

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
  unsigned long long int frag_idx;
  unsigned long long int size;
} USED_MEM;

//메모리풀
static void* memory_pool[MAX_MEM_PAGE];
//
static USED_MEM* memory_log[MAX_MEM_PAGE];

//해당 페이지에 몇 덩어리가 할당 되어있나
static unsigned long long int log_cnt[MAX_MEM_PAGE];
static unsigned int pool_cnt;
signed long long int page_alloc_isable(int page_idx,
                                       unsigned long long int require_size);
void* mpalloc(unsigned long long int size);
void mpfree(void* ptr);
void init(UINT mem_pool_size);
void finit();
#endif
```