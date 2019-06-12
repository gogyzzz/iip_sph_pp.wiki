Contents
===
- [1. Windows](#1-windows)
  * [Requirements](#requirements)
  * [Step](#step)
  * [Note](#note)
- [2. Linux](#2-linux)
  * [Requirements](#requirements-1)
  * [Step](#step-1)
- [3. Note](#3-note)
  * [Git](#git)
----
# 1. Windows
## Requirements  
* CUDA Toolkit 8.0 or higher
* Visual Studio (2013 recommended)
* CMake
## Step
1. Download / Clone this project.
2. Open CMake GUI.
3. Type your own directories as below.  
![CMake](https://imgur.com/XCZhXsl.png)
4. Click [Configure] button, and select your correct Visual Studio Version(64-bit recommended).
![CMake_Configure](https://imgur.com/YE60tsv.png)
5. Click [Generate] button. If error occurs, check your configurations / requirements again.
![CMake_Generate](https://imgur.com/sXesJ9w.png)
6. Click [Open Project] button, or open the project manually.
7. Check your project's solution platform. If target platform is not x64, set it as x64.
8. In your Solution Explorer, You will see ```ALL_BUILD```,```ZERO_CHECK```,```<your project>```.  
Set your project as Start project, VS doesn't support ```ALL_BUILD```
9. Build!
## Note
* You must install Visual Studio first before install CUDA Toolkit.
* If CMake cannot find CUDA_COMPILER and your build tool isn't set with VS2013, try again with VS2013.
* If VS occurs error that it cannot find cublas.lib, please check again your solution target platform.
* You must generate 3 projects if you want to test for each 3 different CMake configurations.

# 2. Linux
## Requirements  
* CMake
* (Optional)Optional Libraries
## Step
1. Download / Clone this project.
```bash
mkdir build
cd build
cmake .. (with option)
make
```
### option
option | description
---|---
-DUSE_OPENBLAS=ON|Use OpenBLAS, openblas must be installed within PATH
-DUSE_MKL=ON|Use Intel MKL, default linking option is set for x64
-DUSE_OPENMP=ON|Enable OpenMP
+ or Edit CMakeLists.txt directly.

# 3. Note
## Git
If you want to edit this prj, type below command to git bash.
```
git update-index --assume-unchanged CMakeLists.txt
```
This command causes Git Bash to stop tracing the file.