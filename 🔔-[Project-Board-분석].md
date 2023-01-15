## 1. Entity/Dto/req/rep 
### 👩 UserAccount
#### Entity - Class
```
UserAccount: userId,userPassward, email, nickname, memo 컬럼
protected UserAccount() {} 빈생성자
public UserAccount(...){this.dd =dd...}모두있는 생성자
of메소드(새로운 엔티티로 복제 - setter가 안되기때문에?) 
hashCode, equals -- ?
```
#### Dto - Record
```
UserAccountDto - userId, userPassword, email, nickname, memo, createdAt, createdBy, modifiedAt, modifiedBy 매개변수
of메소드1 - 모든
of메소드2 - create/update용(userId, userPassword, email, nickname, memo)
from - Entity가 들어가서 Dto가 나온다.
toEntity() - UserAccoutDto.toEntity = UserAccount.of(...)
```
### 🖼 Article
#### Entity -class 
```
Article - id, userAccount, title, content, hashtag, Set<ArticleComment>
+ (createdBy, createdAt, modifiedBy, modifiedAt)
빈생성자
userAccount, title, content, hashtag 생성자
외부에서쓸 of
hashCode/equals
```
#### Dto(ArticleDto)
```
id, userAccountDto, title, content, hashtag, createdBy, createdAt, modifiedBy, modifiedAt
of,from(id, userAccountDto, title, content, hashtag, createdBy, createdAt, modifiedBy, modifiedAt)
toEntity(userAccountDto,title,content,hashtag)
of
```

## 2. 사용할 데이터 repository 쿼리메소드짜오기
## 3. 사용할 로직짜오기(read/list)
## 4. 컨트롤러 만들기 + get방식으로 검색해서 테스트
## 5. 화면에 찍어보기(th.xml)
## 6. Api만들기(비동기 처리를 위한) - create/update/delete
## 7. 서비스/ 컨트롤러 만들기
## 8. 포스트맨을 통한 테스트 진행
## 9. fetch로 연결 진행
deadline : 26일 ( 쉬운 기능들 완료 ! ) 
