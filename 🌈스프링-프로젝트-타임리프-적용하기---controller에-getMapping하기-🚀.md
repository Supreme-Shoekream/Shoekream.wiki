## 이 글은 팀원들과 협업하기 위해 만든 글입니다.
### strp1. git pull origin main 해서 스프링프로젝트를 다운로드 받습니다

### step2. 실행하기 전 appication.yml 또는 yaml 파일은 main> resource 안에 만들어 줍니다.
저는 간단하게 이렇게 적었습니다
```java
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://127.0.0.1:3306/aidev❗❗❗?serverTimezone=Asia/Seoul
    username: root
    password: ❗❗❗
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true

server:
  port: 8889

```
❗❗❗는 다를 수 있는 부분이니 확인하시고 바르게 설정해 주세요!
### step3. 작업하신 파일 중 js css 파일부터 복사 붙여 넣기 후에 html을 가져옵니다.
- html부터 가져오는경우 마음대로 경로가 바뀔 수 있기 때문!!<br>
- 폴더링 작업 필수!!
### step4. html의 css js 경로가 맞는지 확인합니다.
저는 ctrl + F를 통해 "../.."을 ctrl + R을 통해 ""로 한번에 바꿨더니 해결됬습니다!
### step5. 타임리프를 적용합니다.
```html
<!-- Header 시작 -->
    <header th:replace="/fragment/order_header.html :: order_header"></header>
<!-- Header 끝 -->
<!--검수기준 레이어 창 layer_auth_policy-->
    <div th:replace="/layer/layer_auth_policy.html :: layer_auth_policy"></div>
<!--검수기준 레이어창 끝 layer_auth_policy-->
<!--footer 시작-->
    <footer th:replace="/fragment/footer.html :: footer"></footer>
<!--footer 끝-->
```
**< div th:replace=" 그 파일 경로 :: 타임리프에 적용한 이름"></div>**

### step6. 이제 가져온 애들의 css/js를 head에 넣어줍니다.
```html
<link rel="stylesheet" href="/css/buy/header.css">
<link rel="stylesheet" href="/css/layer/layer.css">
<link rel="stylesheet" href="/css/layer/layer_auth_policy.css">
<link rel="stylesheet" href="/css/fragment/footer.css">
```
### step7. 이제 컨트롤러에 이름을 등록해줍니다.
```java
@GetMapping(path="buyselect")   //http://localhost:8889/buyselect
public ModelAndView buyselect(){ //이름은 비슷하게 설정해주세요!
    return new ModelAndView("/buy/buySelect"); //viewName: 페이지이름이랑 같게 경로와 이름을 넣어주세요!
}
```

### 예제(buyselect.html)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SHOEKREAM | 한정판 거래의 FLEX</title>
  <link rel="stylesheet" href="/css/buy/buySelect.css">
  <link data-n-head="ssr" rel="icon" type="image/x-icon" href="https://kream.co.kr/favicon.ico">
  <link rel="stylesheet" href="https://fonts.googleapis.com/earlyaccess/notosanskr.css"/>
  <link rel="stylesheet" href="/css/buy/header.css">
  <link rel="stylesheet" href="/css/layer/layer.css">
  <link rel="stylesheet" href="/css/layer/layer_auth_policy.css">
    <link rel="stylesheet" href="/css/fragment/footer.css">
  <script src="https://code.jquery.com/jquery-3.6.3.min.js"
  integrity="sha256-pvPw+upLPUjgMXY0G+8O0xUf+/Im1MZjXxxgOcBQBXU="
  crossorigin="anonymous"></script>

