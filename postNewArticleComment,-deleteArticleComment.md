### controller
```package com.koreait.projectboard.controller;

import com.koreait.projectboard.dto.UserAccountDto;
import com.koreait.projectboard.dto.request.ArticleCommentRequest;
import com.koreait.projectboard.dto.security.BoardPrincipal;
import com.koreait.projectboard.service.ArticleCommentService;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

@RequiredArgsConstructor
// final이 붙은 필드의 생성자를 자동 생성해주는 lombok
@RequestMapping("/comments")
// 요청 들어온 URI의 요청과 Annotation value 값이 일치하면 해당 클래스나 메소드가 실행
// Controller 객체 안의 메서드와 클래스에 적용 가능
@Controller
// 중간제어자 역할
// 필요한 로직 처리를 위한 서비스를 호출
// @RestController - @Controller와 @ResponseBody가 결합된 어노테이션으로 컨트롤러 클래스의 각 메서드마다 @ResponseBody를 추가할 필요가 없음
```
``` @PostMapping("/new")
    // post 형식으로 해당 url 호출시 메서드 실행
    // /comments/new
    public String postNewArticleComment(
            @AuthenticationPrincipal BoardPrincipal boardPrincipal, // 로그인한 회원정보 확인
            ArticleCommentRequest articleCommentRequest // 글번호, 댓글내용을 저장할수 있는 record 형식으로 데이터 요청받음
    ) {
        articleCommentService.saveArticleComment(articleCommentRequest.toDto(boardPrincipal.toDto()));
        // 유저정보, 글번호, 댓글을 매개변수로 서비스의 저장하는 메서드 호출
        return "redirect:/articles/" + articleCommentRequest.articleId();
        // 글번호를 붙여서 리턴
        // redirect:/articles/{articleId}
    }
```
```@PostMapping ("/{commentId}/delete")
    // post 형식으로 해당 url 호출시 메서드 실행
    public String deleteArticleComment(
            @PathVariable Long commentId,
            // URL 안의 번호를 commentId에 요청받음
            @AuthenticationPrincipal BoardPrincipal boardPrincipal,
            // 유저 정보 저장
            Long articleId
            // 게시글 번호
    ) {
        articleCommentService.deleteArticleComment(commentId, boardPrincipal.getUsername());
        // 댓글번호, 유저이름을 매개변수로 서비스의 삭제하는 메서드 호출
        return "redirect:/articles/" + articleId;
        // 글번호 붙여서 리턴
        // redirect:/articles/{articleId}
    }
```
### service
```
@RequiredArgsConstructor
// final이 붙은 필드의 생성자를 자동 생성해주는 lombok
@Transactional
// 트랜잭션 처리 지원
// 모든 작업들이 성공적으로 완료되어야 작업 묶음의 결과를 적용하고, 어떤 작업에서 오류가 발생했을 때는 이전에 있던 모든 작업들이 성공적이었더라도 없었던 일처럼 완전히 되돌리는 것
@Service
// 비즈니스 로직이나 repository layer 호출하는 함수에 사용
```
```
public void saveArticleComment(ArticleCommentDto dto){
        // ArticleCommentDto 형으로 데이터 받음
        Article article = articleRepository.getReferenceById(dto.articleId());
        // 게시물번호를 참조하여 Article 엔티티 저장
        UserAccount userAccount = userAccountRepository.getReferenceById(dto.userAccountDto().userId());
        // 유저정보에 유저 아이디 참조하여 정보 저장
        articleCommentRepository.save(dto.toEntity(article, userAccount));
        // 저장
        // toEntity(Article article, UserAccount userAccount)
    }
```
```
public void deleteArticleComment(Long articleCommentId, String userId) {
        articleCommentRepository.deleteByIdAndUserAccount_UserId(articleCommentId, userId);
        // 글번호, 유저 아이디 받아서 삭제
    }
```
### repository
```
@RepositoryRestResource
public interface ArticleCommentRepository extends JpaRepository<ArticleComment, Long>,
        QuerydslPredicateExecutor<ArticleComment>,
        QuerydslBinderCustomizer<QArticleComment> {

    List<ArticleComment> findByArticle_Id(Long articleId);
    void deleteByIdAndUserAccount_UserId(Long articleCommentId, String userId);

    @Override
    default void customize(QuerydslBindings bindings, QArticleComment root){
        bindings.excludeUnlistedProperties(true);
        bindings.including(root.content, root.createdAt, root.createdBy);
        bindings.bind(root.content).first(StringExpression::containsIgnoreCase);
        bindings.bind(root.createdAt).first(DateTimeExpression::eq);
        bindings.bind(root.createdBy).first(StringExpression::containsIgnoreCase);
    }
}
```
![image](https://user-images.githubusercontent.com/105429685/212539094-d6022bde-79ad-435f-afde-4f3af994a7c8.png)
### ArticleCommentDto
```
public record ArticleCommentDto(
        Long id,
        Long articleId,
        UserAccountDto userAccountDto,
        String content,
        String createdBy,
        LocalDateTime createdAt,
        String modifiedBy,
        LocalDateTime modifiedAt
) {
    public static ArticleCommentDto of(Long id, Long articleId, UserAccountDto userAccountDto, String content, String createdBy, LocalDateTime createdAt, String modifiedBy, LocalDateTime modifiedAt){
        return new ArticleCommentDto(id, articleId, userAccountDto, content, createdBy, createdAt, modifiedBy, modifiedAt);
    }

    public static ArticleCommentDto of(Long articleId, UserAccountDto userAccountDto, String content) {
        return new ArticleCommentDto(null, articleId, userAccountDto, content, null, null, null, null);
    }

    public static ArticleCommentDto from(ArticleComment entity){
        return new ArticleCommentDto(
                entity.getId(),
                entity.getArticle().getId(),
                UserAccountDto.from(entity.getUserAccount()),
                entity.getContent(),
                entity.getCreatedBy(),
                entity.getCreatedAt(),
                entity.getModifiedBy(),
                entity.getModifiedAt()
        );
    }

    public ArticleComment toEntity(Article article, UserAccount userAccount){
        return ArticleComment.of(
                article,
                userAccount,
                content
        );
    }
}
```
### article
```
@Getter
@ToString(callSuper = true)
@Table(indexes = {
        @Index(columnList = "title"),
        @Index(columnList = "hashtag"),
        @Index(columnList = "createdAt"),
        @Index(columnList = "createdBy")
})
@Entity
public class Article extends AuditingFields{
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Setter @ManyToOne(optional = false) @JoinColumn(name="userId") private UserAccount userAccount;    // 유저 정보
    @Setter @Column(nullable = false) private String title; // 제목
    @Setter @Column(nullable = false, length = 10000) private String content; // 본문
    @Setter private String hashtag; // 해시태그

    @ToString.Exclude
    @OrderBy("createdAt DESC")
    @OneToMany(mappedBy = "article", cascade = CascadeType.ALL)
    private final Set<ArticleComment> articleComments = new LinkedHashSet<>();

    protected Article() {}

    private Article(UserAccount userAccount, String title, String content, String hashtag) {
        this.userAccount = userAccount;
        this.title = title;
        this.content = content;
        this.hashtag = hashtag;
    }

    public static Article of(UserAccount userAccount, String title, String content, String hashtag) {
        return new Article(userAccount, title, content, hashtag);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }

    @Override
    public boolean equals(Object obj) {
        if(this == obj) return true;
        if(!(obj instanceof Article article)) return false;
        return id != null && id.equals(article.id);
    }
}
```
### BoardPrincipal
```
public record BoardPrincipal(
        String username,
        String password,
        Collection<? extends GrantedAuthority> authorities,
        String email,
        String nickname,
        String memo
) implements UserDetails {

    public static BoardPrincipal of(String username, String password, String email, String nickname, String memo){
        Set<RoleType> roleTypes = Set.of(RoleType.USER);
        return new BoardPrincipal(
                username,
                password,
                roleTypes.stream().map(RoleType::getName)
                        .map(SimpleGrantedAuthority::new)
                        .collect(Collectors.toUnmodifiableSet()),
                email,
                nickname,
                memo
        );
    }

    public static BoardPrincipal from(UserAccountDto dto){
        return BoardPrincipal.of(
                dto.userId(),
                dto.userPassword(),
                dto.email(),
                dto.nickname(),
                dto.memo()
        );
    }

    public UserAccountDto toDto(){
        return UserAccountDto.of(
                username,
                password,
                email,
                nickname,
                memo
        );
    }


    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return authorities;
    }

    @Override
    public String getPassword() {
        return password;
    }

    @Override
    public String getUsername() {
        return username;
    }

    @Override
    public boolean isAccountNonExpired() {
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return true;
    }

    @Override
    public boolean isEnabled() {
        return true;
    }

    public enum RoleType {
        USER("ROLE_USER");

        @Getter private final String name;

        RoleType(String name){
            this.name = name;
        }
    }
}
```