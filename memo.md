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

#### 특정 라인만 출력

```bash
sed -n '0,100p' <filename>
```

### 복소수 매크로 

```C
// Y*=X
#define cmul(Y,X,T)\
         T = Y.re\
	 Y.re = Y.re*X.re - Y.im*X.im;\
	 Y.im = T*X.im + Y.im*X.re;\

// Y+=X
#define cadd(Y,X)\
		Y.re = Y.re+X.re;\
		Y.im = Y.im+X.im; 
// Y+=A*B
#define cadd_mul(Y,A,B)\
		Y.re += A.re*B.re - A.im*B.im;\
                Y.im += A.re*B.im + A.im*B.re;
```

### tmux vim system_clipboard

vim --version ==> check +xterm_clipboard  
if not sudo apt-get install vim-gnome  
.vimrc
```
set clipboard=unnamedplus
```
install xclip  
.tmux.conf
```
bind -t vi-copy y copy-pipe "xclip -sel clip -i"
```
