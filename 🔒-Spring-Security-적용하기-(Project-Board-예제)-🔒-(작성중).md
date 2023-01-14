### 👀 들어가기 전에..
>#### 스프링 시큐리티에 대한 키워드
>접근 주체 ( Principal ) : 보호된 대상에 접근하는 클라이언트<br>
>인증 ( Authentication ) : 현재 유저가 누구인지 확인 / 애플리케이션의 작업을 수행할 수 있는 주체임을 증명하는 과정<br>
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
### 🔐 SecurityConfig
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
### 🔑 record BoardPrincipal
설정을 더 해주기 전에 UserDetails 인터페이스를 적용한 record를 만들어준다!     
userAccountRepository에서 정보를 가져와야 보안쪽에서 얘가 사용자 권한을 줘도 되는 애인지 아닌지를 판단 할 것이다.    
findById에서 username을가져온뒤 UserAccountDto::from으로 mapping 받아온 것을 BoardPrinciapal로 받아온다.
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
유저의 구체적인 정보와 권한을 작성했으며 UserAccountDto에서 받아온 데이터로 BoardPrincipal로 만드는 팩토리 메소드와 BoardPrincipal을 UserAccountDto로 만드는 메소드도 구한다.
### 🔐 다시 SecurityConfig
```java
// 이제 이 Optional에서 가져온 유저의 디테일한 정보까지 인증 구현에 사용할 수 있게 된다.
    @Bean
    public UserDetailsService userDetailsService(UserAccountRepository userAccountRepository){
        return username -> userAccountRepository
                .findById(username)          // Optional<UserAccount>
                .map(UserAccountDto::from)   // Optional<UserAccountDto>
                .map(BoardPrincipal::from)   // Optional<BoardPrincipal>
                .orElseThrow(() -> new UsernameNotFoundException("유저를 찾을 수 없습니다 - username: " + username));
    }
// 패스워드 인코더 설정을 팩토리메소드에 있는 createDelegatingPasswordEncoder()로 위임해서 가져온다.
    @Bean
    public PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }

```
### 🎻 JPAConfig
#### 설정 전 모습
초반에 auditorAware설정을 통해서 사용자 데이터를 임의로 설정
```java
@Bean
public AuditorAware<String> auditorAware(){
    return () -> Optional.of("관리자");    // 스프링 시큐리티로 인증 기능을 붙이게 될 때 수정할거임
}
```
#### 설정 후 모습
이제 사용자의 데이터를 userAccountRepository를 통해서 받아오기 때문에 수정
```java
@EnableJpaAuditing
@Configuration
public class JpaConfig {
    @Bean
    public AuditorAware<String> auditorAware(){

        return () -> Optional.ofNullable(SecurityContextHolder.getContext()) //Optional<SecurityContext>
                .map(SecurityContext::getAuthentication)                     //Optional<Authentication>
                .filter(Authentication::isAuthenticated)                     //필터를 통해 인증여부 확인
                .map(Authentication::getPrincipal)                           //Optional<Object>
                .map(BoardPrincipal.class::cast)                             //Optional<BoardPrincipal>
                .map(BoardPrincipal::getUsername);                           //Username 리턴
    }
}
```
* Spring security를 사용하게 되면, security와 관련된 정보를 가지고 있는 SecurityContextHolder
* SecurityContextHolder.getContext를 통해 SecurityContext를 불러온다.
* SecurityConetxt에서 Authentication 정보를 가져오면서 로그인이 되었는지를 확인하는 과정을 거친 뒤 에 로그인 정보인 Principal을 가져오게 된다.
*  BoardPrincipal을 만든 이유!! 여기서 username을 가져오면서 정보를 리턴!

