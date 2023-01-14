
![image](https://user-images.githubusercontent.com/97867479/212446616-746c0cec-cdc9-4db1-9948-ad45cb273a06.png)


@RequestParam과 @RequestBody, @PathVariable 모두 form 태그에서 데이터를 전달할 때 컨트롤러에서 데이터를 인자에 할당하는 대표적인 방법이다.
* @PathVariable URI 변수 처리 (하나의 데이터, 객체를 GET 할 때 사용)
* @RequestBody JSON 처리 (데이터를 저장할 때 사용)

### ApiController

```
@RestController
@RequestMapping("/api/admin")    // http://localhost:8888/api/admin
@RequiredArgsConstructor
public class AdminApiController extends CrudController<AdminApiRequest, AdminApiResponse, Admin> {

    private final AdminApiLogicService adminApiLogicService;

 @Override
    @PutMapping("")     //http://localhost:8889/api/admin/ (put)
    public Header<AdminApiResponse> update(@RequestBody Header<AdminApiRequest> request) {
        return adminApiLogicService.update(request);
    }


    @Override
    @DeleteMapping("{idx}")  //http://localhost:8889/api/admin/{idx} (delete)
    public Header<AdminApiResponse> delete(@PathVariable(name="idx") Long idx) {
        return adminApiLogicService.delete(idx);
    }
}
```

### Service
```
    @Override
    public Header<AdminApiResponse> update(Header<AdminApiRequest> request) {
        AdminApiRequest adminApiRequest = request.getData();
        Optional<Admin> admins = adminRepository.findByAdminid(adminApiRequest.getAdminid());
        return admins.map(
                        admin -> {
                            admin.setName(adminApiRequest.getName());
                            admin.setHp(adminApiRequest.getHp());
                            return admin;
                        }).map(admin -> adminRepository.save(admin))
                .map(admin -> response(admin))
                .map(Header::OK)
                .orElseGet(()->Header.ERROR("데이터 없음")
                );
    }

    @Override
    public Header delete(Long idx) {
        Optional<Admin> admins = adminRepository.findById(idx);
        return admins.map(admin->{
            adminRepository.delete(admin);
            return Header.OK();
        }).orElseGet(()->Header.ERROR("데이터 없음"));
    }
```

### Repository
```
@Repository
public interface AdminRepository extends JpaRepository<Admin, Long>{
    Optional<Admin> findByAdminid(String adminid);
    Optional<Admin> findByAdminidAndAdminpw(String adminid, String adminpw);
}

```


### Entity
```
@Entity             //DB에 만들 테이블임!
@NoArgsConstructor  //매개변수 없는 기본 생성자 생성
@AllArgsConstructor //모든 필드 값을 파라미터로 받는 생성자 생성
@Data               //getter,setter
@Builder             //method.method...가능하게 만들어주는
@ToString(callSuper = true) //부모의 toString을 사용하기 위해
@EqualsAndHashCode(callSuper = true)//Generating equals/hashCode 에러 없애는 방법
@EntityListeners(AuditingEntityListener.class)//이벤트리스너(crud되기전후에 이벤트 발생)
public class Admin extends BaseEntity implements Auditable {    //regDate updateDate쓸때만 적어주시면 됩니다!
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idx;
    private String adminid;
    private String adminpw;
    private String name;
    private String hp;
    @Enumerated(EnumType.STRING)
    private UserStatus status;
}
```

### Js
```
function pop_admin_delete(idx){
    document.querySelector(".layer_admin_delete").style.display = "block";
    const btn_delete = document.querySelector('.btn_delete');
    btn_delete.addEventListener('click',()=>{
        admindelete(idx)
    });
}
function admindelete(idx){
    fetch('http://localhost:8889/api/admin/'+idx, {
        method: "DELETE",

    })
        .then((res) => {
            alert('삭제 완료')
            location.href='/admin/admin';
            return;
        })
        .then((data) => {
            console.log(data);
            return;
        })
        .catch((err)=>{
            alert(err);
        })
}
function close_admin_delete(){
    document.querySelector(".layer_admin_delete").style.display = "none";
}
```


