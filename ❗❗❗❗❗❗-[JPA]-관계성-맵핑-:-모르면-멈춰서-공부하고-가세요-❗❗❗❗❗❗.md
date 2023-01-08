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
### @JoinColumn(name="", referencedColumnName="")   
#### name - 원하는 이름을 마음대로 설정 가능
들어갈 내용: **"테이블에 들어갈 컬럼명"**   
기본값: **필드명_[참조하는테이블의 기본 키 컬럼명]**
#### referencedColumnName - 정확한 값을 넣지 않으면 예외 발생
들어갈 내용: **대상 테이블의 참조하는 컬럼명**
기본값: **참조하는 테이블의 기본 키 컬럼명**
#### foreignkey: 외래 키 제약조건을 직접 지정할 때 사용하며, 테이블을 생성할 때만 사용한다.
#### unique,nullable,insertable, updateable, columnDefinition, table 설정 가능
#### 우리코드 예시
```
public class Brand {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idx;                   // 번호
    private String name;                // 브랜드명
    private Long totalConclusion;      // 총 거래체결 수
    private String modifiedBy;           // 수정한 관리자
    private LocalDateTime modifiedAt;  // 수정 날짜
    private String createdBy;           // 작성자
    private LocalDateTime createdAt;     // 등록날짜

    @ToString.Exclude
    @OneToMany(fetch = FetchType.LAZY, mappedBy = "brand", cascade = CascadeType.ALL)
    private List<Product> products;
```
```
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long idx; // 번호

    private String name; // 상품명
    private String nameKor; // 상품명(한글)
    private String img; // 상품 이미지 주소

    @ManyToOne
    @JoinColumn(name="brand_idx")
    private Brand brand;

    private String size; // 사이즈
    private String category; // 카테고리
    private Long wishCount; // 관심상품수
    private String modelNum; // 모델번호
    private String releaseDate; // 출시일
    private String color; // 컬러
    private String firstPrice; // 발매가
    @OneToMany(fetch = FetchType.LAZY, mappedBy = "product", cascade = CascadeType.ALL)
    @ToString.Exclude
    private List<Conclusion> conclusions;
```
