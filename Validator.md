# Validator

Spring은 기본적으로 입력값에 대해 검증하지 않는다. 예를 들어 올바르지 않은 이메일 주소를 입력한다거나, 특정 값을 입력하지 않았거나 등이다. 이를 검증하기 위해서는 Validator를 사용해야 한다.

```java
public interface Validator {
    boolean supports(Class<?> clazz);
    void validate(Object target, Errors errors);
}
```

supports 메서드는 Validator가 검증할 수 있는 타입인지 검사한다. validate 메서드는 객체를 검증하고 오류를 errors에 담는다. validate 메서드는 보통 검사 대상의 프로퍼티나 상태가 올바른지 검사한다. 만약 올바르지 않다면 rejectValue 메서드를 사용해서 에러 코드를 저장할 수 있다. 에러 코드로는 required, bad 등이 사용된다.

```java
@Override
public void validate(Object target, Errors errors) {
    RegisterRequest regReq = (RegisterRequest) target;
    if (/* ... */) {
        errors.rejectValue("propertyName", "errorCode");
    }
}
```

위 코드를 ValidationUtils를 사용해서 좀 더 간결하게 사용할 수 있다. ValidationUtils의 rejectIfEmptyOrWhitespace, rejectIfEmpty 등 메서드는 프로퍼티가 비었거나 공백인 경우 에러 코드를 저장할 수 있도록 한다.

```java
ValidationUtils.rejectIfEmptyOrWhitespace(errors, "propertyName", "errorCode");
ValidationUtils.rejectIfEmpty(errors, "propertyName", "errorCode");
```