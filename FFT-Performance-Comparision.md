### Unit is micro second

N | Numerical recipes | Ooura 
---|---|---
4|29|**5**
8|34|**7**
16|27|**14**
32|15|**7**
64|26|**13**
128|37|**14**
256|36|**19**
512|45|**19**
1024|84|**34**
2048|141|**62**
4096|380|**118**
8192|842|**230**

+ Ooura's fft is faster and even **FREE** !!
+ Numerical is slower and not free..

### Windows - Intel i5-4690 CPU @3.50GHZ 

+ HFFT
+ Average of 500 operation
+ FFTW requires planning 

N | Ooura | Plan | EXEC 
---|---|---|---
65536|1659|1230616|220
32768|754|682471|94
16384|360|385930|40
8192|162|239415|16
4096|77|160524|7
2048|35|116109|3
1024|16|87190|1
512|8|59170|0.72
256|4|39892|0.41
128|1.7|18661|0.22
64|0.88|7993|0.21
32|0.438|3143|0.126

+ If you need to do FFT for same size of Array many times. FFTW3 is best

