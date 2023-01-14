# 게시글 단일 보기 페이지 (게시글아이디로 조회)

### ArticleController
```java
@RequestMapping("articles")
@Controller
@RequiredArgsConstructor
public class ArticleController {

    private final ArticleService articleService;
    
    @GetMapping("/{articleId}")
    public String article(@PathVariable Long articleId, ModelMap map){
        ArticleWithCommentResponse article = ArticleWithCommentResponse.from(articleService.getArticleWithComments(articleId));
        map.addAttribute("article", article);
        map.addAttribute("articleComments", List.of());
        map.addAttribute("totalCount", articleService.getArticleCount());
        return "articles/detail";
    }

}
```

* @GetMapping path 부분에 /{articleId} 라고 작성하였으므로 URL는 "localhost:포트번호/articles/articleId" 가 된다.
   * articleId는 변수명
* String형 타입의 반환값이 있는 article() 메소드
  * @PathVariable에 위와 동일한 {변수명}을 갖는 파라미터를 추가한다.
  * 파라미터는 Long형 타입의 articleId, ModelMap 클래스 객체 map
  * ModelMap은 데이터만 저장함, addAttribute()사용
* articleService에 존재하는 getArticleWithComments() 메소드에 articleId를 파라미터로 넣어 나온 값을ArticleWithCommentResponse에 존재하는 from() 메소드의 파라미터로 보내 리턴된 값을 ArticleWithCommentResponse형 변수 article에 넣어준다.
* map.addAttribute("article", article): map에 ("article", article) 넣어줌 
   * 쉽게 이해하자면 addAttribute("변수이름 = key", "변수에 넣을 데이터값 = value")
* map.addAttribute("articleComments", List.of()): map에 ("articleComments", List.of()) 넣어줌 -> 구현 안한듯❓
* map.addAttribute("totalCount", articleService.getArticleCount()): map에 ("totalCount", articleService.getArticleCount()) 넣어줌 
   * totalCount에 articleService에 존재하는 getArticleCount() 메소드 값 넣어줌
* 리턴은 detail.html


### ArticleWithCommentResponse
```java
public record ArticleWithCommentResponse(
        Long id,
        String title,
        String content,
        String hashtag,
        LocalDateTime createdAt,
        String email,
        String nickname,
        Set<ArticleCommentResponse> articleCommentResponses
) {
    public static ArticleWithCommentResponse of(
            Long id,
            String title, 
            String content,
            String hashtag,
            LocalDateTime createdAt,
            String email,
            String nickname,
            Set<ArticleCommentResponse> articleCommentResponses 
    ){
        return new ArticleWithCommentResponse(id, title, content, hashtag, createdAt, email, nickname, articleCommentResponses);
    }

    public static ArticleWithCommentResponse from(ArticleWithCommentsDto dto){
        String nickname = dto.userAccountDto().nickname();
        if (nickname == null || nickname.isBlank()) {
            nickname = dto.userAccountDto().userId();
        }
        return new ArticleWithCommentResponse(
                dto.id(),
                dto.title(),
                dto.content(),
                dto.hashtag(),
                dto.createdAt(),
                dto.userAccountDto().email(),
                nickname,
                dto.articleCommentDtoS().stream().map(ArticleCommentResponse::from)
                        .collect(Collectors.toCollection(LinkedHashSet::new))
        );
    }
}
```

* 레코드
   * class 선언 시 들어가는 class 대신 record를 사용한다. 
   * 레코드명(헤더){바디} 의 구조를 가지는데 헤더에 나열되는 필드를 컴포넌트라고 부른다.
   * 접근자, 생성자, toString, equals, hashCode를 선언하지 않아도 자동 생성된다.
   * getter 사용시 getId(), getTitle()이 아닌 컴포넌트명만 사용하면 된다.
      * ex) id(), title() 등 ..
   * 레코드명은 ArticleWithCommentResponse이다.
* 레코드 헤더
   * 컴포넌트 "id, title, content, hashtag, createdAt, email, nickname, articleCommentResponse"가 각각 private final 필드를 가진다.
