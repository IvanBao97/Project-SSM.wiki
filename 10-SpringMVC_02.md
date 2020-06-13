# Spring MVC-day10

[toc]

## 1. 响应数据和结果视图

### 1.1 返回值分类

#### 1.1.1 String

* controller 方法返回字符串可以指定逻辑视图名，通过视图解析器解析为物理视图地址。

  ```java
  @RequestMapping("/testReturnString")
  public String testReturnString() {
  	System.out.println("AccountController 的 testReturnString 方法执行了");
  	return "success"; 
  }
  ```



#### 1.1.2 void

* 把 Servlet 原始 API 作为控制器中方法的参数，进行转发、重定向或响应

  ```java
  @RequestMapping("/testVoid")
  public void testVoid(HttpServletRequest request, HttpServletResponse response) throws Exception {
      System.out.println("Running...");
      //转发的程序
      request.getRequestDispatcher("/WEB-INF/pages/success.jsp").forward(request,response);
  
      //重定向的程序
      response.sendRedirect(request.getContextPath()+"/redirect.jsp");
  
      //直接响应程序
      response.setCharacterEncoding("UTF-8");
      response.setContentType("text/html;charset=UTF-8");
      response.getWriter().write("你好！");
  
          return;
  }
  ```



#### 1.1.3 ModelAndView

* ModelAndView 是 SpringMVC 为我们提供的一个对象，该对象也可以用作控制器方法的返回值。

  ```java
  @RequestMapping("/testModelAndView")
      public ModelAndView testModelAndView(){
          System.out.println("Running...");
  
          //创建ModelAndView对象
          ModelAndView mv = new ModelAndView();
          //模拟从数据库查出User
          User user = new User();
          user.setUsername("Ivan");
          user.setPassword("1234");
          user.setAge(23);
          //把user存入mv对象中，同时也会存入request域中
          mv.addObject("user",user);
          //跳转页面(因为是存入request域，所以此跳转只能是请求转发)
          mv.setViewName("success");
  
          return mv;
      }
  ```

<br>

### 1.2 SpringMVC 框架提供的转发和重定向

#### 1.2.1 转发（Forward）

* 转发是一次请求，不用写项目名称，可以直接访问WEB-INF目录下的内容

  ```java
  /**
   * 使用forward关键字进行请求转发
   * "forward:转发的JSP路径"，不走视图解析器了，所以需要编写完整的路径
   * @return 
   * @throws Exception 
   */ 
  @RequestMapping("/delete")
  public String delete() throws Exception {
      System.out.println("delete方法执行了...");
      // return "forward:/WEB-INF/pages/success.jsp";
      return "forward:/user/findAll"; 
  }
  ```



#### 1.2.2 重定向（Redirect）

* 重定向是两次请求，需要写项目名称，且无法访问WEB-INF目录下的内容

  ```java
  /**
   * 使用redirect关键字进行重定向
   * @return
   * @throws Exception 
   */
  @RequestMapping("/count") 
  public String count() throws Exception { 
      System.out.println("count方法执行了...");
      return "redirect:/add.jsp"; 
      // return "redirect:/user/findAll"; 
  }
  ```

<br>

### 1.3 ResponseBody 响应 json 数据

#### 1.3.1 使用说明

* DispatcherServlet 会拦截到所有的资源，导致一个问题就是静态资源（img、css、js）也会被拦截到，从而不能被使用。需要配置静态资源不进行拦截，在springmvc.xml配置文件添加：

  * \<mvc:resources> 标签

    * location 元素表示 xxx 目录下的包下的所有文件

    * mapping 元素表示以 /xxx 开头的所有请求路径，如 /xxx/a 或者 /xxx/a/b

      ```xml
      <!-- 前端控制器，指定哪些静态资源不被拦截 -->
      <mvc:resources mapping="/js/**" location="/js/"></mvc:resources>
      <mvc:resources mapping="/images/**" location="/images/"></mvc:resources>
      <mvc:resources mapping="/css/**" location="/css/"></mvc:resources>
      ```

