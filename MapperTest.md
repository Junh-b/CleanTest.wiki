# Mapper 테스트

## 개요
- 각 Layer 사이의 Dto를 매핑하기 위해 사용되는 Mapper를 검증합니다.

## 특징
- mapstruct Mapper를 사용해 Dto들을 매핑합니다.
- RequestDto는 Controller(Web Adapter)의 요청을 담는 Dto로써, Usecase 영역의 Command Dto로 매핑됩니다.
- ResponseDto는 Controller(Web Adapter)의 응답을 담는 Dto로써, Domain 영역의 xxxInfo 객체(여기에서는 BookInfo)로부터 매핑됩니다.
- 간단한 매핑의 경우 Happy path만을 테스트하며, default value 설정이나 abstract 매퍼에서 직접 구현한 매핑 메서드가 있을 경우 추가 테스트를 작성합니다.


## 구현 내용
### RequestDto, RequestDtoMapper, RequestDtoMapperTest
![RequestDto.png](blob/MapperTest/RequestDto.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/book/adapter/in/web/BookRequestDto.java)<br>
- RequestDto는 jackson Annotation을 통해, json으로부터 Object로 매핑되기 위한 매핑 정보를 제공합니다.(참고로 이 Mapping은 DtoMapper 테스트에 포함되지 않으며, 웹 어댑터 테스트나 통합 테스트에서 다루어집니다.)
![RequestDtoMapper.png](blob/MapperTest/RequestDtoMapper.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/book/adapter/in/web/BookRequestDtoMapper.java)<br>
- RequestDtoMapper는 mapstruct annotation을 통해 RequestDto로부터 Command 객체로 매핑하기 위한 매핑 정보를 제공합니다.
- mapstruct는 Mapper Annotation이 달려있는 interface를 구현하여, MapperImpl 클래스를 만들어줍니다.

![RequestDtoMapperTest.png](blob/MapperTest/RequestDtoMapperTest.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/book/adapter/in/web/BookRequestDtoMapperTest.java)<br>
- RequestDtoMapper 테스트에서는, Happy Path Test만을 수행합니다.
- 앞에서 언급한대로, default value나 직접 구현한 매핑 메서드가 포함된 경우에는 그 설정/메서드를 검증하는 테스트를 추가 작성해야 합니다.


### ResponseDto, ResponseDtoMapper, ResponseDtoMapperTest
[ResponseDto 코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/book/adapter/in/web/BookResponseDto.java)<br>
[ResponseDtoMapper 코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/book/adapter/in/web/BookResponseDtoMapper.java)<br>
[ResponseDtoMapperTest 코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/book/adapter/in/web/BookResponseDtoMapperTest.java)<br>
- ResponseDto와 관련된 매핑도 RequestDto 매핑과 유사하므로 설명을 생략합니다.


## 고민한 내용
### Dto를 분리하는 이유
- Usecase 영역에서 요청내용을 표현하기 위한 Command가 객체가 있는 상황에서, Web Adapter 영역에 RequestDto를 추가 정의한 것은 관심사의 분리 때문입니다.
- RequestDto에 달려 있는 Jackson Annotation은 Http Body인 Json을 Object로 변환하려는 '웹 어댑터의 역할'을 포함합니다. 
만일, RequestDto를 생략하고 Command 객체가 이 Annotation을 가져야 한다면, 메시지 브로커, gRPC 등으로부터 들어온 요청을 변환하기 위한 Annotation도 가져야 할 것이며, 이는 가독성의 악화 및 예기치 못한 동작을 야기할 수 있습니다.


### Mapper 선택하기
- mapstruct Mapper는 public NoArgsConstructor와, public getter/setter를 요구하는 제약사항을 가지고 있습니다.
public NoArgsConstructor의 경우, 다른 객체 생성 방식 전략(static factory method 등)의 가치를 떨어뜨릴 수 있습니다.
- 이 때문에, Reflection 기반으로 동작하여 위의 제약사항을 가지지 않는 ModelMapper를 고려해보았지만, 성능 차이가 예상보다 심한 것으로 보여 그대로 mapstruct를 사용하기로 결정했습니다.
  [참고 링크](https://www.baeldung.com/java-performance-mapping-frameworks)
- mapstruct가 가지는 제약사항은 특히, 매핑 source나 매핑 target 중 Entity나 ValueObject가 포함될 경우, 이 둘의 디자인을 심각하게 악화시킬 수 있습니다.
    이 둘에 대해서는 mapstruct mapper보다는 직접 mapper를 구현하는 것이 더 나은 선택이 될 수 있습니다.

## TODO
