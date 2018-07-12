Registration  
https://software.seek.intel.com/performance-libraries

Download  
https://software.intel.com/en-us/mkl

# Intel MKL 설치 및 사용

## 가입
![alt text](https://github.com/kooBH/OpenAudioLibraryStudy/blob/master/manuals/mkl_0.PNG)

가입을 해야 사용이 가능하다 

## 설치
![alt text](https://github.com/kooBH/OpenAudioLibraryStudy/blob/master/manuals/mkl_1.PNG)  
사용하는 PC의 OS를[WINDOWS] 선택하고 **Intel Math Kernel Library** 를 다운로드한다

![alt text](https://github.com/kooBH/OpenAudioLibraryStudy/blob/master/manuals/mkl_3.PNG)  
지원하는 Visual Studio  

## 사용
![alt text](https://github.com/kooBH/OpenAudioLibraryStudy/blob/master/manuals/mkl_4.PNG)
프로젝트 속성 -> 구성속성 에 Intel performance library 가 추가 되었다 

Intel Math Kernel Library 
+ USE Intel MKL  
Sequential 을 체크하면 사용이 가능하다. 


Option | Discription
---|---
-mkl or -mkl=parallel | to link with a certain Intel MKL threading layer depending on the threading option provided: <br>For -qopenmp the OpenMP threading layer for Intel compilers <br>For -tbb the Intel® Threading Building Blocks (Intel® TBB) hreading layer
-mkl=sequential | to link with sequential version of Intel MKL.
-mkl=cluster | to link with Intel MKL cluster components (sequential) that use Intel MPI.






