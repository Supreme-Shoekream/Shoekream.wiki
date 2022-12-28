✔ 협업을 위한 개발가이드로 팀원을 위해 작성한 글입니다.

## **방법: jQuery**


### **👀 원리파악**
1.    전달 받을 value값을 놓을 위치에 id를 설정해준다 (#input_shoesize)


```html
<input type="text" placeholder="선택하세요" disabled="disabled" autocomplete="off" value="" class="input_txt hover text_fill" name="shoesize" id="input_shoesize">
```

2.    불러 올 값이 있는 장소이다

`<div class="layer lg size_layer" style="display: none;">`

3.    Size_submit_btn 태그를 클릭 시에 아래의 값을 불러올 수 있도록 해야 한다

```html
<div class="layer_btn">`
    <a type="button" class="btn solid disabled medium" id="size_submit_btn"> 확인 </a>
</div>
```
 
4.    size_layer 클래스 안에 있는 size_item 클래스 안에 있는 btn 클래스의 값을 가져 와야 한다

`<div class="size_item">`
                            `<a type="button" class="btn outlinegrey medium">`
                                `<span class="info_txt">240</span>`
                            `</a>`
                        `</div>`
 
### 🎃 필요한 개념
1. .value()<br>
input, select와 textarea의 값을 불러오기 위해 사용되는 방법이다<br>
참고: https://api.jquery.com/val/<br>

2. .on() <br>
The .on() method attaches event handlers to the currently selected set of elements in the jQuery object<br>
참고: https://api.jquery.com/on/

### **예제 (join.html loginStyle.css join.js)**

`$(document).on('click', '#size_submit_btn', function(){
    $(".size_layer").css('display', 'none');//팝업닫고
    $("#input_shoesize").val(document.querySelector('.size_item.active .btn').text.trim());
});`