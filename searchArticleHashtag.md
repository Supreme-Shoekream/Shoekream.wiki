# 컨트롤러
```
@GetMapping("/search-hashtag")
    public String searchArticleHashtag(
            @RequestParam(required = false)String searchValue,
            @PageableDefault(size = 10, sort = "id", direction = Sort.Direction.DESC) Pageable pageable, ModelMap map
    ){
        Page<ArticleResponse> articles = articleService.searchArticleViaHashTag(searchValue, pageable).map(ArticleResponse::from); // 1.
        List<Integer> barNumbers = paginationService.getPaginationBarNumbers(pageable.getPageNumber(), articles.getTotalPages());  // 2.
        List<String> hashTags = articleService.getHashtags();  // 3.

        map.addAttribute("articles", articles);                //1번
        map.addAttribute("hashtags", hashTags);                // 3번
        map.addAttribute("paginationBarNumbers", barNumbers);  // 2번
        map.addAttribute("searchTypes", SearchType.values());  // TITLE("제목"), CONTENT("본문"), ID("유저ID"), NICKNAME("닉네임"), HASHTAG("해시태그")
        return "articles/search-hashtag";                      // search-hashtag.th.xml
    }
```

## 1. articleService.searchArticleViaHashTag(searchValue, pageable)
```
@Transactional(readOnly = true)
    public Page<ArticleDto> searchArticleViaHashTag(String hashtag, Pageable pageable){
        if(hashtag == null || hashtag.isBlank()){
            return Page.empty(pageable);  // hashtag가 null이거나, 비어 있으면 emptyList 반환
        }
        return articleRepository.findByHashtag(hashtag, pageable).map(ArticleDto::from); // hashtag에 값이 있을 경우   1-1
    }
```

### 1-1-1. articleRepository.findByHashtag(hashtag, pageable)
* hashtag로 article 찾기
### 1-1-2. ArticleDto::from: findByHashtag로 찾아온 Article 객체를 Dto로 변환해주는 함수
```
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
```

## 2.  paginationService.getPaginationBarNumbers(pageable.getPageNumber(), articles.getTotalPages())
```
 public List<Integer> getPaginationBarNumbers(int currentPageNumber, int totalPages){
        int startNumber = Math.max(currentPageNumber - (BAR_LENGTH / 2), 0); // 현재 페이지넘버에서 바길이(여기선 5)/2를 뺀 값과 0 중 큰 값을 바의 시작값으로 설정
        int endNumber = Math.min(startNumber + BAR_LENGTH, totalPages);       // 시작값에서 바길이(5)를 더한 값과 총 페이지수 중 작은 값을 바의 끝값으로 설정
        return IntStream.range(startNumber, endNumber).boxed().toList(); // 시작값부터 끝값까지(int)를 boxed()를 통해 Integer타입으로 변환, 리스트에 저장한 것을 반환
    }
```

## 3. articleService.getHashtags()
```
 public List<String> getHashtags(){
        return articleRepository.findAllDistinctHashtags();  // 3-1
    }
```

### 3-1-1. findAllDistinctHashtags()
```
public interface ArticleRepositoryCustom {
    List<String> findAllDistinctHashtags();
}
```
* Custom Repository
   * 쿼리메소드로 해결할 수 없는 경우 코딩으로 구현하는 것. 기능 추가, 기존 기능에 덮어쓰기 모두 가능
=> 위의 findAllDistinctHashtags() 메서드를 정의해주고 나면, 구현체를 만들어 줘야 함. 
  구현체의 이름은 인터페이스의 이름에 Impl을 붙여서‼

### 3-1-2. ArticleRepositoryCustomImpl
```
public class ArticleRepositoryCustomImpl extends QuerydslRepositorySupport implements ArticleRepositoryCustom {
    public ArticleRepositoryCustomImpl() {
        super(Article.class);  // 엔티티 타입을 super에 넘겨 준다. super: QuerydslRepositorySupport 
    }

    @Override
    public List<String> findAllDistinctHashtags() {
        QArticle article = QArticle.article; // QArticle 생성( 쿼리 메소드에서 Q클래스를 사용하는 이유: static의 성격이기 때문에 객체생성하지 않고 property 접근 가능
        return from(article)   //getRequiredQuerydsl().createQuery(path).select(path)
                .distinct()
                .select(article.hashtag)
                .where(article.hashtag.isNotNull())
                .fetch();
    }
}
```



# search-hashtag.th.xml
```
<attr sel="main" th:object="${articles}"> // 1번으로 내려준  Page<ArticleResponse> articles

<attr sel="#hashtags" th:remove="all-but-first">  // 첫 번째 div 제외하고 삭제
            <attr sel="div" th:each="hashtag : ${hashtags}">  // 3번으로 내려준 List<String> hashTags 하나씩 반복문
                <attr sel="a" th:class="'text-reset'" th:text="${hashtag}" th:href="@{/articles/search-hashtag( // 해시태그 각각 출력, 클릭시 해당 페이지, 정렬 정보, 클릭한 해시태그를 전달하고 페이지 이동
                    page=${param.page},
                    sort=${param.sort},
                    searchValue=${hashtag}
                )}"/>
            </attr>
        </attr>
```