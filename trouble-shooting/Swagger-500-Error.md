### 문제 정의
CustomException을 적용하고 Swagger 접속 시 다음과 같은 오류가 발생했다.
> java.lang.NoSuchMethodError: 'void org.springframework.web.method.ControllerAdviceBean.<init>(java.lang.Object)'

---

### 해결 과정
1. **Swagger 호환성 검토**  
Swagger 버전을 변경하며 호환성을 확인했으나, 공식 문서를 통해 문제가 없음을 확인하였다.


2. **인증 및 인가 문제 배제**  
Swagger 접속 시 500 에러가 발생했지만 경로 접근은 가능한 점을 고려하여 인증 및 인가 문제는 아니라고 판단하였다.


3. **컨트롤러 접근 문제 확인**  
Swagger가 컨트롤러에 접근할 때 문제가 발생한다고 판단하고, Exception Handler가 떠올랐다.
`CustomException`을 주석 처리한 결과 Swagger 접속이 가능해졌다.


4. **문제 원인 좁히기**  
부분적인 테스트를 통해 `@RestControllerAdvice` 어노테이션이 문제임을 확인하였다.
대체할 수 있는 다른 어노테이션도 시도해보았으나 해결되지 않았다.


5. **유사 사례 적용**  
비슷한 사례를 참고하여 `@RestControllerAdvice(basePackages="com.sparta.project.controller")`와 같은 형태로 패키지 및 컨트롤러 클래스를 지정해보았으나 문제는 해결되지 않았다.


6. **해결책 발견**  
자문을 통해 Swagger에서 제공하는 `@Hidden` 어노테이션을 적용하면 Swagger 문서화 대상에서 해당 클래스가 제외될 수 있다는 방법을 제시받았다.
`@Hidden` 어노테이션을 추가한 결과 문제를 해결할 수 있었으며, Swagger 설정이나 의존성을 변경하지 않고도 정상적으로 동작하였다.

---

### 결과
`@Hidden` 어노테이션을 적용하여 Swagger 500 오류 문제를 해결하였으며, API 문서화와 실제 애플리케이션 동작 모두 정상적으로 작동함을 확인하였다.