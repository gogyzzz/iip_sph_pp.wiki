# IIP speech preprocessing

C library for speech preprocessing.

## Target Platform
* Ubuntu 16.04 x64 (or higher)
* Windows 10 x64
* Mac high sierra 10.13.5
* 임베디드 보드(라즈베리 파이나 zynx 보드 등)

## Requirement
* cmake 3.6 or higher  
* (OPTION) OpenBLAS  
* (OPTION) IntelMKL  
* (OPTION) OpenMP  

## 개발순서

1. matrix, matrix operation, I/O
1. BLAS
1. Exception handling
1. Optimization
1. Basic signal processing 
1. Speech preprocessing

## Installation
[설치 가이드](https://github.com/gogyzzz/iip_sph_pp/wiki/Install_Guide) 참조.

## Example
[Code Example](https://github.com/gogyzzz/iip_sph_pp/wiki/Examples) 참조.

## 참고
* [Intel MKL Reference](https://software.intel.com/en-us/mkl-developer-reference-c-overview)
* [Netlib.org](http://www.netlib.org/)
* [Discussion with SY](https://docs.google.com/document/d/1rCuWjxcCX7lz-VraY0BthAHz8QdSYxDVFVWy7HIMcDo/edit)
* [Open audio library study document](https://github.com/kooBH/OpenAudioLibraryStudy)

## LICENSE
> AWESOME TEXT