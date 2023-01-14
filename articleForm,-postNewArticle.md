### Controller
```java
@GetMapping("form")               // form으로 맵핑
    public String articleForm(ModelMap map){             
        map.addAttribute("formStatus", FormStatus.CREATE);   //데이터 전달
        return "articles/form";    // 뷰 페이지 설정
    }
```
#### domain~type FormStatus
```java
저장과 수정 요청 여부를 판단하기 위해 추가함
public enum FormStatus {
    CREATE("저장", false),
    UPDATE("수정", true);

    @Getter private final String description;
    @Getter private final Boolean update;

    FormStatus(String description, Boolean update){
        this.description = description;      //값넣기
        this.update = update;
    }
}
```

### Controller
```java
  @PostMapping ("/form")
    public String postNewArticle(
            @AuthenticationPrincipal BoardPrincipal boardPrincipal,   //세션 정보 UserDetails에 접근할 수 있는 어노테이션
            ArticleRequest articleRequest
    ) {
        articleService.saveArticle(articleRequest.toDto(boardPrincipal.toDto())); // 유저정보를 불러와서 게시글 정보 저장!
        return "redirect:/articles";                                  //다시 게시글페이지로 이동
    }
```
#### BoardPrincipal~~ todto
유저정보 가져오기!!
```java
 public UserAccountDto toDto(){
        return UserAccountDto.of(
                username,
                password,
                email,
                nickname,
                memo
        );
    }
```
### ArticleRequest
글쓴이에 게시글 내용넣기!!
```java
    public ArticleDto toDto(UserAccountDto userAccountDto) {
        return ArticleDto.of(
                userAccountDto,
                title,
                content,
                hashtag
        );
    }
```

#### AtricleDto ~of
dto에 게시글내용 넣기
```java
  public static ArticleDto of(UserAccountDto userAccountDto, String title, String content, String hashtag){
        return new ArticleDto(null, userAccountDto, title, content, hashtag, null, null, null, null);
    }
```
### ArticleService
```java
   public void saveArticle(ArticleDto dto){
        UserAccount userAccount = userAccountRepository.getReferenceById(dto.userAccountDto().userId()); 
                    //글쓴이의 게시글에 유저id를 찾아서 userAccount에 넣기
        articleRepository.save(dto.toEntity(userAccount)); //entity에 저장하기!
    }
```

### ArticleDto
```java
   public Article toEntity(UserAccount userAccount){
        return Article.of(
                userAccount,
                title,
                content,
                hashtag
        );
    }
```
