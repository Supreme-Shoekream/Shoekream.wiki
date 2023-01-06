```
debug: false  # true로 하면 오류가 났을 때 배포상태라면 보안상 취약해짐 모든
management.endpoints.web.exposure.include: "*" # spring-boot-actuator 엔드포인트 설정

logging:
  level:
    com.koreait.projectboard: debug   # 필요한 부분만 로그가 뜨도록 함
    org.springframework.web.servlet: debug
    org.hibernate.type.descriptor.sql.BasicBinder: trace

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/aidev
    username: root
    password: wndms3124
    driver-class-name: com.mysql.cj.jdbc.Driver   # DB설정
  jpa:
    defer-datasource-initialization: true   # data.sql가 실행되기를 원한다면
    hibernate.ddl-auto: create              # 테이블 생성관련 설정(아래 참고)
    show-sql: true                          # Hibernate가 DB에 날리는 모든 쿼리를 보여준다.
    properties:
      hibernate.format_sql: true             # SQL 정리되게 보여주기
      hibernate.default_batch_fetch_size: 100 #복잡한 조회쿼리 작성시 지연로딩으로 발생해야 하는 쿼리를 IN절로 한번에 모아보내는 기능
  sql.init.mode: always
  data.rest:
    base-path: /api
    detection-strategy: annotated #어노테이션을 걸어논 아이만 api에 접근가능 - repo에 어노테이션 추가!
  thymeleaf3.decoupled-logic: true #thymeleaf 구문을 따로 분리시켜서 작성하고, index를 순수 마크업 상태로 유지시키는 방법

server.port: 8989
```
jpa.hibernate.ddl-auto: 속성 종류
- create: 기존테이블 삭제 후 다시 생성 (DROP + CREATE)
- create-drop: create와 같으나 종료시점에 테이블 DROP
- update: 변경분만 반영(운영DB에서는 사용하면 안됨)
- validate: 엔티티와 테이블이 정상 매핑되었는지만 확인
- none: 사용하지 않음(사실상 없는 값이지만 관례상 none이라고 한다.)        
 개발 초기 단계는 create 또는 update
 테스트 서버는 update 또는 validate
 스테이징과 운영 서버는 validate 또는 none