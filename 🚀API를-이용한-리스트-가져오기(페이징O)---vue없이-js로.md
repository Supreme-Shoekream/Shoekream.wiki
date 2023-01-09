### API 만들기

#### controller
```java
@GetMapping("")     //http://localhost:8888/api/user?page=1 (get)
public Header<List<UserApiResponse>> findAll
	(@PageableDefault(sort={"id"},direction=Sort.Direction.DESC) Pageable pageable){
    return userApiLogicService.search(pageable);
}
```
Header<List<UserApiResponse>><br>
@PageableDefault:

  
#### Service
```java
public Header<List<UserApiResponse>> search(Pageable pageable){
        Page<Users> users = baseRepository.findAll(pageable);

        List<UserApiResponse> userApiResponses = users.stream().map(
                user -> response(user)).collect(Collectors.toList());
        //collect 특정 자료구조로 바꿔달라는 뜻 그중에서도 List 형태!!
        Pagination pagination = Pagination.builder()
                .totalPages(users.getTotalPages())  //전체 페이지수
                .totalElements(users.getTotalElements())    //전체 페이지 요소
                .currentPage(users.getNumber()) //현재 페이지
                .currentElements(users.getNumberOfElements())   //현재 페이지 요소
                .build();
        return Header.OK(userApiResponses, pagination);
    }
```
  
#### Pasible
```java
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Pagination {
    private Integer totalPages;
    private Long totalElements;
    private Integer currentPage;
    private Integer currentElements;

}
```
### JavaScript 
#### ✅✅✅` `백쿼트로 묶인 부분을 반복하는 거라서 중간에 주석같은 거 넣으시면 안되요
```javascript
(async function() {
    searchStart(0);

    async function searchStart(index) {
        console.log("index : " + index);
        try {
            const response = await fetch(`/api/admin?page=${index}`);
            const data = await response.json();
            console.log(data);

            let pagination = data.pagination;
            let totalPages = pagination.totalPages;
            let currentPage = pagination.currentPage + 1;
            let itemList = "";
            data.data.forEach(dto => {
                itemList += `
          <tr class="bg-pink">
            <td >${dto.idx}</td>
            <td>${dto.adminid}</td>
            <td>${dto.name}</td>
            <td>${dto.hp}</td>
            <td>
              <div class="dropdown">
                <a
                  class="btn btn-link font-24 p-0 line-height-1 no-arrow dropdown-toggle"
                  href="#"
                  role="button"
                  data-toggle="dropdown"
                >
                  <i class="dw dw-more"></i>
                </a>
                <div
                  class="dropdown-menu dropdown-menu-right dropdown-menu-icon-list"
                >
                  <a class="dropdown-item view" href="#" onclick="pop_admin_view(${dto.idx})"
                  ><i class="dw dw-eye"></i> View</a
                  >
                  <a class="dropdown-item edit" href="#" onclick="pop_admin_edit(${dto.idx})"
                  ><i class="dw dw-edit2"></i> Edit</a
                  >
                  <a class="dropdown-item delete" href="#" onclick="pop_admin_delete(${dto.idx})"
                  ><i class="dw dw-delete-3"></i> Delete</a
                  >
                </div>
              </div>
            </td>
          </tr>
        `;
            });
            document.querySelector("#itemList").innerHTML = itemList

            let lastPage = data.pagination.totalPages;

            let pageStr = "";
            if (lastPage != 0) {
                pageStr += "<<";
            }
            for (let i = 0; i < lastPage; i++) {
                pageStr +=
                    "&nbsp;&nbsp; <span class='pages' id='" +
                    i +
                    "'>" +
                    (i + 1) +
                    " </span> &nbsp;&nbsp;";
            }
            if (lastPage != 0) {
                pageStr += ">>";
            }
            document.querySelector("#showPage").innerHTML = "총 "+ totalPages+" 페이지 중 " +currentPage+" 페이지"
            document.querySelector("#pageNum").innerHTML = pageStr;
        }catch (error){
        console.log(error)
        }
    }
    document.addEventListener("click", event => {
        if (event.target.matches(".pages")) {
            let pageId = event.target.id;
            searchStart(pageId);
        }
    });
})();
```
  
  
### Html
#### head에 vue와 jquery cdn 추가
```
<script src="https://code.jquery.com/jquery-3.6.3.min.js" 
        integrity="sha256-pvPw+upLPUjgMXY0G+8O0xUf+/Im1MZjXxxgOcBQBXU=" 
        crossorigin="anonymous"></script>
```
#### 총 페이지수와 현재 페이지
  ```
<div id="showPage" class="card-box">
	<i class="fas fa-table me-1"></i>
	총 {{totalPages}}페이지 중 {{currentPage}}페이지
</div>
```
#### HTML 테이블 = innerHTML로 대체되기때문에 안에 내용은 영향을 받지 않습니다!
```
<tbody id="itemList">
            <tr class="bg-pink">
              
            </tr>
            </tbody>
```



