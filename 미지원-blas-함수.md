# BLAS Level 1 Routines and Functions
* cblas_?sdot

```
float cblas_sdsdot (const MKL_INT n, const float sb, const float *sx, const MKL_INT incx, const float *sy, const MKL_INT incy);
double cblas_dsdot (const MKL_INT n, const float *sx, const MKL_INT incx, const float *sy, const MKL_INT incy);
```
[Reference (Intel® Math Kernel Library)](https://software.intel.com/en-us/mkl-developer-reference-c-cblas-sdot#7EAA9448-1EF0-404D-B8FB-C233A6B0142F)  
  `cblas_sdsdot()`은 `dot()`과 +연산을 이용해 직접 값을 얻을 수 있으며, `cblas_dsdot()`은 input은 float, output은 double로 현재 구조상 이용이 불가능한 형태이므로 제외되었습니다.

# Else
* func_name
```
function prototype
```
[Reference](미지원_blas_함수)  
  reason(if possible)