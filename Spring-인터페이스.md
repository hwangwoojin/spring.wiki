# 인터페이스 종류

## Container

Spring 가장 상위에는 BeanFactory 인터페이스가 있다. 그 하위에 ApplicationContext 인터페이스 있다. 두 인터페이스는 객체의 생성, 초기화, 제거 등 전반적인 관리를 담당하기 때문에 Container 혹은 Spring Container라고 부른다.

### BeanFactory

Spring 가장 상위에 위치한 인터페이스이다. 객체 생성과 검색을 처리한다. (예: getBean)

### ApplicationContext

BeanFactory 하위에 위치한 인터페이스이다. BeanFactory 의 기능에 메시지, 프로필, 환경 변수등 추가적인 기능도 처리한다.

## Annotation, XML, Groovy 를 위한 인터페이스

Spring 가장 하위에는 세 개의 클래스가 존재한다. 이 클래스는 각각 객체의 정보를 처리하는 방법이 다르다.

### AnnotationConfigApplicationContext

```java
AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext(MyContext);
MyBean myBean = ctx.getbean("myBean", MyBean.class);
```

자바 Annotation 코드로부터 객체 정보를 가져온다.

### GenericXmlApplicationContext

XML 파일로부터 객체 정보를 가져온다.

### GenericGroovyApplicationContext

Groovy 코드로부터 객체 정보를 가져온다.
