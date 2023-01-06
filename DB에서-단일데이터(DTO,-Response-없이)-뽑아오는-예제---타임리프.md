## HTML

![](https://user-images.githubusercontent.com/61074722/211011544-45aff2d2-b865-46e2-a3bc-2b62a9e8685c.png)

***


## th.xml

![](https://user-images.githubusercontent.com/61074722/211011755-8d60c69f-43ad-40e6-9e32-c6da6e3ca8c3.png)


***


## Controller

```
@RequestMapping("list")
@Controller
@RequiredArgsConstructor
public class MovieController {

    private final MovieService movieService;

    @GetMapping
    public String movies(ModelMap map){
        map.addAttribute("movies", movieService.list());
        return "movieList";
    }
}
```

## Service
```
@Service
@RequiredArgsConstructor
@Transactional
public class MovieService {

    private final MovieRepository movieRepository;

    @Transactional(readOnly=true)
    public List<Movie> list(){
        return movieRepository.findAll();
    }
}

```
***


## 참고

+) ThymeleafConfig 넣어주기
```
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.ConstructorBinding;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.thymeleaf.spring5.templateresolver.SpringResourceTemplateResolver;

@Configuration
public class ThymeleafConfig {
    @Bean
    public SpringResourceTemplateResolver thymeleafTemplateResolver(
            SpringResourceTemplateResolver defaultTemplateResolver
            Thymeleaf3Properties thymeleaf3Properties
    ) {
        defaultTemplateResolver.setUseDecoupledLogic(thymeleaf3Properties.isDecoupledLogic());

        return defaultTemplateResolver;
    }

    @RequiredArgsConstructor
    @Getter
    @ConstructorBinding
    @ConfigurationProperties("spring.thymeleaf3")
    public static class Thymeleaf3Properties {
        /**
         * Use Thymeleaf 3 Decoupled Logic
         */
        private final boolean decoupledLogic;
    }
}

```



# +) main에 추가

@ConfigurationPropertiesScan