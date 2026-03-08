## 1. 배경
### 1.1 모놀리식 아키텍처와 마이크로서비스 아키텍처 트랜잭션 차이
* **모놀리식 아키텍처**: 
    * 단일 DB를 사용하기 때문에 ACID 트랜잭션을 직접적으로 활용할 수 있다.
    * 비즈니스 로직 처리 중 예외가 발생하면 `Rollback` 명령어 한 번으로 모든 변경사항을 물리적으로 취소하고 데이터 일관성을 회복한다.
* **마이크로 서비스**:
    * 각 서비스는 독립적인 DB를 가진다. 단일 `Rollback`으로 여러 서비스의 DB 상태를 한 번에 되돌리는 것이 물리적으로 불가능하다.

### 1.2 분산 환경에서 발생하는 문제
* **데이터 원자성 파괴**: 앞 단의 서비스에서 로직이 성공하여 메시지를 전송했을 때 뒷 단의 서비스에서 실패할 수 있다. 이 때, 시스템 전체로 봤을 때 '성공'과 '실패'가 공존하는 데이터 불일치 상태가 발생한다.
* **

## 2. 문제 정의
### 2.1 데이터 불일치 시나리오

* **1단계**: 매칭 확인서 생성 (Match 서비스)
    * 사용자가 `계약서 확인` 버튼을 누르면 Match 서비스에서 즉시 매칭 확인서 생성하고 자신의 DB에 저장
    * 이 때 생성된 확인서는 결제가 완료되어야만 다음 단계로 넘어갈 수 있다.
* **2단계**: 결제 요청 신호 전송
    * 매칭 확인서가 만들어지면, 결제(Payment) 서비스로 이벤트 메시지 전송
* **3단계**: 결제 실패(Payment 서비스)
    * 결제 서비스가 메시지를 받았으나, 사용자의 잔고가 부족하여 결제에 실패하고 그대로 로직 종료
    * 실패했다는 사실을 Match 서비스에게 알리지 않는다면, 결제 서비스 내에서만 상황이 끝난 것이다.
* **4단계**: 버려진 매칭 확인서
    * 결제가 실패했음에도 매칭 확인서는 계속 남아있음

## 3. 해결 방법
### 3.1 2단계 커밋(2PC: Two-Phase Commit)
* **동작 원리**: 중앙 조정자가 모든 서비스에 `Prepare` 요청을 보내고, 모든 서비스로부터 OK 사인을 최종적으로 `Commit` 명령을 내린다. 하나라도 실패하면 `Rollback`한다.
* **장점**: 
    * 강한 일관성 보장: 모든 서비스가 동시에 성공하거나 실패함을 완벽히 보장
    * 데이터베이스 수준에서 지원하는 경우 어플리케이션 레벨의 복잡한 보상 로직이 필요 없다.
* **단점**: 
    * 성능 저하: 모든 서비스의 응답이 올 때까지 리소스를 잠그는(Blocking) 특성 때문에 대기 시간이 길어지고 처리량이 낮아진다.
    * 장애 위험성: 중앙 조정자에 문제가 생기면 단일 장애 지점(SPOF) 문제가 발생한다.

