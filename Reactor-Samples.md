# N개 조회 후 조합

`Flux<Model>` 에서 각 `Model`에 대한 추가속성을 조회(api)해서 `Flux<CompositeModel>`로 변환 후 반환

# 다양한 모델을 조회 후 조합

뉴스, 포스트, 큐레이터 등 메인화면에 노출되는 여러가지 API를 한 번에 호출해서 조합

# Retry

푸시메시지를 발송한 후 푸시메시지가 정상적으로 발송되었는지 확인
만약 푸시가 정상적으로 발송되지 않았으면 푸시실패 발행

```java
    Long messageId = messageIdGetter.getMessageId();
    PushMessageResponse response =
            Mono.just(messageId)
                .map(this::getMessageByApi)
                .retryWhen(
                        Retry.anyOf(WaitingException.class)
                             .fixedBackoff(Duration.ofMillis(gapMillis))
                             .retryMax(retryMax)
                             .doOnRetry(this::logRetry))
                .doOnError(this::logError)
                .onErrorReturn(PushMessageResponse.EMPTY)
                .blockOptional()
                .orElse(PushMessageResponse.EMPTY);

    if (FAIL == response.getStatus()) {
        pushFailNotificator.send(new ContactMessagePushFail(message));
    }
```
