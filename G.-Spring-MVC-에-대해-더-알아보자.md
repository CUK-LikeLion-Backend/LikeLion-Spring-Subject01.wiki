# MVC란?

- MVC는 Model-View-Controller의 약자입니다.
- 원래는 제록스 연구소에서 일하던 트뤼그베 린즈커그가 처음으로 소개한 개념으로, 데스트톱 어플리케이션용으로 고안되었습니다.
- Model : 모델은 뷰가 렌더링하는데 필요한 **데이터**입니다. 예를 들어 사**용자가 요청한 상품 목록이나, 주문 내역**이 이에 해당합니다.
- View : 웹 애플리케이션에서** 뷰(View)는 실제로 보이는 부분**이며, 모델을 사용해 렌더링을 합니다. 뷰는 JSP, JSF, PDF, XML등으로 결과를 표현합니다.
- Controller : 컨트롤러는 사용자의 **액션에 응답하는 컴포넌트**입니다. 컨트롤러는 모델을 업데이트하고, 다른 액션을 수행합니다.

MVC Model 1 아키텍처
<img width="496" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/bc8b5743-f43d-43e8-8c2c-090bf584ff3b">

MVC Model 2 아키텍처
<img width="507" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/aeeaf74b-c9a7-4258-90b9-47717327c241">

MVC Model2 발전형태
<img width="567" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/7d625b75-5da0-4fae-855c-43563b4f29ea">

Spring Web Module
Model2 MVC 패턴을 지원하는 Spring Module
<img width="429" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/a4113b12-4c1c-4650-a820-763780b73e85">


**핵심 개념** 

- DispatcherServlet
- HandlerMapping
- HandlerAdapter
- ViewResolver

<img width="570" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/f44ba1ed-1e15-4525-98ae-19479132692a">
Spring MVC 기본 동작 흐름
 
### DispatcherServlet

프론트 컨트롤러 (Front Controller)
클라이언트의 모든 요청을 받은 후 이를 처리할 핸들러에게 넘기고 핸들러가 처리한 결과를 받아 사용자에게 응답 결과를 보여준다.
DispathcerServlet은 여러 컴포넌트를 이용해 작업을 처리한다.
<img width="451" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/54814ee3-6463-4c2c-91da-e81ec050e13c">
DispatcherServlet 내부 동작흐름

(자세한 내용은 [이 링크](http://jess-m.tistory.com/15)참고)


