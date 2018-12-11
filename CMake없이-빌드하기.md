### 경로

기본적으로 .c 파일들은 source 폴더에
.h 파일들은 header파일에 있다.
하지만 CMake가 프로젝트 설정에서 디렉토리 경로에 source폴더와 header폴더를 추가했기 때문에
각각의 .c와 .h 파일들은 폴더를 고려하지 않고 include되어있다.
따라서 CMake없이 빌드하기 위해선 
+ 프로젝트의 설정에 디렉토리를 추가하거나
+ 또는 소스파일과 헤더파일들은 다 같이 두면된다. 

### 전처리 분기용 값

아래의 코드에 있는 매크로변수들로 분기하여 조건에 맞게 컴파일한다.
CMake에서 설정해주는 옵션이지만 CMake를 사용하지 않으려면  
+ 아래의 전처리 구문들을 iip_type.h(라이브러리의 최상위 헤더파일) 의 맨 위에
옵션에 따라 수정하여 추가해주면 된다. 

<details><summary> without_cmake.h </summary>

```C
/*************************************
 * Header for building without CMAKE *
 *************************************/

/* You have to
 * 1. set defines.
 * 2. add header folder to project path
 *    or keep all sources and headers together.
 * 3. link libraries you use manually.
 * */

/**** Defines ****/
/* set 1 for your OS
 * MAC is considered as UNIX
 */
#define OS_UNIX   0
#define OS_WIN    0

/* set 1 if you use BLAS
 * */
#define USE_CBLAS 0

/* set 1 for your BLAS
 * */
#define USE_OPEN  0
#define USE_MKL   0

```

</details>

### 추가
사용할 코드에
```
#include "mother.h"
```
만 추가하면 끝