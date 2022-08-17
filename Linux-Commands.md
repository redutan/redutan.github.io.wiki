# 쉘 로그인 시 기동 순서

bash인 경우
* `/etc/profile`
  * `/etc/profile.d/*.sh`
  * `/etc/bash.bashrc`
* `~/.profile`
  * `~/.bashrc`
    * `~/.bash_aliases`(if exists)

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