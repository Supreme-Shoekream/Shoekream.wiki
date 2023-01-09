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



### step5. HTML 준비하기
adminpage > register.html
```html
<div class="layer_content">
	<div class="bottom">
		<div class="user_bind">
			<div class="user_input">
				<div class="input_box" id="id_input_box">
					<h4 class="input_title">관리자 아이디</h4>
					<div class="input_item"><input type="text" autocomplete="off" class="input_txt" id="id_input"></div>
					<p class="input_error" id="id_input_error"></p>
				</div>
				<div class="input_box" id="password_input_box">
					<h4 class="input_title">관리자 비밀번호</h4>
					<div class="input_item"><input type="password"  autocomplete="off" class="input_txt" id="password_input"></div>
					<p class="input_error" id="password_input_error"></p>
				</div>
				<div class="input_box" id="name_input_box">
					<h4 class="input_title">관리자 이름</h4>
					<div class="input_item"><input type="text" autocomplete="off" class="input_txt" id="name_input"></div>
					<p class="input_error" id="name_input_error"></p>
				</div>
				<div class="input_box" id="hp_input_box">
					<h4 class="input_title">관리자 전화번호</h4>
					<div class="input_item"><input type="text" maxlength="13" oninput="autoHyphen(this)" autocomplete="off" class="input_txt" id="hp_input"></div>
					<p class="input_error" id="hp_input_error"></p>
				</div>
			</div>
		</div>
	</div>

	<div class="layer_btn">
		<a href="#" class="btn btn_delete outlinegrey medium"> 취소 </a>
		<a disabled="disabled" href="#" class="btn btn_save solid medium disabled"> 생성 </a>
	</div>
```
### step6. 자바스크립트 만들기
#### 1. 이벤트를 줄 DOM객체 잡아 addEventListener을 해준다. btn.addEventListener(조건,함수)
#### 2. input 요소를 const로 저장한다.
#### 3. fetch에 데이터를 담아 서버로 전송!
#### 4. 성공/실패에 따라 결과물을 달라지게 해준다.
```javascript
window.onload = function(){
    const btn = document.querySelector('.btn_save');
    btn.addEventListener('click',sendit);
}
function sendit() {
    //request로 필요한 DOM 객체 선택
    const adminid = document.getElementById('id_input');
    const adminpw = document.getElementById('password_input');
    const name = document.getElementById('name_input')
    const hp = document.getElementById('hp_input')

    fetch('http://localhost:8889/api/admin', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            //우리가 만든데이터
            "transaction_time":`${new Date()}`,
            "resultCode":"ok",
            "description":"정상",
            "data":{
                "adminid":`${adminid.value}`,
                "adminpw":`${adminpw.value}`,
                "name":`${name.value}`,
                "hp":`${hp.value}`
            }
        }),
    })
        .then((res) => {
            alert('등록성공')
            location.href='/admin';
            return; //리턴을 걸어서 진행하는 것을 막는다!
        })
        .then((data) => {
            console.log(data);
            return;
        })
        .catch((err)=>{
            alert(err);
        })
}
// input 타입 넘버에 maxlength 설정
function maxLengthCheck(object){
    if (object.value.length > object.maxLength){
        object.value = object.value.slice(0, object.maxLength);
    }
}

// 디바운스
let timer=false;//최초 false
const debounce=(e, callback)=> {
    if (timer) {
        clearTimeout(timer);
    }
    timer = setTimeout(function () {
        callback('' + e.target.value);
    }, 100); //200ms 이후 반응(디바운스)
}

// 아이디 정규 표현식
function validateId(strId){
    const reg_id = /^[a-zA-Z0-9]{2,10}$/;
    if(!reg_id.test(''+strId)){
        return false;
    }
    return true;
}

// 비밀번호 정규 표현식
function validatePassword(strPassword){
    const reg_password = /^.*(?=^.{8,16}$)(?=.*\d)(?=.*[a-zA-Z])(?=.*[!@#$%^&+=]).*$/;
    if(!reg_password.test(''+strPassword)){
        return false;
    }
    return true;
}

// 이름 정규 표현식
function validateName(strName){
    // const reg_name =  /^[가-힣a-zA-Z]+$/;
    const reg_name = /^[가-힣]{2,6}$/;
    if(!reg_name.test(''+strName)){
        return false;
    }
    return true;
}

// 휴대폰 번호 자동 하이픈(-) 정규식
const autoHyphen = (target) => {
    target.value = target.value
        .replace(/[^0-9]/g, '')
        .replace(/^(\d{2,3})(\d{3,4})(\d{4})$/, `$1-$2-$3`);
}

// 휴대폰 번호 정규 표현식
function validateHp(strHp){
    const reg_hp = /^01(?:0|1|6|7|8|9)-(?:\d{3}|\d{4})-\d{4}$/;
    if(!reg_hp.test(''+strHp)){
        return false;
    }
    return true;
}

// 아이디 유효성 검사
document.querySelector('#id_input').addEventListener('input', e=>{
    let strId=e.target.value;
    let errorMsg='';
    if(!validateId(strId)){
        errorMsg='영문과 숫자만 입력해주세요. (2-10자)';
        document.querySelector('#id_input_box').className='has_button input_box has_error';
        document.querySelector('#id_input').setAttribute('validateresult',false);
    } else {
        document.querySelector('#id_input_box').className='has_button input_box fill';
        document.querySelector('#id_input').setAttribute('validateresult',true);
    }
    document.querySelector('#id_input_error').innerHTML=errorMsg;
});

// 비밀번호 유효성 검사
document.querySelector('#password_input').addEventListener('input', e=>{
    let strPassword=e.target.value;
    let errorMsg='';
    if(!validatePassword(strPassword)){
        errorMsg='영문, 숫자, 특수문자를 조합해서 입력해주세요. (8-16자)';
        document.querySelector('#password_input_box').className='has_button input_box has_error';
        document.querySelector('#password_input').setAttribute('validateresult',false);
    } else {
        document.querySelector('#password_input_box').className='has_button input_box fill';
        document.querySelector('#password_input').setAttribute('validateresult',true);
    }
    document.querySelector('#password_input_error').innerHTML=errorMsg;
});

// 이름 유효성 검사
document.querySelector('#name_input').addEventListener('input', e=>{
    let strName=e.target.value;
    let errorMsg='';
    if(!validateName(strName)){
        errorMsg='이름을 정확히 입력해주세요.';
        document.querySelector('#name_input_box').className='has_button input_box has_error';
        document.querySelector('#name_input').setAttribute('validateresult',false);
    } else {
        document.querySelector('#name_input_box').className='has_button input_box fill';
        document.querySelector('#name_input').setAttribute('validateresult',true);
    }
    document.querySelector('#name_input_error').innerHTML=errorMsg;
});

// 휴대폰 번호 유효성 검사
document.querySelector('#hp_input').addEventListener('input', e=>{
    debounce(e, strHp=>{
        let errorMsg='';
        if(!validateHp(strHp)){
            errorMsg='휴대폰 번호를 정확히 입력해주세요.';
            document.querySelector('#hp_input_box').className='input_box has_error';
            document.querySelector('#hp_input').setAttribute('validateresult',false);
        } else {
            document.querySelector('#hp_input_box').className='input_box fill';
            document.querySelector('#hp_input').setAttribute('validateresult',true);
        }
        document.querySelector('#hp_input_error').innerHTML=errorMsg;
    })
});

// 버튼 활성화
let strPassword
let strName
let strHp
document.querySelectorAll('#password_input').forEach((item) =>{
    item.addEventListener('blur', e=>{
        strPassword=e.target.value;
        if((validatePassword(strPassword))&&(validateName(strName))&&(validateHp(strHp))){
            $(".btn_save").removeClass("active");
            $(".btn_save").removeClass("disabled")
        }else{
            $(".btn_save").addClass("active");
            $(".btn_save").addClass("disabled")
        }
    })
})

document.querySelectorAll('#name_input').forEach((item) =>{
    item.addEventListener('blur', e=>{
        strName=e.target.value;
        if((validatePassword(strPassword))&&(validateName(strName))&&(validateHp(strHp))){
            $(".btn_save").removeClass("active");
            $(".btn_save").removeClass("disabled")
        }else{
            $(".btn_save").addClass("active");
            $(".btn_save").addClass("disabled")
        }
    })
})

document.querySelectorAll('#hp_input').forEach((item) =>{
    item.addEventListener('blur', e=>{
        strHp=e.target.value;
        if((validatePassword(strPassword))&&(validateName(strName))&&(validateHp(strHp))){
            $(".btn_save").removeClass("active");
            $(".btn_save").removeClass("disabled")
        }else{
            $(".btn_save").addClass("active");
            $(".btn_save").addClass("disabled")
        }
    })
});
```

