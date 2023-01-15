![image](https://user-images.githubusercontent.com/97867479/212458477-3e5cc43d-ba6a-4845-b6a2-b5708f6ef8b0.png)


# Controller란
사용자의 요청(Request)을 처리 한 후 지정된 뷰에 모델 객체를 넘겨주는 역할이다. 즉 사용자의 요청이 진입하는 지점이며 요청에 따라 어떤 처리를 할지 결정을 Service에 넘겨주고 그 후 Service에서 실질적으로 처리한 내용을 View에게 넘겨준다.

## @RequestMapping
우리는 특정 uri로 요청을 보내면 Controller에서 어떠한 방식으로 처리할지 정의를 한다.
<br>
이때 들어온 요청을 특정 메서드와 매핑하기 위해 사용하는 것이 @RequestMapping이다.
<br>
[@RequestMapping](https://mungto.tistory.com/436)

## @RequiredArgsConstructor
이 어노테이션을 사용하면 간단한 방법으로 생성자 주입을 해줄 수 있다

생성자:
* private final ArticleService articleService;
* private final PaginationService paginationService;

## @PathVariable
@RequestParam과 @RequestBody, @PathVariable 모두 form 태그에서 데이터를 전달할 때 컨트롤러에서 데이터를 인자에 할당하는 대표적인 방법이다.
* @PathVariable URI 변수 처리 (하나의 데이터, 객체를 GET 할 때 사용)
* @RequestBody JSON 처리 (데이터를 저장할 때 사용)

## @AuthenticationPrincipal
인증된 세션유저를 가져오기 위해 @AuthenticationPrincipal 어노테이션을 통해 BoardPrincipal를 구현한 유저 객체를
주입할 때 사용

## ModelMap
@RequestMapping 메서드로 ModelAndView, Model, Map을 리턴하는 경우 모델 데이터가 뷰(view)에 전달된다
이때 ModelMap Class는 View에 data를 심어 같이 전달해준다.
<br>
[Model, ModelMap, ModelAndView 차이점](https://javaoop.tistory.com/56)

# 1. ArticleController
```
@RequestMapping("articles")
@Controller
@RequiredArgsConstructor
public class ArticleController {

    private final ArticleService articleService;
    private final PaginationService paginationService;

    @GetMapping("/{articleId}/form")
    public String updateArticleForm(@PathVariable Long articleId, ModelMap map){
        ArticleResponse article = ArticleResponse.from(articleService.getArticle(articleId));
        map.addAttribute("article", article);
        map.addAttribute("formStatus", FormStatus.UPDATE);
        return "articles/form";
    }

    @PostMapping ("/{articleId}/form")
    public String updateArticle(
        @PathVariable Long articleId,
        @AuthenticationPrincipal BoardPrincipal boardPrincipal,
        ArticleRequest articleRequest
    ) {
            articleService.updateArticle(articleId, articleRequest.toDto(boardPrincipal.toDto()));
            return "redirect:/articles/" + articleId;
    }

    @PostMapping("/{articleId}/delete")
    public String deleteArticle(
            @PathVariable Long articleId,
            @AuthenticationPrincipal BoardPrincipal boardPrincipal
    ) {
        articleService.deleteArticle(articleId, boardPrincipal.getUsername());
        return "redirect:/articles";
    }
}
```

# 서비스란
Service는 알맞은 정보를 가공하여 Controller에게 데이터를 넘긴다

## @Transactional
모든 작업들이 성공적으로 완료되어야 작업 묶음의 결과를 적용하고, 어떤 작업에서 오류가 발생했을 때는 이전에 있던 모든 작업들이 성공적이었더라도 없었던 일처럼 완전히 되돌리는 것
<br>
[트랜잭션(Transaction)이란?](https://tecoble.techcourse.co.kr/post/2021-05-25-transactional/)
<br>
[@Transaction(readOnly = true) 읽기전용 존재 이유](https://cupeanimus.tistory.com/90)
<br>
[:: 이중콜론](http://yoonbumtae.com/?p=2776)

# 2. ArticleService
```
    @Transactional(readOnly = true)
    public ArticleDto getArticle(Long articleId){
        return articleRepository.findById(articleId)
                .map(ArticleDto::from)
                .orElseThrow(() -> new EntityNotFoundException("게시글이 없습니다 - articleId: " + articleId));
    }

    public void updateArticle(Long articleId, ArticleDto dto){
        try{
            Article article = articleRepository.getReferenceById(articleId);
            if(dto.title() != null) { article.setTitle(dto.title());}
            if(dto.content() != null) { article.setContent(dto.content());}
            article.setHashtag(dto.hashtag());
        }catch(EntityNotFoundException e){
            log.warn("게시글 업데이트 실패. 게시글을 찾을 수 없음 - dto: {}", dto);
        }
    }

    public void deleteArticle(long articleId, String userId) {
        articleRepository.deleteByIdAndUserAccount_UserId(articleId, userId);
    }
```

# Repository란
Entity에 의해 생성된 DB에 접근하는 메서드 들을 사용하기 위한 인터페이스

# 3. ArticleRepository
```
@RepositoryRestResource
public interface ArticleRepository extends
        JpaRepository<Article, Long>{

    void deleteByIdAndUserAccount_UserId(Long articleId, String userid);
}
```

# 4. BoardPrincipal(record)
```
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

# 5. ArticleDto
```
public record ArticleDto(
        Long id,
        UserAccountDto userAccountDto,
        String title,
        String content,
        String hashtag,
        String createdBy,
        LocalDateTime createdAt,
        String modifiedBy,
        LocalDateTime modifiedAt
) {
    public static ArticleDto of(UserAccountDto userAccountDto, String title, String content, String hashtag){
        return new ArticleDto(null, userAccountDto, title, content, hashtag, null, null, null, null);
    }
    public static ArticleDto of(Long id, UserAccountDto userAccountDto, String title, String content, String hashtag, String createdBy, LocalDateTime createdAt, String modifiedBy, LocalDateTime modifiedAt){
        return new ArticleDto(id, userAccountDto, title, content, hashtag, createdBy, createdAt, modifiedBy, modifiedAt);
    }

    public static ArticleDto from(Article entity){
        return new ArticleDto(
                entity.getId(),
                UserAccountDto.from(entity.getUserAccount()),
                entity.getTitle(),
                entity.getContent(),
                entity.getHashtag(),
                entity.getCreatedBy(),
                entity.getCreatedAt(),
                entity.getModifiedBy(),
                entity.getModifiedAt()
        );
    }

    public Article toEntity(UserAccount userAccount){
        return Article.of(
                userAccount,
                title,
                content,
                hashtag
        );
    }
}
```

# 6. form.html
```
<header id="article-form-header" class="py-5 text-center">
      <h1>게시글 작성</h1>
</header>

<form id="article-form">
      <div class="row mb-3 justify-content-md-center">
        <label for="title" class="col-sm-2 col-lg-1 col-form-label text-sm-end">제목</label>
        <div class="col-sm-8 col-lg-9">
          <input type="text" class="form-control" id="title" name="title" required>
        </div>
      </div>
      <div class="row mb-3 justify-content-md-center">
        <label for="content" class="col-sm-2 col-lg-1 col-form-label text-sm-end">본문</label>
        <div class="col-sm-8 col-lg-9">
          <textarea class="form-control" id="content" name="content" rows="5" required></textarea>
        </div>
      </div>
      <div class="row mb-4 justify-content-md-center">
        <label for="hashtag" class="col-sm-2 col-lg-1 col-form-label text-sm-end">해시태그</label>
        <div class="col-sm-8 col-lg-9">
          <input type="text" class="form-control" id="hashtag" name="hashtag">
        </div>
      </div>
      <div class="row mb-5 justify-content-md-center">
        <div class="col-sm-10 d-grid gap-2 d-sm-flex justify-content-sm-end">
          <button type="submit" class="btn btn-primary" id="submit-button">저장</button>
          <button type="button" class="btn btn-secondary" id="cancel-button">취소</button>
        </div>
      </div>
    </form>
```

[Thymeleaf 기본문법](https://eblo.tistory.com/55)
[Thymeleaf 기본문법(영문)](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html)

Conditional operators:
<br>
If-then: (if) ? (then)
<br>
If-then-else: (if) ? (then) : (else)
<br>
Default: (value) ?: (defaultvalue)
<br>
No-Operation: _  "do nothing"

# 7. form.th.xml
```
<attr sel="#article-form-header/h1" th:text="${formStatus} ? '게시글 ' + ${formStatus.description} : _"/>

    <attr sel="#article-form" th:action="${formStatus?.update} ? '/articles/' + ${article.id} + '/form' : '/articles/form'" th:method="post">
        <attr sel="#title" th:value="${article?.title} ?: _"/>
        <attr sel="#content" th:value="${article?.content} ?: _"/>
        <attr sel="#hashtag" th:value="${article?.hashtag} ?: _"/>
        <attr sel="#submit-button" th:text="${formStatus?.description} ?: _"/>
        <attr sel="#cancel-button" th:onclick="'history.back()'"/>
```

th.xml에서 첫줄의 의미는

`<attr sel="#article-form-header/h1" th:text="${formStatus} ? '게시글 ' + ${formStatus.description} : _"/>`

html를 보면 article-form-header란 아이디를 가진 h1에는 "게시글 작성" 이라고 쓰여져 있다. 
아래 FormStatus enum Type에 가서 상황과 상태에 알맞게 description 쓰여진 "저장" 또는 "수정"으로 바꿔준다

ArticleController로 돌아가보면
<br>
게시글 수정에는 "update(수정)",
<br>
* map.addAttribute("formStatus", FormStatus.UPDATE);
<br>
게시글 등록에는 "create(저장)" 으로 표시되게 하였다
<br>
* map.addAttribute("formStatus", FormStatus.CREATE);

![image](https://user-images.githubusercontent.com/97867479/212473567-e190c580-a04d-4631-93b0-8494faddff01.png)

![image](https://user-images.githubusercontent.com/97867479/212473492-fee1ec53-0f04-462b-9aa7-10fe7cb290f7.png)

# 8. FormStatus
```
public enum FormStatus {
    CREATE("저장", false),
    UPDATE("수정", true);

    @Getter private final String description;
    @Getter private final Boolean update;

    FormStatus(String description, Boolean update){
        this.description = description;
        this.update = update;
    }
}
```
