과제 수행을 위한 테이블 생성 방법 안내입니다.
MySql Workbench 혹은 IntelliJ 자체 내장 DB연결을 통해 테이블 생성이 가능합니다.
이 글에서는 MySQL WorkBench 를 이용하여 테이블을 생성해보겠습니다.


! 만약 mysql workbench 설치가 되어있지 않다면 아래 링크 참조하세요
[workbench 설치](https://blog.naver.com/tipsware/221303732044)

# 1. MySQL Workbench 실행
workbench 프로그램을 설치했다면, 시작 메뉴에 아래와 같이 프로그램이 추가되어있기 때문에, 'MySQL Workbench 8.0 (본인 설치한 버전) CE' 프로그램을 선택해서 실행하면 됩니다.
<img width="604" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/6f88dff5-03a1-4052-8117-0080f47b97c7">

# 2. MySQL 에 접속하기
<img width="451" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/c7b4525b-015b-4d77-a250-adc818806d1d">

MYSQL 을 설치할때 입력했던 root 계정에 대한 암호를 'password'항목에 입력하고, 'OK' 버튼을 누르면됩니다.
<img width="275" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/1f18bb4d-d7f1-4892-8e19-5b275c266e2d">

# 3. Schema(스키마, 데이터베이스)만들기
프로젝트를 위해서 데이터베이스를 구성하겠다고 마음을 먹었다면, 제일 먼저 해야할 작업이 스키마 생성하여 그 스키마에 프로젝트에 사용할 데이터구조를 정의하는 것 입니다.
접속하면 아래와 같은 화면이 출력됩니다.
<img width="457" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/12f1f5f4-626d-4fe6-9be3-c2fde2da07d8">

스키마를 추가하려면, 원통모양의 아이콘을 선택합니다.
<img width="572" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/1bcef295-ea94-4c9d-bab3-3897a03930b9">

스키마에 관한 기본 정보를 입력하고 Apply 버튼을 눌러서 스키마를 생성하면 됩니다.
<img width="578" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/7ae4ee8d-f61e-42af-836b-d18a9198f3f8">

생성하려는 스키마가 맞는지 한번더 확인하고 apply 하면 됩니다.

<img width="578" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/827a348c-b127-4cca-8bbd-e22f7abc7b09">
위 창에서 출력되는 소스가 SQL  기반 명령문이기 때문에, 이 명령문을 기억해두면 나중에 해당 프로그램을 사용하지 않고, 명령문만으로 테이블 생성, 조회, 등등의 여러 명령을 이용할 수 있습니다.

설정한 이름의 스키마가 성공적으로 생성되었다면 아래의 그림처럼 Schemas 목록에 추가됩니다.
<img width="178" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/7d6919fb-26f3-425e-9d41-4885bce90592">

# 4. 스키마에 테이블 추가하기
Tables 항목을 마우스로 우클릭하여 출력되는 메뉴에서 Create Tables 항목을 선택하면됩니다.
<img width="214" alt="image" src="https://github.com/CUK-LikeLion-Backend/LikeLion-Spring-Subject01/assets/79689822/e45df4d5-b147-42c6-aa7b-ee165e9b994c">

자세한 사항은 다음 글을 참고해주세요
[참고](https://m.blog.naver.com/tipsware/221304314735)
