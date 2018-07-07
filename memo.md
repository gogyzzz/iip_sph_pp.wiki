### 로컬파일 강제로 덮어 씌우기

```
git fetch --all
git reset --hard origin/master
git pull origin master
```

#### 수정한 파일 되돌리기

```
git checkout --<file>
```

시스템 변수
```
O:\CUDA\bin;O:\CUDA\libnvvp;C:\Program Files\Microsoft MPI\Bin\;C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.5\bin;C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v7.5\libnvvp;C:\ProgramData\Oracle\Java\javapath;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Program Files (x86)\NVIDIA Corporation\PhysX\Common;C:\Program Files\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files\Git\cmd;;C:\TDM-GCC-64\bin;C:\Program Files (x86)\Microsoft SDKs\TypeScript\1.0\;C:\Program Files\Microsoft SQL Server\120\Tools\Binn\;C:\Program Files (x86)\GtkSharp\2.12\bin;C:\CertiPro\sdk\bin;O:\ProgramData\Anaconda3;O:\ProgramData\Anaconda3\Scripts;C:\Program Files\dotnet\;C:\Program Files\Microsoft SQL Server\130\Tools\Binn\;O:\Libraries\ffmpeg\bin\ffprobe.exe;O:\Libraries\ffmpeg\bin\ffplay.exe;O:\Libraries\ffmpeg\bin\ffmpeg.exe;;O:\Program Files (x86)\CMake\bin
```
->
```
O:\CUDA\bin;O:\CUDA\libnvvp;C:\Program Files\Microsoft MPI\Bin\;C:\Program Files (x86)\Common Files\Oracle\Java\javapath;C:\ProgramData\Oracle\Java\javapath;C:\Windows\system32;C:\Windows;C:\Windows\System32\Wbem;C:\Windows\System32\WindowsPowerShell\v1.0\;C:\Program Files (x86)\NVIDIA Corporation\PhysX\Common;C:\Program Files\Microsoft SQL Server\110\Tools\Binn\;C:\Program Files\Git\cmd;;C:\TDM-GCC-64\bin;C:\Program Files (x86)\Microsoft SDKs\TypeScript\1.0\;C:\Program Files\Microsoft SQL Server\120\Tools\Binn\;C:\Program Files (x86)\GtkSharp\2.12\bin;C:\CertiPro\sdk\bin;O:\ProgramData\Anaconda3;O:\ProgramData\Anaconda3\Scripts;C:\Program Files\dotnet\;C:\Program Files\Microsoft SQL Server\130\Tools\Binn\;O:\Libraries\ffmpeg\bin\ffprobe.exe;O:\Libraries\ffmpeg\bin\ffplay.exe;O:\Libraries\ffmpeg\bin\ffmpeg.exe;;O:\Program Files (x86)\CMake\bin
```

사용자변수
```
C:\cocos2d-x-3.10\templates;C:\cocos2d-x-3.10\tools\cocos2d-console\bin;C:\Program Files\Bandizip\7z;C:\Program Files\Microsoft VS Code\bin;%ffmpeg%;
```

