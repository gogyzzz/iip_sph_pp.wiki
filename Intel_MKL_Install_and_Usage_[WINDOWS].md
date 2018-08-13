Registration  
https://software.seek.intel.com/performance-libraries

Download  
https://software.intel.com/en-us/mkl

# Intel MKL Install and Usage

## Registration  
![alt text](https://github.com/kooBH/OpenAudioLibraryStudy/blob/master/manuals/mkl_0.PNG)

Since license of MKL applys on User, you need to register.  
MKL의 라이센스는 유저별로 적용되기 때문에, 등록해야한다  

## Installation
![alt text](https://github.com/kooBH/OpenAudioLibraryStudy/blob/master/manuals/mkl_1.PNG) 
Choose Opreation System you are using on your PC, [WINDOWS]   
Download **Intel Math Kernel Library**   
자신의 PC에 맞는 운영체제를 선택한뒤  **Intel Math Kernel Library**   를 다운로드 한다    

![alt text](https://github.com/kooBH/OpenAudioLibraryStudy/blob/master/manuals/mkl_3.PNG)    
Supported Visual Studio versions      
지원되는 Visaul Studio 버전들  

## 사용
![alt text](https://github.com/kooBH/OpenAudioLibraryStudy/blob/master/manuals/mkl_4.PNG)  
Prject Property -> Component Property, Intel performance libary is added.  
프로젝트 속성 -> 구성속성 에 Intel performance library 가 추가 되었다   

Intel Math Kernel Library 
+ USE Intel MKL  
Check Sequential to Use. See below table for further options.  
Sequential 을 체크하면 사용이 가능하다. 아래의 표에 추가적인 옵션에 대한 설명이 있다  


Option | Discription
---|---
-mkl or -mkl=parallel | to link with a certain Intel MKL threading layer depending on the threading option provided: <br>For -qopenmp the OpenMP threading layer for Intel compilers <br>For -tbb the Intel® Threading Building Blocks (Intel® TBB) hreading layer
-mkl=sequential | to link with sequential version of Intel MKL.
-mkl=cluster | to link with Intel MKL cluster components (sequential) that use Intel MPI.






