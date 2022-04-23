# JDBC

JDBC란 데이터베이스를 연결하고 작업하기 위한 인터페이스이다. 기존에 Spring 없이 JDBC를 사용해서 데이터베이스와 연결하기 위해서는 DriverManager와 Statement를 사용했다.

```java
Connection con = null;
PreparedStatement st = null;
ResultSet rs = null;
String sql = "...";
try {
    con = DriverManager.getConnection(/* ... */);
    st = con.preparedStatement(sql);
    rs = st.executeQuery();
    /* ... */
} catch (SQLException e) {
    /* ... */
} finally {
    rs.close();
    st.close();
    con.close();
}
```

여기서 데이터베이스와의 연결을 초기화하고, 사용 후 소멸시키는 코드는 사실상 모든 코드에서 중복된다.

# jdbcTemplate

Spring에서는 이를 위해 JdbcTemplate을 제공한다. 아래와 같은 방식으로 사용할 수 있다.

## query

select 문의 경우 query를 사용한다.

```java
List<Member> results = jdbcTemplate.query(
    "select * from user where name = ?",
    new RowMapper<Member>() {
        @Override
        public Dto mapRow(ResultSet rs, int rowNum) throws SQLException {
            return new Dto(/* ... */);
        }
    },
    name
);
```

## queryForObject

총 row 반환과 같이 배열이 아닌 하나의 객체만 반환하는 경우 queryForObject를 사용할 수 있다.

```java
public int count() {
    int count = jdbcTemplate.queryForObject(
        "select count(*) from user",
        Integer.class
    );
    return count;
}
```

## update

insert, update, delete 쿼리는 update 메서드를 사용한다.

```java
public void update(User user) {
    jdbcTemplate.update(
        "update user set name = ?, password = ? where email = ?",
        user.getName(), user.getPassword(), user.getEmail()
    );
}
```

## PreparedStatementCreator

jdbcTemplate의 update 메서드에서 쿼리 대신 PreparedStatement를 사용하고 싶다면 PreparedStatementCreator 인터페이스를 사용하면 된다.

```java
public void update(User user) {
    jdbcTemplate.update(
        new PreparedStatementCreator() {
            @Override
            public PreparedStatement createpreparedStatement(Connection con) throws SQLException {
                PreparedStatement st = con.preparedStatement("insert into user (email, password, name) values (?, ?, ?)");
                st.setString(1, user.getEmail());
                st.setstring(2, user.getPassword());
                st.setstring(3, usesr.getName());
                return st;
            }
        }
    );
}
```

## KeyHolder

KeyHolder는 insert시 AUTO_INCREMENT되는 행의 값을 구하기 위해 사용할 수 있다.

```java
KeyHolder keyHolder = new GeneratedKeyHolder();

jdbcTemplate.update(
    new PreparedStatementCreator() {
        @Override
        public PreparedStatement createPreparedStatement(Connection con) throws SQLException {
            PreparedStatement st = con.preparedStatement(
                "insert into ...",
                new String[] {"ID"} 
            );
            /* ... */
        }
    },
    keyHolder
);

Number keyValue = keyHolder.getKey();
long keyLongValue = keyValue.longValue();
```

위 코드에서 pareparedStatement 메서드의 두번째 인자로 String 배열이 추가되었다. 이는 AUTO_INCREMENT되는 행의 이름을 지정해 준 것이다. 그러면 insert 실행 후 자동으로 증가한 ID 값을 keyHolder에서 가져올 수 있다.

# 트랜잭션

기존 JDBC에서 트랜잭션 관리를 위해서 setAutoCommit, commit, rollback 등의 메서드를 직접 사용한 것과 달리, Spring에서는 @Transaction Annotation을 사용하기만 하면 된다.

```java
@Transactional
public void insert(User user) {
    /* ... */
}
```

@Transactional Annotation으로 묶인 메서드는 하나의 트랜잭션으로 관리된다. @Transactional을 사용하기 위해서는 설정 Bean에서 @EnableTransactionManagement를 사용해주어야 한다.

```java
@Configuration
@EnableTransactionManagement
public class AppContext {
    @Bean
    public PlatformTransactionManager() {
        DataSourceTransactionManager tm = new DataSourceTransactionManager();
        tm.setDataSource(dataSource());
        return tm;
    }
}
```

@Transactional에서 별다른 속성값을 부여하지 않은 경우 Spring에서 PlatformTransactionManager 타입의 빈을 찾아서 자동으로 사용한다. PlatformTransactionManager는 Spring의 트랜잭션 인터페이스이다. DB와 상관없이 트랜잭션을 처리하기 위해 사용하며 AOP를 사용하여 트랜잭션의 공통 기능을 사용할 수 있도록 한다. 즉 프록시를 생성해서 실제 기능이 성공적으로 동작한 경우에만 커밋하고, 그렇지 않은 경우는 다시 롤백할 수 있도록 한다.

트랜잭션 롤백의 경우 RuntimeException이 발생할 때 수행된다. DB 연동이 되지 않을때 발생하는 DataAccessException의 경우 RuntimeException을 상속받기 때문에 롤백이 수행된다. 그러나 SQLException의 경우 RuntimeException을 상속받지 않아서 롤백이 수행되지 않는다. 이 경우 아래와 같이 처리해주어야 한다.

```java
@Transactional(rollbackFor = SQLException.class)
public void method() {
    /* ... */
}
```

## 트랜잭션 전파

```java
@Transactional
public method() {
    method2();
}

public method2() {
    /* ... */
}
```

위 코드와 같이 @Transactional이 선언된 메서드 내부에서 @Transactional이 없는 메서드를 호출한 경우가 있다. 이 경우 method2도 method와 같은 트랜잭션 범위에서 실행된다. 이를 트랜잭션 전파라고 한다.

```java
@Transactional
public method() {
    method2();
}

@Transactional
public method2() {
    /* ... */
}
```

위와 같은 경우도 있을 수 있는데, 이 경우 둘 다 같은 트랜잭션 범위에서 수행된다. 만약 method2만 별도의 트랜잭션 범위로 실행해주고 싶다면 속성값으로 propagation.REQUIRES_NEW를 주면 된다.

```java
@Transactional(propagation = propagation.REQUIRES_NEW)
public method2() {
    /* ... */
}
```