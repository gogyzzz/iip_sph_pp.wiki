### Below functions require initialization of memory pool
```C
init(<size of initial memory pool>);
```
### And to free memory pool
```C
finit();
```


### List of functions with memory pool

```C
void transpose  (MAT* mat);
void ctranspose  (CMAT* mat);

void repmat(MAT* mat, DIM* dim);
void crepmat(CMAT* mat, DIM* dim);

void shiftdim(MAT* mat, SINT n);
void cshiftdim(CMAT* mat, SINT n);

void permute(MAT* mat, UINT seq);
void cpermute(CMAT* mat, UINT seq);

void hermit(CMAT* mat);

//2~6 size of invert & det don't use memory pool
void invert_nbyn(DTYPE* X, DTYPE* Y, UINT n);
void cinvert_nbyn(CTYPE* X, CTYPE* Y, UINT n);

DTYPE det_nbyn(MAT* mat);
CTYPE cdet_nbyn(CMAT* mat);

void fft(MAT*in,CMAT*out);
void ifft(CMAT*in, MAT*out);
void cfft(CMAT*in,MAT*out);
void cifft(MAT*in,CMAT*out);
void hfft(MAT*in, CMAT*out);
void hifft(CMAT*in, MAT*out);

```