# Clean Test
이 프로젝트는 Clean Architecture와 DDD에서의 테스트에 초점을 맞추고 있습니다.  

## 특징
- 테스트 전략을 설명하기 위해 간단한 도메인 모델만을 사용합니다.
- Service, Controller, Domain 뿐만이 아니라, Validator, Serialization, Mapper 등의 테스트들도 포함합니다.
- wiki를 통해, 각 테스트에 대한 작성 방법, 주요 고려 사항들을 확인할 수 있습니다.

## 테스트 작성에 사용할 유즈케이스
- 새로운 책을 등록할 수 있다.
- 책의 가격을 변경할 수 있다.
- 책의 정보를 조회할 수 있다.

## 테스트 유형
- 이 페이지에서는 테스트의 개요만을 설명하며, 코드 예시와 자세한 설명은 각각의 서브 페이지에서 이어집니다.
### Acceptance Test / 인수 테스트
[인수 테스트](https://github.com/Junh-b/CleanTest/wiki/AcceptanceTest)
- 인수 테스트는 인수 조건인 Acceptance Criteria 만족 여부를 체크하여, 개발의 진척도를 확인하기 위해 작성됩니다.

### Controller(Web Adapter) Integration Test(선택)
- 컨트롤러와 Framework는 긴밀하게 연결되는 경우가 많기 때문에, 컨트롤러는 통합 테스트로 수행됩니다.
- 따라서, 컨트롤러 테스트에서는 Framework와 관련된 직렬화, 반직렬화, Exception에 따른 Response 반환 등을 테스트합니다.
- 인수 테스트에서 다루어지지 않은 몇가지 코너 케이스들을 추가적으로 테스트합니다.

### Service Unit Test
[서비스 단위 테스트](https://github.com/Junh-b/CleanTest/wiki/ServiceUnitTest)
- 서비스에 대한 테스트는 Usecase(Interface)가 아니라 실제 구현체에 대한 테스트입니다.
- 서비스는 엔티티와 달리 상태를 가지지 않기 때문에, 화이트 박스 테스트의 형식으로 도메인 영역의 메서드 호출 여부 등을 검증합니다.

### Service Integration Test
- Domain Event 발행 등, 서비스 단에서 적용되는 Framework 기능들이 제대로 적용되었는지 확인하는 테스트입니다.

### Domain Unit Test
- Entity, Domain Service, Value Object 등의 도메인 요소들을 테스트합니다.

### Infra(Persistence Adapter) Integration Test
- 데이터베이스 매핑의 유효성과 직접 정의한 쿼리의 동작등을 검증합니다.
- 프레임워크가 기본적으로 제공하는 findById와 같은 Operation은 검증을 생략합니다.(인수 테스트에 포함)

### Validation Test
[Validation Test](https://github.com/Junh-b/CleanTest/wiki/ValidationTest)
- Usecase 영역에 정의된 Command 객체에 대한 다양한 Instance들을 검증합니다.
- 직접 정의한 Constraint의 경우, 해당 Validator의 테스트를 추가로 작성합니다.

### Serialization(Response) Test
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/common/exception/ErrorResponseTest.java)<br>
- jackson ObjectMapper를 통해 ResponseDto와 ErrorResponse에 대한 json 직렬화를 검증합니다.

### Mapper Test
[Mapper Test](https://github.com/Junh-b/CleanTest/wiki/MapperTest)
- 각 Layer 사이의 Dto를 매핑하기 위해 사용되는 Mapper를 검증합니다.
