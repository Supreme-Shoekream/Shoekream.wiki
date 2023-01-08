# 시작하기
### Dependency 추가
    build.gradle 파일의 Dependency에 추가 (라이브러리 사용)   
        implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
### 코드 추가하기
    해당 코드를 선언하여 사용   
        <html lang="ko" xmlns:th="http://www.thymeleaf.org"   

# Thymeleaf 문법
### th:text
    * JSP의 EL 표현식인 ${}와 마찬가지로 타임리프도 ${} 표현식을 사용해서 컨트롤러에서 전달받은 데이터에 접근
    * 해당 속성은 일반적인 텍스트 형식으로 화면에 출력
    * th:text="${attributeName}" -> controller에서 모델맵으로 저장한 attributeName사용
    *    <attr sel=".name" th:text="${address.name}"/>
### th:fragment
    * 공통되는 사용되는 레이아웃을 분리해 최소화 하여 사용
    *    <header th:fragment="header"> -> fragment html 파일에서 fragment 지정
### th:replace
    *  fragment 지정한 레이아웃을 불러온다
    *    <header th:replace="/header::header"/>
### th:value
    * 엘리먼트들의 value값을 지정한다.
    *    <input type="text" th:value="${data.idx}"/>
    *    <attr sel=".name" th:value="${data.idx}"
### th:href
    * a태그와 같이 특정 위치로 이동
    *    <a th:href="@{/my/address}">
    * 파라미터 값을 추가 가능
    *    <a th:href="@{/my/address(idx=1)}">
    * 파라미터값이 여러개인 경우 쉼표로 구분
    *    <a th:href="@{/my/address(idx=1, action='show_all')}">
    * 서버에서 받아온 값을 바로 파라미터로 주는 방법
    *    <a th:href="@{/my/address(idx=${address.name})}">
### th:object
    * 커맨드 객체를 지정
    * 해당 오브젝트 정보를 model에 담아서 넘겨주어야 함
### th: field
    * HTML 태그의 id, name, value 속성을 자동으로 만듬
    * value는 모델맵에 저장된 값을 사용
    *    th:field="*{address.name}"
### th:checked
    * 동적인 radiobox
    *    th:checked="${address.addressBasic == true}"
### th:if, th:unless
    * if문 - th:if="${address.addressBasic == true}"
    * else문 - th:unless="${address.addressBasic == true}"
### th:each
    * 특정 요소를 for문처럼 반복하는 방법
    *    th:each="address : ${address}"