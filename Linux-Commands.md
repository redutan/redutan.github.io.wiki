# FileSystem

FHF (Filesystem Hierarchy Standard) 표준 파일 시스템

```
/ : 루트 디렉토리
/bin : 기본적인 명령어
/boot : 부트로더 디렉토리
/dev : 시스템 디바이스 (장치파일)
/etc : 각종 설정파일
/home : 사용자의 홈 디렉토리
/lib : 라이브러리 (및 커널모듈)
/media : 외부 저장소 (cdrom, usb 등)
/mnt : 외부 저장소 또는 파일시스템 마운트포인트 /proc : 시스템 설정들의 가상파일시스템 (pseudo-file 시스템)
/root : 루트 사용자의 홈 디렉토리
/sbin : 시스템 (관리자용) 명령어
/tmp : 임시 저장소
/usr : 일반 사용자들 공통파일
/var : 시스템 운용중에 생성되는 임시 데이터 저장소
```

# 쉘 로그인 시 기동 순서

bash인 경우
* `/etc/profile`
  * `/etc/profile.d/*.sh`
  * `/etc/bash.bashrc`
* `~/.profile`
  * `~/.bashrc`
    * `~/.bash_aliases`(if exists)

## 스크립트

```bash
# 스크립트 작성 및 /bin/sh 또는 /bin/bash 를 통해 실행
$ /bin/sh test1.sh
# 실행퍼미션을통한직접실행
$ chmod +x test1.sh 
$ ./test1.sh
# 이때, 해당 쉘 스크립트의 속성을 첫 줄에 정의 (she(#)bang(!) 또는 shabang, hashbang) 
- #!/bin/bash
- #!/usr/bin/perl
- #!/usr/bin/python
#shebang 무시하고 직접 실행
$ bash -m test1.sh
```

## 스크립트 입출력 인자

* `$0`: 스크립트/명령어 이름
* `$#`: 전달된파라미터수
* `$$`: 프로세스번호
* `$?`: 실행결과
* `$1,$2,...`: 입력인자
* `$*`: 입력인자 모두


# Shell Keymap

- `Ctrl + L`: 현재 입력 글자들은 남겨둔 채 'clear' 실행
- `Ctrl + U`: 현재 커서 위치부터 그 줄 처음부분 까지 지우기 
- `Ctrl + D`: 현재 커서에 있는 글자 지우기
- `Alt + B`: 이전 단어로 커서 이동
  - `Esc 누르고 땐 후 바로 B`도 똑같이 작동하는데 맥에서 유용함
- `Alt + F`: 다음 단어로 커서 이동
  - `Esc 누르고 땐 후 바로 B`도 똑같이 작동하는데 맥에서 유용함
- `Ctrl + A`: 줄 맨 앞으로 커서 이동
- `Ctrl + E`: 줄 맨 뒤로 커서 이동
- `Ctrl + F`: 한 칸 앞으로 이동( <- 키 와 동일)
- `Ctrl + B`: 한 칸 뒤로 이동(-> 키 와 동일)
- `Ctrl + K`: 현재 커서 위치로부터 그 줄 끝 부분까지 텍스트 지우기

# Redirection(`> >> 1> 2> &> < <<`)

```bash
# 출력 결과물을 표준 출력(1)에 보내고 에러 출력도 표준 출력과 같은 곳으로 보낸다.
$ ls tmp/* > result.txt 2>&1
# 출력 결과물을 표준 출력(1)과 에러 출력(2) 둘 다 보낸다.
$ ls tmp/* &> result.txt

# 표준 입력으로 부터 end(delim)값이 들어올 때까지 의 입력 결과를 파일로 출력
$ cat << end > hello.txt
```

# Pipeline(`|`)

# nmap

서버 사이에서 ACL을 포트 범위로 검사

* 열려있으면 `open`
* 막혀있으면 `filtered`
* 닫혀있으면 `closed`

```bash
$ nmap -p 1024-65535 10.10.10.10

Starting Nmap ...
Namp scan report for 10.10.10.10
PORT     STATE    SERVICE
1433/tcp filtered ms-sql-s
1521/tcp filtered oracle
...
```