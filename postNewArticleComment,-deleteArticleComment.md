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

### repository

### ArticleCommentDto

### article

### BoardPrincipal