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
        return articleRepository.findAllDistinctHashtags();   // Article객체들에서 중복을 허용하지 않고 모든 hashtag를 List<String>으로 반환
    }
```

# search-hashtag.th.xml
```
<attr sel="main" th:object="${articles}"> // 1번으로 내려준 Page<ArticleResponse> articles
        <attr sel="#hashtags" th:remove="all-but-first"> 
            <attr sel="div" th:each="hashtag : ${hashtags}">
                <attr sel="a" th:class="'text-reset'" th:text="${hashtag}" th:href="@{/articles/search-hashtag(
                    page=${param.page},
                    sort=${param.sort},
                    searchValue=${hashtag}
                )}"/>
            </attr>
        </attr>

        <attr sel="#article-table">
            <attr sel="thead/tr">
                <attr sel="th.title/a" th:text="'제목'" th:href="@{/articles(
                    page=${articles.number},
                    sort='title' + (*{sort.getOrderFor('title')} != null ? (*{sort.getOrderFor('title').direction.name} != 'DESC' ? ',desc' : '') : ''),
                    searchType=${param.searchType},
                    searchValue=${param.searchValue}
                )}"/>
                <attr sel="th.hashtag/a" th:text="'해시태그'" th:href="@{/articles(
                    page=${articles.number},
                    sort='hashtag' + (*{sort.getOrderFor('hashtag')} != null ? (*{sort.getOrderFor('hashtag').direction.name} != 'DESC' ? ',desc' : '') : ''),
                    searchType=${param.searchType},
                    searchValue=${param.searchValue}
                )}"/>
                <attr sel="th.user-id/a" th:text="'작성자'" th:href="@{/articles(
                    page=${articles.number},
                    sort='userAccount.userId' + (*{sort.getOrderFor('userAccount.userId')} != null ? (*{sort.getOrderFor('userAccount.userId').direction.name} != 'DESC' ? ',desc' : '') : ''),
                    searchType=${param.searchType},
                    searchValue=${param.searchValue}
                )}"/>
                <attr sel="th.created-at/a" th:text="'작성일'" th:href="@{/articles(
                    page=${articles.number},
                    sort='createdAt' + (*{sort.getOrderFor('createdAt')} != null ? (*{sort.getOrderFor('createdAt').direction.name} != 'DESC' ? ',desc' : '') : ''),
                    searchType=${param.searchType},
                    searchValue=${param.searchValue}
                )}"/>
            </attr>

            <attr sel="tbody" th:remove="all-but-first">
                <attr sel="tr[0]" th:each="article : ${articles}">
                    <attr sel="td.title/a" th:text="${article.title}" th:href="@{'/articles/'+${article.id}}"/>
                    <attr sel="td.hashtag" th:text="${article.hashtag}"/>
                    <attr sel="td.user-id" th:text="${article.nickname}"/>
                    <attr sel="td.created-at/time" th:datetime="${article.createdAt}" th:text="${#temporals.format(article.createdAt, 'yyyy-MM-dd')}"/>

                </attr>
            </attr>
        </attr>
    </attr>

    <attr sel="#pagination">
        <attr sel="li[0]/a" th:text="'previous'"
              th:href="@{/articles(page=${articles.number - 1}, searchType=${param.searchType}, searchValue=${param.searchValue})}"
              th:class="'page-link' + (${articles.number} <= 0 ? ' disabled':'')" />
        <attr sel="li[1]" th:class="page-item" th:each="pageNumber : ${paginationBarNumbers}">
            <attr sel="a" th:text="${pageNumber + 1}" th:href="@{/articles(page=${pageNumber}, searchType=${param.searchType}, searchValue=${param.searchValue})}"
                  th:class="'page-link' + (${pageNumber} == ${articles.number} ? ' disabled' : '')"/>

        </attr>
        <attr sel="li[2]/a" th:text="'next'"
              th:href="@{/articles(page=${articles.number + 1}, searchType=${param.searchType}, searchValue=${param.searchValue})}"
              th:class="'page-link' + (${articles.number} >= ${articles.totalPages - 1} ? ' disabled':'')" />
    </attr>
```