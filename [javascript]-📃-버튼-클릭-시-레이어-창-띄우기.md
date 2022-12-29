### ✔ 협업을 위한 개발가이드로 팀원을 위해 작성한 글입니다.
![image](https://user-images.githubusercontent.com/114373450/209967705-3349d41d-64f8-4ef6-82e8-6a2c8bd1ed07.png)

### 👀 원리
div안에 내용을 보이지 않게 설정해두었다가(display : none) 버튼을 클릭했을때 보이도록하는 (display:block) 기능입니다!<br>
반대로 레이어창이 나오고 닫고 싶을땐 X 버튼이나 닫기버튼을 누르면 다시 보이지 않게 설정(display : none)해줍니다.<br>

### 🎃 필요한 개념
1. [CSS] 선택자<br>
참고: [css 선택자 모음집](https://webty.tistory.com/60)

2. [CSS] display 속성 : none <--> block<br>
참고 https://ofcourse.kr/css-course/display-%EC%86%8D%EC%84%B1

3. [Javascript] DOM - document.getElementBy..
> #### document 객체의 메소드
>querySelector(): 선택자로 선택되는 요소를 선택<br>
>getElementById(): 해당 아이디의 요소를 선택 <br>
>getElementsByTagName(): 해당 태그 이름의 요소를 모두 선택해 배열로 저장<br>
>getElementsByClassname(): 해당 클래스에 속한 요소를 모두 선택해 배열로 저장<br>
>getElementsByName(): 해당 name 속성값을 가지는 요소를 모두 선택해 배열로 저장<br>
>querySelectorAll(): 선택자로 선택되는 요소를 모두 선택해 배열로 저장

참고: http://www.tcpschool.com/javascript/js_dom_document

4. [javascript] 이벤트 리스너
> #### 이벤트 등록<br>
>객체.addEventListner(이벤트명, 실행할이벤트리스너, 이벤트전파방식);<br>
>이벤트 타입 : 이벤트 리스너를 등록할 이벤트 타입<br>
>실행할 이벤트 리스너 : 지정된 이벤트가 발생했을 때 실행할 이벤트 리스너<br>
>이벤트 전파 방식 : false면 버블링(bubbling) 방식, true면 캡처링(capturing) 방식<br>

#### (참고) 이벤트 제거
객체.removeEventListner(이벤트타입, 이벤트리스너);

참고: https://nevertrustbrutus.tistory.com/310


### 예제 
(buyselect.html buyselect.css buyselect.js+ layer_auth_policy.html layer_auth_policy.css )

### ⛏ 방법1: 자바스크립트 인라인 이벤트

**step1.레이어 div을 만들고 class 또는 id 값 주기- 레이어의 초기상태를 보이지 않게 숨기기**
`<div class="layer lg layer_auth_policy" style="display:none">`

**step2. 레이어창 css효과주기**
> 스타일 설정이 핵심! ( layer.css에 전체 내용이 있습니다!!)
```css
//전체화면 뒤에 dimm 처리 z-index를 통해 원래화면 앞으로 가져온다.
`.layer { position: fixed; top: 0; left: 0; right: 0; bottom: 0; 
          background-color: rgba(34, 34, 34, .5); z-index: 1010;}`
//레이어 창 height와 width 결정
`.layer_auth_policy.md .layer_container{height: calc(100% - 60px); width: 580px;}`
//레이어 창이 정 가운데 가도록 설정
`.layer_container { overflow: hidden; position: absolute; top: 50%; left: 50%;
    -webkit-transform: translate(-50%, -50%); transform: translate(-50%, -50%);}`
```
**우리는 이미 준비해놨기 때문에 링크만 걸면 됩니다!**
```
<link rel="stylesheet" href="../../css/layer/layer.css">
<link rel="stylesheet" href="../../css/layer/layer_auth_policy.css">
```
**step3. 태그를 통해 클릭했을 때 함수를 호출 합니다.**
1. href이용시
```
<a href="javascript:openPop()">정산계좌 등록</a>
<a href="javascript:closePop();">닫기</a>
```
2. onclick이용시
```
<button type="button" class="btn btn_standard outlinegrey small btn_layer_open" 
          onclick="pop_auth_policy()"> 검수기준 </button>
<a class="btn_layer_close"  onclick="close_auth_policy()"><img src="../../img/close.png"></a>
```
**step4. 자바 스크립트 함수 완성**
```javascript
function close_auth_policy(){
    document.querySelector('.layer_auth_policy').style.display="none"
//.layer_auth_policy를 선택하고! 스타일을 줍니다! 안보이도록!
}
function pop_auth_policy(){
    document.querySelector('.layer_auth_policy').style.display="block"
//.layer_auth_policy를 선택하고! 스타일을 줍니다! 보이도록!
}
```

### ⚒ 방법2 jquery 활용
step0. head에 jquery cdn 추가
```
<script src="https://code.jquery.com/jquery-3.6.3.min.js"
    integrity="sha256-pvPw+upLPUjgMXY0G+8O0xUf+/Im1MZjXxxgOcBQBXU=" crossorigin="anonymous"></script>
```

step1. 위와 동일합니다

step2. 위와 동일합니다.

step3. 위와 동일합니다.

step4. jquery로 이벤트와 효과 부여하기 (javascript 대신 넣기)
기본문법: https://soft91.tistory.com/9 참고
```javascript
//기본 틀
$("버튼선택자").이벤트등록메서드(function() {
        $("레이어창선택자").효과메서드;
});

<script type="text/javascript">
$(document).ready(function() {

    $(".btn_layer_open").click(function() {
        $(".layer_auth_policy").fadeIn();
    });

    $(".btn_layer_close").click(function(){
        $(".layer_auth_policy").fadeOut();
    });
});
</script>
```
### 📌 방법3 자바스크립트 화살표 함수 이용
추가예정
