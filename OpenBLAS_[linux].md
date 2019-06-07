# Installation

```bash
$ git clone https://github.com/xianyi/OpenBLAS.git
$ cd OpenBLAS
# (Basically OpenBLAS uses openMP, but default thread number is set by 4, If you have different number of core
# You need to adjust it)
# (기본적으로 OPENMP를 사용하지만, 쓰레드수의 기본값을 4로 해두었기 때문에, 다르다면 조정해야한다)
$ export OMP_NUM_THREADS= 8
$ make USE_OPENMP=1          
$ sudo make PREFIX=/usr/ install 
# ( Install generated library files on location set by PREFIX= )
#( 생성된 라이브러리 파일을 PREFIX= 로 지정된 위치의 lib 폴더에 설치)
```
At OpenBLAS folder, libopenblas.a libopenblas.so + libarary files with cpu name are generated.  
OpenBLAS 폴더에 libopenblas.a libopenblas.so + cpu이름이 붙은 라이브러리파일 들이 생성된다.

If you want to install in perfered location, install and export the location to PATH.  
원하는 위치에 설치하고 싶다면, 설치후 해당 경로를 PATH에 export 해야합니다 

### Note
github에서 바로 받는건 develop 버전을 받기 때문에 ```make```시 에러가 발생한다면  
http://www.openblas.net/ 에서 받아서 사용하십시오. 


