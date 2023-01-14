### 👀 들어가기 전에..
>#### 스프링 시큐리티에 대한 키워드
>접근 주체 ( Principal ) : 보호된 대상에 접근하는 클라이언트<br>
>인증 ( Authentication ) : 현재 유저가 누구인지 확인 / 애플리케이션의 작업을 수행할 수 있는 주체임을 증명하는 과정<br>
>ex ) HTTP Basic Authentication 폼 로그인
>인가 ( Authorize ) : 현재 유저가 어떤 서비스, 페이지에 접근할 수 있는 권한이 있는지 검사<br>
>권한 ( Authorization ) : 인증된 주체가 애플리케이션의 동작을 수행할 수 있도록 허락되있는지를 결정<br>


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
설정을 안해주면 무작정 로그인 페이지가 나타나기 때문에 그것을 막기위해 간단하게 설정한 모습!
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
mvcMatchers{ }.permitAll() 이 안에 로그인 없이 들어갈 수 있는 페이지를 적는다.

```java
@Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                .authorizeHttpRequests(auth -> auth
                        .mvcMatchers(
                                HttpMethod.GET,
                                "/",
                                "articles",
                                "/articles/search-hashtag"
                        ).permitAll()
                        .anyRequest().authenticated()
                )
                .formLogin();

        return  http.build();
    }
```
### DataRestConfig


### 