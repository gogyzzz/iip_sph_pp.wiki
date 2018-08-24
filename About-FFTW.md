http://www.fftw.org/   
www.fftw.org/fftw3_doc/index.html#Top 

## Document Note

+ GNU General Public License
+ Optional :  cycle counters, SIMD instructions
+ FFTW is likely to push compilers to their limits -> might be an error in old compiler version
+ single precision build
<details>

```
On a Unix system: configure --enable-float. On a non-Unix system: edit config.h to #define the symbol FFTW_SINGLE
 (for FFTW 3.x). In both cases, you must then recompile FFTW. In FFTW 3, all FFTW identifiers will then begin with
 fftwf_ instead of fftw_.
```
</details>

+ encapsulated the input/output arrays
+ need to initialize - plan - take several seconds
   * FFTW_ESTIMATE : heuristic planer
   * [Using saved plan](http://www.fftw.org/faq/section3.html#savePlans)
+ Authors seem to hate Windows and Visual Studio
+ FFTW uses a variety of FFT algorithms and implementation styles that can be arbitrarily composed to adapt itself to a machine. See Q4.1 `How does FFTW work?'.
+ FFTW uses a code generator to produce highly-optimized routines for computing small transforms.
+ FFTW uses explicit divide-and-conquer to take advantage of the memory hierarchy. 

## Linux Installation

1. download : http://www.fftw.org/download.html
2. tar -xzvf
3. ./configure
4. make <optional flags>
5. sudo make install
6. Link option must be  -lm -lfftw3 (-lm must be front of -lfftw3)

## Windows Installation - Visual Studio

1. download : http://www.fftw.org/install/windows.html
2. unzip
3. run \<Your Visual Studio Folder\>\Common7\Tools\VsDevCmd.bat
4. at location of unziped folder
```
lib /machine:x64 /def:libfftw3-3.def
```
-> 64bit, double-precision

5. libfftw3-3.lib will be generated
6. copy "fftw3.h","libfftw3-3.lib","libfftw3-3.dll" to your project
7. Properties -> C/C++ -> General -> Additional include directories : fftw3.h directory
8. Properties -> Linker -> General -> Additional library directories : libfftw3-3.dll directory
9. Properties -> Linker -> Input -> Additional dependency : libfftw3-3.lib
+ .dll and .lib must be together

10. include "fftw3.h"
11. ERROR : These 3 lines keep making error (Vs2013, VS2017)
```C
FFTW_DEFINE_API(FFTW_MANGLE_DOUBLE, double, fftw_complex)
FFTW_DEFINE_API(FFTW_MANGLE_FLOAT, float, fftwf_complex)
FFTW_DEFINE_API(FFTW_MANGLE_LONG_DOUBLE, long double, fftwl_complex)
```
12. It seems like there is incompatible pre-processor syntax for MSVC
13. Modified working fftw3.h for this libarary DTPYE,CTYPE -  https://github.com/gogyzzz/iip_sph_pp/issues/143 


## Note
```
--enable-openmp: Like --enable-threads, but using OpenMP compiler directives in order to induce parallelism rather than spawning its own threads directly, and installing an ‘fftw3_omp’ library rather than an ‘fftw3_threads’ library (see Multi-threaded FFTW). You can use both --enable-openmp and --enable-threads since they compile/install libraries with different names. By default, the OpenMP routines are not compiled.


```