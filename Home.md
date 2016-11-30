***
                Spring MVC 프레임워크를 활용한 종합정보 시스템 홈페이지 구현

***
# 개요
1. 프로그램 설명
2. 프로그램 구현 및 동작 순서에 따라서 실행되는 코드설명


***
## 1. 프로그램 설명
이 프로그램은 종합정보 시스템에서 학점 조회 및 수강신청 관련 기능을 구현한 프로그램으로
다음 4가지 기능을 수행 할 수 있게 만들었다.

1.1 학기별 이수 학점 조회 기능 : 학기별 이수학점 조회와 상세보기를 통한 학기별
                               세부 이수 과목을 보여준다.

1.2 이수 구분별 학점 조회 기능 : “일교” ,“핵교A” ,“핵교B”, “전지”, “전선”, “전기” 
                               구분별 학점 조회를 볼 수 있다.

1.3 수강 신청 기능 : 2017 학년도 1학기 수강 신청을 할 수 있다.

1.4 수강 신청 조회 기능 : 수강 신청 내역을 확인 할 수 있다.
***
## 2. 프로그램 구현 및 동작 순서에 따라서 실행되는 코드설명  
**2.1 홈페이지에 접속한다 :**

Tomcat에 의해 맨처음 home.jsp 파일이 실행되어 처음 화면이 나타나게된다.
각 목록별로 ${pageContext.request.contextPath}/url"로 지정해 놓았다

학기별 이수 학점조회 : ${pageContext.request.contextPath}/semesterSearch

구분별 학점 조회 : ${pageContext.request.contextPath}/classificationSearch

수강 신청하기 : ${pageContext.request.contextPath}/enrolment

수강 신청 조회 메뉴 : ${pageContext.request.contextPath}/enrolmentSearch

![](https://github.com/wlstn900/SpringHomework2/blob/master/images/image1.PNG)
***
**2.2 학기별 이수 학점 조회를 눌렀을 때**

home.jsp에서 Controller의 @RequestMapping("/semesterSearch") 부분을 찾아 해당 메소드가 동작한다. 
![](https://github.com/wlstn900/SpringHomework2/blob/master/images/image2.PNG)