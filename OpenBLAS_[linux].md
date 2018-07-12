# Installation

```bash
$ git clone https://github.com/xianyi/OpenBLAS.git
$ cd OpenBLAS
# (기본적으로 OPENMP를 사용하지만, 코어수의 기본값을 4로 해두었기 때문에, 다르다면 조정해야한다)
$ export OMP_NUM_THREADS= 8  (PC의 코어수)
$ make USE_OPENMP=1          
$ sudo make PREFIX=/usr/ install ((옵션)생성된 라이브러리 파일을 PREFIX= 로 지정된 위치의 lib 폴더에 설치)
```

OpenBLAS 폴더에 libopenblas.a libopenblas.so + cpu이름이 붙은 라이브러리파일 들이 생성된다

# Usage

동적으로 링크한다면 /usr/lib에 설치했다면 링크옵션으로 -lopenblas 를 주면된다    
정적으로 빌드할 것이면 libopenblas.a를 사용하면 된다  
