# Validation 테스트

## 개요
- Usecase 영역에 정의된 Command 객체에 대한 다양한 Instance들을 검증합니다.
- 직접 정의한 Constraint의 경우, 해당 Validator의 테스트를 추가로 작성합니다.

## 특징
- 대부분의 Validation 로직은 Bean Validation API([링크](https://beanvalidation.org/2.0/spec/))을 사용합니다.
- 기본 Validator(SizeValidator, DecimalMinValidator 등)는 테스트를 생략하며, 직접 구현한 Custom Validator는 테스트를 작성합니다.
- NotNull과 같이 명시할 속성이 없는 Constraint들은 단위 테스트를 생략하지만, Size와 같이 명시할 속성이 있는 Constraint들은 그 Constraint가 달린 클래스에 대해 단위 테스트를 작성합니다.
  (이 프로젝트에서는 Command 클래스([링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/book/application/port/in/BookCommand.java))에 해당합니다.)


## 구현 내용
### Custom Constraint와 Validator 구현
![CustomConstraint.png](blob/ValidationTest/CustomConstraint.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/common/validation/constraint/DistinguishableName.java) <br>
- DistinguishableName은 이름 그대로, 식별력 있는 이름임을 보장하는 Custom Constraint입니다.
- 이 Constraint는 Annotation의 형태로 정의되며, Custom Validator인 DistinguishableNameValidator에 의해 검증됩니다.
- 주요 argument들은 다른 표준 Constraint들이 가지는 argument를 그대로 따릅니다.


![CustomValidator.png](blob/ValidationTest/CustomValidator.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/common/validation/validator/DistinguishableNameValidator.java)<br>
- 여기에서 식별력 있는 이름은 다음 조건을 가지는 문자열로 정의했습니다.
  - 빈 문자열이어서는 안된다.
  - 공백 문자로만 이루어져서는 안된다.
  - 문자열 맨 앞과 뒤에 공백 문자열이 포함되어서는 안된다. (ex, "Junha"는 허용되지만, " Junha"는 허용되지 않음)
  - 문자를 구분하기 위한 공백 문자는 space로 한정되며, Tab(\t), NewLine(\n)등의 문자는 포함되어서는 안된다.

![ValidatorTest.png](blob/ValidationTest/ValidatorTest.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/common/validation/validator/DistinguishableNameValidatorTest.java)<br>
- Custom Validator 테스트코드에서는 Tab포함할 경우, NewLine포함할 경우, 빈 문자열일 경우 등의 코너케이스들에 대해 기대한 대로 동작하는지 테스트합니다.

![TestObject.png](blob/ValidationTest/TestObject.png)<br>
- 현재 Constraint에만 집중할 수 있도록, 테스트하고자 하는 Constraint만을 가진 클래스를 정의해 테스트합니다.

### Validation의 대상이 되는 Command 클래스와 그의 테스트
![BookCommand.png](blob/ValidationTest/BookCommand.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/book/application/port/in/BookCommand.java)<br>
- 이 프로젝트 내에서 Validation의 대상은 Usecase 영역(Clean Architecture)의 Command 객체입니다.
- Command는 Service/Usecase의 요청 Argument로 사용됩니다. 예를 들어 `BookCommand.RegisterBook`은 책 등록 서비스에 대한 요청 내용을 담고 있습니다.

![BookCommandValidationTest.png](blob/ValidationTest/BookCommandValidationTest.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/book/application/port/in/bookcommand/RegisterBookCommandValidationTest.java)<br>
- 각각의 Command 객체마다 Validation 테스트를 작성했습니다.
- 이 테스트 내에서는 Size, Min등 Argument를 직접 지정해야 하는 Constraint에 대해서만 테스트를 수행합니다.(이유는 뒤에서 설명)

### Service에서 Validation 작업 수행 
![RegisterBookService.png](blob/ValidationTest/RegisterBookService.png)<br>
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/main/java/net/junhabaek/tddpractice/book/application/servicce/RegisterBookService.java)<br>
- 위 Command 객체는 Service 클래스에 Validated와 Valid annotation을 추가함으로써, Validator에 의해 자동으로 검증되도록 했습니다.
- 프레임워크의 기능을 사용하는 것이기 때문에, 서비스 단위테스트에서는 동작하지 않으며, 서비스 통합테스트나 인수 테스트에서 검증 로직의 실행 여부를 추가적으로 체크해야 합니다.


## 고민한 내용
### Validation을 어느 Layer에서 처리하는가?
- Validation 로직이 들어갈만한 위치를 크게 3가지 생각해볼 수 있습니다.
  1. Web Adapter(Controller) 영역
  2. Usecase(Service) 영역
  3. Domain Service(Domain) 영역
- 먼저, Web Adapter 영역에는 충분히 Validation 로직이 들어갈 수 있습니다.
  하지만, Service를 호출할 수 있는 것은 단순히 Web Adapter 뿐만 아니라 gRPC, 메시지 브로커, 테스트 코드 등이 될 수 있고, 이들은 공통적인 Validation 요구사항을 가집니다.
  (만일 다르다면, 서비스 분리를 암시할 수 있음)
- 한편, Web Adapter 영역에는 '빠른 응답'을 위해 다른 영역과 중복된 검증 로직을 배치하는 경우도 고려해볼 수 있습니다.
- 다음으로, Domain 영역에도 Validation 로직이 들어갈 수 있습니다.
  하지만, Domain 영역이 담당할 Validation 로직은 'Domain Invariant'(DDD)에 대한 검증이 되어야 하며, 요청값에 대한 검증을 Domain 영역이 담당할 필요는 없다고 판단했습니다.
- 이에 따라, 요청값에 대한 검증은 Usecase 영역에서 담당하게 되었습니다.

## TODO
### 이외에도 여러 코너케이스들의 커버 필요성
- 현재, DistinguishableNameValidator는 일부 식별력에 혼동을 일으키는 문자열(특히 공백 문자를 포함한)을 걸러내는 역할을 하고 있습니다.
- 하지만, 구현된 로직 외에도 space bar의 연속 2개 사용 등 커버되지 못한 케이스들이 있고, 그들의 추가 구현이 필요합니다.

### NotNull 등 attribute가 없는 Constraint들에 대해서도 테스트 추가?
- 이 프로젝트에서는 NotNull등의 attribute가 없는 Constraint는 단위 테스트를 생략하고 있습니다.
  이는, Size와 같이 attribute에 따라 다른 동작을 하는 Constraint들과 달리, NotNull은 어디에 부착되어도 동일한 기능을 하기 때문입니다.
  이러한 개발자의 개입없이 동일하게 동작하는 프레임워크/라이브러리 기능에 대해서는 테스트를 생략해도 된다고 판단했습니다.
- 하지만, 여전히 Interpolator가 생성하는 Constraint 위반 메시지는 NotNull에서도 설정할 수 있으며, 이는 충분히 검증의 대상이 될 수 있습니다.
  이 검증은 현재 통합 테스트나 인수 테스트에서 느슨하게 테스트하고 있습니다.
- 이 검증은 개발자의 실수로 빠뜨릴 가능성이 충분히 있기 때문에, Command 단위 테스트 내의 
하나의 테스트 케이스에서 한번에 모든 NotNull을 테스트 하는 것을 고려중입니다.
