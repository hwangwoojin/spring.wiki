# Spring MVC

Spring MVC가 동작하는 방식은 다음과 같다.

1. 브라우저에서 사용자가 요청을 보낸다.
2. 요청한 URL과 매칭되는 컨트롤러를 매핑한다.
3. 컨트롤러에 처리 요청을 보내고, 컨트롤러에서 처리 한다.
4. ViewResolver에서 View를 검색한다.
5. 결과를 View로 생성해서 응답으로 보낸다.

구체적으로는 다음과 같다.

## 컨트롤러 매핑

웹 브라우저에서 요청이 들어오면 이를 DispatcherServlet이 받아서 HandlerMapping Bean에 넘긴다. HandlerMapping Bean은 요청에 해당하는 컨트롤러를 찾아서 다시 DispatcherServlet에 보낸다.

## 요청 처리

DispatcherServlet은 매핑된 컨트롤러를 HandlerAdapter Bean에 보낸다. HandlerAdapter는 적절한 메서드를 호출해서 요청을 처리하고, 그 결과를 ModelAndView 객체로 만들어서 다시 DispatcherServlet에 보낸다.

## View 생성

DispatcherServlet은 ViewResolver에 ModelAndView를 넘긴다. ViewResolver는 ModelAndView 객체에서 컨트롤러가 반환해야하는 View 객체를 찾거나 생성해서 다시 DispatcherServlet에 넘긴다. JSP를 실행하는 경우 ViewResolver는 매번 새로운 View 객체를 생성해서 반환한다.

## 응답 결과 생성

DispatcherServlet은 생성된 View 객체에서 응답 결과를 생성하고 반환한다.

# Spring 컨트롤러

## 메서드

@GetMapping, @PostMapping Annotation을 통해 어떤 방식의 요청을 처리할지를 설정할 수 있다. 이외에도 @PutMapping, @PatchMapping 등도 존재한다. 컨트롤러에 들어오는 요청의 정보를 가져오기 위해서는 HttpServletRequest 파라미터를 사용하면 된다.

```java
@PostMapping("/login")
public String login(HttpServletRequest request) {
    String name = request.getParameter("name");
    /* ... */
}
```

또는 @RequestParam Annotation을 사용할 수도 있다.

```java
@PostMapping("/login")
public String login(@RequestParam(value = "name", defaultValue = false) Sting name) {
   /* ... */
}
```

이런 방식의 경우 파라미터 갯수가 늘어날수록 코드도 길어진다. 이를 위해서는 커맨드 객체인 RegisterRequest를 사용할 수 있다.

```java
@PostMapping
public String login(RegisterRequest request) {
    User user = new User(request);
    /* ... */
}
```

RegisterRequest 객체는 Dto 객체와 유사한 역할을 한다. 즉 파라미터로 넘겨줬을 때 세터 메서드를 통해 자동으로 값이 할당될 수 있도록 한다.

이 RegisterRequest 객체는 jsp 파일에서도 사용할 수 있다. 이 때 이름은 가장 앞글자만 소문자로 바꾼 registerRequest이다.

```java
${registerRequest.name}
```

만약 registerRequest 말고 다른 이름을 사용하고 싶다면 @ModelAttribute를 사용해주면 된다.

```java
@PostMapping
public String login(@ModelAttribute("myRegReq") RegisterRequest request) {
    /* ... */
}
```

이 경우 jsp에서 myRegReq를 통해 파라미터 값에 접근할 수 있다.

만약 

## 리다이렉트

컨트롤러 메서드에서 반환값을 redirect: 로 시작하게되면 나머지 경로의 주소로 리다이렉트한다.

```java
@GetMapping()
public class method() {
    return "redirect:/login";
}
```

## 단순한 컨트롤러

만약 특정 view만 호출하는 단순한 컨트롤러의 경우 아래와 같은 코드이다.

```java
@Controller
public class MainController {
    @RequestMapping("/main")
    public String main() {
        return "main";
    }
}
```

이 코드의 경우 단순히 요청 경로와 View의 이름만 연결해주고 있다. 이는 addViewControllers 메서드를 통해 불필요한 컨트롤러를 없애줄 수 있다.

```java
@Configuration
@EnableWebMvc
public class MvcConfig implements WebMvcConfigure {
    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addViewController("/main").setViewName("main");
    }
}
```