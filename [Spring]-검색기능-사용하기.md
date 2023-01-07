## HTML
검색하기를 누르면 /board/search에 요청이 들어가서 "keyword"라는 이름으로 값을 보낸다


![Cap 2023-01-07 12-30-41-313](https://user-images.githubusercontent.com/117071413/211129378-c8d1a056-3a8a-4d05-81ba-3ed32bb1ebd3.png)

## Controller

@RequestParam 으로 요청이 들어온 값 중 "keyword"로 넘어온 값을 받아서 해당 키워드가 포함된
리스트를 넘겨주는 searchPosts를 사용하고 model을 통해 view에 값을 넘겨준다
searchPosts는 Service에서 구현해준다.

![Cap 2023-01-07 12-34-50-306](https://user-images.githubusercontent.com/117071413/211129507-286d3cfe-76a6-4c5b-a768-119eee96a5c4.jpg)

## Service

repository를 이용하여 title에 keyword 값이 포함된 데이터만 가져온다. findByTitleContaining은 repository에 선언해줘야한다.

BoardDto에 데이터를 매핑하여 리턴해준다.

![Cap 2023-01-07 12-39-31-906](https://user-images.githubusercontent.com/117071413/211129628-7c72a717-c21f-4aee-8580-9784e1301324.png)

## Repository

JpaRepository에서는 By 뒷 부분은 SQL의 where 조건 절에 해당된다. 따라서, Containing을 붙여주면 검색이 된다.

실행 결과

입력 전
![Cap 2023-01-07 12-42-06-250](https://user-images.githubusercontent.com/117071413/211129732-9b543021-dbf4-4f22-94be-9f0cef7b14f2.png)

검색 창 입력 후 검색 클릭
![Cap 2023-01-07 12-42-26-382](https://user-images.githubusercontent.com/117071413/211129738-92efef62-b9f7-4021-ae1a-e915a4c4d1c2.png)

결과
![Cap 2023-01-07 12-42-37-779](https://user-images.githubusercontent.com/117071413/211129748-f7d26256-ee32-4ea0-956c-e8be955343c7.png)


====================================================================

우선 검색기능을 사용하는 방식과 플로우만 작성했습니다

월요일에 게시판 수업이 끝나면 수업한 내용으로 추가 보충하여 다시 재업로드 하겠습니다