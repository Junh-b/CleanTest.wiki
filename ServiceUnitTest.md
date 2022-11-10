# 서비스 단위 테스트

## 개요
- 서비스에 대한 테스트는 Usecase(Interface)가 아니라 실제 구현체에 대한 테스트입니다.
- 서비스는 엔티티와 달리 상태를 가지지 않기 때문에, 화이트 박스 테스트의 형식으로 도메인 영역의 메서드 호출 여부 등을 검증합니다.

## 특징
- 화이트 박스 테스트인 만큼, 특정 메서드가 호출되었는지, 호출시 어떤 Argument가 전달되었는지, 기대한 경로에 따라 로직이 수행되는지 등을 검증합니다.
- Mockito를 사용해 주요 특정 메서드 호출 여부, 전달된 Argument를 검증합니다.
- 결과값은 Transaction, Event, Validation 등 프레임워크에 의존적이기 때문에, 
서비스 단위 테스트가 아니라 서비스 통합 테스트에서 집중적으로 수행합니다.

## 구현 내용
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/book/application/port/in/RegisterBookServiceTest.java)
### Service Test Example
![BookServiceTest.png](blob/ServiceUnitTest/BookServiceTest.png)
- 서비스 단위 테스트에서는 프레임워크와 독립성을 가지고자 합니다.
- 테스트 대상 서비스에서 호출하는 영속성기능(Save)에 대한 Port인 SaveBookPort를 Mocking합니다.
- 서비스 내에서 특정 메서드가 호출되었는지, 적절한 Argument가 전달되었는지를 검증합니다.
- 마지막으로, 서비스의 결과로 반환된 Dto에 대한 검증을 합니다.(이미지에서는 생략)

### 프레임워크 의존적인 id, 생성일자 할당을 mocking
![PortMocking.png](blob/ServiceUnitTest/PortMocking.png)
- 이 프로젝트에서 Book 엔티티는 GeneratedValue, CreatedDate 등의 Annotation을 가지고 있습니다. 이 Annotation에 의해 Id 필드와, 날짜 필드는 JPA가 알아서 채워주게 됩니다.
- 하지만, 서비스 단위 테스트에서는 프레임워크 의존성을 제거하고자 했기 때문에, Mocking된 영속성 Port가 이 필드를 채워주도록 구현했습니다.


## 고민한 내용
### 서비스 통합 테스트가 있다면 서비스 단위 테스트는 생략 가능하지 않을까?
- 결론부터 말하자면, 화이트박스 테스트가 필요하다면, 서비스 단위 테스트는 여전히 유효하다고 판단했습니다.
- 특히, 서비스는 상태가 없으며, Create, Update, Delete의 경우 결과값을 전부/일부 생략하는 개발 방식을 선택할 수도 있기 때문에,
결과값이나 getter를 사용한 상태 검증으로 서비스가 올바르게 동작하는지 테스트하기 어려울 수 있습니다.
- 이런 상황에서 EntityManager 등을 사용해 DB 내용을 검증하는 방식으로, Create, Update, Delete의 동작을 검증할 수도 있습니다.
- 하지만,실제 Production DB에 연결하는 테스트는 너무 무겁고, h2와 같은 in memory db를 사용하기에는 실제 환경에서 테스트가 깨지는 false negative 상황을 마주할 수 있습니다.
- 이러한 이유로, 서비스에 대한 가장 기본적인 테스트는 Mocking을 사용한 단위 테스트로 결정했습니다.
- 한편으로, Mocking이 포함된 화이트 박스 테스트는, 리팩토링에 취약할 수 있기 때문에, 핵심적인 부분만을 테스트할 수 있도록 유의해야 합니다.


## TODO