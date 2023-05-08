# Spring JDBC

JDBC 프로그래밍을 보면 반복되는 개발 요소가 있습니다.
이러한 반복적인 요소는 개발자를 지루하게 만듭니다.
개발하기 지루한 JDBC의 모든 저수준 세부사항을 스프링 프레임워크가 처리해줍니다.
개발자는 필요한 부분만 개발하면 됩니다.

(JDBC에 대해 모르시는 분은 찾아봐주시길 바랍니다.)

# Spring JDBC 패키지

org.springframework.jdbc.core
- JdbcTemplate 및 관련 Helper 객체 제공

org.springframework.jdbc.datasource
- DataSource를 쉽게 접근하기 위한 유틸 클래스, 트랜젝션매니져 및 다양한 DataSource 구현을 제공

# 실습코드

**JdbcTemplate select 예제1**

열의 수 구하기
```
int rowCount = this.jdbcTemplate.queryForInt("select count(*) from t_actor");
```

**JdbcTemplate select 예제2**

변수 바인딩 사용하기
```
int countOfActorsNamedJoe = this.jdbcTemplate.queryForInt("select count(*) from t_actor where first_name = ?", "Joe"); 
```

**JdbcTemplate select 예제3**

String값으로 결과 받기
```
String lastName = this.jdbcTemplate.queryForObject("select last_name from t_actor where id = ?", new Object[]{1212L}, String.class); 
```

**JdbcTemplate select 예제4**

한 건 조회하기
```
Actor actor = this.jdbcTemplate.queryForObject(

  "select first_name, last_name from t_actor where id = ?",

  new Object[]{1212L},

  new RowMapper<Actor>() {

    public Actor mapRow(ResultSet rs, int rowNum) throws SQLException {

      Actor actor = new Actor();

      actor.setFirstName(rs.getString("first_name"));

      actor.setLastName(rs.getString("last_name"));

      return actor;

    }

  });
```

**JdbcTemplate select 예제5**

여러 건 조회하기
```
List<Actor> actors = this.jdbcTemplate.query(

  "select first_name, last_name from t_actor",

  new RowMapper<Actor>() {

    public Actor mapRow(ResultSet rs, int rowNum) throws SQLException {

      Actor actor = new Actor();

      actor.setFirstName(rs.getString("first_name"));

      actor.setLastName(rs.getString("last_name"));

      return actor;

    }

  });
```

**JdbcTemplate select 예제6**

중복 코드 제거 (1건 구하기와 여러 건 구하기가 같은 코드에 있을 경우)
```
public List<Actor> findAllActors() {

  return this.jdbcTemplate.query( "select first_name, last_name from t_actor", new ActorMapper());

}

private static final class ActorMapper implements RowMapper<Actor> {

  public Actor mapRow(ResultSet rs, int rowNum) throws SQLException {

    Actor actor = new Actor();

    actor.setFirstName(rs.getString("first_name"));

    actor.setLastName(rs.getString("last_name"));

    return actor;

  }

}
```

**JdbcTemplate insert 예제**

INSERT 하기
```
this.jdbcTemplate.update("insert into t_actor (first_name, last_name) values (?, ?)",  "Leonor", "Watling");
```

**JdbcTemplate update 예제**

UPDATE 하기
```
this.jdbcTemplate.update("update t_actor set = ? where id = ?",  "Banjo", 5276L);
```

**JdbcTemplate delete 예제**

DELETE 하기
```
this.jdbcTemplate.update("delete from actor where id = ?", Long.valueOf(actorId));
```


JDBC 프로그래밍이 불편해서 이를 해결하기 위해서 등장한 기술에는 Spring JDBC 외에도 다양한 기술들이 존재합니다. 대표적으로** JPA와 MyBatis**가 그러한 기술입니다. 문제를 해결하는 방법이 왜 여러 가지가 존재할끼요?

[ 더 알아보기 ] 
- JPA
- MyBatis