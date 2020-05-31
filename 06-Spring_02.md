# Spring-day06

[toc]

## 1. 基于 XML 的 Spring 的 IoC 实现 CRUD

* 技术选型：
  * 使用 spring 的 IoC 实现对象的管理
  * 使用 DBUtils 作为持久层解决方案
  * 使用 c3p0 数据源

### 1.1 配置 pom 文件

```xml
    <dependencies>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>5.0.2.RELEASE</version>
        </dependency>
        <dependency>
            <groupId>commons-dbutils</groupId>
            <artifactId>commons-dbutils</artifactId>
            <version>1.4</version>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.6</version>
        </dependency>
        <dependency>
            <groupId>c3p0</groupId>
            <artifactId>c3p0</artifactId>
            <version>0.9.1.2</version>
        </dependency>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
```

<br>

### 1.2 编写实体类

```java
public class Account implements Serializable {
    private Integer id;
    private String name;
    private Float money;

    setter(){}...
    getter(){}...
        
    toString(){}
}
```

<br>

### 1.3 编写业务层和持久层代码

* **AccountServiceImpl.class**

  ```java
  public class AccountServiceImpl implements AccountService {
  
      //需要注入的bean数据类型
      private AccountDao accountDao;
  
      //使用spring创建bean的setter方法
      public void setAccountDao(AccountDao accountDao) {
          this.accountDao = accountDao;
      }
  
      public List<Account> findAll() {
          return accountDao.findAll();
      }
  
      public Account findById(Integer id) {
          return accountDao.findById(id);
      }
  
      public void saveAccount(Account account) {
          accountDao.saveAccount(account);
      }
  
      public void updateAccount(Account account) {
          accountDao.updateAccount(account);
      }
  
      public void deleteAccount(Integer id) {
          accountDao.deleteAccount(id);
      }
  }
  ```

  

* **AccountDaoImpl.class**

  ```java
  public class AccountDaoImpl implements AccountDao {
  
      //需要注入的bean数据类型
      private QueryRunner runner;
  
      //使用spring创建bean的setter方法
      public void setRunner(QueryRunner runner) {
          this.runner = runner;
      }
  
      public List<Account> findAll() {
          try {
              return runner.query("select * from account",new BeanListHandler<Account>(Account.class));
          } catch (Exception e) {
              throw new RuntimeException(e);
          }
      }
  
      public Account findById(Integer id) {
          try {
              return runner.query("select * from account where id = ? ",new BeanHandler<Account>(Account.class),id);
          } catch (Exception e) {
              throw new RuntimeException(e);
          }
      }
  
      public void saveAccount(Account account) {
          try {
              runner.update("insert into account(name, money) values(?,?)", account.getName(),account.getMoney());
          } catch (Exception e) {
              throw new RuntimeException(e);
          }
      }
  
      public void updateAccount(Account account) {
          try {
              runner.update("update account set name=?, money=? where id = ? ",
                      account.getName(), account.getMoney(), account.getId());
          } catch (Exception e) {
              throw new RuntimeException(e);
          }
      }
  
      public void deleteAccount(Integer id) {
          try {
              runner.update("delete from account where id = ? ", id);
          } catch (Exception e) {
              throw new RuntimeException(e);
          }
      }
  }
  ```

<br>

### 1.4 编写 bean.xml 配置文件

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd">
    
    <!--配置Service-->
    <bean id="accountService" class="com.bao.service.impl.AccountServiceImpl">
        <!--注入dao-->
        <property name="accountDao" ref="accountDao"></property>
    </bean>

    <!--配置Dao-->
    <bean id="accountDao" class="com.bao.dao.impl.AccountDaoImpl">
        <!--注入QueryRunner-->
        <property name="runner" ref="runner"></property>
    </bean>

    <!--配置QueryRunner，默认为单例，为了防止线程冲突，改为多例-->
    <bean id="runner" class="org.apache.commons.dbutils.QueryRunner" scope="prototype">
        <!--注入数据源-->
        <constructor-arg name="ds" ref="dataSource"></constructor-arg>
    </bean>

    <!--配置数据源-->
    <bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource">
        <!--注入连接数据库的必备信息-->
        <property name="driverClass" value="com.mysql.jdbc.Driver"></property>
        <property name="jdbcUrl" value="jdbc:mysql://localhost:3306/ssm_day05_spring?characterEncoding=utf8"></property>
        <property name="user" value="yifan"></property>
        <property name="password" value="byf8522479."></property>
    </bean>
