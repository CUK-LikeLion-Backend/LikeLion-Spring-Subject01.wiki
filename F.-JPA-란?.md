# JPA란 무엇인가?
JPA (Java Persisitence API)는 자바 진영의 ORM 기술 표준.
![image](https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/646ca96b-0ae1-4e78-8504-e3f4fa64a57d)

어플리케이션과 JDBC 사이에서 동작
![image](https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/ea00b10a-f144-440e-bdbd-29bb9f889b37)



### 장점
- SQL문이 아닌 Method를 통해 DB를 조작할 수 있어, 개발자는 객체 모델을 이용하여 비즈니스 로직을 구성하는데만 집중할 수 있음. (우린 아직 sql 문을 안배웠으니 유용하겠죠?)
(내부적으로는 쿼리를 생성하여 DB를 조작함. 하지만 개발자가 이를 신경 쓰지 않아도됨)
- Query와 같이 필요한 선언문, 할당 등의 부수적인 코드가 줄어들어, 각종 객체에 대한 코드를 별도로 작성하여 코드의 가독성을 높임
- 객체지향적인 코드 작성이 가능하다. 오직 객체지향적 접근만 고려하면 되기때문에 생산성 증가
- 매핑하는 정보가 Class로 명시 되었기 때문에 ERD를 보는 의존도를 낮출 수 있고 유지보수 및 리팩토링에 유리
- 예를들어 기존 방식에서 MySQL 데이터베이스를 사용하다가 PostgreSQL로 변환한다고 가정해보면, 새로 쿼리를 짜야하는 경우가 생김. 이런 경우에 ORM을 사용한다면 쿼리를 수정할 필요가 없음

### 단점
- 프로젝트의 규모가 크고 복잡하여 설계가 잘못된 경우, 속도 저하 및 일관성을 무너뜨리는 문제점이 생길 수 있음
- 복잡하고 무거운 Query는 속도를 위해 별도의 튜닝이 필요하기 때문에 결국 SQL문을 써야할 수도 있음
- 학습비용이 비쌈

## 왜 JPA 를 사용해야해요?
짧게말하면, SQL 구문을 모르거나 생각하고 싶지 않을때 쓸 수 있습니다.

JPA는 반복적인 CRUD SQL을 처리해준다. JPA는 매핑된 관계를 이용해서 SQL을 생성하고 실행하는데, 개발자는 어떤 SQL이 실행될지 생각만하면 되고, 예측도 쉽게 할 수 있다. 추가적으로 JPA는 네이티브 SQL이란 기능을 제공해주는데 관계 매핑이 어렵거나 성능에 대한 이슈가 우려되는 경우 SQL을 직접 작성하여 사용할 수 있다.


JPA를 사용하여 얻을 수 있는 가장 큰 것은 SQL아닌 객체 중심으로 개발할 수 있다는 것이다. 이에 따라 당연히 생산성이 좋아지고 유지보수도 수월하다. 또한 JPA는 패러다임의 불일치도해결하였다. 예를 들면 JAVA에서는 부모클래스와 자식클래스의 관계 즉, 상속관계가 존재하는데 데이터베이스에서는 이러한 객체의 상속관계를 지원하지 않는다(상속 기능을 지원하는 DB도 있지만 객체 상속과는 다름). 이런 상속관계를 JPA는 아래와 같은 방식으로 해결하였다.
![image](https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/f319ff8c-e131-44b2-aa54-8fbec335bb78)

## ORM (Object Relational Mapping)
객체와 테이블을 매핑해서 패러다임의 불일치를 개발자 대신 해결해준다.

ORM(Object-Relational Mapping)
우리가 일반 적으로 알고 있는 애플리케이션 Class와 RDB(Relational DataBase)의 테이블을 매핑(연결)한다는 뜻이며, 기술적으로는 어플리케이션의 객체를 RDB 테이블에 자동으로 영속화 해주는 것이라고 보면된다.


**객체를 저장하는 코드**
```
jpa.persist(member);    // 저장
```

**객체를 조회하는 코드**
```
Member member = jpa.find(memberId); // 조회
```

## JPA 소개
EJB 3.0에서 하이버네이트를 기반으로 새로운 자바 ORM 기술 표준이 만들어졌는데 이것이 바로 JPA

## 왜 JPA를 사용해야 하는가?
### 생산성
- JPA를 자바 컬렉션에 객체를 저장하듯 JPA에게 저장할 객체를 전달.
- INSERT SQL을 작성하고 JDBC API 사용하는 지루하고 반복적인 일을 JPA가 대신 처리해준다.
- CREATE TABLE같은 DDL문 자동 생성
- 데이터베이스 설계 중심의 패러다임을 객체 설계 중심으로 역전

```
jpa.persist(member);    // 저장
Member member = jpa.find(memberId);     // 조회
```


***

# 라이브러리와 프로젝트 구조

## 메이븐과 사용 라이브러리 관리
### 메이븐
- 자바 어플리케이션은 메이븐 같은 도구를 사용해서 라이브러리를 관리하고 빌드
- 크게 2가지, "라이브러리 관리 기능", "빌드 기능"
- http://maven.apache.org/

### 라이브러리 관리 기능
- 자바 어플리케이션 개발하려면 jar 파일로 된 여러 라이브러리 필요.
- 예전에는 직접 내려 받아 사용.
- 메이븐은 사용할 라이브러리 이름과 버전만 명시하면 라이브러리를 자동으로 내려받고 관리해준다.

### 빌드 기능
- 어플리케이션을 직접 빌드하는 것은 고된 작업.
- 어플리케이션을 빌드하는 표준화된 방법을 제공.

### 메이븐 설정 파일 - pom.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>jpabook</groupId>
    <artifactId>ch02-jpa-start1</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>

        <!-- 기본 설정 -->
        <java.version>1.6</java.version>
        <!-- 프로젝트 코드 인코딩 설정 -->
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

        <!-- JPA, 하이버네이트 버전 -->
        <hibernate.version>4.3.10.Final</hibernate.version>
        <!-- 데이터베이스 버전 -->
        <h2db.version>1.4.187</h2db.version>

    </properties>


    <dependencies>
        <!-- JPA, 하이버네이트 -->
        <dependency>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-entitymanager</artifactId>
            <version>${hibernate.version}</version>
        </dependency>
        <!-- H2 데이터베이스 -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <version>${h2db.version}</version>
        </dependency>
    </dependencies>

</project>
```
### <dependencies>에 사용할 라이브러리 지정
groupId + artifactId + version만 적어주면 라이브러리를 메이븐 공식 저장소에서 내려받아 라이브러리를 추가해준다.

http://www.mvnrepository.com/

### JPA, 하이브네이트(hibernate-entitymanager)
JPA 표준과 하이버네이트를 포함하는 라이브러리 hibernate-entitymanager를 라이브러리로 지정하면 다음 중요 라이브러리를 함께 내려받는다.

- hibernate-core.jar
- hibernate-jpa-2.1-api.jar



자세한 내용은 다음링크 참고
[링크](https://ultrakain.gitbooks.io/jpa/content/)