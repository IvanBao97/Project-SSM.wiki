#  Spring MVC-day09

[toc]





自定义类型转换器会覆盖spring定义好的类型转换器

## 1. SpringMVC 的基本概念

### 1.1 关于三层架构和 MVC

#### 1.1.1 三层构架

开发架构一般都是基于两种形式：

* C/S：客户端/服务器
* B/S：浏览器/服务器
  * 在 B/S 架构中，系统标准的三层架构包括：
    * 表现层（web层）：
      * 负责接收客户端请求，向客户端响应结果，通常客户端使用 http 协议请求 web 层，web 需要接收 http 请求，完成 http 响应。
      * 表现层包括展示层和控制层：控制层负责接收请求，展示层负责结果的展示。
      * 表现层依赖业务层，接收到客户端请求一般会调用业务层进行业务处理，并将处理结果响应给客户端。
      * 表现层的设计一般都使用 MVC 模型。（MVC 是表现层的设计模型，和其他层没有关系）
    * 业务层（ service层）：
      * 负责业务逻辑处理。
      * web 层依赖业务层，但是业务层不依赖 web 层。
      * 业务层在业务处理时可能会依赖持久层，如果要对数据持久化需要保证事务一致性。（即事务应该放到业务层来控制）
    * 持久层（dao层）
      * 负责数据持久化。
      * 包括数据层即数据库和数据访问层，数据库是对数据进行持久化的载体，数据访问层是业务层和持久层交互的接口。
      * 业务层需要通过数据访问层将数据持久化到数据库中。通俗的讲，持久层就是和数据库交互，对数据库表进行曾删改查的。



#### 1.1.2 MVC 模型

MVC 全名是 Model View Controller，是模型(model)－视图(view)－控制器(controller)的缩写，是一种用于设计创建 Web 应用程序表现层的模式。

* Model（模型）：
  * 通常指的就是我们的数据模型。作用一般情况下用于封装数据。
* View（视图）：
  * 通常指的就是我们的 jsp 或者 html。作用一般就是展示数据的。
  * 通常视图是依据模型数据创建的。
* Controller（控制器）：
  * 是应用程序中处理用户交互的部分。作用一般就是处理程序逻辑的。

<br>

### 1.2 Spring MVC 概述

#### 1.2.1 Spring MVC 基本概念

* SpringMVC 是一种基于 Java 的实现 MVC 设计模型的请求驱动类型的轻量级 Web 框架，属于 Spring FrameWork 的后续产品，已经融合在 Spring Web Flow 里面。
* Spring 框架提供了构建 Web 应用程序的全功能 MVC 模块。使用 Spring 可插入的 MVC 架构，从而在使用 Spring 进行 WEB 开发时，可以选择使用 Spring 的 Spring MVC 框架或集成其他 MVC 开发框架，如 Struts2 等。
* SpringMVC 已经成为目前最主流的 MVC 框架之一，并且随着 Spring3.0 的发布，全面超越 Struts2，成
  为最优秀的 MVC 框架。它通过一套注解，让一个简单的 Java 类成为处理请求的控制器，而无须实现任何接口。同时它还支持 RESTful 编程风格的请求。



#### 1.2.2 Spring MVC 在三层架构的位置



<img src="https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring%20MVC/Day09/Struc.png?raw=true" alt="Struc.png" style="zoom: 67%;" />



#### 1.2.3 Spring MVC 的优势

* 清晰的角色划分：
  * 前端控制器（DispatcherServlet）
  * 请求到处理器映射（HandlerMapping）
  * 处理器适配器（HandlerAdapter）
  * 视图解析器（ViewResolver）
  * 处理器或页面控制器（Controller）
  * 验证器（ Validator）
  * 命令对象（Command 请求参数绑定到的对象就叫命令对象）
  * 表单对象（Form Object 提供给表单展示和提交到的对象就叫表单对象）。
