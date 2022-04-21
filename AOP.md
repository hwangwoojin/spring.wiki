# 프로그램 수행시간 측정하기

어느 코드가 동작하는 시간을 측정하고 싶다고 하자. 가장 간단한 방법은 해당 코드 앞과 뒤에 시간 측정 코드를 집어넣는 것이다.

```java
long start = System.nanoTime();
/* ... */
long end = System.nanoTime();
```

이 코드의 문제점은 측정하고 싶어하는 모든 코드마다 들어가야 한다는 것과, 측정할 코드가 많아질 수록 관리하기가 힘들다는 것이다. 그래서 코드마다 시간을 구현하는 것이 아니라 클래스를 위임(delegate)해서 시간을 측정할 수 있다.

```java
public class Delegate {
    private Runner delegate;

    public Delegate(Runner runner) {
        this.runner = runner;
    }

    public void run() {
        long start = System.nanoTime();
        delegate.run();
        long end = System.nanoTime();
        /* ... */
    }
}
```

위 코드에서 delegate를 통해 클래스를 받으면, run 메서드 수행시 delegate로 받은 클래스를 수행하게되고 시간을 측정할 수 있다.

```java
Runner runner = new Runner();
Delegate delegate = new Delegate(runner);
delegate.run(); // runner.run() 이 수행된다.
```

이 때 Delegate 클래스는 실행을 다른 객체에 위임하고 부가적인 기능만 제공하므로 프록시라고 할 수 있다. 또는 기능을 추가했다는 관점에서 데코레이터라 하기도 한다.

# AOP

AOP(Aspect Oriented Programming)은 관점 표현 프로그래밍이다.위의 수행시간 프로그램에서 수행하는 코드와 시간을 측정하는 코드를 분리해서 구현한 것처럼, 핵심 관점(기능)과 공통 관점(기능)을 분리해서 구현하는 방식을 말한다. Spring은 런타임에 프록시 객체를 생성해서 공통 기능을 삽입하는 방식으로 이를 동작시킨다.

## Aspect

AOP에서 여러 객체에 공통적으로 적용되는 기능을 말한다. 수행시간 프로그램에서 시간을 측정하는 기능이 해당된다. 이 외에도 트랜잭션이나 보안 등이 있다.

## Advice

공통 관심 기능을 언제 적용할지를 정의한다. Advice는 어느 시점에 어떤 기능을 적용할 지 정의한다. 시점에는 크게 다섯가지가 존재한다.

### Before Advice

메서드 호출 전에 실행한다.

### After Returning Advice

메서드가 실행된 이후에 실행한다. 익셉션이 발생한 경우 실행하지 않는ㄴ다.

### After Throwing Advice

익셉션이 발생한 경우에 실행한다.

### After Advice

메서드가 실행된 이후에 실행한다. 익셉션 발생 여부와 상관없이 실행한다.

### Around Advice

메서드 실행 전, 후, 익셉션 발생 시점에 실행한다. Advice 중 다양한 시점에 삽입할 수 있어서 자주 사용된다.

## Joinpoint

Advice를 적용할 지점을 의미한다. Spring에서는 프록시로 AOP를 구현했기 때문에 메서드 호출시에만 적용 가능하다.

## Pointcut

실제 Advice가 적용되는 Joinpoint를 말한다. Joinpoint의 부분 집합이다. Spring에서는 정규 표현식이나 AspectJ를 사용해서 정의한다.

## Weaving

Advice를 핵심 코드에 사용하는 것을 말한다.

# Spring AOP

Spring에서는 Annotation을 사용해서 AOP를 사용할 수 있다. Aspect로 사용할 클래스에 @Aspect를 붙인다. 공통기능을 적용할 Pointcut에 @Pointcut을 붙인다. 그리고 공통 기능을 구현한 메서드에 @Around를 붙이면 된다. 그러면 프록시는 Spring에서 자동으로 생성한다.

```java
@Aspect
public class ExecuteTimeAspect {
    @Pointcut("execution(public * aop..*(..))")
    private void publicTarget() {

    }

    @Around("publicTarget()")
    public Object measureTime(ProceedingJoinPoint) throws Throwable {
        long start = System.nanoTime();
        try {
            Object result = joinPoint.proceed();
            return result;
        } finally {
            long end = System.nanoTime();
            /* ... */
        }
    }
}
```

@Aspect Annotation을 사용하면 Advice와 Pointcut을 사용할 수 있다. 위 코드에서 @Pointcut은 공통 기능을 사용할 대상에 사용되었다. 속성값은 aop라는 패키지와 그 하위에 있는 패키지의 public 메서드를 Pointcut으로 설정한다는 의미이다.

이때 Pointcut의 속성값을 execution 명시자라고 한다. 일반적으로 다음과 같은 규칙을 가지고 있다.

```
execution(수식어패턴? 리턴타입패턴 클래스이름패턴?메서드이름패턴(파라미터패턴))
```

수식어패턴은 public, protected 가 있다. 하지만 Spring AOP는 public에서만 사용한다. 각 패턴은 *을 이용해서 모든 값을 표현하고 ..을 이용해서 0개 이상이라는 의미를 표현한다. 위의 execution 패턴은 public, 모든 리턴 타입, aop 패키지의 모든 메서드, 파라미터에 대해서 Pointcut이 수행된다.

@Around Annotation은 Around Advice를 사용할 대상에 사용되었다. @Around의 속성값으로는 공통 기능으로 publicTarget을 사용하겠다는 것을 의미한다. 파라미터로 주어진 ProceedingJoinPoint는 프록시 대상 객체에 대한 정보를 가지고 있으며 proceed 메서드를 통해 실행시킬 수 있다. 그 외에도 getSignature, getTarget, getArgs 등의 메서드를 통해 호출한 메서드의 정보를 가져올 수도 있다.

구현한 Aspect 클래스를 사용하기 위해서는 설정 코드에서 @EnableAspectJAutoProxy를 추가해주어야 한다. 이 Annotation은 @Aspect가 붙은 객체를 찾아서 @Pointcut 설정과 @Around 설정을 자동으로 사용해준다.

```java
@Configuration
@EnableAspectJAutoProxy
public class AppContext {
    @Bean
    public ExecuteTimeAspect executeTimeAspect() {
        return new ExecuteTimeAspect();
    }
}
```

@EnableAspectJautoProxy는 프록시를 생성할 때 인터페이스 기반으로 생성한다. 그래서 만약 Bean을 가져올 때 인터페이스가 아닌 클래스로 가져오게 되면 익셉션이 발생한다.

```java
@Aspect
public class ExecuteTimeAspect implements ExecuteTime {

}

public class ExecuteTimeImpl implements ExecuteTime {

}

/* ... */

ExecuteTimeImpl executeTime = ctx.getBean("executeTime", ExecuteTimeImpl); // 익셉션 발생
```

이 경우 @EnableAspectJAutoProxy에서 proxyTargetClass의 속성값을 설정해주면 인터페이스가 아닌 자바 클래스를 가져와서 프록시를 생성한다.

```java
@Configuration
@EnableAspectAutoProxy(proxyTargetClass = true)
public class AppContext {
    /* ... */
}
```

Aspect는 하나의 Pointcut에 여러개가 적용될 수 있지만 순서가 보장되지는 않기 때문에 순서를 원한다면 @Order Annotation을 사용해야 한다.

```java
@Aspect
@Order(1)
public class Aspect1 {
    /* ... */
}

@Aspect
@Order(2)
public class Aspect2 {
    /* ... */
}
```