### 이거 복사 붙여넣기해서 ❗ 부분만 수정해서 쓰시면 될것같아요
```
window.onload = function(){
    const btn = document.querySelector('❗.btn_save');
    btn.addEventListener('click',sendit);
}
function sendit() {
    //request로 필요한 DOM 객체 선택
    ❗const adminid = document.getElementById('id_input');
    ❗const adminpw = document.getElementById('password_input');
    ❗const name = document.getElementById('name_input')
    ❗const hp = document.getElementById('hp_input')

    fetch(❗'http://localhost:8889/api/admin', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            //우리가 만든데이터
            "transaction_time":`${new Date()}`,
            "resultCode":"ok",
            "description":"정상",
            "data":{
                ❗"adminid":`${adminid.value}`,
                ❗"adminpw":`${adminpw.value}`,
                ❗"name":`${name.value}`,
                ❗"hp":`${hp.value}`
            }
        }),
    })
        .then((res) => {
            ❗location.href='/admin';
            return; //리턴을 걸어서 진행하는 것을 막는다!
        })
        .then((data) => {
            console.log(data);
            return;
        })
        .catch((err)=>{
            alert(err);
        })
```
-------------
## READ: 단일조회👀👀👀👀👀👀👀
### Service
```java
public Header<AdminApiResponse> read(Long idx) {
        return adminRepository.findById(idx).map(admins -> response(admins))
                .map(Header::OK).orElseGet(()->Header.ERROR("데이터 없음"));
    }
```
### Controller
```java
    @GetMapping("{idx}")     //http://localhost:8888/api/admin/{id} (get)
    public Header<AdminApiResponse> read(@PathVariable(name="idx") Long id) {
        return adminApiLogicService.read(id);
    }
```
### javascript
```java
function pop_admin_view(idx){

    fetch('http://localhost:8889/api/admin/'+idx)
        .then((response) => response.json())
        .then((data) => {
            console.log(data)
            console.log(data.data.adminid)
            document.querySelector(".adminid").innerHTML=data.data.adminid;
            document.querySelector(".status").innerHTML=data.data.status;
            document.querySelector(".name").innerHTML=data.data.name;
            document.querySelector(".hp").innerHTML=data.data.hp;
        })
    //미리 내용 채우고나서
    document.querySelector(".layer_admin_view").style.display = "block";
}
function close_admin_view(){
    document.querySelector(".layer_admin_view").style.display = "none";
}
```
--------
## 수정 update✅✅✅
```java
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
```
### controller: putMapping을 해줍니다
```java
@PutMapping("")     //http://localhost:8888/api/admin/ (put)
    public Header<AdminApiResponse> update(@RequestBody Header<AdminApiRequest> request) {
        return adminApiLogicService.update(request);
    }```