* 分工明确，而且扩展点相当灵活，可以很容易扩展，虽然几乎不需要。 
* 由于命令对象就是一个 POJO，无需继承框架特定 API，可以使用命令对象直接作为业务对象。 
* 和 Spring 其他框架无缝集成，是其它 Web 框架所不具备的。 
* 可适配，通过 HandlerAdapter 可以支持任意的类作为处理器。
* 可定制性，HandlerMapping、ViewResolver 等能够非常简单的定制。 
* 功能强大的数据验证、格式化、绑定机制。 
* 利用 Spring 提供的 Mock 对象能够非常简单的进行 Web 层单元测试。 
* 本地化、主题的解析的支持，使我们更容易进行国际化和主题的切换。
* 强大的 JSP 标签库，使 JSP 编写更容易。



#### 1.2.4 Spring MVC 和 Struts2 的对比

* 共同点：
  * 它们都是表现层框架，都是基于 MVC 模型编写的。
  * 它们的底层都离不开原始 ServletAPI。
  * 它们处理请求的机制都是一个核心控制器。
* 区别：
  * Spring MVC 的入口是 Servlet, 而 Struts2 是 Filter 
  * Spring MVC 是基于方法设计的，而 Struts2 是基于类，Struts2 每次执行都会创建一个动作类。即SpringMVC 创建的对象是单例，Struts2 创建的对象是多例的。所以 Spring MVC 会稍微比 Struts2 快些。
  * Spring MVC 使用更加简洁, 同时还支持 JSR303, 处理 ajax 的请求更方便 (JSR303 是一套 JavaBean 参数校验的标准，它定义了很多常用的校验注解，我们可以直接将这些注解加在我们 JavaBean 的属性上面，就可以在需要校验的时候进行校验了。)
  * Struts2 的 OGNL 表达式使页面的开发效率相比 Spring MVC 更高些，但执行效率并没有比 JSTL 提升，尤其是 struts2 的表单标签，远没有 html 执行效率高。

<br>

<br>

## 2. Spring MVC 入门

### 2.1 入门案例代码

#### 2.1.1 在 pom.xml 导入依赖文件坐标

```xml
 <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.13</maven.compiler.source>
    <maven.compiler.target>1.13</maven.compiler.target>
    <spring.version>5.0.2.RELEASE</spring.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-context</artifactId>
      <version>${spring.version}</version>
    </dependency>

    <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-web</artifactId>
      <version>${spring.version}</version>
    </dependency>

    <dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-webmvc</artifactId>
    <version>${spring.version}</version>
    </dependency>

    <dependency>
      <groupId>javax.servlet</groupId>
      <artifactId>servlet-api</artifactId>
      <version>2.5</version>
      <scope>provided</scope>
    </dependency>

    <dependency>
      <groupId>javax.servlet.jsp</groupId>
      <artifactId>jsp-api</artifactId>
      <version>2.0</version>
      <scope>provided</scope>
    </dependency>
  </dependencies>
```



#### 2.1.2 在 web.xml 配置文件中核心控制器 DispatcherServlet

```xml
<!-- SpringMVC的核心控制器 -->
  <servlet>
    <servlet-name>dispatcherServlet</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class> <!--固定写法-->
    <!-- 配置Servlet的初始化参数，读取springMVC的配置文件，创建spring容器 -->
    <init-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>classpath:springmvc.xml</param-value>
    </init-param>
    <!-- 配置服务器启动时创建servlet对象 -->
    <load-on-startup>1</load-on-startup>
  </servlet>

  <servlet-mapping>
    <servlet-name>dispatcherServlet</servlet-name>
    <url-pattern>/</url-pattern> <!--写/表示：发送任何请求都会经过该Servlet-->
  </servlet-mapping>
```



