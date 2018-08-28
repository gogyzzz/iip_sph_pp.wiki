![header](https://user-images.githubusercontent.com/30633906/44706769-a5be3300-aadd-11e8-8a8c-bf592c428258.png)

#### iip_type.h additionally includes
HEADER | CONDITION
---|---
windows.h | OS is Windows
lapacke.h  | USE_CBLAS is ON
cblas.h   |  USE_CLBAS is ON and OS is Linux
mkl.h     | USE_CBLAS is ON and OS is Windows


+ [How to Create Header-Dependency-Graph By Doxygen [Windows]](https://github.com/gogyzzz/iip_sph_pp/wiki/How-to-Create-Header-Dependency-Graph-By-Doxygen-%5BWindows%5D)
