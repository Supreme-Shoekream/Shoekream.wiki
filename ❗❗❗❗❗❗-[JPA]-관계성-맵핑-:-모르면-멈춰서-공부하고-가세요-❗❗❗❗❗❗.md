## ✅ 들어가기 전에 알아야할 내용

> ### 🛫 ORM(Object-Relational Mapping)
> - 객체와 관계형 DB를 매핑
> - 객체를 마치 자바 컬렉션에 저장할 수 있고, 적절한 SQL을 생성해서 DB객체에 저장

> ### 🌈JPA(Java Persistance API)
> - 자바의 ORM 기술 표준
> - 객체를 DB에 저장하고 관리할 떄 개발자가 직접 SQL을 작성하지 않아도 됨
> - JPA가 개발자 대신 적절한 SQL을 생성해서 DB에 전달하고 객체를 자동으로 Mapping
> - 스프링 부트는 ORM 프레임워크(Hibernate)가 탑제되어 있음

## ✅ @JoinColumn과 연관관계의 주인 (mappedBy)
[잘 정리 되어있는 글](https://ttl-blog.tistory.com/126)   
>### @JoinColumn(name="", referencedColumnName="")   
>#### name - 원하는 이름을 마음대로 설정 가능
>들어갈 내용: **"테이블에 들어갈 컬럼명"**   
>기본값: **필드명_[참조하는테이블의 기본 키 컬럼명]**

>#### referencedColumnName - 정확한 값을 넣지 않으면 예외 발생
>들어갈 내용: **대상 테이블의 참조하는 컬럼명**
>기본값: **참조하는 테이블의 기본 키 컬럼명**

#### foreignkey: 외래 키 제약조건을 직접 지정할 때 사용하며, 테이블을 생성할 때만 사용한다.

#### @Column처럼 unique,nullable,insertable, updateable, columnDefinition, table 설정 가능

#### 우리코드 예시
```
public class Brand {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idx;                   // 번호
    private String name;                // 브랜드명

    @ToString.Exclude
    @OneToMany(fetch = FetchType.LAZY, mappedBy = "brand", cascade = CascadeType.ALL)
    private List<Product> products;
```
```
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idx; // 번호

    @ManyToOne
    @JoinColumn(name="brand_name", referencedColumn="name")
    private Brand brand;
```
이렇게 되면 테이블에는 아래와 같이 들어간다고 생각하시면 됩니다!   
```
         idx | brand_name |  -- 내가 정한이름
         1   |   nike     |  -- 예시(name을 foreign key로 설정) 
```
만약에 아무것도 안쓰고 @JoinColumn만 쓴다면 기본값이 들어가겠죠?
```
         idx | brand_idx |   -- 기본값 : 필드명_참조하는테이블 Primary key 컬럼명
         1   |     3     |   -- brand의 Primary key인 idx
```
저희는 안전하게 모두 작성을 해준겁니다!

## ✅ 연관관계 주인 
### 연관관계 주인 정하는 법 : 테이블의 외래 키가 있는 곳
### OneToMany, ManyToOne 관계는 항상 Many쪽이 외래키를 가지기 때문에 연관관계 주인입니다!
### 양방향 매핑 시 주의할 점 : 연관관계의 주인을 정해줘야한다.
> 아무리 주인이 아닌 곳에서 객체를 변경해 보아봤자 데이터베이스에는 적용이 안된다. (null값이 들어감)
> 꼭 연관관계의 주인에 값을 세팅해 주어야 하며, 가급적 두 객체 모두에게 값을 세팅해주도록 하는 것이 좋다.
### 연관관계 주인의 역할: 외래키를 등록, 수정, 삭제 (주인이 아니면 외래키를 읽기만 가능)
### 연관관계 주인을 세팅 안했을때 문제: 자세한건 위 링크 참고

## ✅ MappedBy
> 연관관계의 주인을 지정해주는 속성✨✨: "나는 내 연관관계의 주인의 [???] 필드에 해당해!"
> 연관관계의 주인은 mappedBy 속성을 사용하지 않는다.
> 주인이 아니라면 mappedBy 속성을 사용해서 주인이 아님을 설정합니다. 속성의 값으로는 연관관계의 주인을 지정해줍니다.
> mappedBy 속성에 들어올 이름은, 연관관계 주인의 해당 속성의 필드명과 일치해야 합니다.
예를들어 Product에서 Brand를 private Brand ipip;라고 설정했다면, Brand에서 @OneToMany(mappedby="ipip")라고 해야합니다.
보통 필드명과 클래스명을 같도록 private Brand brand라고 쓰기때문에, Brand에서 @OneToMany(mappedby="brand")라고 쓴겁니다!


