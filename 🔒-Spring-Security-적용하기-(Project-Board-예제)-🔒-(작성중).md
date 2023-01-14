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
>※ antMatchers, mvcMatchers 차이
>특정경로 지정해서 권한을 설정할때 antMatchers, mvcMatchers가 있는데 antMatchers는 URL 매핑 할때 개미패턴, mvcMatchers는 mvc패턴이다. antMatchers(”/info”) 하면 /info URL과 매핑 되지만 mvcMatchers(”/info”)는 /info/, /info.html 이 매핑이 가능하다.
>* http.authorizeRequests() 메서드로 특정한 경로에 특정한 권한을 가진 사용자만 접근할 수 있도록 설정할 수 있다.
>* mvcMatchers() : 특정 경로를 지정해서 권한 설정 가능
>* formLogin() : 인증이 필요한 요청은 스프링시큐리티에서 사용하는 기본 Form Login Page 사용
* .authorizeRequests() : 요청에 대한 권한을 지정할 수 있다.
* .anyRequest().authenticated() : 인증이 되어야 한다는 이야기이다.
* .anonymous() : 인증되지 않은 사용자도 접근할 수 있다.
* .fullyAuthenticated() : 완전히 인증된 사용자만 접근할 수 있다.
* .hasRole() or hasAnyRole() : 특정 권한을 가지는 사용자만 접근할 수 있다.
* .hasAuthority() or hasAnyAuthority() : 특정 권한을 가지는 사용자만 접근할 수 있다.
* .hasIpAddress() : 특정 아이피 주소를 가지는 사용자만 접근할 수 있다.
* .access() : SpEL? 표현식에 의한 결과에 따라 접근할 수 있다.
* .not() : 접근 제한 기능을 해제
* .permitAll() or denyAll() : 접근을 전부 허용하거나 제한한다.
* .rememberMe() : 로그인한 사용자만 접근할 수 있다. 리멤버기능 
```java
@Configuration
public class SecurityConfig {
 @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeRequests(auth -> auth
                        .requestMatchers(PathRequest.toStaticResources().atCommonLocations()).permitAll()
                        .mvcMatchers(
                                HttpMethod.GET,
                                "/",
                                "/articles",
                                "/articles/search-hashtag"
                        ).permitAll()
                        .anyRequest().authenticated()

                )
                .formLogin().and()
                .logout()
                    .logoutSuccessUrl("/")      //로그아웃 페이지
                    .and()
                .build();
    }
    
}
```
### record BoardPrincipal
설정을 더 해주기 전에 UserDetails 인터페이스를 적용한 record를 만들어준다!
userAccountRepository에서 정보를 가져와야 보안쪽에서 얘가 사용자 권한을 줘도 되는 애인지 아닌지를 판단 할 것이다. findById에서 username을가져온뒤 UserAccountDto::from으로 mapping 받아온 것을 BoardPrinciapal로 받아온다.
```java
package com.koreait.projectboard.dto.security;

import com.koreait.projectboard.dto.UserAccountDto;
import lombok.Getter;
import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import java.util.Collection;
import java.util.Set;
import java.util.stream.Collectors;

public record BoardPrincipal(
        String username,
        String password,
        Collection<? extends GrantedAuthority> authorities,
        String email,
        String nickname,
        String memo
) implements UserDetails {

    public static BoardPrincipal of(String username, String password, String email, String nickname, String memo){
        Set<RoleType> roleTypes = Set.of(RoleType.USER);
        return new BoardPrincipal(
                username,
                password,
                roleTypes.stream().map(RoleType::getName)
                        .map(SimpleGrantedAuthority::new)
                        .collect(Collectors.toUnmodifiableSet()),
                email,
                nickname,
                memo
        );
    }

    public static BoardPrincipal from(UserAccountDto dto){
        return BoardPrincipal.of(
                dto.userId(),
                dto.userPassword(),
                dto.email(),
                dto.nickname(),
                dto.memo()
        );
    }

    public UserAccountDto toDto(){
        return UserAccountDto.of(
                username,
                password,
                email,
                nickname,
                memo
        );
    }


    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return authorities;
    }

    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return username;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }

    public enum RoleType {
        USER("ROLE_USER");

        @Getter private final String name;

        RoleType(String name){
            this.name = name;
        }
    }
}
```
### 
### DataRestConfig


