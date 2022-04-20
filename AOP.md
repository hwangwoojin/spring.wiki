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
