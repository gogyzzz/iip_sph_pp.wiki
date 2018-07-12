## 목적

음성 전처리 알고리즘을 각종 환경에 대응 가능하도록 하나의 코드로 작성할 수 있는 라이브러리 개발

## 타겟 환경

- ubuntu linux 16.04(x64, CUDA 9.0)
- windows 10 (x64, CUDA 8.0)
- mac high sierra 10.13.5(no CUDA supported)
- 임베디드 보드(라즈베리 파이나 zynx 보드 등)

## 개발순서

1. matrix, matrix operation, I/O
1. BLAS
1. Exception handling
1. Optimization
1. Basic signal processing 
1. Speech preprocessing

## 시작하기
- [설치가이드](Install_Guide)
- [Windows MKL 설치](Intel_MKL_설치_및_사용_[WINDOWS])
- [OpenBLAS](OpenBLAS_[linux])

## Reference
- [미지원 함수 목록](미지원_blas_함수)
- [잠재적인 오차](오차)