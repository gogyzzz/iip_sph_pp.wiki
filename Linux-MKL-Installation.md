   
## 1. Installation  
At https://software.seek.intel.com/performance-libraries  
Submit and Download file.
```bash
Sudo tar -xzvf <file>  
# run install.sh or install_GUI.sh.
```
## 2. Environment Variables  
Use a script which sets environment variables.    
$ source <mklvars.sh path>/mklvars.sh \<your architecture\>

+ ex)
```bash	
$ source /opt/intel/compilers_and_libraries_2018/linux/mkl/bin/mklvars.sh intel64
```
	
### \<arch\>   
+ 32bit -> ia32
+ 64bit -> intel64  

exported environment variables by mklvars.sh is not permenant.  
To set that automatically, append 
```bash	
$ source <mklvars.sh path>/mklvars.sh <your architecture>
```
to your
~/.bashrc(when open a terminal) or  
 ~/.profile(when you are logined)
	  
## 3. Compile(Optional)
CMAKE of this library is set MKL flags for 
```CMAKE
 # == Options ==
 # Intel(R) MKL 2018.0
 # Linux
 # None
 # GNU C/C++
 # Intel(R) 64
 # Dynamic
 # 32-bit integer 
 # OpenMP threading
 # Intel(R) (libmop5)

```

If you want to use different setting. modify  
section 7. Defines and Libraries of CMakeLists.txt.  
See.  
[Build Advisor](https://software.intel.com/en-us/articles/intel-mkl-link-line-advisor/)    
For your option.  
ex )
+ link line  
-Wl,--start-group ${MKLROOT}/lib/intel64/libmkl_intel_ilp64.a ${MKLROOT}/lib/intel64/libmkl_sequential.a ${MKLROOT}/lib/intel64/libmkl_core.a -Wl,--end-group -lpthread -lm -ldl
+ compile option  
-DMKL_ILP64 -m64 -I${MKLROOT}/include

+ gcc command
```bash 
gcc  -DMKL_ILP64 -m64 -I${MKLROOT}/include  mkl-lab-solution.o  -Wl,--start-    group ${MKLROOT}/lib/intel64/libmkl_intel_ilp64.a ${MKLROOT}/lib/intel64/lib    mkl_sequential.a ${MKLROOT}/lib/intel64/libmkl_core.a -Wl,--end-group -lpthread -lm -ldl  -lm
```  

Order of flags are important. If order is wrong, it may not be compiled.   
[Guide](https://software.intel.com/en-us/articles/intel-math-kernel-library-intel-mkl-2018-getting-started)  
## 4. Usage  
	
```C
#include "mkl.h"
```  