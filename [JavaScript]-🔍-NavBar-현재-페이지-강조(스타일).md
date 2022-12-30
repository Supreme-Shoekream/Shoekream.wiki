### 👀 원리파악
URL을 저장하고 각 메뉴에 name을 지정하여 <br>
URL이 name을 포함하고 있는 경우 스타일 클래스를 추가

### 🎃 필요한 개념
includes() : 매개변수를 포함하고 있는 경우 true <br>
포함하지 않는 경우 false를 반환

⛏ 예제( point.html + point.js )
```html
/* html에 name 지정 */
<li class="menu_item"><a name="profile" href="/users/html/my/profile.html" class="menu_link">프로필 정보 </a></li>
<li class="menu_item"><a name="address" href="/users/html/my/address.html" class="menu_link">주소록</a></li>
<li class="menu_item"><a name="payment" href="/users/html/my/payment.html" class="menu_link">결제 정보</a></li>
<li class="menu_item"><a name="account" href="/users/html/my/account.html" class="menu_link">판매 정산 계좌</a></li>
<li class="menu_item"><a name="receipt" href="/users/html/my/receipt.html" class="menu_link">현금영수증정보</a></li>
<li class="menu_item"><a name="point" href="/users/html/my/point.html" class="menu_link">포인트 </a></li>
```

```javascript
/* js 이용하여 Class 추가 */
window.onload = menuSelect();

function menuSelect(){
var link = window.location.href
var menuList = document.getElementsByClassName("menu_link")
for(let i=0;i<menuList.length;i++){
    if(link.includes(menuList[i].getAttribute('name'))){
        menuList[i].classList.add('menu_select')
    }
  }
}
```