* Springmvc 默认用 MappingJacksonHttpMessageConverter 对 json 数据进行转换，因此需要在 pom.xml 中导入 jackson 的依赖坐标。

  ```xml
  <dependency>
      <groupId>com.fasterxml.jackson.core</groupId>
      <artifactId>jackson-databind</artifactId>
      <version>2.9.0</version>
  </dependency>
  
  <dependency>
      <groupId>com.fasterxml.jackson.core</groupId>
      <artifactId>jackson-core</artifactId>
      <version>2.9.0</version>
  </dependency>
  
  <dependency>
      <groupId>com.fasterxml.jackson.core</groupId>
      <artifactId>jackson-annotations</artifactId>
      <version>2.9.0</version>
  </dependency>
  ```



#### 1.3.2 代码演示

* ajax.jsp

  ```java
  <html>
  <head>
      <title>Title</title>
      <script src="js/jquery.min.js"></script>
      <script>
          $(function () {
              $("#btn").click(function () {
                  //发送异步请求
                  $.ajax({
                      //编写json格式的属性
                      url:"user/testAjax",
                      contentType:"application/json;charset=utf-8",
                      data:'{"username":"Ivan","password":"1234","age":30}',
                      type:"post",
                      success:function (data) {
                          //data（服务器端响应的json数据），进行解析
                          alert(data.username);
                          alert(data.password);
                          alert(data.age);
                      }
                  })
              })
          })
      </script>
  </head>
  <body>
      <button id="btn">发送ajax请求</button>
  </body>
  </html>
  ```

  

* AjaxContorller.class

  ```java
  @RequestMapping("/testAjax")
  //使用@Response注解完成User类型到json类型的转换
  @ResponseBody 
  //@RequestBody注解获取请求体数据，并把json的字符串转换成JavaBean的对象
  public User testAjax(@RequestBody User user){ 
      System.out.println("Running...");
      //客户端发送ajax请求，传来json格式的数据，服务器端把json格式的数据封装到user对象中
      System.out.println(user);
      //模拟查询数据库
      user.setUsername("Mia");
      user.setAge(22);
      //响应
      return user;
  }
  ```

<br>

<br>

## 2. Spring MVC 实现文件上传

### 2.1 传统文件上传方式

#### 2.1.1 文件上传的必要前提

* form 表单的 enctype 属性取值必须是：multipart/form-data
  * enctype：表单请求正文的类型
    * 默认值：application/x-www-form-urlencoded
* method 属性取值必须是 Post
* 提供一个文件选择域 \<input type="file" />



#### 2.1.2 文件上传的原理分析

* 当 form 表单的 enctype 取值为默认值 application/x-www-form-urlencoded 时：

  * form 表单的正文内容是：key=value&key=value&key=value...

* 当 form 表单的 enctype 取值为 Mutilpart/form-data 时：

  * request.getParameter() 将失效
  * 请求正文内容就变成：每一部分都是 MIME 类型描述的正文

  ```
  -----------------------------7de1a433602ac						分界符
  Content-Disposition: form-data; name="userName"					协议头
  aaa 															协议的正文
  -----------------------------7de1a433602ac
  Content-Disposition: form-data; name="file"; 
  filename="C:\Users\zhy\Desktop\fileupload_demofile\b.txt"
  Content-Type: text/plain 										协议的类型（MIME 类型）
  bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
  -----------------------------7de1a433602ac--
  ```



#### 2.1.3 借助 Commons-fileupload 组件实现文件上传

* **pom.xml**

  ```xml
  <!-- 解析上传文件的组件坐标 -->
  <dependency>
      <groupId>commons-fileupload</groupId>
      <artifactId>commons-fileupload</artifactId>
      <version>1.3.1</version>
  </dependency>
  <dependency>
      <groupId>commons-io</groupId>
      <artifactId>commons-io</artifactId>
      <version>2.4</version>
  </dependency>
  ```

