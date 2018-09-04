## 스카우터 web-api 활성화

*scouter.conf*
```bash
# web-api
net_http_server_enabled=true
net_http_api_enabled=true
net_http_port=6180
```

## 스카우터 페이퍼 설치

```bash
mkdir -p ~/tmp
cd ~/tmp

wget https://github.com/mindplates/scouter-paper/releases/download/1.9.253/scouter-paper-v1.9.253.zip
unzip -d ./scouter-paper ./scouter-paper-v1.9.253.zip

# 스카우터 자체 http 서버(jetty)로 이전
cp -rf ./scouter-paper/* ~/apps/scouter/server/extweb
```
> 스카우터 재시작 필요

http://{domain or ip}:11801/extweb/index.html 으로 접속

* 적절하게 setting 값을 변경 후 기동

## References
* http://gunsdevlog.blogspot.com/2018/04/scouter-web-ui-paper.html
* https://github.com/scouter-project/scouter/blob/master/scouter.document/tech/Web-API-Guide_kr.md