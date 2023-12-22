# Circuit Breaker(회로차단기)

* Release It 에서 처음 소개된 패턴
* 원격 서비스 호출 시 서비스 장애가 전파되는 것을 방지하는 패턴
* Cloud, MSA 환경에서 필수 패턴 중 하나(네트워크-IO는 신뢰할 수 없는 부수효과 유발자다)


![circuit breaker](https://files.readme.io/39cdd54-state_machine.jpg)

* Close: 회로차단기가 닫혀 있으니까 통신이 잘되는 상태
* Open: 어짜피 통신은 계속 실패하니 회로 차단기를 열어서 통신이 그냥 실패하게 한다(일종의 fail fast)
* Half-Open: 통신이 가능한지 시도해 보는 상태

