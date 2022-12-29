✔ 협업을 위한 개발가이드로 팀원을 위해 작성한 글입니다.

## **방법: JavaScript**


### **👀 원리파악**

![image](https://user-images.githubusercontent.com/97867479/209888381-5c06a5b9-c0a0-4e32-a54c-aade06d55310.png)

1.    위의 경우처럼 input type="text" 대신 input type="number"를 이용하면 숫자만 입력이 가능하다!
<br>
      그리고 아래 예시처럼 text 타입은 입력 수 제한이 가능하지만 number 타입은 불가능 하다

<br>`<input type="text" name="inputBox" maxlength="10">`<br>

![image](https://user-images.githubusercontent.com/97867479/209888540-f244f003-87d6-4740-a740-c462153c3815.png)
<br>
[참고 이미지: https://cofs.tistory.com/215]
 
### 🎃 필요한 개념

참고: https://cofs.tistory.com/215

이 문제를 대체할 방법은 2가지가 있다!

**1. max와 min 속성을 이용하기**
number 타입은 max와 min 속성을 사용 가능하다. 하지만 항상 적용되지 않으므로 좋은 방법은 아니라고 한다.

`<input type="number" name="inputBox" min="5" max="10">`<br>
<br>

**2. oninput 이벤트를 사용하여 자바스크립트로 처리**

html에 oninput 이벤트를 적용하면 해결할 수 있다

`<input type="number" maxlength="11" oninput="maxLengthCheck(this)" class="input_txt in_essValue" name="hp" placeholder="숫자만 입력">` <br>
<br>

자세한 방법은 아래 예제에서 확인해보자

[🎇추가정보] 아래 테이블은 html의 input 태그 type 속성모음이다

![image](https://user-images.githubusercontent.com/97867479/209888926-5d27c5f9-49ed-4add-a32d-6b67a8dc677a.png)
<br>
[참고 이미지: https://cofs.tistory.com/215]

### **예제 (join.html join.js)**

`<input type="number" maxlength="11" oninput="maxLengthCheck(this)" class="input_txt in_essValue" name="hp" placeholder="숫자만 입력">`

```js
// input 타입 넘버에 maxlength 설정
function maxLengthCheck(object){
    if (object.value.length > object.maxLength){
        object.value = object.value.slice(0, object.maxLength);
    }    
}
```