#### 2.1.3 编写 springmvc.xml 的配置文件

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:mvc="http://www.springframework.org/schema/mvc"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation=" http://www.springframework.org/schema/beans
       http://www.springframework.org/schema/beans/spring-beans.xsd
       http://www.springframework.org/schema/mvc
       http://www.springframework.org/schema/mvc/spring-mvc.xsd
       http://www.springframework.org/schema/context
       http://www.springframework.org/schema/context/spring-context.xsd">

    <!-- 配置spring创建容器时要扫描的包 -->
    <context:component-scan base-package="com.bao"></context:component-scan>

    <!-- 配置视图解析器 -->
    <bean id="internalResourceViewResolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver">
        <!--配置文件路径目录-->
        <property name="prefix" value="/WEB-INF/pages/"></property>
        <!--配置文件后缀名-->
        <property name="suffix" value=".jsp"></property>
    </bean>

    <!-- 配置spring开启注解mvc的支持（默认将处理器、映射器、适配器注册，其他需要在标签属性注册） -->
    <mvc:annotation-driven></mvc:annotation-driven>

</beans>
```



#### 2.1.4 编写 index.jsp 和 HelloController 控制器类

* **index.jsp**

  ```jsp
  <%@ page contentType="text/html;charset=UTF-8" language="java" %>
  <html>
  <head>
      <title>Title</title>
  </head>
  <body>
      <h3>入门案例</h3>
      <a href="${ pageContext.request.contextPath }/hello">入门案例</a>
      </body>
  </html>
  ```

* **HelloController.class**

  ```java
  /**
   * 控制器类
   */ 
  @Controller public class HelloController {
      /**
       * 接收请求
       * @return
       */ 
      @RequestMapping(path="/hello") 
      public String sayHello() { 
          System.out.println("Hello SpringMVC!!"); 
          //跳转到名称为success的页面，文件目录路径和后缀名需要依赖springmvc.xml中配置的视图解析器
          return "success"; 
      } 
  }
  ```



#### 2.1.5 在 WEB-INF 目录下创建 pages 文件夹，编写 success.jsp 的成功页面

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Title</title>
</head>
<body>
    <h3>入门成功</h3>
</body>
</html>
```



<br>

### 2.2 入门案例分析

<img src="https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring%20MVC/Day09/Processing.png?raw=true" alt="Processing.png"  />

1. 服务器启动，应用被加载。读取到 web.xml 中的配置创建 spring 容器并且初始化容器中的对象。
2. 浏览器发送请求，被 DispatherServlet 捕获，该 Servlet 并不处理请求，而是把请求转发出去。转发的路径是根据请求 URL，匹配 @RequestMapping 中的内容。
3. 匹配到了后，执行对应方法。该方法有一个返回值。
4. 根据方法的返回值，借助 InternalResourceViewResolver 找到对应的结果视图。
5. 渲染结果视图，响应浏览器。



* **Spring MVC 执行流程**

  ![springmvc执行流程原理.jpg](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring%20MVC/Day09/springmvc%E6%89%A7%E8%A1%8C%E6%B5%81%E7%A8%8B%E5%8E%9F%E7%90%86.jpg?raw=true)

<br>

### 2.3 RequestMapping 注解

* 源码：

  ```java
  @Target({ElementType.METHOD, ElementType.TYPE})
  @Retention(RetentionPolicy.RUNTIME)
  @Documented
  @Mapping
  public @interface RequestMapping { }
  ```

* 作用：建立请求 URL 和处理方法之间的对应关系

* 出现位置：

  * 类上：请求 URL 的第一级访问目录。

    * 此处不写的话，就相当于应用的根目录。写的话需要以/开头。
    * jsp 页面上的 `${ pageContext.request.contextPath }`也可以省略不写，但是路径上不能写 /

  * 方法上：请求 URL 的第二级访问目录。

  * 目的是为了使我们的 URL 可以按照模块化管理。

    * Eg：

      ```java
      @Controller
      @RequestMapping("/account")
      public class AccountController {
          
          @RequestMapping("/find")
          public List<Account> findAll(){...}
          
          @RequestMapping("/delete")
          public void delete(){...}
      }
      ```

