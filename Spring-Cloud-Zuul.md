# Zuul

* 넷플릭스에서 만든 API Gateway
* https://github.com/Netflix/zuul

> Zuul is a gateway service that provides dynamic routing, monitoring, resiliency, security, and more.

# Zull을 선택한 이유?
* 넷플릭스에서 만듬
* java로 되어 있기 때문에 proxy 기능을 사용하면서도 ViewTemplate(ex:FreeMarker)를 이용해서 페이지를 직접 서비스할 수도 있다.
* spring-boot starter이 기본 제공되어서 application.yml에 설정을 통합할 수 있다.

# Zuul in Netflix’s Cloud Architecture

![Zuul in Netflix’s Cloud Architecture](https://cdn-images-1.medium.com/max/2000/1*Cv4CCYNTlGnIkQ4VkP4pHg.png)

# Zuul Filters

![Zuul Filters Lifecycle](https://camo.githubusercontent.com/4eb7754152028cdebd5c09d1c6f5acc7683f0094/687474703a2f2f6e6574666c69782e6769746875622e696f2f7a75756c2f696d616765732f7a75756c2d726571756573742d6c6966656379636c652e706e67)

# Dependencies

`build.gradle`
```groovy
compile('org.springframework.cloud:spring-cloud-starter-zuul') {
    exclude group: 'com.google.code.findbugs', module: 'annotations'
    exclude group: 'com.google.code.findbugs', module: 'jsr305'
}
```

# Configuration

`ZuulConfiguration.java`
```java
```