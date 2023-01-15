
# ArticleController
```Java
    @GetMapping
    public String articles(
            @RequestParam(required = false)SearchType searchType,
            @RequestParam(required = false)String searchValue, // searchType(enum)의 값과 searchValue(검색)의 값을 가져온다
            @PageableDefault(size = 10, sort = "id", direction = Sort.Direction.DESC) Pageable pageable, ModelMap map
    ){
        Page<ArticleResponse> articles = articleService.searchArticles(searchType, searchValue, pageable).map(ArticleResponse::from); // 검색창에 값을 입력하면 페이지를 만들어줌 .map을 사용해서 ArticleResponse로 바꿔서 Articles에 저장
        List<Integer> barNumbers = paginationService.getPaginationBarNumbers(pageable.getPageNumber(), articles.getTotalPages()); // PaginationService를 호출하여 페이지를 만들어줌
        map.addAttribute("articles", articles);  // 뒤에 객체를 앞에 저장
        map.addAttribute("paginationBarNumbers", barNumbers);
        map.addAttribute("searchTypes", SearchType.values());
        return "articles/index"; // 게시판 페이지로 리턴시켜줌
    }
```

# SearchType
```Java
package com.koreait.projectboard.domain.type;

import lombok.Getter;

public enum SearchType {
    TITLE("제목"),
    CONTENT("본문"),
    ID("유저ID"),
    NICKNAME("닉네임"),
    HASHTAG("해시태그");

    @Getter private final String description;

    SearchType(String description){
        this.description = description;
    }
}
```
# PaginationService

```Java

@Service
public class PaginationService {

    private static final int BAR_LENGTH = 5;

    public List<Integer> getPaginationBarNumbers(int currentPageNumber, int totalPages){
        int startNumber = Math.max(currentPageNumber - (BAR_LENGTH / 2), 0);
        int endNumber = Math.min(startNumber + BAR_LENGTH, totalPages);
        return IntStream.range(startNumber, endNumber).boxed().toList();
    }

    public int currentBarLength(){
        return BAR_LENGTH;
    }
}
```

# service

```Java
    @Transactional(readOnly = true) // 데이터에 권한을 주지 않는다
    public Page<ArticleDto> searchArticles(SearchType searchType, String searchKeyword, Pageable pageable){ 
        if(searchKeyword == null || searchKeyword.isBlank()){ 
            return articleRepository.findAll(pageable).map(ArticleDto::from); // 검색값이 null인지 공백인지 확인하여 articleRepository에 반환
        }
        return switch (searchType) { // searchType의 해당 선택값을 찾아서 출력
            case TITLE -> articleRepository.findByTitleContaining(searchKeyword, pageable).map(ArticleDto::from);
            case CONTENT -> articleRepository.findByContentContaining(searchKeyword, pageable).map(ArticleDto::from);
            case ID -> articleRepository.findByUserAccount_UserIdContaining(searchKeyword, pageable).map(ArticleDto::from);
            case NICKNAME -> articleRepository.findByUserAccount_NicknameContaining(searchKeyword, pageable).map(ArticleDto::from);
            case HASHTAG -> articleRepository.findByHashtag(searchKeyword, pageable).map(ArticleDto::from);
        };
    }
```

# ArticleRepository
```Java

@RepositoryRestResource
public interface ArticleRepository extends
        JpaRepository<Article, Long>, // JpaRepository를 호출하여 엔티티데이터 crud
        ArticleRepositoryCustom,
        QuerydslPredicateExecutor<Article>,
        QuerydslBinderCustomizer<QArticle> {

    Page<Article> findByTitleContaining(String title, Pageable pageable);
    Page<Article> findByContentContaining(String content, Pageable pageable);
    Page<Article> findByUserAccount_UserIdContaining(String userId, Pageable pageable);
    Page<Article> findByUserAccount_NicknameContaining(String nickname, Pageable pageable);
    Page<Article> findByHashtag(String hashtag, Pageable pageable);         

    // findBy 값을 통해서 포함하고 있는 모든 값을 찾아서 문자열의 값을 데이터에서 찾아옴

    void deleteByIdAndUserAccount_UserId(Long articleId, String userid);

```

# ArticleResponse
```Java

public record ArticleResponse(
        Long id,
        String title,
        String content,
        String hashtag,
        LocalDateTime createdAt,
        String email,
        String nickname
) {
    public static ArticleResponse of(Long id, String title, String content, String hashtag, LocalDateTime createdAt, String email, String nickname){
        return new ArticleResponse(id, title, content, hashtag, createdAt, email, nickname);
    }
       // static이 붙은 멤버변수는 인스턴스를 생성하지 않아도 사용가능

    public static ArticleResponse from(ArticleDto dto){
        String nickname = dto.userAccountDto().nickname();
        if (nickname == null || nickname.isBlank()){
            nickname = dto.userAccountDto().userId();
        }
       // ArticleDto를 사용하여 인스턴스를 생성 nickname 값이 null인지 공백인지 확인한 후 공백일 경우에 userId를 response로 변환함

        return new ArticleResponse( //
                dto.id(),
                dto.title(),
                dto.content(),
                dto.hashtag(),
                dto.createdAt(),
                dto.userAccountDto().email(),
                nickname
        );
    }
}
```

# index.th.xml

```Java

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

            // th:href="@{/articles(page=${articles.number} 동적으로 URL을 만들어줌
            // 제목, 해시태그, 작성자, 작성일을 클릭할 때 내림차순. 한번더 클릭하면 현재 정렬기준에서 반대 차순으로 정렬

            <attr sel="tbody" th:remove="all-but-first">
                <attr sel="tr[0]" th:each="article : ${articles}">
                    <attr sel="td.title/a" th:text="${article.title}" th:href="@{'/articles/'+${article.id}}"/>
                    <attr sel="td.hashtag" th:text="${article.hashtag}"/>
                    <attr sel="td.user-id" th:text="${article.nickname}"/>
                    <attr sel="td.created-at/time" th:datetime="${article.createdAt}" th:text="${#temporals.format(article.createdAt, 'yyyy-MM-dd')}"/>

            // 데이터를 출력해주는 부분
            // all-but-first = 첫번째 자식 노드를 제외하고 모든 자식 노드를 제거
            // all = 자신을 포함한 모든 자식 노드를 제거
            // body = 자신을 제외하고 모든 자식 노드를 제거
            // tag = 자신은 제거하고 모든 자식은 제거하지 않음

                </attr>
            </attr>
        </attr>


```