* **Controller.class**

  ```java
  @RequestMapping("/fileUpload1")
  public String fileUpload1(HttpServletRequest request) throws Exception {
      System.out.println("fileUpload1 is running...");
  
      //1.完成对上传文件的存储
      //1.1 上传位置
      String path = request.getSession().getServletContext().getRealPath("/uploads/");
      //1.2 创建File对象，一会向该路径下上传文件
      File file = new File(path);
      //1.3 判断该路径是否存在
      if (!file.exists()) {
          file.mkdir();
      }
  
      //2.使用fileUpload组件完成对上传文件的解析
      // 创建磁盘文件项工厂
      DiskFileItemFactory factory = new DiskFileItemFactory();
      ServletFileUpload upload = new ServletFileUpload(factory);
      // 解析request对象
      List<FileItem> items = upload.parseRequest(request);
      for (FileItem item : items) {
          //判断当前item是否是上传文件对象
          if (item.isFormField()) {
              //普通表单项
          } else {
              //上传文件项
              //获取上传文件名称
              String fileName = item.getName();
              //把文件名设置成唯一值
              String uuid = UUID.randomUUID().toString().replace("-", "");
              fileName = uuid + "-" + fileName;
              //完成文件上传
              item.write(new File(path, fileName));
              //删除临时文件
              item.delete();
          }
      }
      return "success";
  }
  ```

  

<br>

### 2.2 Spring MVC 文件上传

#### 2.2.1 原理分析