</beans>
```



<br>

<br>

## 2. 基于注解的 Spring 的 IoC 实现 CRUD

### 2.1 常用注解

* 用于创建对象的注解：作用和 \<bean> 标签实现的功能一样
  * **@Component**
    * 作用：用于把当前类存入 spring 容器中
    * 属性：
      * value：用于指定 bean 的 id。当不写此属性时，默认值是当前类名（首字母改为小写）
  * **@Controller**：一般用于表现层
  * **@Service**：一般用于业务层
  * **@Repository**：一般用于持久层
    * 以上三个注解的作用和属性与 @Component 一样
    * 它们是 spring 框架为开发者提供明确的三层使用注解，使三层对象更加清晰

<br>

* 用于注入数据的注解：作用和 \<property> 标签实现的功能一样

  * **@Autowired**
    * 作用：自动按照类型注入。只要容器中由唯一的一个 bean 对象类型和要注入的变量类型匹配，就可以注入成功
    * 出现位置：可以是变量上，也可以是方法上
    * 细节：在使用注解注入时，set方法就不是必须的了
  * **@Qualifier**
    * 作用：在按照类注入的基础上，再按照名称注入。
    * 细节：给类成员注入时，不能单独使用，必须和 @Autowired 一起使用。给方法参数注入时，可以单独使用。
    * 属性：
      * value：用于指定注入 bean 的 id
  * **@Resource**
    * 作用：直接按照bean的id注入。可以独立使用
    * 属性：
      * name：用于指定bean的id

  ===============以上3个注解不能注入基本类型和String类型===============

  * **@Value**
    * 作用：用于注入基本类型和 String 类型的数据
    * 属性：
      * value：用于指定数据的值。它可以使用 spring 中的 SpEL（spring 中的el表达式）

<br>

* 用于改变作用范围的注解：作用和 \<bean> 标签中的 scope 属性功能一样
  * **@Scope**
    * 作用：用于指定 bean 的作用范围
    * 属性：
      * value：指定范围的取值。常用取值：singleton（默认），prototype

<br>

* 和生命周期相关的注解：作用和 \<bean> 标签中的 init-method 和 destroy-method 属性功能一样
  * **@PreDestroy**
    * 作用：用于指定销毁方法
  * **@PostConstract**
    * 作用：用于指定初始化方法

<br>

* 和配置类有关的注解：

  * **@Configuration**

    * 作用：指定当前类是一个配置类
    * 细节：
      * 当配置类作为 AnnotationConfigApplicationContext对象创建的参数时，该注解可以不写

  * **@ComponentScan**

    * 作用：用于通过注解指定spring在创建容器时要扫描的包

    * 属性：

      * basePackages：用于指定创建容器时要扫描的包

      * value：和 basePackages 的作用一样

      * 源码：

        ```java
        @AliasFor("basePackages")
        String[] value() default {};
        
        @AliasFor("value")
        String[] basePackages() default {};
        ```

    * 等同于：bean.xml配置文件中的 `<context:component-scan base-package="com.bao">\</context:component-scan>`

  * **@Bean**

    * 作用：用于把当前方法的返回值作为bean对象存入spring的ioc容器中
    * 属性：
      * name：用于指定bean的id。默认值时当前方法的名称
    * 细节：
      * 当使用注解配置方法时，如果有参数，spring会取容器中查找有没有可用的bean对象
      * 查找方式和 @Autowired 注解一样

  * **@Import**

    * 作用：用于导入其他的配置类
    * 属性：
      * value：用于指定其他配置类的字节码
    * 当我们使用@Import注解后，有@Import注解的类就父配置类，被导入的类就是子配置类

  * **@PropertySource**

    * 作用：用于指定properties文件的位置
    * 属性：
      * value：指定文件的名称和路径
        * 关键字：classpath：表示在类路径下

<br>

### 2.2 改写业务层和持久层代码

* **AccountServiceImpl.class**

  ```java
  @Service("accountService") //建立业务层bean对象，并存入spring核心容器
  public class AccountServiceImpl implements AccountService {
  
      @Autowired //spring数据注入
      private AccountDao accountDao;
  
      public List<Account> findAll() {...}
  
      public Account findById(Integer id) {...}
  
      public void saveAccount(Account account) {...}
  
      public void updateAccount(Account account) {...}
  
      public void deleteAccount(Integer id) {...}
  }
  ```

  

* **AccountDaoImpl.class**

  ```java
  @Repository("accountDao") //建立持久层bean对象，并存入spring核心容器
  public class AccountDaoImpl implements AccountDao {
  
      @Autowired //spring数据注入
      private QueryRunner runner;
      
      public List<Account> findAll() {...}
  
      public Account findById(Integer id) {...}
  
      public void saveAccount(Account account) {...}
  
      public void updateAccount(Account account) {...}
  
      public void deleteAccount(Integer id) {...}
  }
  ```

<br>

### 2.3 编写配置类

* **主配置类：SpringConfiguration.class**

  ```java
  @Configuration
  @ComponentScan({"com.bao"})
  @Import(JdbcConfig.class) //导入数据库配置类，导入后可以不写@ComponentScan注解
  public class SpringConfiguration {}
  ```

  

* **数据库配置类：JdbcConfig.class**

  ```java
  @Configuration
  @PropertySource("classpath:jdbcConfig.properties") //读取jdbcConfig配置文件中的数据库信息
  public class JdbcConfig {
      
      @Value("${jdbc.driver}")
      private String driver;
  
      @Value("${jdbc.url}")
      private String url;
  
      @Value("${jdbc.username}")
      private String username;
  
      @Value("${jdbc.password}")
      private String password;
  
      /**
       * 用于创建一个QueryRunner对象
       * @param dataSource
       * @return
       */
      @Bean(name = "runner")
      @Scope("prototype")
      public QueryRunner createQueryRunner(DataSource dataSource) {
          return new QueryRunner(dataSource);
      }
  
      /**
       * 创建数据源对象
       * @return
       */
      @Bean(name = "dataSource")
      public DataSource createDataSource() {
          try {
              ComboPooledDataSource ds = new ComboPooledDataSource();
              ds.setDriverClass(driver);
              ds.setJdbcUrl(url);
              ds.setUser(username);
              ds.setPassword(password);
              return ds;
          } catch (Exception e){
              throw new RuntimeException(e);
          }
      }
  }
  ```

  

<br>

<br>

## 3. Spring 整合 Junit

### 3.1 测试遇到的问题

在测试类中，每个测试方法都有以下代码：

```java
//基于xml配置的获取ApplicationContext
ApplicationContext ac = new ClassPathXmlApplicationContext("bean.xml");

