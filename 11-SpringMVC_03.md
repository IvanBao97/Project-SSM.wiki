# Spring MVC-Day11

[toc]

## 1. 搭建整合环境

### 1.1 整合说明

* SSM 整合可以使用多种方式，咱们会选择 XML + 注解的方式
* 为了更好的复用各个子模块，选择maven父子工程的结构整合

<img src="https://raw.githubusercontent.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/master/SSM_Note_Img/Spring%20MVC/Day11/01.bmp" alt="img" style="zoom: 67%;" />

### 1.2 整合思路

1. 搭建整合的环境
2. 把 Spring 的配置搭建完成
3. 使用 Spring 整合 SpringMVC 框架
4. 使用 Spring 整合 MyBatis 框架



### 1.3 创建 maven 的工程（使用到工程的聚合和拆分的概念）

1. 创建 ssm_parent 父工程（打包方式选择pom，必须的）

2. 创建 ssm_web 子模块（打包方式是war包）

3. 创建 ssm_service 子模块（打包方式是jar包）

4. 创建 ssm_dao 子模块（打包方式是jar包）

5. 创建 ssm_domain 子模块（打包方式是jar包）

6. web 依赖于 service，service 依赖于 dao，dao 依赖于 domain

7. 在 ssm_parent 的 pom.xml 文件中引入坐标依赖

   ```xml
   <properties>
       <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
       <maven.compiler.source>1.13</maven.compiler.source>
       <maven.compiler.target>1.13</maven.compiler.target>
       <spring.version>5.0.2.RELEASE</spring.version>
       <slf4j.version>1.6.6</slf4j.version>
       <log4j.version>1.2.12</log4j.version>
       <shiro.version>1.2.3</shiro.version>
       <mysql.version>5.1.6</mysql.version>
       <mybatis.version>3.4.5</mybatis.version>
   </properties>
   
   <dependencies>
       <!-- spring -->
       <dependency>
           <groupId>org.aspectj</groupId>
           <artifactId>aspectjweaver</artifactId>
           <version>1.6.8</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-aop</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-context</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-context-support</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-web</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-orm</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-beans</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-core</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-test</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-webmvc</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.springframework</groupId>
           <artifactId>spring-tx</artifactId>
           <version>${spring.version}</version>
       </dependency>
   
       <dependency>
           <groupId>junit</groupId>
           <artifactId>junit</artifactId>
           <version>4.12</version>
           <scope>test</scope>
       </dependency>
   
       <dependency>
           <groupId>mysql</groupId>
           <artifactId>mysql-connector-java</artifactId>
           <version>${mysql.version}</version>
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
   
       <dependency>
           <groupId>jstl</groupId>
           <artifactId>jstl</artifactId>
           <version>1.2</version>
       </dependency>
   
       <!-- log start -->
       <dependency>
           <groupId>log4j</groupId>
           <artifactId>log4j</artifactId>
           <version>${log4j.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.slf4j</groupId>
           <artifactId>slf4j-api</artifactId>
           <version>${slf4j.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.slf4j</groupId>
           <artifactId>slf4j-log4j12</artifactId>
           <version>${slf4j.version}</version>
       </dependency>
   
       <!-- log end -->
       <dependency>
           <groupId>org.mybatis</groupId>
           <artifactId>mybatis</artifactId>
           <version>${mybatis.version}</version>
       </dependency>
   
       <dependency>
           <groupId>org.mybatis</groupId>
           <artifactId>mybatis-spring</artifactId>
           <version>1.3.0</version>
       </dependency>
   
       <dependency>
           <groupId>c3p0</groupId>
           <artifactId>c3p0</artifactId>
           <version>0.9.1.2</version>
           <type>jar</type>
           <scope>compile</scope>
       </dependency>
   </dependencies>
   ```

8. 部署 ssm_web 的项目，只要把 ssm_web 项目加入到 tomcat 服务器中即可

<br>

### 1.4 在 ssm_domain 项目中编写实体类

* Account.class

  ```java
  public class Account implements Serializable {
  
      private Integer id;
      private String name;
      private Double money;
  
      public Integer getId() {
          return id;
      }
  
      public void setId(Integer id) {
          this.id = id;
      }
  
      public String getName() {
          return name;
      }
  
      public void setName(String name) {
          this.name = name;
      }
  
      public Double getMoney() {
          return money;
      }
  
      public void setMoney(Double money) {
          this.money = money;
      }
  
      @Override
      public String toString() {
          return "Account{" +
                  "id=" + id +
                  ", name='" + name + '\'' +
                  ", money=" + money +
                  '}';
      }
  }
  
  ```

