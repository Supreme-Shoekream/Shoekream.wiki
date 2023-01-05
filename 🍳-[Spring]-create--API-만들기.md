### 이글은 팀원들과 협업하기 위해 작성한 글입니다.
## 🍳 create 적용해보기
### 예제) 회원가입 
### step0. 해당 테이블에 대해 entity 작성
- 테이블 자체라고 보시면 됩니다. <br>
❗❗❗extends BaseEntity implements Auditable은 createdAt modifiedAt 이 있을경우만 써주세요❗❗❗
```java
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
### Step1. AdminUserApiRequest, AdminUserApiResponse 만들기 
request에는 입력받는데이터를 적고, response는 보낼데이터로 테이블에 있는 모든 내용을 적으시면 됩니다!<br>

>#### 보충설명
>클라이언트와 서버 간에 통신을 할 대 클라이언트는 서버에게 요청(request)을 하고 서버는 클라이언트에게 응답(response)을 합니다.<br>
>request객체는 클라이언트(브라우저)를 통해 서버에 어떤 정보를 요청하는 정보를 담고있는 객체이다.<br>
>response객체는 서버가 클라이언트의 요청에 응답하는 정보를 담고 있는 객체이다.<br>

그래서 API를 이용한 create에서는 request가 "나 이걸로 DB에 등록 시켜줘"라는 요청이고, response는 "DB에 등록해달라는 요청을 들어주기위해 DB에 맞는 형태"정도가 될것같아요!<br> 
**request**
```java
@NoArgsConstructor
@AllArgsConstructor
@Data
@Builder
public class AdminApiRequest {
    //입력되는 것만 적어준다.(ex)회원가입
    private String adminid;
    private String adminpw;
    private String name;
    private String hp;
}
```
**response**
```java
@NoArgsConstructor
@AllArgsConstructor
@Data
@Builder
public class AdminApiResponse {
    private Long idx;
    private String adminid;
    private String adminpw;
    private String name;
    private LocalDateTime regDate;
    private UserStatus status;
}

```
### step2. repository만들기 
-  DB에 저장하는용도<br>
- 일단 만들어 놓고 나중에 쿼리메소드를 사용해야할때 추가 작성하는 곳입니다.<br>
ex) 로그인시 id and pw 조건을 적고싶을때, 검색할때 containing을 적을 때<br>
**adminrepository**
```java
@Repository
public interface AdminRepository extends JpaRepository<Admin, Long>{
}
```
### step3. CRUD controller 추상클래스와 interface를 적용하여 APIcontroller 만들기 + 컨트롤러 부분에 create 추가하기<br>


**AdminApiController**
```java
@Service
@RequiredArgsConstructor
public class AdminApiLogicService extends BaseService<AdminApiRequest, AdminApiResponse, Admin>{

    private final AdminRepository adminRepository;

    private AdminApiResponse response(Admin users){
        AdminApiResponse adminUserApiResponse = AdminApiResponse.builder()
                .idx(users.getIdx())
                .adminid(users.getAdminid())
                .adminpw(users.getAdminpw())
                .name(users.getName())
                .hp(users.getHp())
                .createdAt(users.getCreatedAt())
                .status(users.getStatus())
                .build();
        return adminUserApiResponse;
    }
}
```
### step4. AdminUserApiLogicService 만들기 
-로직을 구현해 repository에 전달해 저장하도록 돕고 contoroller에 성공여부를 알려주는 용도
```java
@Service
@RequiredArgsConstructor
public class AdminApiLogicService extends BaseService<AdminApiRequest, AdminApiResponse, Admin>{

    private final AdminRepository adminRepository;

    private AdminApiResponse response(Admin users){
        AdminApiResponse adminUserApiResponse = AdminApiResponse.builder()
                .idx(users.getIdx())
                .adminid(users.getAdminid())
                .adminpw(users.getAdminpw())
                .name(users.getName())
                .hp(users.getHp())
                .createdAt(users.getCreatedAt())
                .status(users.getStatus())
                .build();
        return adminUserApiResponse;
    }
}
```


---------------
😊😊수정중입니다!!
### step5. HTML 준비하기

### step6. 자바스크립트 만들기
#### 1. 이벤트를 줄 DOM객체 잡아 addEventListener을 해준다. btn.addEventListener(조건,함수)
#### 2. input 요소를 const로 저장한다.
#### 3. fetch에 데이터를 담아 서버로 전송!
#### 4. 성공/실패에 따라 결과물을 달라지게 해준다.
```
window.onload = function (){                             //문서 불러오는 시점에서 실행
    const btn = document.getElementById('registBtn');   
    btn.addEventListener('click',sendit);                //클릭시 sendit 함수
}
function sendit(){
    const userid = document.getElementById('userid');    // id
    const userpw = document.getElementById('userpw');    // pw
    const name = document.getElementById('name');        


    if(userid.value==''){                         //id가 없으면 alert띄우기
        alert('아이디를 입력하세요');
        userid.focus()
        return false;
    }

    if(userpw.value==''){
        alert('비밀번호를 입력하세요');
        userpw.focus()
        return false;
    }
    if(name.value==''){
        alert('이름을 입력하세요');
        name.focus()
        return false;
    }

fetch('http://localhost:9988/api/admin', {                      // URL 부분
        method: 'POST',                                         // HTTP방식(GET, POST, PUT, DELETE)
        headers: { 'Content-Type': 'application/json' },        // header옵션을 통해 json으로 설정
        body: JSON.stringify({                                  // body옵션을 json으로 하여 옵션 설정
            "transaction_time":`${new Date()}`, 
            "resultCode":"ok",
            "description":"정상",
            "data":{
                "userid":`${userid.value}`,                     // 입력받는 데이터
                "userpw":`${userpw.value}`,
                "name":`${name.value}`
            }
        }),
    })
        .then((res) => {                                        // 응답객체를 통해 응답상황을 띄워줌
            alert('등록성공')
            location.href='/login';
        })
        .then((data) => {
            console.log(data);
            return;
        })
        .catch((err) => {                                       // 오류시 뜨는 부분
            alert('에러!!');
            location.reload();
            return;
        });
}
```