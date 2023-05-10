Welcome to the LikeLion-Spring-Subject01 wiki!

# 스프링의 정의
Spring 이란?

JAVA의 웹 프레임워크로 JAVA 언어를 기반으로 사용한다.
JAVA로 다양한 어플리케이션을 만들기 위한 프로그래밍 틀이라 할 수 있다.

JAVA의 활용도가 높아지면서, JAVA를 이용한 기술이 JSP, Mybatis, JPA 등의 기술이 생겨났다.
Spring은 다른 사람의 코드를 참조하기 쉽고 편리한 구조로
앞서 말한 기술들을 더 쉽게 사용해주는 오픈소스 프레임워크 이다.

# 스프링 부트 ?

스프링 부트는 스프링으로 애플리케이션을 만들 때에 필요한 설정을 간편하게 처리해주는 별도의 **프레임워크**
ex )
![image](https://user-images.githubusercontent.com/79689822/236858269-a6e5d44c-69c1-425b-9997-b6e595413d50.png)


## 왜 스프링부트인가?

## 스프링부트가 왜 마이크로서비스에 적합한가?

## 스프링부트의 용어 알아보기

- Spring Initializr
- Auto Configuration
- Starter Projects

***

# Spring Framework란?

- 엔터프라이즈급 어플리케이션을 구축할 수 있는 가벼운 솔루션이자, 원스-스탑-숍(One-Stop-Shop)
- 원하는 부분만 가져다 사용할 수 있도록 **모듈화가 잘 되어 있습니다.**
- IoC 컨테이너입니다.
- 선언적으로 트랜잭션을 관리할 수 있습니다.
- 완전한 기능을 갖춘 MVC Framework를 제공합니다.
- AOP 지원합니다.
- 스프링은 도메인 논리 코드와 쉽게 분리될 수 있는 구조로 되어 있습니다
<img width="516" alt="image" src="https://user-images.githubusercontent.com/79689822/236860692-d360e9df-855a-4084-9b43-0255aacc3978.png">

# **스프링 프레임워크**의 특징
1. IoC(Inversion of Control, 제어 반전)

개발자는 JAVA 코딩시 new 연산자, 인터페이스 호출, 데이터 클래스 호출 방식으로 객체를 생성, 소멸시킨다.
여기서 IoC란 객체의 생성부터 소멸까지 개발자가 아닌 스프링컨테이너가 대신 해주는 것이다

제어권이 개발자가 아닌 IoC에 있으며,
IoC가 개발자의 코드를 호출해 필요한 객체를 생성, 소멸 하며 생명주기를 관리하는 것이다.

2. DI(Dependency Injection, 의존성 주입)

프로그램에서 구성 요소의 의존 관계가 소스코드 내부가 아닌
외부의 설정 파일을 통해 정의 되는 방식이다.

코드 간의 재사용을 높이고, 소스코드를 다양한 곳에 사용하며 모듈 간의 결합도를 낮출 수 있다.

대표적으로 라이브러리나 API, 프레임워크를 연동 할 때 연결하는 소스코드를 직접 작성하는게 아닌
외부 파일을 연결해 불러오는 방식이다.
3. AOP(Aspect Object Programming, 관점 지향 프로그래밍)

로깅, 트랜잭션, 보안 등 여러 모듈에서 공통적으로 사용하는 기능을 분리하여 관리 할 수 있다.

각각의 클래스가 있다고 가정하자. 각 클래스들은 서로 코드와 기능들이 중복되는 부분이 많다. 코드가 중복될 경우 실용성과 가독성 및 개발 속도에 좋지 않다. 중복된 코드를 최대한 배제하는 방법은 중복되는 기능들을 전부 빼놓은 뒤 그 기능이 필요할때만 호출하여 쓰면 훨씬 효율성이 좋다.

즉, AOP는 여러 객체에 공통으로 적용할 수 있는 기능을 구분함으로써 재사용성을 높여주는 프로그래밍 기법이다.

4. POJO(Plain Old Java Object) 방식

POJO는 Java EE를 사용하면서 해당 플랫폼에 종속되어 있는 무거운 객체들을 만드는 것에 반발하여 나타난 용어이다.

별도의 프레임 워크 없이 Java EE를 사용할 때에 비해 인터페이스를 직접 구현하거나 상속받을 필요가 없어 기존 라이브러리를 지원하기 용이하고, 객체가 가볍다.

즉, getter/setter를 가진 단순한 자바 오브젝트를 말한다.

# 스프링 MVC 전체 구조
## MVC 란
 MVC 란
![image](https://user-images.githubusercontent.com/79689822/236854593-fae96068-da4a-421c-8809-5c5fc8dd6127.png)
MVC는 Model-View-Controller의 약자이며, 어플리케이션을 구성하는 요소를 역할에 따라 세 가지 모듈로 나누어 구분한 패턴이다.
1. Model(모델)

어플리케이션의 데이터이며, 모든 데이터 정보를 가공하여 가지고 있는 컴포넌트이다.
- 사용자가 이용하려는 모든 데이터를 가지고 있어야하며, View(뷰) 또는 Controller(컨트롤러)에 대해 어떠한 정보도 알 수 없어야 한다.
- 변경이 일어나면 처리 방법을 구현해야한다.

2. View(뷰)
시각적인 UI 요소를 지칭하는 용어이다.
- Model(모델)이 가지고 있는 데이터를 저장하면 안된다.
- Model(모델)이나 Controller(컨트롤러)에 대한 정보를 알면 안되며 단순히 표시를 해주는 역할을 가지고 있다.

- 변경이 일어나면 처리 방법을 구현해야한다.

3. Controller(컨트롤러)
Model(모델)과 View(뷰)를 연결해주는 역할을 한다.
- Model(모델) 또는 View(뷰)에 대한 정보를 알아야한다.
- Model(모델) 또는 View(뷰)의 변경을 인지하여 대처를 해야한다.


# spring 동작 순서

![image](https://user-images.githubusercontent.com/79689822/236855130-09bb4df0-cdc7-4738-a502-6231e66a73b1.png)

이 흐름이 spring 동작순서의 전부이다.

1. 핸들러 조회: 핸들러 매핑을 통해 요청 URL에 매핑된 핸들러(컨트롤러)를 조회한다.
2. 핸들러 어댑터 조회: 핸들러를 실행할 수 있는 핸들러 어댑터를 조회한다.
3. 핸들러 어댑터 실행: 핸들러 어댑터를 실행한다.
4. 핸들러 실행: 핸들러 어댑터가 실제 핸들러를 실행한다.
5. ModelAndView 반환: 핸들러 어댑터는 핸들러가 반환하는 정보를 ModelAndView로 변환해서 반환한다.
6. viewResolver 호출: 뷰 리졸버를 찾고 실행한다.
JSP의 경우: InternalResourceViewResolver 가 자동 등록되고, 사용된다.
7. View 반환: 뷰 리졸버는 뷰의 논리 이름을 물리 이름으로 바꾸고, 렌더링 역할을 담당하는 뷰 객체를 반환한다.
JSP의 경우 InternalResourceView(JstlView) 를 반환하는데, 내부에 forward() 로직이 있다.
8. 뷰 렌더링: 뷰를 통해서 뷰를 렌더링 한다.


[이 밖의 스프링 레퍼런스 추천]
- [김영한 스프링 입문](https://www.inflearn.com/course/%EC%8A%A4%ED%94%84%EB%A7%81-%EC%9E%85%EB%AC%B8-%EC%8A%A4%ED%94%84%EB%A7%81%EB%B6%80%ED%8A%B8#curriculum)
- [스프링 공식 docs 한글버전](https://godekdls.github.io/Spring%20Boot/documentation-overview/)
- 이외의 추천할만한 자료 있으면 공유부탁드립니다.

[추가로 알아보면 좋을만한 것]
- spring boot 와 jpa
- spring boot 에서 사용하는 도커
- spring boot 의 프로젝트 빌드
- 테스트 코드
***
1. spring 섹션 n줄 요약.

## spring frame work 의 핵심 기능: 의존성 주입
- @Component, @Autowired, IOC Container, ApplicationContext, Componenet Scan etc...
- 모듈과 스프링 프로젝트를 제공한다. 

## 즉, Spring MVC 는 스프링 모듈이다.
- mvc 는 대부분 dispatcher servelt, ModelAndView, View Resolver 등 스프링 mvc로 어플리케이션을 구축하기위해서는 많은것들을 구성해야한다.

## 이를 해결해주는것이 바로 Spring boot 이다.애플리케이션을 신속하게 구축하게 해준다.
스프링 부트를 사용하면, 위에서 말한 것들을 수동으로 구성할 필요가없다.
스프링 부트는 여러 어플리케이션을 쉽게 구축할 수 있는 다양한 starter Projects를 제공한다.