<br>

### 1.5 在 ssm_dao 项目中编写持久层接口

* AccountDao

  ```java
  public interface AccountDao {
      
      public void saveAccount(Account account);
      
      public List<Account> findAll(); 
  }
  ```

<br>

### 1.6 在 ssm_service 项目中编写业务层接口和实现类

* AccountService

  ```java
  public interface AccountService {
  
      public void saveAccount(Account account);
      
      public List<Account> findAll(); 
  }
  ```

  

* AccountServiceImpl

  ```java
  @Service("accountService")
  public class AccountServiceImpl implements AccountService {
      
      private AccountDao account;
      
      public void saveAccount(Account account) { }
      
      public List<Account> findAll() {
          System.out.println("业务层：查询所有账户...");
          return null; 
      } 
  }
  ```

<br>

<br>

## 2. Spring 框架代码编写

### 2.1 搭建 Spring 的开发环境

* 在 ssm_web 项目中创建 applicationContext.xml 的配置文件，编写具体的配置信息。

  ```xml
  <?xml version="1.0" encoding="UTF-8"?> 
  <beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context" xmlns:aop="http://www.springframework.org/schema/aop" xmlns:tx="http://www.springframework.org/schema/tx" xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd
  http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx.xsd">
      
      <!-- 开启注解扫描，扫描的是service和dao层的注解，忽略web层注解，因为web层让SpringMVC管理 --> 
      <context:component-scan base-package="com.bao"> 
          <!-- 配置要忽略的注解 --> 
          <context:exclude-filter type="annotation" expression="org.springframework.stereotype.Controller"/> 
      </context:component-scan> 
      
  </beans>
  ```

<br>

### 2.2 测试 Spring 的开发环境

* 在 ssm_web 项目中编写测试方法，进行测试

  ```java
  public class ServiceTest {
      @Test public void run1(){ 
          ApplicationContext ac = new ClassPathXmlApplicationContext("classpath:applicationContext.xml");
          AccountService as = (AccountService) ac.getBean("accountService"); 
          as.findAll(); 
      } 
  }
  ```

<br>

<br>

## 3. Spring 整合 Spring MVC

### 3.1 搭建和测试 SpringMVC 的开发环境

* 在 web.xml 中配置 DispatcherServlet 前端控制器和解决中文乱码的过滤器

  ```xml
  <!-- 配置解决中文乱码的过滤器 -->
  <filter>
      <filter-name>characterEncodingFilter</filter-name>
      <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
      <init-param>
          <param-name>encoding</param-name>
          <param-value>UTF-8</param-value>
      </init-param>
  </filter>
  <filter-mapping>
      <filter-name>characterEncodingFilter</filter-name>
      <url-pattern>/*</url-pattern>
  </filter-mapping>
  
  <!-- 配置前端控制器：服务器启动必须加载，需要加载springmvc.xml配置文件 -->
  <servlet>
      <servlet-name>dispatcherServlet</servlet-name>
      <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
      <!-- 配置初始化参数，创建完DispatcherServlet对象，加载springmvc.xml配置文件 -->
      <init-param>
          <param-name>contextConfigLocation</param-name>
          <param-value>classpath:springMVC.xml</param-value>
      </init-param>
      <!-- 服务器启动的时候，让DispatcherServlet对象创建 -->
      <load-on-startup>1</load-on-startup>
  </servlet>
  <servlet-mapping>
      <servlet-name>dispatcherServlet</servlet-name>
      <url-pattern>/</url-pattern>
  </servlet-mapping>
  ```



