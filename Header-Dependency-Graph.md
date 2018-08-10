![header](https://user-images.githubusercontent.com/39723411/43941599-b92cf3f4-9caf-11e8-90ee-9da14ef22c58.PNG)

#### iip_type.h includes
HEADER | CONDITION
---|---
windows.h | OS is Windows
lapacke.h  | USE_CBLAS is ON
cblas.h   | : USE_CLBAS is ON and OS is Linux
mkl.h     | USE_CBLAS is ON and OS is Windows

