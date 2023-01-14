### 🐘 build.gradle
스프링 시큐리티 관련해서 gradle에 추가하기 위해 [spring initializr](https://start.spring.io/)에 접속하였다.
![image](https://user-images.githubusercontent.com/114373450/212470609-1f3b7561-3b67-47c2-96f9-7c884b8e9151.png)<br>
타임리프에서 연동해서 쓰기때문에 타임리프와 시큐리티를 등록한 후 explore한다.
![image](https://user-images.githubusercontent.com/114373450/212470627-67ca8cd9-fede-45c9-950c-693d3aed2850.png)<br>
이중에서 우리는 중복없이 가져오기 위해 아래 두개의 의존성을 추가해주었다.
```gradle
implementation 'org.springframework.boot:spring-boot-starter-security'
implementation 'org.thymeleaf.extras:thymeleaf-extras-springsecurity5'
```
### SecurityConfig
#### 설정 전 모습
설정을 안해주면 모든페이지가 잠기기때문에, 간단하게 설정한 모습!
```java
@Configuration
public class SecurityConfig {
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        return http
                .authorizeRequests(auth -> auth.anyRequest().permitAll())
                .formLogin().and()
                .build();
    }
```
#### 설정 후 모습
```java
```
### DataRestConfig


### 