# 컨트롤러
```
@GetMapping("/search-hashtag")
    public String searchArticleHashtag(
            @RequestParam(required = false)String searchValue,
            @PageableDefault(size = 10, sort = "id", direction = Sort.Direction.DESC) Pageable pageable, ModelMap map
    ){
        Page<ArticleResponse> articles = articleService.searchArticleViaHashTag(searchValue, pageable).map(ArticleResponse::from); // 1.
        List<Integer> barNumbers = paginationService.getPaginationBarNumbers(pageable.getPageNumber(), articles.getTotalPages());  // 2.
        List<String> hashTags = articleService.getHashtags();  // 3.

        map.addAttribute("articles", articles);
        map.addAttribute("hashtags", hashTags);
        map.addAttribute("paginationBarNumbers", barNumbers);
        map.addAttribute("searchTypes", SearchType.values());
        return "articles/search-hashtag";
    }
```

## 1. articleService.searchArticleViaHashTag(searchValue, pageable)
```
@Transactional(readOnly = true)
    public Page<ArticleDto> searchArticleViaHashTag(String hashtag, Pageable pageable){
        if(hashtag == null || hashtag.isBlank()){
            return Page.empty(pageable);  // hashtag가 null이거나, 비어 있으면 emptyList 반환
        }
        return articleRepository.findByHashtag(hashtag, pageable).map(ArticleDto::from); // hashtag에 값이 있을 경우   1-1
    }
```

### 1-1-1. articleRepository.findByHashtag(hashtag, pageable)
* hashtag로 article 찾기
### 1-1-2. ArticleDto::from: findByHashtag로 찾아온 Article 객체를 Dto로 변환해주는 함수
```
public static ArticleDto from(Article entity){
        return new ArticleDto(
                entity.getId(),
                UserAccountDto.from(entity.getUserAccount()),
                entity.getTitle(),
                entity.getContent(),
                entity.getHashtag(),
                entity.getCreatedBy(),
                entity.getCreatedAt(),
                entity.getModifiedBy(),
                entity.getModifiedAt()
        );
    }
```

## 2.  paginationService.getPaginationBarNumbers(pageable.getPageNumber(), articles.getTotalPages())
```
 public List<Integer> getPaginationBarNumbers(int currentPageNumber, int totalPages){
        int startNumber = Math.max(currentPageNumber - (BAR_LENGTH / 2), 0); // 현재 페이지넘버에서 바길이(여기선 5)/2를 뺀 값과 0 중 큰 값을 바의 시작값으로 설정
        int endNumber = Math.min(startNumber + BAR_LENGTH, totalPages);       // 시작값에서 바길이(5)를 더한 값과 총 페이지수 중 작은 값을 바의 끝값으로 설정
        return IntStream.range(startNumber, endNumber).boxed().toList(); // 시작값부터 끝값까지(int)를 boxed()를 통해 Integer타입으로 변환, 리스트에 저장한 것을 반환
    }
```

## 3. articleService.getHashtags()
```
public List<String> getHashtags(){
        return articleRepository.findAllDistinctHashtags();   // Article객체들에서 중복을 허용하지 않고 모든 hashtag를 List<String>으로 반환
    }
```