* 属性：

  * path：用于指定请求的 URL 
  * value：用于指定请求的 URL 
  * method：用于指定指定该方法的请求方式
  * params：用于指定限制请求参数的条件
    * 它支持简单的表达式。要求请求参数的 key 和 value 必须和配置的一模一样
    * Eg:
      * params = {"accountName"}，表示请求参数必须有 accountName
      * params = {"moeny!100"}，表示请求参数中 money 不能是 100
  * headers：用于指定发送请求中必须包含的请求头

<br>

<br>

## 3. 请求参数绑定

### 3.1 绑定说明

* **绑定机制**

  * 表单中请求参数都是基于 key=value 的。SpringMVC 绑定请求参数的过程是通过把表单提交请求参数，作为控制器中方法参数进行绑定的。

  * Eg：

    * param.jsp

      ```jsp
      <a href="account/findAccount?accountId=10">查询账户</a>
      ```

    * Controller.class

      ```java
      @RequestMapping("/findAccount")
      public String findAccount(Integer accountId) {
      	System.out.println("查询了账户...." + accountId);
      	return "success"; 
      }
      ```



* **支持的数据类型**
  * 基本类型参数：
    * 包括基本类型和 String 类型
  * POJO 类型（JavaBean）参数：
    * 包括实体类，以及关联的实体类
  * 数组和集合类型参数：
    * 包括 List 结构和 Map 结构的集合（包括数组）



* **使用要求**
  * 如果是基本类型或者 String 类型：
    * 要求我们的参数名称必须和控制器中方法的形参名称保持一致。(严格区分大小写)
  * 如果是 POJO （JavaBean）类型，或者它的关联对象：
    * 要求表单中参数名称和 POJO 类的属性名称保持一致。并且控制器方法的参数类型是 POJO 类型。
  * 如果是集合类型，有两种方式：
    * 第一种：
      * 要求集合类型的请求参数必须在 POJO 中且表单中请求参数名称要和 POJO 中属性名称相同。
      * 给 List 集合中的元素赋值，使用下标。
      * 给 Map 集合中的元素赋值，使用键值对。
    * 第二种：
      * 接收的请求参数是 json 格式数据。需要借助一个注解实现。



* **数据类型转换**

  * Spring MVC 还可以实现一些数据类型自动转换

    * 内置转换器全都在：`org.springframework.core.convert.support` 包下

  * 如遇特殊类型转换要求，需要我们自己编写自定义类型转换器

    * Eg：Spring MVC 无法自动将字符串 "2020-10-01" 转换成对应的日期类

      * converter.jsp

        ```jsp
        <a href="account/deleteAccount?date=2018-01-01">
        ```

      * Controller.class

        ```java
        @RequestMapping("/deleteAccount")
        public String deleteAccount(Date date) {
        	System.out.println("删除了账户..."+date);
        	return "success"; 
        }
        ```

      * String2DateConverter.class

        ```java
        public class String2DateConverter implements Converter<String, Date> {
            /**
             * 用于把 String 类型转成日期类型
             */
            @Override
            public Date convert(String source) {
            	DateFormat format = null;
            	try {
            		if(StringUtils.isEmpty(source)) {
                        throw new NullPointerException("请输入要转换的日期");
                    }
                    format = new SimpleDateFormat("yyyy-MM-dd");
                    Date date = format.parse(source);
                    return date;
                } catch (Exception e) {
                    throw new RuntimeException("输入日期有误");
                } 
            } 
        }
        ```

      * springmvc.xml

        ```xml
        	 <!-- 配置类型转换器工厂 -->
            <bean id="conversionService" class="org.springframework.context.support.ConversionServiceFactoryBean">
                <!-- 给工厂注入一个新的类型转换器 -->
                <property name="converters">
                    <set>
                        <!-- 配置自己编写的转换类 -->
                        <bean class="com.bao.utils.String2DateConverter"/>
                    </set>
                </property>
            </bean>
        
            <!-- 配置spring开启注解mvc的支持（默认将处理器、映射器、适配器注册，其他需要在标签属性注册） -->
            <mvc:annotation-driven conversion-service="conversionService"></mvc:annotation-driven>
        ```