### ⚙ DataRestConfig
* data rest 기본 설정은 id를 감추는 것인데, 회원 계정에 한해서 userId가 노출되게 함 
* 타임리프에 id를 찍어주기 위해 사용!
```java
Configuration
public class DataRestConfig {   
    @Bean
    public RepositoryRestConfigurer repositoryRestConfigurer(){
        return RepositoryRestConfigurer.withConfig((config, cors) ->
            config.exposeIdsFor(UserAccount.class)
        );
    }
}
```

### 🎄 컨트롤러: 인증이 필요한 곳에는 @AuthenticationPrincipal BoardPrincipal boardPrincipal 매개변수를 추가한다!
(ex)ArticleController
```java
@PostMapping("/{articleId}/delete")
    public String deleteArticle(@PathVariable Long articleId,
                                @AuthenticationPrincipal BoardPrincipal boardPrincipal
    ){
      
        
        articleService.deleteArticle(articleId, boardPrincipal.getUsername());

        return "redirect:/articles";
    }
@PostMapping("/{articleId}/form")
    public String updateArticle(@PathVariable Long articleId, ArticleRequest articleRequest,
                                @AuthenticationPrincipal BoardPrincipal boardPrincipal
    ){
        articleService.updateArticle(articleId,articleRequest.toDto(boardPrincipal.toDto()));
        return "redirect:/articles/" + articleId;
    }
@PostMapping("/form")
    public String postNewArticle(ArticleRequest articleRequest,
                                 @AuthenticationPrincipal BoardPrincipal boardPrincipal
    ){
        
        articleService.saveArticle(articleRequest.toDto(boardPrincipal.toDto()));
        return "redirect:/articles";
    }
```
(ex)ArticleCommentController
```java
 @PostMapping("/new")
    public String postNewArticleComment(ArticleCommentRequest articleCommentRequest,
                                        Long articleId,
                                        @AuthenticationPrincipal BoardPrincipal boardPrincipal
                                        ) {
        articleCommentService.saveArticleComment(articleCommentRequest.toDto(boardPrincipal.toDto()));
        return "redirect:/articles/" + articleCommentRequest.articleId();
    }

    @PostMapping("/{commentId}/delete")
    public String deleteArticleComment(@PathVariable Long commentId,
                                       Long articleId,
                                       @AuthenticationPrincipal BoardPrincipal boardPrincipal
    ){
        articleCommentService.deleteArticleComment(commentId, boardPrincipal.username());

        
        return "redirect:/articles/" + articleId ;
    }
```
### 🎁 서비스: 수정과 삭제 관련 내용을 수정
(ex)ArticleService
updateArticle을 보면 파라미터가 articleId, ArticleDto만 있지 유저의 정보는 추가되어있지 않은 모습이다. 따라서 작성된 게시글 작성자의 id와 인증된 사용자의 id가 같은 경우에만 수정을 할수 있어야 한다.
```java
 public void updateArticle(Long articleId,ArticleDto dto) {
        try {
            Article article = articleRepository.getReferenceById(articleId);
            UserAccount userAccount = userAccountRepository.getReferenceById(dto.userAccountDto().userId());

            if(article.getUserAccount().equals(userAccount)) {
                if (dto.title() != null) {
                    article.setTitle(dto.title());
                }
                if (dto.content() != null) {
                    article.setContent(dto.content());
                }
                article.setHashtag(dto.hashtag());
            }
        } catch (EntityNotFoundException e) {
            log.warn("게시글 업데이트 실패. 게시글을 수정하는데 필요한 정보를  찾을수 없습니다 - {}", e.getLocalizedMessage());
        }
    }
```
(ex)ArticleCommentService
```java
public void deleteArticleComment(Long articleCommentId, String userId){
        articleCommentRepository.deleteByIdAndUserAccount_UserId(articleCommentId,userId);
    }
```
### header.html과 header.th.xml 
#### html
```html
 <div class="text-end">
      <span id="username" class="text-white me-2">username</span>
      <a role="button" id="login" class="btn btn-outline-light me-2">Login</a>
      <a role="button" id="logout" class="btn btn-outline-light me-2"></a>
 </div>
```
#### th.xml
```xml
<?xml version="1.0"?>
<thlogic xmlns:th="http://www.thymeleaf.org">
    <attr sel="#home" th:href="@{/}"/>
    <attr sel="#hashtag" th:href="@{/articles/search-hashtag}"/>
    <attr sel="#username" sec:authorize="isAuthenticated()" sec:authentication="name"/>
    <attr sel="#login" sec:authorize="!isAuthenticated()" th:href="@{/login}"/>
    <attr sel="#logout" sec:authorize="isAuthenticated()" th:href="@{/logout}"/>
</thlogic>
```

