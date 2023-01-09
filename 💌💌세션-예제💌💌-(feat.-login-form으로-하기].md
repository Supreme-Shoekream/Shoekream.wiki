
## PageController
```
package com.koreait.day8.controller.page;

import com.koreait.day8.service.AdminUserApiLogicService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.servlet.ModelAndView;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpSession;

@Controller
@RequestMapping("")    //http://localhost:8889/
public class PageController {

    @Autowired
    private AdminUserApiLogicService adminUserApiLogicService;

    @GetMapping(path="")   //http://localhost:8889/
    public ModelAndView index(HttpServletRequest request){
        HttpSession session = request.getSession(false);
        String id=null;
        String name = null;

        if(session== null){
            System.out.println("세션이 없습니다");
            return new ModelAndView("/login");
        }else{
            id = (String) session.getAttribute("id");
            name = (String) session.getAttribute("name");
            System.out.println("세션이 있습니다");
            return new ModelAndView("/index")
                    .addObject("id",id)
                    .addObject("name",name);
        }

    }   //viewName: 페이지이름이랑 같아야함

    @GetMapping(path="users")   //http://localhost:8889/users
    public ModelAndView users(HttpServletRequest request){
        HttpSession session = request.getSession(false);
        String id=null;
        String name = null;

        if(session== null){
            System.out.println("세션이 없습니다");
            return new ModelAndView("/login");
        }else{
            id = (String) session.getAttribute("id");
            name = (String) session.getAttribute("name");
            System.out.println("세션이 있습니다");
            return new ModelAndView("/users")
                    .addObject("id",id)
                    .addObject("name",name);
        }

//        return new ModelAndView("users.html");
    }
    @GetMapping(path="userRegister") //http://localhost:8889/userRegister
    public ModelAndView userRegister(HttpServletRequest request){
        HttpSession session = request.getSession(false);
        String id=null;
        String name = null;

        if(session== null){
            System.out.println("세션이 없습니다");
            return new ModelAndView("/login");
        }else{
            id = (String) session.getAttribute("id");
            name = (String) session.getAttribute("name");
            System.out.println("세션이 있습니다");
            return new ModelAndView("/userRegister")
                    .addObject("id",id)
                    .addObject("name",name);
        }

//        return new ModelAndView("users.html");
    }

    @GetMapping(path="products")   //http://localhost:8889/products
    public ModelAndView products(){
        return new ModelAndView("products.html");
    }

    @GetMapping(path="login")   //http://localhost:8889/login
    public ModelAndView login(){
        return new ModelAndView("login.html");
    }

    @PostMapping(path="/loginOk")   //http://localhost:8889/loginOk
    public String loginOk(HttpServletRequest request, String userid, String userpw){
        if(adminUserApiLogicService.read(userid, userpw).getData() != null){
            HttpSession session = request.getSession();
            String name = adminUserApiLogicService.read(userid, userpw).getData().getName();
            session.setAttribute("id", userid);
            session.setAttribute("name", name);
            return "redirect:/";
        }else{
            return "redirect:/login";
        }
    }

    @GetMapping(path="register")   //http://localhost:8889/register
    public ModelAndView register(){
        return new ModelAndView("register.html");
    }

    @GetMapping(path="brands")   //http://localhost:8889/products
    public ModelAndView brands(){
        return new ModelAndView("brands.html");
    }

    @GetMapping(path="buy")   //http://localhost:8889/buy
    public ModelAndView buy(){
        return new ModelAndView("buy.html");
    }

    @GetMapping(path="sell")   //http://localhost:8889/sell
    public ModelAndView sell(){
        return new ModelAndView("sell.html");
    }

    @GetMapping(path="notice")   //http://localhost:8889/notice
    public ModelAndView notice(){
        return new ModelAndView("notice.html");
    }


    @GetMapping("/logout")
    public String logout(HttpServletRequest request){
        HttpSession session = request.getSession();
        session.invalidate();
        return "redirect:/login";
    }


}

```

