# JPA란 무엇인가?
JPA (Java Persisitence API)는 자바 진영의 ORM 기술 표준.

어플리케이션과 JDBC 사이에서 동작
![image](https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/ea00b10a-f144-440e-bdbd-29bb9f889b37)

## ORM (Object Relational Mapping)
객체와 테이블을 매핑해서 패러다임의 불일치를 개발자 대신 해결해준다.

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