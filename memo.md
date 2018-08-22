### 로컬파일 강제로 덮어 씌우기

```
git fetch --all
git reset --hard origin/master
git pull origin master
```

#### 파일에서 찾아 바꾸기
```
sed -i 's/<from>/<to>/g' <file>
```

#### 수정한 파일 되돌리기

```
git checkout --<file>
```

#### 특정 라인만 출력

```bash
sed -n '0,100p' <filename>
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
