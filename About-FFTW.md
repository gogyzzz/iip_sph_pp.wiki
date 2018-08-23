http://www.fftw.org/   

## Document Note

+ GNU General Public License
+ Optional :  cycle counters, SIMD instructions
+ FFTW is likely to push compilers to their limits -> might be an error in old compiler version
+ single precision build
<details>
```
On a Unix system: configure --enable-float. On a non-Unix system: edit config.h to #define the symbol FFTW_SINGLE (for FFTW 3.x). In both cases, you must then recompile FFTW. In FFTW 3, all FFTW identifiers will then begin with fftwf_ instead of fftw_.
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

## Installation in Linux

1. download : http://www.fftw.org/download.html
2. tar -xzvf
3. ./configure
4. make <optional flags>
5. sudo make install

## Note
```
--enable-openmp: Like --enable-threads, but using OpenMP compiler directives in order to induce parallelism rather than spawning its own threads directly, and installing an ‘fftw3_omp’ library rather than an ‘fftw3_threads’ library (see Multi-threaded FFTW). You can use both --enable-openmp and --enable-threads since they compile/install libraries with different names. By default, the OpenMP routines are not compiled.


```