<br>

### 3.2 代码演示

#### 3.2.1 基本类型和 String 类型作为参数

* param.jsp

  ```jsp
  <a href="account/findAccount?accountId=10&accountName=zhangsan">查询账户</a>
  ```

* Contorller.class

  ```java
  @RequestMapping("/findAccount")
  public String findAccount(Integer accountId,String accountName) {
      System.out.println("查询了账户..." + accountId + "," + accountName);
      return "success"; 
  }
  ```

<br>

#### 3.2.2 POJO 类型（JavaBean）作为参数

* Account.class

  ```java
  public class Account implements Serializable {
      private Integer id;
      private String name;
      private Float money;
      private Address address;
      
      setter(){}...
      getter(){}...
          
      toString(){}
  }
  ```

* Address.class

  ```java
  public class Address implements Serializable {
      private String provinceName;
      private String cityName;
      
      setter(){}...
      getter(){}...
          
      toString(){}
  }
  ```

* param.jsp

  ```jsp
  <form action="account/saveAccount" method="post">
      账户名称：<input type="text" name="name" ><br/>
      账户金额：<input type="text" name="money" ><br/>
      账户省份：<input type="text" name="address.provinceName" ><br/>
      账户城市：<input type="text" name="address.cityName" ><br/>
      <input type="submit" value="保存">
  </form>
  ```

* Contorller.class

  ```java
  @RequestMapping("/saveAccount")
  public String saveAccount(Account account) {
  	System.out.println("保存了账户..." + account);
  	return "success"; 
  }
  ```

<br>

#### 3.2.3 POJO 类（JavaBean）中包含集合类型参数

* Account.class

  ```java
  public class User implements Serializable {
      private String username;
      private String password;
      private Integer age;
      private List<Account> accounts;
      private Map<String,Account> accountMap;
  	
      setter(){}...
      getter(){}...
          
      toString(){}
  }
  ```

* param.jsp

  ```jsp
  <form action="account/updateAccount" method="post">
      用户名称：<input type="text" name="username" ><br/>
      用户密码：<input type="password" name="password" ><br/>
      用户年龄：<input type="text" name="age" ><br/>
      账户 1 名称：<input type="text" name="accounts[0].name" ><br/>
      账户 1 金额：<input type="text" name="accounts[0].money" ><br/>
      账户 2 名称：<input type="text" name="accounts[1].name" ><br/>
      账户 2 金额：<input type="text" name="accounts[1].money" ><br/>
      账户 3 名称：<input type="text" name="accountMap['one'].name" ><br/>
      账户 3 金额：<input type="text" name="accountMap['one'].money" ><br/>
      账户 4 名称：<input type="text" name="accountMap['two'].name" ><br/>
      账户 4 金额：<input type="text" name="accountMap['two'].money" ><br/>
      <input type="submit" value="保存">
  </form>
  ```

* Contorller.class

  ```java
  @RequestMapping("/updateAccount")
  public String updateAccount(User user) {
  	System.out.println("更新了账户...."+user);
  	return "success"; 
  }
  ```

<br>

#### 3.2.4 请求参数乱码问题

* 在 web.xml 中配置一个修改编码的过滤器

  ```xml
  <!--配置解决中文乱码的过滤器-->
  <filter>
      <filter-name>characterEncodingFilter</filter-name>
      <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
      <!--配置过滤器初始化参数-->
      <init-param>
          <param-name>encoding</param-name>
          <param-value>UTF-8</param-value>
      </init-param>
      <!-- 启动过滤器 --> 
      <init-param> 
          <param-name>forceEncoding</param-name>
          <param-value>true</param-value>
      </init-param>
  </filter>
  
  <!-- 过滤所有请求 -->
  <filter-mapping>
      <filter-name>characterEncodingFilter</filter-name>
      <url-pattern>/*</url-pattern>
  </filter-mapping>
  ```

<br>

<br>

## 4. 常用注解

