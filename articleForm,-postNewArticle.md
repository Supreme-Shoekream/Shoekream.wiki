```java
@GetMapping("form")               // form으로 맵핑
    public String articleForm(ModelMap map){             
        map.addAttribute("formStatus", FormStatus.CREATE);   //데이터 전달
        return "articles/form";    // 뷰 페이지 설정
    }
```

```java
저장과 수정 요청 여부를 판단하기 위해 추가함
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
```java
    public ArticleDto toDto(UserAccountDto userAccountDto) {
        return ArticleDto.of(
                userAccountDto,
                title,
                content,
                hashtag
        );
    }

  public static ArticleDto of(UserAccountDto userAccountDto, String title, String content, String hashtag){
        return new ArticleDto(null, userAccountDto, title, content, hashtag, null, null, null, null);
    }

```
