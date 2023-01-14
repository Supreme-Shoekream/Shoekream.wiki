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

@AuthenticationPrincipal: 인증된 세션유저를 가져오기 위해 @AuthenticationPrincipal 어노테이션을 통해 BoardPrincipal를 구현한 유저 객체를
주입할 때 사용

### ArticleController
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

## 서비스란
Service는 알맞은 정보를 가공하여 Controller에게 데이터를 넘긴다

### ArticleService
```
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

## Repository란
Entity에 의해 생성된 DB에 접근하는 메서드 들을 사용하기 위한 인터페이스

### ArticleRepository
```
@RepositoryRestResource
public interface ArticleRepository extends
        JpaRepository<Article, Long>{

    void deleteByIdAndUserAccount_UserId(Long articleId, String userid);
}
```

### BoardPrincipal(record)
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

### ArticleDto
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


