# Circuit Breaker(회로차단기)

* [Release It](https://wikibook.co.kr/release-it/) 에서 처음 소개된 패턴
* 원격 서비스 호출 시 서비스 장애가 전파되는 것을 방지하는 패턴
* Cloud, MSA 환경에서 필수 패턴 중 하나


![circuit breaker](https://files.readme.io/39cdd54-state_machine.jpg)

* Close: 회로차단기가 닫혀 있으니까 통신이 잘되는 상태.
* Open: 연결하는 서버의 통신이 계속 실패하니 아예 통신을 시도하지 않고 바로 실패(or Fallback)하는 상태. fail-fast
* Half-Open: 통신이 가능한지 시도해 보는 상태. Open 상태에서 주기적으로 Half-Open 상태로 바뀜. 여기에서 통신이 성공 상태로 판단되면 Close 상태로 바뀜.

## Spring Cloud Circuit Breaker

[spring-cloud-circuitbreaker](https://spring.io/projects/spring-cloud-circuitbreaker/)

현재는 [resilience4j](https://github.com/resilience4j/resilience4j) 구현체를 가장 많이 사용하고 있음 
* https://resilience4j.readme.io/docs/circuitbreaker

좋은 읽을거리
* https://velog.io/@akfls221/resilience4j-%EB%A1%9C-%EC%95%8C%EC%95%84%EB%B3%B4%EB%8A%94-%EC%84%9C%ED%82%B7%EB%B8%8C%EB%A0%88%EC%9D%B4%EC%BB%A4%ED%8C%A8%ED%84%B4CircuitBreaker

```kts
implementation("org.springframework.cloud:spring-cloud-starter-circuitbreaker-resilience4j")
```





