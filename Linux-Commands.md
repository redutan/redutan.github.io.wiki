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