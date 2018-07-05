## 목적

각종 환경에 대응 가능한 음성 전처리 알고리즘을 하나의 코드로 작성할 수 있는 라이브러리 개발

각종 환경이란 다음을 의미함.

- 리눅스, 윈도우, MAC, 임베디드 보드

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

### 로컬파일 강제로 덮어 씌우기

```
git fetch --all
git reset --hard origin/master
git pull origin master
```