### 로그인 시도
로그인으로 들어가서 유저 계정과 비밀번호를 입력해 들어가면 에러가 난다.
![image](https://user-images.githubusercontent.com/114373450/212474872-7c13a354-60f6-4b2b-8ae5-0ceb05d10dab.png)<br>
데이터 암호화 때문에 PasswordEncoder에 id가 null로 나타났다.   
테스트 단계에서는 data.sql에 {noop}를 붙여준다. 그래서 비밀번호가 그대로 보여지게 설정한다. -> 로그인 성공!


### index.th.xml
로그인이 되어있는 경우에만 글을 쓸수 있도록 게시판 페이지의 글쓰기 버튼을 인증 여부에 따라 나타나거나 사라지게 설정
```xml
<attr sel="#write-article" sec:authorize="isAuthenticated()" th:href="@{/articles/form}"></attr>
```

### detail.th.xml
게시글 페이지의 수정과 삭제버튼은 게시글 작성자와 인증 사용자가 같은 경우에만 나타나게 설정해서 다른 사람들이 수정,삭제를 할수 없게 설정
```xml
<attr sel="#article-buttons" th:if="${#authorization.expression('isAuthenticated()')} and *{userId} == ${#authentication.name}">
<attr sel="#delete-article-form" th:action="'/articles/' + *{id} + '/delete'" th:method="post">
<attr sel="#update-article" th:href="'/articles/' + *{id} + '/form'" />
</attr>
...

<attr sel="div/small/time" th:datetime="${articleComment.createdAt}"
th:text="${#temporals.format(articleComment.createdAt, 'yyyy-MM-dd HH:mm:ss')}"/>
<attr sel="div/p" th:text="${articleComment.content}"/>
<attr sel="button" th:if="${#authorization.expression('isAuthenticated()')} and ${articleComment.userId} == ${#authentication.name}" />
```
### 수정기능 오류 해결
userAccount 도메인에서 equals()에 오류가 생긴것을 발견했다. userId를 비교하는 내용에서 that.id 같은 표현이 본래의 역할을 수행하고 있지 않아서 userId비교가 되지 않아서 수정되지 않은 것이다. 따라서 제대로 getter를 사용해서 값을 불러오게 수정했고 이름또한 that으로 통일 시켰다.
#### Article
```java
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof Article that) ) return false;
        return id != null && id.equals(that.getId());
    }
```
#### ArticleComment
```java
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof ArticleComment that)) return false;
        return id != null && id.equals(that.getId());
    }
```
#### UserAccount
```java
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof UserAccount that)) return false;
        return userId != null && userId.equals(that.getUserId());
    }
```
### 출처
[게시판-만들기-인증-기능-구현](https://velog.io/@jhs000123/%EA%B2%8C%EC%8B%9C%ED%8C%90-%EB%A7%8C%EB%93%A4%EA%B8%B0-%EC%9D%B8%EC%A6%9D-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84)
[게시판-만들기-인증기능-구현-뷰](https://velog.io/@jhs000123/%EA%B2%8C%EC%8B%9C%ED%8C%90-%EB%A7%8C%EB%93%A4%EA%B8%B0-%EC%9D%B8%EC%A6%9D%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84-%EB%B7%B0)