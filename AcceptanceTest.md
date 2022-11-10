# 인수 테스트

## 개요
- 인수 테스트는 인수 조건인 Acceptance Criteria 만족 여부를 체크하여, 개발의 진척도를 확인하기 위해 작성됩니다.

## 특징
- RestAssured를 사용한 E2E(프론트엔드 개발자 입장) 테스트
- 코너 케이스의 생략(컨트롤러, Command 테스트에서 이 역할을 대신)

## 구현 내용
### Acceptance Test
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/base/AcceptanceTest.java)
- 인수 테스트들은 일괄적으로 AcceptanceTest를 상속하여 구현됩니다.
- 이 AcceptanceTest class는 RestAssured관련 설정, Table 초기화를 수행합니다.

### Table 초기화를 통한 테스트간의 결합 제거
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/utils/jpa/ResetTableTool.java)<br>
![ResetTableTool.png](blob/AcceptanceTest/ResetTableTool.png)
- 테스트 전략에 따라, 다른 테스트 간 데이터베이스 적용 사항을 유지하는 전략을 사용할 수도 있으나, 
이 프로젝트에서는 독립적인 테스트 실행을 추구합니다.
- RDB와의 상호작용을 포함한 테스트를 구현할 때에는, table의 Auto Increment 카운터가 초기화 되지 않는 issue가 있습니다.
- 인수 테스트의 각 케이스 사이의 연관성을 원하지 않았기 때문에, 이 id의 시작지점을 초기화하는 코드를 작성했습니다.

### Table 관련 Annotation 추출
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/utils/jpa/HibernateTool.java)
- 위 Table 초기화를 위한 Table 이름, primary key 이름의 정보는 TableIdPair 인스턴스로 전달됩니다.
- 이 TableIdPair를 Entity class로부터 쉽게 추출하기 위해, 별도의 utility class를 구현했습니다.
- Table, Column annotation을 통해 지정된 이름이 있다면 그 이름을 추출하고, 없다면 hibernate default naming 전략에 따라 추출합니다.

### Acceptance Test Example
[코드 링크](https://github.com/Junh-b/CleanTest/blob/main/src/test/java/net/junhabaek/tddpractice/book/adapter/in/web/BookAcceptanceTest.java)<br>
![BookAcceptanceTest.png](blob/AcceptanceTest/BookAcceptanceTest.png)
- BookAcceptanceTest는 AcceptanceTest를 상속합니다.
- BookAcceptanceTest는 getEntityClasses 메서드를 오버라이딩 하여 Table이름, Id이름 추출의 대상이 될 엔티티 클래스를 명시해야 합니다.
- 테스트 작성은 크게 성공 테스트/실패 테스트로 나뉘며(이미지는 성공 테스트),응답의 json 구조가 기대와 일치하는지를 검증합니다.

## 고민한 내용
### 인수 테스트에 RestDocs 추가?
- AcceptanceTest에 RestDocs를 결합하여, 테스트 작성과 문서화를 동시에 제공할 수 있습니다.
- 하지만 AcceptanceTest는 최종 사용자 입장에서 작성되어야 하는 테스트이기 때문에, RestDocs관련 설정들이 최종사용자가 테스트를 이해하기 어렵게 할 수 있다고 생각하여 생략했습니다.

## TO DO
### 상속 대신, Junit Extension을 통한 확장
- 사실 JUnit5에서 테스트의 기능을 확장하기 위해 권장되는 방식은 JUnit Extension입니다.
- Spring테스트를 할 때 SpringExtension을 추가하거나, Mockito를 사용할 때 MockitoExtension을 추가하는 사례를 찾을 수 있습니다.
- [참고 링크](https://stackoverflow.com/questions/56904620/junit-5-inject-spring-components-to-extension-beforeallcallback-afterallcall)

### 인수 테스트의 완결성 보완
- 현재 인수 테스트는 json 응답만을 검증하고 있지만, 실제로는 성공했을 때 DB상에 반영되었는지, 실패했을 때 DB상에 반영되지 않았는지 여부를 추가적으로 검증해야 합니다.
- 이를 위해 EntityManager를 사용해서 검증을 할지, 조회 API를 추가 호출하는 방식으로 검증을 할지 고민 중입니다.

### then 부분의 가독성 개선
- BDDAssertion을 사용해 가독성을 개선했지만, 여전히 then부분은 최종 사용자가 이해하기에 충분치 않을 수 있습니다.
- then으로 시작하는 각 검증 코드들을 별도의 메서드로 추출하여, 테스트 이름과 같이 더 가독성 좋은 이름으로 바꾸는 것을 고려중입니다.