### 3.2 Saga 패턴
* **동작 원리**: 각 서비스가 로컬 트랜잭션을 수행하고, 실패 시 보상 이벤트를 발행한다.
* 2가지 종류
    * 코레오그래피: 중앙 통제자 없이 서비스들이 서로 이벤트를 주고 받으며 알아서 반응하는 방식
        * **장점**:
            * **낮은 결합도**: 서비스들이 서로의 존재를 깊게 알 필요가 없어 추가/삭제가 자유롭고 확장이 용이하다.
            * **단순한 구조**: 별도의 중앙 관리 시스템을 구축할 필요가 없어 초기 도입이 빠르다.
        * **단점**:
            * **비즈니스 흐름 파악의 어려움**: 서비스가 늘어날수록 어떤 이벤트가 어디로 흘러가는지 전체 지도를 파악하기 힘들다.
            * **테스트 복잡성**: 여러 서비스 간의 이벤트 연쇄 반응을 시뮬레이션하고 테스트하기가 까다롭다.

    * 오케스트레이션: 중앙의 오케스트레이션가 각 서비스에게 무엇을 해야 할 지 순차적으로 지시하고, 실패 시 보상 트랜잭션 실행도 명령
        * **장점**:
            * **흐름의 가시성**: 중앙 관리자가 모든 상태를 추적하므로 복잡한 비즈니스 로직을 한눈에 파악하고 관리하기 쉽다.
            * **순환 의존성 방지**: 오케스트레이터가 순서를 제어하므로 서비스 간 서로를 호출하는 꼬임 현상을 방지할 수 있다.
        * **단점**:
            * **중앙 집중화**: 오케스트레이터 자체에 너무 많은 비즈니스 로직이 몰려 '뚱뚱한 서비스'가 될 위험이 있다.
            * **인프라 비용**: 중앙 관리 인프라를 별도로 구축하고 유지보수해야 하는 부담이 있다.

=> 분산 트랜잭션 구현을 위해 Saga 패턴의 코레오그래피(Choreography) 방식을 선택!!

이유:  
* **높은 가용성과 성능 최적화**: 2PC 방식은 모든 서비스가 응답할 때까지 대기를 해야 하기 때문에, 성능 저하를 일으킨다.
* **개발 공수**: 오케스트레이션 방식은 중앙 관리자라는 별도의 시스템을 설계하고 구축해야하는 공수가 추가된다.

## 4. 실전 구현
### 4.1 아키텍처 개요

* **1단계**: 매칭 확인서 생성 (Match 서비스)
    * 사용자가 계약서 확인 버튼을 클릭하면 Match 서비스는 즉시 매칭 확인서를 생성하고 DB에 저장합니다. (상태: 결제 대기)
* **2단계**: 비동기 결제 요청 발행
     * 매칭 서비스는 결제에 필요한 정보를 담은 AgreementConfirmedEvent를 SNS/SQS를 통해 Payment 서비스로 전송합니다. 이때 Match 서비스는 응답을 기다리지 않고 즉시 제어권을 반환합니다.
* **3단계**: 결제 처리 및 비즈니스 예외 발생 (Payment 서비스)
     * Payment 서비스는 이벤트를 수신하여 사용자의 잔고를 확인합니다. 만약 '잔고 부족'이 발생하면 결제 로직을 중단하고 **PaymentFailedEvent (보상 신호)** 를 발행합니다.
* **4단계**: 보상 이벤트 수신 및 논리적 롤백 (Match 서비스)
     * Match 서비스는 결제 실패 이벤트를 비동기로 수신합니다. 수신 즉시 CancelAgreementUseCase를 실행하여, 이미 DB에 저장되어 있던 매칭 확인서의 상태를 **CANCELED (취소)** 로 변경합니다.
* **5단계**: 데이터 정합성 완성 (최종적 일관성)
     * 물리적인 삭제 대신 상태값을 변경하는 '논리적 롤백'을 통해, 결제는 이루어지지 않았고 매칭은 취소되었다는 최종적인 데이터 일관성을 달성합니다.



<img width="800" alt="image" src="https://github.com/user-attachments/assets/ab2cd468-e846-4e98-a5bc-f0858ba1f5a4" />


### 4.2 도메인 이벤트 정의
* `PaymentSucceededEvent`(결제 성공)
```java

@Getter
@RequiredArgsConstructor
public class PaymentSucceededEvent implements DomainEvent {
    private final Long matchId;
    private final Long agreementId;
    private final Long disabledId;
}## 
```
* `PaymentFailedEvent` (결제 실패)
```java
@Getter
@RequiredArgsConstructor
public class PaymentFailedEvent implements DomainEvent {
    private final Long matchId;
    private final Long agreementId;
    private final Long disabledId;
}## 
```

