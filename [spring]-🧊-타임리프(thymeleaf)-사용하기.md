# 시작하기
### Dependency 추가
    build.gradle 파일의 Dependency에 추가 (라이브러리 사용)   
        implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
### 코드 추가하기
    해당 코드를 선언하여 사용   
        <html lang="ko" xmlns:th="http://www.thymeleaf.org"   

# Thymeleaf 문법
### th:text
    * JSP의 EL 표현식인 ${}와 마찬가지로 타임리프도 ${} 표현식을 사용해서 컨트롤러에서 전달받은 데이터에 접근할 수 있다.
    * 해당 속성은 일반적인 텍스트 형식으로 화면에 출력한다.
### th:fragment

### th:block
### th:replace
### th:href
### th:action
### th:object
### th:field
### th:checked
### th:if, th:unless
### th:each
### th URI GET 파라미터 추가 방식