</head>
<body>
    <!-- Header 시작 -->
    <header th:replace="/fragment/order_header.html :: order_header"></header>
    <!-- Header 끝 -->
    <div class="container buy lg">
        <div class="content_area">
            <div class="buy_before">
                <div class="buy_before_check">
                    <div class="product_info">
                        <div class="product_thumb">
                            <div class="product" style="background-color: rgb(235, 240, 245);">
                                <img class="product_img" src="https://kream-phinf.pstatic.net/MjAyMjEyMDFfMTUy/MDAxNjY5ODg2NzQ5NTA1.W-ENBVBUcJ1HF3wOE4t2XVqe2UWB_yt992EeH70Jymkg.f6izHKIFNoOtH8A66N0D17fN-VXMVtpNSCPfLM0QLRAg.PNG/a_2b04630496ac4730a559f772a04e4972.png?type=m_webp">
                            </div>
                        </div>
                        <div class="product_detail">
                            <p class="code">DQ0581-001</p>
                            <p class="name">Nike x Sacai Zoom Cortez SP Iron Grey</p>
                            <p class="translated_name">나이키 x 사카이 줌 코르테즈 SP 아이언 그레이</p>
                        </div>
                    </div>
                </div>
                <div class="buy_before_select">
                    <div class="select_area lg">
                        <ul class="select_list">
                        <li class="select_item">
                            <button role="button" aria-selected="false" class="select_link buy bid" >
                                <div class="link_inner">
                                    <span class="size"> 225 </span>
                                    <span class="price">구매입찰</span>
                                </div>
                            </button>
                        </li>
                        <li class="select_item">
                            <button role="button" aria-selected="true" class="select_link buy" >
                                <div class="link_inner">
                                    <span class="size"> 230 </span>
                                    <span class="price">345,000</span>
                                </div>
                            </button>
                        </li>
                        <li class="select_item">
                            <button role="button" aria-selected="false" class="select_link buy" >
                                <div class="link_inner">
                                    <span class="size"> 235(US 4.5) </span>
                                    <span class="price">340,000</span>
                                </div>
                            </button>
                        </li>
                        <li class="select_item">
                            <button role="button" aria-selected="false" class="select_link buy" >
                                <div class="link_inner">
                                    <span class="size"> 235(US 5) </span>
                                    <span class="price">340,000</span>
                                </div>
                            </button>
                        </li>
                        <li class="select_item">
                            <button role="button" aria-selected="false" class="select_link buy" >
                                <div class="link_inner">
                                    <span class="size"> 240(US 5.5) </span>
                                    <span class="price">334,000</span>
                                </div>
                            </button>
                        </li>
                        <li class="select_item">
                            <button role="button" aria-selected="false" class="select_link buy">
                                <div class="link_inner">
                                    <span class="size">240(US 6) </span>
                                    <span class="price">314,000</span>
                                </div>
                            </button>
                        </li>
                    </ul>
                </div>
                <div class="order_btn_area" style="display: none;" id="next">
                    <a  href="#" class="btn_order order_buy buy clickable" >
                        <div  class="box">
                            <div  class="order_case_info">
                                <span  class="order_price">345,000</span>
                                <span  class="order_desc">일반배송</span>
                            </div>
                        </div>
                    </a>
                </div>
            </div>
        </div>
        <!--검수기준 레이어 창 layer_auth_policy-->
        <div th:replace="/layer/layer_auth_policy.html :: layer_auth_policy"></div>
        <!--검수기준 레이어창 끝 layer_auth_policy-->
    </div>
        <!--footer 시작-->
    <footer th:replace="/fragment/footer.html :: footer"></footer>
        <!--footer 끝-->
</div>
</body>
<script type="text/javascript" src="/js/buy/buySelect.js"></script>
</html>
```
java(pageController)
```java
package com.supreme.shoekream.controller.page;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.servlet.ModelAndView;

@Controller
@RequestMapping("/")
public class pageController {

    @GetMapping(path="buy")   //http://localhost:8889/buy
    public ModelAndView buy(){
        return new ModelAndView("/buy/buy");
    }   //viewName: 페이지이름이랑 같아야함

    @GetMapping(path="buyselect")   //http://localhost:8889/buyselect
    public ModelAndView buyselect(){
        return new ModelAndView("/buy/buySelect");
    }

}
```