### 4.3 상태 관리
* `MatchuStatus`
```java
public enum MatchStatus {
    PAYMENT_PENDING,
    PAYMENT_COMPLETED,
    CANCELLED,
}
```

### 4.4 이벤트 처리 흐름
### Match 서비스 -> Payment 서비스
사용자가 계약서 확인 버튼을 클릭했을 때, Match 서비스에서 매칭 데이터를 생성하고 결제 요청을 비동기로 전달하는 과정이다.


```java
@Service
@RequiredArgsConstructor
public class ConfirmAgreementUseCase{
    // ...
    private final MatchRepository matchRepository;
    private final DomainEventPublisher eventPublisher;

    public Result execute(ConfirmAgreementUseCase.Param param){
        // ... 
        Match match = Match.create(
        ...
        );
        Match savedMatch = matchRepository.save(match);
        
        eventPublisher.publish(new AgreementConfirmedEvent(
                    ...
                    )
        );
    }
}

```

### Payment 서비스 꿀(결제금액) 차감
Payment 서비스는 수신한 이벤트를 바탕으로 실제 결제를 시도하며, 결과에 따라 성공/보상 이벤트를 발행한다.
```java
try {
    useHoneyUseCase.execute(param);

    // 4. 결제 성공 이벤트 발행
    eventPublisher.publish(new PaymentSucceededEvent(
        event.getMatchId(),
        event.getAgreementId(),
        event.getDisabledId()
    ));

     
    } catch (NotEnoughHoneyException e) {
        eventPublisher.publish(new PaymentFailedEvent(
            event.getMatchId(),
            event.getAgreementId(),
            event.getDisabledId()
        ));
    } catch (Exception e){}
```
### Match 서비스 후처리
Payment 서비스로부터 날아온 이벤트를 수신한 Match 서비스는, 각 결과에 맞는 후처리를 수행하여 데이터 정합성을 확보한다.


결제 성공 시 매칭 확인서의 상태를 `PAYMENT_COMPLETED`로 변경한다.
```java
@Service
@RequiredArgsConstructor
public class CompleteMatchPaymentUseCase implements UseCase<CompleteMatchPaymentUseCase.Param, Void> {
    private final MatchRepository matchRepository;

    @Transactional
    @Override
    public Void execute(Param param) {
        param.validate();

        Match match = matchRepository.findById(param.getMatchId())
                .orElseThrow(MATCH_NOT_FOUND::toException);

        match.completePayment();

        return null;
    }
}
```
결제 실패 시, 매칭 확인서의 상태를 `CANCELED`로 변경한다.
```java
@Service
@RequiredArgsConstructor
public class CancelAgreementUseCase implements UseCase<CancelAgreementUseCase.Param, Void> {
    private final AgreementReader agreementReader;
    private final MatchRepository matchRepository;

    @Transactional
    @Override
    public Void execute(Param param) {
        param.validate();

        Match match = matchRepository.findById(param.getMatchId())
                .orElseThrow(MATCH_NOT_FOUND::toException);
        match.cancel();

        return null;
    }
}
```
## 5. 결론
분산 환경에서 발생할 수 있는 데이터 불일치 문제를 해결하기 위해 Saga 패턴(코레오그래피) 를 도입했다.

  - 결제 성공 시: PaymentSucceededEvent → Match 상태 완료 처리
  - 결제 실패 시: PaymentFailedEvent → Agreement + Match 상태 롤백 (보상 트랜잭션)

이를 통해 유령 매칭 문제를 방지하고 서비스 간 데이터 정합성을 확보했다.

* **아쉬운 점**: 비동기 연쇄 반응을 한눈에 검증할 수 있는 통합 테스트 환경을 구축하지 못한 점이 아쉬움으로 남음.

* **향후 과제**: LocalStack 등을 활용한 인프라 모킹 테스트 도입 및 **분산 트레이싱(Zipkin 등)**을 통한 이벤트 가시성 확