//基于注解配置的获取ApplicationContext
ApplicationContext ac = new AnnotationConfigApplicationContext(SpringConfiguration.class);

AccountService as = ac.getBean("accountService",AccountService.class);
```


代码的作用是获取容器，如果不写的话，直接会提示空指针异常。所以又不能轻易删掉。

<br>

### 3.2 改进方法

* 在 pom.xml 中导入 spring-test 坐标

  ```xml
  <dependency>
      <groupId>org.springframework</groupId>
      <artifactId>spring-test</artifactId>
      <version>5.0.2.RELEASE</version>
  </dependency>
  ```

  

* 添加注解编写测试类

  * **@Runwith**
    * 用 Spring 框架提供的运行器替换原有 Junit 运行器
  * **@ContextConfiguration**
    * locations 属性：用于指定配置文件的位置。如果是类路径下，需要用 classpath 表明
    * classes 属性：用于指定注解的类。当不使用 xml 配置时，需要用此属性指定注解类的位置。

  ```java
  @RunWith(SpringJUnit4ClassRunner.class)
  @ContextConfiguration(classes = SpringConfiguration.class)
  public class AccountServiceTest {
  
      @Autowired
      private AccountService accountService = null;
  
      @Test
      public void testFindAll(){
          //3.执行方法
          List<Account> accounts = accountService.findAll();
          for (Account account : accounts) {
              System.out.println(account);
          }
      }
  
      @Test
      public void testFindById(){
          //3.执行方法
          Account account = accountService.findById(1);
          System.out.println(account);
      }
  
      @Test
      public void testSaveAccount(){
          Account account = new Account();
          account.setName("ddd");
          account.setMoney(1500F);
          //3.执行方法
          accountService.saveAccount(account);
      }
  
      @Test
      public void testUpdateAccount(){
          Account account = new Account();
          account.setId(4);
          account.setName("ddd");
          account.setMoney((Float.parseFloat("2500")));
          //3.执行方法
          accountService.updateAccount(account);
      }
  
      @Test
      public void testDeleteAccount(){
          //3.执行方法
          accountService.deleteAccount(4);
      }
  }
  ```

<br>

<br>

## 4.  Spring 基于注解和基于 XML 的选择问题

* **注解的优势：**
  * 配置简单，维护方便（我们找到类，就相当于找到了对应的配置）。
* **XML** **的优势：**
  * 修改时，不用改源码。不涉及重新编译和部署。
* **Spring 管理 Bean 方式的比较**：

|                    |            基于XML配置             |                 基于注解配置                 |
| :----------------: | :--------------------------------: | :------------------------------------------: |
|      Bean定义      |      \<bean id="" class=""/>       | @Component/@Controller/@Service/@Repository  |
|      Bean名称      |          通过id或name指定          |              @Component("xxxx")              |
|      Bean注入      |            \<property>             | @Autowired-按类型注入  @Qualifier-按名称注入 |
| 生命过程、作用范围 | init-method, destroy-method, scope |     @PostConstruct, @PreDestroy, @Scope      |
|      使用场景      |    Bean来自第三方，如其他jar包     |          Bean的实现类由用户自己开发          |