![img](https://raw.githubusercontent.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/master/SSM_Note_Img/Spring%20MVC/Day10/03-%E5%8E%9F%E7%90%86.bmp)

* **为什么 id 必须要固定？**

  * 原因是在Spring MVC的核心类DispatcherServlet中, 把这些bean的id固定了. 你必须保证bean的id相同, 才能正常工作. 对应的代码如下:

    ```java
    public class DispatcherServlet extends FrameworkServlet {
     
        /** Well-known name for the MultipartResolver object in the bean factory for this namespace. */
        public static final String MULTIPART_RESOLVER_BEAN_NAME = "multipartResolver";
     
        /** Well-known name for the LocaleResolver object in the bean factory for this namespace. */
        public static final String LOCALE_RESOLVER_BEAN_NAME = "localeResolver";
     
        /** Well-known name for the ThemeResolver object in the bean factory for this namespace. */
        public static final String THEME_RESOLVER_BEAN_NAME = "themeResolver";
     
        /**
         * Well-known name for the HandlerMapping object in the bean factory for this namespace.
         * Only used when "detectAllHandlerMappings" is turned off.
         * @see #setDetectAllHandlerMappings
         */
        public static final String HANDLER_MAPPING_BEAN_NAME = "handlerMapping";
    	
        ...
    }
    ```



#### 2.2.2 代码实现

* **编写 Controller.class 控制类**

  ```java
   @RequestMapping("/fileUpload2")
  public String fileUpload2(HttpServletRequest request, MultipartFile upload) throws Exception {
      System.out.println("fileUpload2 is running...");
  
      // 先获取到要上传的文件目录
      String path = request.getSession().getServletContext().getRealPath("/uploads/");
      // 创建File对象，一会向该路径下上传文件
      File file = new File(path);
      // 判断路径是否存在，如果不存在，创建该路径
      if(!file.exists()) {
          file.mkdirs();
      }
  
      // 获取到上传文件的名称
      String filename = upload.getOriginalFilename();
      String uuid = UUID.randomUUID().toString().replaceAll("-", "").toUpperCase();
      // 把文件的名称唯一化
      filename = uuid + "_" + filename;
      // 上传文件
      upload.transferTo(new File(path,filename));
  
      return "success";
  }
  ```

* **配置文件解析器**

  ```xml
  <!-- 配置文件解析器对象，要求id名称必须是multipartResolver -->
  <bean id="multipartResolver" class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
      <property name="maxUploadSize" value="10485760"/> <!-- 10*1024*1024 -->
  </bean>
  ```

  

<br>

### 2.3 Spring MVC 跨服务器文件上传

* 在实际开发中，我们会有很多处理不同功能的服务器：

  * 应用服务器：负责部署我们的应用
  * 数据库服务器：运行我们的数据库
  * 缓存和消息服务器：负责处理大并发访问的缓存和消息
  * 文件服务器：负责存储用户上传文件的服务器。

* 代码实现：

  * **编写 Controller.class 控制类**

    ```java
    @RequestMapping("/fileUpload3")
    public String fileUpload3(HttpServletRequest request, MultipartFile upload) throws Exception {
        System.out.println("fileUpload3 is running...");
    
        // 定义图片服务器的请求路径
        String path = "http://localhost:9090/day02_springmvc5_02image/uploads/";
        // 获取到上传文件的名称
        String filename = upload.getOriginalFilename();
        String uuid = UUID.randomUUID().toString().replaceAll("-", "").toUpperCase();
        // 把文件的名称唯一化
        filename = uuid + "_" + filename;
    
        // 向图片服务器上传文件
        // 创建客户端对象
        Client client = Client.create();
        // 连接图片服务器
        WebResource webResource = client.resource(path+filename);
        // 上传文件
        webResource.put(upload.getBytes());
    
        return "success";
    }
    ```

  * **配置文件解析器**

    ```xml
    <bean id="multipartResolver"
    class="org.springframework.web.multipart.commons.CommonsMultipartResolver">
          <property name="maxUploadSize" value="10485760"/> <!-- 10*1024*1024 -->
    </bean>
    ```

<br>

<br>

## 3. Spring MVC 中的异常处理

### 3.1 异常处理的思路

* 系统中异常包括两类：
  * 预期异常：通过捕获异常从而获取异常信息
  * 运行时异常 RuntimeException：主要通过规范代码开发、测试通过手段减少运行时异常的发生。
* 系统的 dao、service、controller 出现都通过 throws Exception 向上抛出，最后由 springmvc 前端
  控制器交由异常处理器进行异常处理，如下图：

![img](https://raw.githubusercontent.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/master/SSM_Note_Img/Spring%20MVC/Day10/05.bmp)

### 3.2 代码实现异常处理

#### 3.2.1 编写自定义异常类

```java
/**
 * 自定义异常类
 */
public class SysException extends Exception {
    //存储异常信息
    private String message;

    public SysException(String message) {
        this.message = message;
    }

    @Override
    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }
}
```



#### 3.2.2 编写自定义异常处理器

```java
/**
 * 异常处理器
 */
public class SysExceptionResolver implements HandlerExceptionResolver {
    /**
     * 处理异常业务逻辑
     * @param httpServletRequest
     * @param httpServletResponse
     * @param o
     * @param e
     * @return
     */
    @Override
    public ModelAndView resolveException(HttpServletRequest httpServletRequest, HttpServletResponse httpServletResponse, Object o, Exception e) {
        //准备获取异常对象
        SysException sysException = null;
        //如果抛出的是系统自定义异常则直接转换
        if (e instanceof SysException) {
            sysException = (SysException) e;
        } else {
            //如果抛出的不是系统自定义异常则重新构造一个系统错误异常。
            e = new SysException("系统正在维护");
        }
        //创建ModelAndView
        ModelAndView modelAndView = new ModelAndView();
        modelAndView.addObject("errorMessage", e.getMessage());
        modelAndView.setViewName("error");

        return modelAndView;
    }
}
```



#### 3.2.3 配置异常处理器

```xml
<bean id="sysExceptionResolver" class="com.bao.exception.SysExceptionResolver"></bean>
```

<br>

<br>

## 4. Spring MVC 中的拦截器

### 4.1 拦截器的作用

* Spring MVC 的处理器拦截器类似于 Servlet 开发中的过滤器 Filter，用于对处理器进行预处理和后处理。它也是 AOP 思想的具体应用。
* 用户可以自己定义一些拦截器来实现特定的功能。要想自定义拦截器， 要求类必须实现：HandlerInterceptor 接口。
* 拦截器链（Interceptor Chain）指将拦截器按一定的顺序联结成一条链。在访问被拦截的方法或字段时，拦截器链中的拦截器就会按其之前定义的顺序被调用。

<br>

### 4.2 拦截器（Interceptor）和过滤器（Filter）的区别

* 过滤器是 servlet 规范中的一部分，任何 java web 工程都可以使用。
* 过滤器在 url-pattern 中配置了/*之后，可以对所有要访问的资源拦截
* 拦截器是 SpringMVC 框架自己的，只有使用了 SpringMVC 框架的工程才能用。
* 拦截器它是只会拦截访问的控制器方法，如果访问的是 jsp, html, css, image 或者 js 则不会进行拦截。

<br>

### 4.3 自定义拦截器实现

#### 4.3.1 编写 Controller 控制器类

```java
@RequestMapping("/testInterceptor")
public String testInterceptor(){
    System.out.println("Controller is running...");
    return "success";
}
```

#### 4.3.2 编写一个类实现 HandlerInterceptor 接口

```java
public class MyInterceptor implements HandlerInterceptor {
    /**
     * 预处理
     * @param request
     * @param response
     * @param handler
     * @return
     * @throws Exception
     */
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        System.out.println("preHandle is running...");
        return true;
    }

    /**
     * 后处理方法
     * @param request
     * @param response
     * @param handler
     * @param modelAndView
     * @throws Exception
     */
    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) throws Exception {
        System.out.println("postHandle is running...");
    }

    /**
     * 最终处理方法
     * @param request
     * @param response
     * @param handler
     * @param ex
     * @throws Exception
     */
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        System.out.println("afterCompletion is running...");
    }
}
```

#### 4.3.3 配置拦截器

```xml
<!-- 配置拦截器 -->
    <mvc:interceptors>
        <!-- 配置拦截器1 -->
        <mvc:interceptor>
            <!-- 配置要拦截的具体方法 -->
            <mvc:mapping path="/user/*"/>
            <!-- 配置不要拦截的方法 <mvc:exclude-mapping path=""/> -->
            <!-- 配置拦截器对象 -->
            <bean id="myInterceptor" class="com.bao.interceptor.MyInterceptor"></bean>
        </mvc:interceptor>
    </mvc:interceptors>