* 레코드 바디
   * public static ArticleWithCommentResponse of() : ArticleWithCommentResponse형으로 반환값이 있는 of() 메소드
      * 파라미터로 Long id, String title, String content, String hashtag, LocalDateTime createdAt, String email, String nickname, Set<ArticleCommentResponse> articleCommentResponses를 받는다.
      * 리턴값은 ArticleWithCommentResponse(id, title, content, hashtag, createdAt, email, nickname, articleCommentResponses)
   *  public static ArticleWithCommentResponse from() : ArticleWithCommentResponse형으로 반환값이 있는 from() 메소드
      * 파라미터로 ArticleWithCommentsDto dto를 받는다.
      * dto안에 있는 userAccountDto에 접근하여 nickname의 값을 가져와 nickname에 넣어준다.
      * 만약 nickname이 널값 또는 비었다면 dto안에 있는 userAccountDto에 접근하여 userId의 값을 가져와 nickname에 넣어준다.
      * 리턴값은 ArticleWithCommentResponse의 형태로 한다.
      ArticleWithCommentResponse(
                dto.id(),
                dto.title(),
                dto.content(),
                dto.hashtag(),
                dto.createdAt(),
                dto.userAccountDto().email(),
                nickname,
                dto.articleCommentDtoS().stream().map(ArticleCommentResponse::from)
                        .collect(Collectors.toCollection(LinkedHashSet::new))
        );
      * dto.articleCommentDtoS().stream().map(ArticleCommentResponse::from).collect(Collectors.toCollection(LinkedHashSet::new))



### ArticleService
```java
@Transactional(readOnly = true)
    public ArticleWithCommentsDto getArticleWithComments(Long articleId){ // 검색(보기)
        return articleRepository.findById(articleId)
                .map(ArticleWithCommentsDto::from)
                .orElseThrow(() -> new EntityNotFoundException("게시글이 없습니다 - articleId: " + articleId));
    }
```
* ArticleWithCommentsDto의 형태로 반환값이 있는 getArticleWithComments() 메소드
   * 파라미터로 Long형 타입의 articleId를 받는다.
* articleRepository.findById(articleId): articleId로 검색하여 값을 가져온다.
* .map(ArticleDto::from): ArticleDto의 from()를 사용하여 나온 값을 .map()에 넣어준다.
* .orElseThrow(() -> new EntityNotFoundException("게시글이 없습니다 - articleId: " + articleId)): 아니라면 게시글이 없음을 알리며 articleId값도 같이 알려준다

```java
 public long getArticleCount(){
        return articleRepository.count();
    }
```
* long형 타입의 리턴값이 있고, 파라미터를 받지 않는 getArticleCount() 메소드
* 카운트해서 리턴값으로 넘겨줌




### ArticleWithCommentDto
```java
public record ArticleWithCommentsDto(
        Long id,
        UserAccountDto userAccountDto,
        Set<ArticleCommentDto> articleCommentDtoS,
        String title,
        String content,
        String hashtag,
        LocalDateTime createdAt,
        String createdBy,
        LocalDateTime modifiedAt,
        String modifiedBy
) {
    public static ArticleWithCommentsDto of(
            Long id,
            UserAccountDto userAccountDto,
            Set<ArticleCommentDto> articleCommentDtoS,
            String title,
            String content,
            String hashtag,
            LocalDateTime createdAt,
            String createdBy,
            LocalDateTime modifiedAt,
            String modifiedBy
    ){
        return new ArticleWithCommentsDto(id, userAccountDto, articleCommentDtoS, title, content, hashtag, createdAt, createdBy, modifiedAt, modifiedBy);
    }

    public static ArticleWithCommentsDto from(Article entity){
        return new ArticleWithCommentsDto(
                entity.getId(),
                UserAccountDto.from(entity.getUserAccount()),
                entity.getArticleComments().stream().map(ArticleCommentDto::from).collect(Collectors.toCollection(LinkedHashSet::new)),
                entity.getTitle(),
                entity.getContent(),
                entity.getHashtag(),
                entity.getCreatedAt(),
                entity.getCreatedBy(),
                entity.getModifiedAt(),
                entity.getModifiedBy()
        );
    }
}
```