```javascript
function pop_admin_edit(idx){
    document.querySelector(".layer_admin_edit").style.display = "block";
    //adminid를 찍어줘야함
    const adminid2 =document.getElementById('adminid_edit')
    fetch('http://localhost:8889/api/admin/'+idx)
        .then((response) => response.json())
        .then((data) => {
            adminid2.innerHTML=data.data.adminid;
        })
    const btn_edit = document.querySelector('.btn_edit');
    btn_edit.addEventListener('click',()=>{
        sendedit(idx)
    });
}
function sendedit(idx) {
    //request로 필요한 DOM 객체 선택
    const adminid2 =document.getElementById('adminid_edit')
    const adminpw2 = document.getElementById('password_edit');
    const name2 = document.getElementById('name_edit')
    const hp2 = document.getElementById('hp_edit')

    fetch('http://localhost:8889/api/admin', {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
            //우리가 만든데이터
            "transaction_time":`${new Date()}`,
            "resultCode":"ok",
            "description":"정상",
            "data":{
                "adminid" : adminid2.innerHTML,
                "adminpw":`${adminpw2.value}`,
                "name":`${name2.value}`,
                "hp":`${hp2.value}`
            }
        }),
    })
        .then((res) => {
            alert('수정성공')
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
```
## Delete 삭제하기 ❗❗❌❌❌❗❗❌❌❌
### Service
```
 public Header delete(Long idx) {
        Optional<Admin> admins = adminRepository.findById(idx);
        return admins.map(admin->{
            adminRepository.delete(admin);
            return Header.OK();
        }).orElseGet(()->Header.ERROR("데이터 없음"));
    }
```
### Controller
```java
    @DeleteMapping("{idx}")  //http://localhost:8888/api/admin/{idx} (delete)
    public Header<AdminApiResponse> delete(@PathVariable(name="idx") Long idx) {
        return adminApiLogicService.delete(idx);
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
}```