```

#### 4.3.4 运行结果

```
preHandle is running...
Controller is running...
postHandle is running...
success.jsp is running...
afterCompletion is running...
```

<br>

### 4.4 拦截器的中方法

* preHandle 方法是 controller 方法执行前执行
  * 可以使用 request 或者 response 跳转到指定的页面
  * return true：放行，执行下一个拦截器，如果没有拦截器，执行 controller 中的方法。
  * return false：不放行，不会执行controller中的方法。

* postHandle 是 controller 方法执行后， JSP 视图执行前执行
  * 可以使用 request 或者 response 跳转到指定的页面
  * 如果指定了跳转的页面，那么 controller 方法跳转的页面将不会显示。
* afterCompletion 是在 JSP 页面执行后执行
  * afterCompletion 方法是在 JSP 执行后执行
  * request 或者 response 不能再跳转页面了

<br>

### 4.5 案例

* 需求：

  * 有一个登录页面，需要写一个 controller 访问页面
  * 登录页面有一提交表单的动作，需要在 controller 中处理。
    * 判断用户名密码是否正确
    * 如果正确, 向 session 中写入用户信息
    * 返回登录成功
  * 拦截用户请求，判断用户是否登录
    * 如果用户已经登录, 放行
    * 如果用户未登录, 跳转到登录页面

* 代码实现：

  * 控制器代码：

    ```java
    
    ```

  

  * 拦截器代码：

    ```java
    
    ```

    