### 4.1 @RequestParam

* 作用：

  * 把请求中指定名称的参数给控制器中的形参赋值。

* 属性：

  * value：请求参数中的名称。
  * required：请求参数中是否必须提供此参数。
    * 默认值：true。表示必须提供，如果不提供将报错。

* 代码演示：

  * anno.jsp

    ```jsp
    <a href="springmvc/useRequestParam?name=test">requestParam 注解</a>
    ```

  * Controller.class

    ```java
    @RequestMapping("/useRequestParam")
    public String useRequestParam(
        @RequestParam("name") String username,
        @RequestParam(value="age",required=false) Integer age){
        System.out.println(username+","+age);
        return "success"; 
    }
    ```

<br>

### 4.2 @ResquestBody

* 作用：

  * 用于获取请求体内容。
    * 直接使用得到是 key=value&key=value...结构的数据。get 请求方式不适用。

* 属性：

  * required：是否必须有请求体。默认值是 true。
    * 当取值为 true 时, get 请求方式会报错。如果取值为 false，get 请求得到是 null。

* 代码演示：

  * anno.jsp

    ```jsp
    <form action="springmvc/useRequestBody" method="post">
    	用户名称：<input type="text" name="username" ><br/>
    	用户密码：<input type="password" name="password" ><br/>
    	用户年龄：<input type="text" name="age" ><br/>
    	<input type="submit" value="保存">
    </form>
    ```

  * Controller.class

    ```java
    @RequestMapping("/useRequestBody")
    public String useRequestBody(@RequestBody(required=false) String body) {
        System.out.println(body);
        return "success"; 
    }
    ```

<br>

### 4.3 @PathVariable

* 作用：

  * 用于绑定 url 中的占位符。
    * 例如：请求 url 中 /delete/{id}，这个{id}就是 url 占位符。

* 属性：

  * value：用于指定 url 中占位符名称。
  * required：是否必须提供占位符。

* 代码演示：

  * anno.jsp

    ```jsp
    <a href="springmvc/usePathVariable/100">pathVariable 注解</a>
    ```

  * Controller.class

    ```java
    @RequestMapping("/usePathVariable/{id}")
    public String usePathVariable(@PathVariable("id") Integer id) {
        System.out.println(id);
        return "success"; 
    }
    ```

<br>

### 4.4 @RequestHeader

* 作用：

  * 用于获取请求消息头。

* 属性：

  * value：提供消息头名称
  * required：是否必须有此消息头

* 代码演示：

  * anno.jsp

    ```jsp
    <a href="springmvc/useRequestHeader">获取请求消息头</a>
    ```

  * Controller.class

    ```java
    @RequestMapping("/useRequestHeader")
    public String useRequestHeader(
        @RequestHeader(value="Accept-Language",required=false) String requestHeader){
        System.out.println(requestHeader);
        return "success"; 
    }
    ```

<br>

### 4.5 @CookieValue

* 作用：

  * 用于把指定 cookie 名称的值传入控制器方法参数。

* 属性：

  * value：指定 cookie 的名称。
  * required：是否必须有此 cookie。

* 代码演示：

  * anno.jsp

    ```jsp
    <a href="springmvc/useCookieValue">绑定 cookie 的值</a>
    ```

  * Controller.class

    ```java
    @RequestMapping("/useCookieValue")
    public String useCookieValue(
        @CookieValue(value="JSESSIONID",required=false) String cookieValue){
        System.out.println(cookieValue);
        return "success"; 
    }
    ```

<br>

### 4.6 @ModelAttribute

* 作用：

  * 该注解是 SpringMVC 4.3 版本以后新加入的。它可以用于修饰方法和参数。
    * 出现在方法上：表示当前方法会在控制器的方法执行之前，先执行。它可以修饰没有返回值的方法，也可以修饰有具体返回值的方法。
    * 出现在参数上：获取指定的数据给参数赋值。

* 属性：

  * value：用于获取数据的 key。
    * key 可以是 POJO 的属性名称，也可以是 map 结构的 key。