## Service
```
package com.koreait.day8.service;

import com.koreait.day8.model.entity.AdminUser;
import com.koreait.day8.model.enumclass.UserStatus;
import com.koreait.day8.model.network.Header;
import com.koreait.day8.model.network.request.AdminUserApiRequest;
import com.koreait.day8.model.network.response.AdminUserApiResponse;
import com.koreait.day8.repository.AdminUserRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.kafka.KafkaProperties;
import org.springframework.stereotype.Service;

import java.util.Optional;

@Service
@RequiredArgsConstructor
public class AdminUserApiLogicService extends BaseService<AdminUserApiRequest, AdminUserApiResponse, AdminUser>{

    private final AdminUserRepository adminUserRepository;

    private AdminUserApiResponse response(AdminUser users){
        AdminUserApiResponse adminUserApiResponse = AdminUserApiResponse.builder()
                .id(users.getId())
                .userid(users.getUserid())
                .userpw(users.getUserpw())
                .name(users.getName())
                .regDate(users.getRegDate())
                .lastLoginAt(users.getLastLoginAt())
                .status(users.getStatus())
                .build();
        return adminUserApiResponse;
    }

    @Override
    public Header<AdminUserApiResponse> create(Header<AdminUserApiRequest> request) {
        AdminUserApiRequest adminUserApiRequest = request.getData();

        AdminUser users = AdminUser.builder()
                .userid(adminUserApiRequest.getUserid())
                .userpw(adminUserApiRequest.getUserpw())
                .name(adminUserApiRequest.getName())
                .status(UserStatus.REGISTERED)
                .build();
        AdminUser newUsers = baseRepository.save(users);
        return Header.OK(response(newUsers));
    }

    @Override
    public Header<AdminUserApiResponse> read(Long id) {
        return null;
    }
    public Header<AdminUserApiResponse> read(String userid, String userpw) {
        return adminUserRepository.findByUseridAndUserpw(userid,userpw).map(
                users -> response(users)).map(Header::OK)
                .orElseGet(()-> Header.ERROR("아이디 또는 비밀번호가 틀렸습니다.")
        );
    }

    @Override
    public Header<AdminUserApiResponse> update(Header<AdminUserApiRequest> request) {
        return null;
    }

    @Override
    public Header<AdminUserApiResponse> delete(Long id) {
        return null;
    }

    public Header<AdminUserApiResponse> login(Header<AdminUserApiRequest> request){
        AdminUserApiRequest adminUserApiRequest = request.getData();
        Optional<AdminUser> adminUser =adminUserRepository.findByUseridAndUserpw(
                adminUserApiRequest.getUserid(),adminUserApiRequest.getUserpw()
        );
        if (!adminUser.isEmpty()){
            return Header.OK();
        }
        return Header.ERROR("아이디 또는 비밀번호가 틀렸음!");

    }
}
```
## 스크립트에서 세션 가져온 모습
```
<form method="post" action="/loginOk" id="frm">
								<div class="input-group custom">
									<input
										type="text"
										class="form-control form-control-lg"
										placeholder="Username"
										id="userid"
										name="userid"
									/>
									<div class="input-group-append custom">
										<span class="input-group-text"
											><i class="icon-copy dw dw-user1"></i
										></span>
									</div>
								</div>
								<div class="input-group custom">
									<input
										type="password"
										class="form-control form-control-lg"
										placeholder="**********"
										id="userpw"
										name="userpw"
									/>
									<div class="input-group-append custom">
										<span class="input-group-text"
											><i class="dw dw-padlock1"></i
										></span>
									</div>
								</div>
								<div class="row">
									<div class="col-sm-12">
										<div class="input-group mb-0">
											<a
												class="btn btn-primary btn-lg btn-block"

												id="loginBtn"
												>Sign In</a>
										</div>
<!--										<div-->
<!--											class="font-16 weight-600 pt-10 pb-10 text-center"-->
<!--											data-color="#707373"-->
<!--										>-->
<!--											OR-->
<!--										</div>-->
<!--										<div class="input-group mb-0">-->
<!--											<a-->
<!--												class="btn btn-outline-primary btn-lg btn-block"-->
<!--												href="register.html"-->
<!--												>Register To Create Account</a-->
<!--											>-->
<!--										</div>-->
									</div>
								</div>
							</form>
```
## HTML [form]으로 보냄
```
```