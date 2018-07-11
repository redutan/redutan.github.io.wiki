# nmap

서버 사이에서 ACL을 포트 범위로 검사

* 열려있으면 `open`
* 막혀있으면 `filtered`
* 닫혀있으면 `closed`

```bash
$ nmap -p 1024-65535 10.10.10.10
```