* 代码演示：

  * 基于 Map 的修饰方法有返回值

    * 需求：

      * 修改用户信息，要求用户的密码不能修改

    * anno.jsp

      ```jsp
      <!-- 修改用户信息 --> 
      <form action="springmvc/updateUser" method="post">
      	用户名称：<input type="text" name="username" ><br/>
      	用户年龄：<input type="text" name="age" ><br/>
      	<input type="submit" value="保存">
      </form>
      ```

    * Controller.class

      ```java
      /**
       * 查询数据库中用户信息
       * @param user
       */
      @ModelAttribute
      public User showModel(String username) {
      	//模拟去数据库查询
          User abc = findUserByName(username);
          System.out.println("执行了 showModel 方法"+abc);
          return abc; 
      }
      
      /**
       * 模拟修改用户方法
       * @param user
       * @return
       */
      @RequestMapping("/updateUser")
      public String testModelAttribute(User user) {
          System.out.println("控制器中处理请求的方法：修改用户："+user);
          return "success"; 
      }
      ```

  <br>

  * 基于 Map 的修饰方法无返回值

    * 需求：

      * 修改用户信息，要求用户的密码不能修改

    * anno.jsp

      ```jsp
      <!-- 修改用户信息 --> 
      <form action="springmvc/updateUser" method="post">
          用户名称：<input type="text" name="username" ><br/>
          用户年龄：<input type="text" name="age" ><br/>
          <input type="submit" value="保存">
      </form>
      ```

    * Controller.class

      ```java
      /**
       * 查询数据库中用户信息
       * @param user
       */
      @ModelAttribute
      public void showModel(String username,Map<String,User> map) {
          //模拟去数据库查询
          User user = findUserByName(username);
          System.out.println("执行了 showModel 方法"+user);
          map.put("abc",user);
      }
      
      /**
       * 模拟修改用户方法
       * @param user
       * @return
       */
      @RequestMapping("/updateUser")
      public String testModelAttribute(@ModelAttribute("abc")User user) {
          System.out.println("控制器中处理请求的方法：修改用户："+user);
          return "success"; 
      }
      ```

<br>

### 4.7 @SessionAttributes

* 作用：

  * 用于多次执行控制器方法间的参数共享。

* 属性：

  * value：用于指定存入的属性名称
  * type：用于指定存入的数据类型。

* 代码演示：

  * anno.jsp

    ```jsp
    <a href="springmvc/save">存入 SessionAttribute</a> <hr/>
    <a href="springmvc/find">取出 SessionAttribute</a> <hr/>
    <a href="springmvc/delete">清除 SessionAttribute</a>
    ```

  * Controller.class

    ```java
    @Controller("sessionAttributeController")
    @RequestMapping("/springmvc")
    @@SessionAttributes(value= {"username","age"},types={String.class,Integer.class}) // 把数据存入到session域对象中 
    public class SessionAttributeController {
        /**
         * 把数据存入 SessionAttribute
         * @param model
         * @return
         * Model 是 spring 提供的一个接口，该接口有一个实现类 ExtendedModelMap
         * 该类继承了 ModelMap，而 ModelMap 就是 LinkedHashMap 子类
         */
        @RequestMapping(path="/save") 
        public String save(Model model) {
            System.out.println("向session域中保存数据");
            model.addAttribute("username", "root");
            model.addAttribute("age", 20);
            return "success"; 
        }
        
        /**
         * 从session中获取值 
         * @return
         */ 
        @RequestMapping(path="/find") 
        public String find(ModelMap modelMap) {
            String username = (String) modelMap.get("username");
            Integer age = (Integer) modelMap.get("age");
            System.out.println(username + " : " + " : " + age);
            return "success"; 
        }
        
        /**
        * 清除值
        * @return
        */ 
        @RequestMapping(path="/delete") 
        public String delete(SessionStatus status) {
            status.setComplete();
            return "success"; 
        }
    }
    ```

    