th.xml
1. 오브젝트가져오기
```
th:object="${articles}"
```
2. form
```
th:action="${formStatus?.update} ? '/articles/' + ${article.id} + '/form' : '/articles/form'" th:method="post"
th:action="@{/articles}" 
th:method="get"
```
3.반복
반복 바로 위태그에 remove  반복 시작요소에 each
```
th:remove="all-but-first"
th:each="searchType : ${searchTypes}" 
```
4.입력
```
th:value="${searchType.name}" -- input,textarea,select 값
th:text="${searchType.description}" -- 안에 값입력
th:value="${article?.hashtag} ?: _" -- 있으면 그값 아니면 _
```
5.true,false로
```
th:selected="${param.searchType != null && (param.searchType.toString == searchType.name)}"
```
6. param 
```
${param.searchValue}
```
7.a태그 href 
7-1)오름차순내림차순왔다갔다!
```
th:text="'제목'" th:href="@{/articles(
                    page=${articles.number},
                    sort='title' + (*{sort.getOrderFor('title')} != null ? (*{sort.getOrderFor('title').direction.name} != 'DESC' ? ',desc' : '') : ''),
                    searchType=${param.searchType},
                    searchValue=${param.searchValue}
                )}"
```
7-2) 이동
```
th:href="@{'/articles/'+${article.id}}
th:href="@{'/buy/'+${product.data.idx}}"
th:href="@{/articles/form}"
th:href="@{/articles/search-hashtag(
                    page=${param.page},
                    sort=${param.sort},
                    searchValue=${hashtag}
                )}"/>
```
*{}이건 안먹는 것 같아요!

8. 날짜
```
<attr sel="td.created-at/time" th:datetime="${article.createdAt}" th:text="${#temporals.format(article.createdAt, 'yyyy-MM-dd')}"/>
```

9.페이징 버튼 조건
```
<attr sel="li[0]/a" th:text="'previous'"
              th:href="@{/articles(page=${articles.number - 1}, searchType=${param.searchType}, searchValue=${param.searchValue})}"
              th:class="'page-link' + (${articles.number} <= 0 ? ' disabled':'')" />
<attr sel="a" th:text="${pageNumber + 1}" th:href="@{/articles(page=${pageNumber}, searchType=${param.searchType}, searchValue=${param.searchValue})}"
                  th:class="'page-link' + (${pageNumber} == ${articles.number} ? ' disabled' : '')"/>
<attr sel="li[2]/a" th:text="'next'"
              th:href="@{/articles(page=${articles.number + 1}, searchType=${param.searchType}, searchValue=${param.searchValue})}"
              th:class="'page-link' + (${articles.number} >= ${articles.totalPages - 1} ? ' disabled':'')" />
```

10.onclick
```
 th:onclick="'history.back()'"
```
11.security
```
<attr sel="#username" sec:authorize="isAuthenticated()" sec:authentication="name"/>
<attr sel="#login" sec:authorize="!isAuthenticated()" th:href="@{/login}"/>
<attr sel="#logout" sec:authorize="isAuthenticated()" th:href="@{/logout}"/>
<attr sel="#write-article" sec:authorize="isAuthenticated()" th:href="@{/articles/form}"/>
```