### 문제 정의
Spring HATEOAS에서 제공하는 `PagedResourcesAssembler` 객체를 사용해 컨트롤러에서 `Page` 객체를 `PagedModel` 객체로 변환하려 했으나, `@RequiredArgsConstructor`를 사용한 생성자 주입이 실패했다.  
다음과 같은 오류가 발생했다.
> java.lang.NullPointerException: Cannot invoke "org.springframework.data.web.PagedResourcesAssembler.toModel(org.springframework.data.domain.Page)" because "this.pagedResourcesAssembler" is null

---

### 해결 과정

1. **명시적 주입 시도**
    - `@Autowired`를 사용하여 `PagedResourcesAssembler`를 명시적으로 주입하려 했으나 동일한 문제가 발생하였다.

2. **주입 시점 문제 해결**
    - `PagedResourcesAssembler` 객체의 생성 및 주입 시점이 문제일 수 있다고 판단하였다.
    - 찾아보니 컨트롤러 레벨이나 응답 데이터를 생성하는 단계에서 동적으로 생성되기 때문에, Spring이 관리해주는 Bean과는 라이프사이클에 차이가 존재한다는 것을 알 수 있었다.
    - 그래서 컨트롤러의 생성자 주입 대신 **메서드 파라미터 주입** 방식을 사용하였다.

3. **Spring HATEOAS의 지원 확인**
    - Spring HATEOAS는 컨트롤러 메서드의 파라미터를 통해 `PagedResourcesAssembler` 객체를 안전하게 주입할 수 있도록 지원한다.
    - 이를 활용하여 파라미터 방식으로 객체를 주입하였다.

---

### 결과
메서드 파라미터 주입 방식을 사용하여 `PagedResourcesAssembler` 객체가 정상적으로 주입되었으며, `Page` 객체를 `PagedModel` 객체로 변환하는 작업이 성공적으로 진행되었다.

- `PagedResourcesAssembler`와 같은 빈은 **메서드 파라미터 주입 방식**을 통해 안전하게 사용할 수 있다. 생성자 주입이나 필드 주입이 실패할 경우, 메서드 파라미터 주입 방식을 고려하는 것이 좋은 대안이 될 수 있다.