* 创建 springmvc.xml 的配置文件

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
  
      <!-- 扫描controller的注解，别的不扫描 -->
      <context:component-scan base-package="com.bao">
          <context:include-filter type="annotation" expression="org.springframework.stereotype.Controller"/>
      </context:component-scan>
  
      <!-- 配置视图解析器 -->
      <bean id="viewResolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver">
          <!-- JSP文件所在的目录 -->
          <property name="prefix" value="/WEB-INF/pages/" />
          <!-- 文件的后缀名 -->
          <property name="suffix" value=".jsp" />
      </bean>
  
      <!-- 设置静态资源不过滤 -->
      <mvc:resources location="/css/" mapping="/css/**" />
      <mvc:resources location="/images/" mapping="/images/**" />
      <mvc:resources location="/js/" mapping="/js/**" />
  
      <!-- 开启对SpringMVC注解的支持 -->
      <mvc:annotation-driven />
  </beans>
  ```



* 测试 SpringMVC 的框架搭建是否成功

  * 创建 AccountController 类，编写方法，进行测试

    ```java
    @Controller 
    @RequestMapping("/account") 
    public class AccountController {
        /**
         * 查询所有的数据
         * @return 
         */ 
        @RequestMapping("/findAll")
        public String findAll() { 
            System.out.println("表现层：查询所有账户...");
            return "list"; 
        } 
    }
    ```

<br>

### 3.2 Spring 整合 Spring MVC 过程

* 配置原理分析

![img](https://raw.githubusercontent.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/master/SSM_Note_Img/Spring%20MVC/Day11/02.bmp)

* 在项目启动的时候，就去加载 applicationContext.xml 的配置文件，在 web.xml 中配置 ContextLoaderListener 监听器（该监听器默认只能加载 WEB-INF 目录下的 applicationContext.xml 的配置文件）。

  ```xml
  <!--spring整合springMVC-->
  <!--配置Spring的监听器，默认只加载WEB-INF目录下的applicationContext.xml配置文件-->
  <listener>
      <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
  </listener>
  <!--设置配置文件路径-->
  <context-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>classpath:applicationContext.xml</param-value>
  </context-param>
  ```



* 在 controller 中注入 service 对象，调用 service 对象的方法进行测试

  ```java
  @Controller
  @RequestMapping("/account")
  public class AccountController {
      
      @Autowired 
      private AccountService accoutService;
  
      @RequestMapping("/findAll") 
      public String findAll() {
          System.out.println("表现层：查询所有账户...");
          accoutService.findAll();
          return "list"; 
      } 
  }
  ```

<br>

<br>

## 4. Spring 整合 Mybatis

### 4.1 搭建和测试 Mybatis 的开发环境

* 在 ssm_web 项目中编写 SqlMapConfig.xml 的配置文件

  ```xml
  <?xml version="1.0" encoding="UTF-8"?> 
  <!DOCTYPE configuration 
  PUBLIC "-//mybatis.org//DTD Config 3.0//EN" 
  "http://mybatis.org/dtd/mybatis-3-config.dtd">
  
  <configuration> 
      <environments default="mysql"> 
          <environment id="mysql"> 
              <transactionManager type="JDBC"/> 
              <dataSource type="POOLED"> 
                  <property name="driver" value="com.mysql.jdbc.Driver"/> 
                  <property name="url" value="jdbc:mysql:///ssm"/> 
                  <property name="username" value="root"/> 
                  <property name="password" value="root"/> 
              </dataSource> </environment> 
      </environments> 
      <!-- 使用的是注解 --> 
      <mappers> 
          <!-- 该包下所有的dao接口都可以使用 --> 
          <package name="com.bao.dao"/> 
      </mappers>
  </configuration>
  ```



* 在 AccountDao 接口的方法上添加注解，编写 SQL 语句

  ```java
  public interface AccountDao {
      
      @Insert(value="insert into account (name,money) values (#{name},#{money})")
      public void saveAccount(Account account);
      
      @Select("select * from account")
      public List<Account> findAll();
  }
  ```



*  编写测试的方法

  ```java
  public class MybatisTest {
  
      private AccountDao accountDao;
      private InputStream in;
      private SqlSession session;
  
      @Before
      public void init() throws Exception {
          //加载Mybatis配置文件
          in = Resources.getResourceAsStream("SqlMapConfig.xml");
          //创建SqlSessionFactory对象
          SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(in);
          //创建SqlSession对象
          session = factory.openSession();
          //获取代理对象
          accountDao = session.getMapper(AccountDao.class);
      }
  
      @After
      public void destroy() throws Exception{
          //关闭资源
          session.close();
          in.close();
      }
  
      @Test
      public void testFindAll() {
          //调用方法
          List<Account> accounts = accountDao.findAll();
          for (Account account : accounts) {
              System.out.println(account);
          }
      }
  
      @Test
      public void testSaveAccount(){
          //调用方法
          Account account = new Account();
          account.setName("oliver");
          account.setMoney(6666d);
          accountDao.saveAccount(account);
          //提交事务
          session.commit();
      }
  }
  ```

<br>

### 4.2 Spring 整合 Mybatis 过程

* 把 SqlMapConfig.xml 配置文件中的内容配置到 applicationContext.xml 配置文件中

  ```xml
  <!-- 配置C3P0的连接池对象 --> 
  <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource"> 
      <property name="driverClassName" value="com.mysql.jdbc.Driver" /> 
      <property name="url" value="jdbc:mysql:///ssm" /> 
      <property name="username" value="root" /> 
      <property name="password" value="root" /> 
  </bean> 
  
  <!-- 配置SqlSession的工厂 --> 
  <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean"> 
      <property name="dataSource" ref="dataSource" /> 
  </bean> 
  
  <!-- 配置扫描dao的包 --> 
  <bean id="mapperScanner" class="org.mybatis.spring.mapper.MapperScannerConfigurer"> 
      <property name="basePackage" value="com.bao.dao"/>
  </bean>
  ```



* 在 AccountDao 接口中添加 @Repository 注解

  ```java
  @Repository 
  public interface AccountDao {
      
      @Insert(value="insert into account (name,money) values (#{name},#{money})")
      public void saveAccount(Account account);
      
      @Select("select * from account") 
      public List<Account> findAll(); 
  }
  ```



* 在 service 中注入 dao 对象

  ```java
  @Service("accountService")
  public class AccountServiceImpl implements AccountService { 
      
      @Autowired 
      private AccountDao accountDao;
      
      public void saveAccount(Account account) {
          System.out.println("业务层：保存账户...");
  		return accountDao.saveAccount(account);
      }
      
      public List<Account> findAll() {
          System.out.println("业务层：查询所有账户...");
          return accountDao.findAll(); 
      }
  }
  ```



* 在 applicationContext.xml 中配置 Spring 的声明式事务管理

  ```xml
  <!--配置事务管理器-->
  <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
      <property name="dataSource" ref="dataSource"/>
  </bean>
  <!--配置事务通知-->
  <tx:advice id="txAdvice" transaction-manager="transactionManager">
      <tx:attributes>
          <tx:method name="find*" read-only="true"/>
          <tx:method name="*" isolation="DEFAULT"/>
      </tx:attributes>
  </tx:advice>
  <!--配置AOP增强-->
  <aop:config>
      <aop:advisor advice-ref="txAdvice" pointcut="execution(* com.bao.service.impl.*ServiceImpl.*(..))"/>
  </aop:config>
  ```

<br>

<br>

## 5. 测试 SSM 整合结果

### 5.1 编写 jsp 页面

* index.jsp

  ```jsp
  <%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
  <html>
      <head> 
          <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
          <title>主页</title>
      </head> 
      <body> 
          <a href="account/findAll">访问查询账户</a> 
          <hr/>
          <form action="account/saveAccount" method="post">
              账户名称：<input type="text" name="name"/><br/>
              账户金额：<input type="text" name="money"><br/>
              <input type="submit" value="保存"/>
          </form>
      </body>
  </html>
  ```

  

* list.jsp

  ```jsp
  <%@ page contentType="text/html;charset=UTF-8" language="java" isELIgnored="false" %>
  <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
  <html> 
      <head>
          <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
          <title>账户的列表页面</title>
      </head>
      <body>
          <table border="1" width="300px"> 
              <tr>
                  <th>编号</th>
                  <th>账户名称</th>
                  <th>账户金额</th>
              </tr>
              <c:forEach items="${accounts}" var="account" varStatus="vs">
                  <tr>
                      <td>${vs.count}</td>
                      <td>${account.name }</td> 
                      <td>${account.money }</td>
                  </tr>
              </c:forEach>
          </table>
      </body>
  </html>
  ```

  

### 5.2 修改 Controller 方法，进行测试

```java
@Controller
@RequestMapping("/account")
public class AccountController {
    
    @Autowired
    private IAccountService accountService;
    
    /**
     * 查询所有账户
     * @return
     */
    @RequestMapping("/findAll")
    public ModelAndView findAllAccount() {
        List<Account> accounts = accountService.findAllAccount();
        ModelAndView mv = new ModelAndView();
        mv.addObject("accounts", accounts);
        mv.setViewName("accountlist");
        return mv; 
    }
    
    @RequestMapping("/saveAccount")
    public String saveAccount(Account account) {
        accountService.saveAccount(account);
        return "redirect:/account/findAll"; 
    } 
}
```

