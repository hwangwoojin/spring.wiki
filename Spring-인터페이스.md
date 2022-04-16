# 인터페이스 종류

## BeanFactory

Spring 가장 상위에 위치한 인터페이스이다. 객체 생성과 검색을 처리한다. (예: getBean)

## ApplicationContext

BeanFactory 하위에 위치한 인터페이스이다. 메시지, 프로필, 환경 변수등을 처리한다.

## 그 외

Spring 가장 하위에는 세 개의 클래스가 존재한다. 이 클래스는 각각 객체의 정보를 처리하는 방법이 다르다.

### AnnotationConfigApplicationContext

자바 Annotation 코드로부터 객체 정보를 가져온다.

### GenericXmlApplicationContext

XML 파일로부터 객체 정보를 가져온다.

### GenericGroovyApplicationContext

Groovy 코드로부터 객체 정보를 가져온다.
