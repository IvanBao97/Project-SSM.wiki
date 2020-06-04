# Spring-day08

[toc]

## 1. Spring 中的 JdbcTemplate

### 1.1 JdbcTemplate 概述

![持久层总图.jpg](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring/Day08/%E6%8C%81%E4%B9%85%E5%B1%82%E6%80%BB%E5%9B%BE.jpg?raw=true)



* Spring 框架中提供的一个对象，对原始 Jdbc API 对象的简单封装。
* Spring 框架为我们提供了很多的操作模板类。
  * 操作关系型数据的：
    * JdbcTemplate
    * HibernateTemplate
  * 操作 nosql 数据库的：
    * RedisTemplate
  * 操作消息队列的：
    * JmsTemplate

<br>

### 1.2 JdbcTemplate 对象创建

* 源码

  ```java
  public JdbcTemplate() {}
  
  public JdbcTemplate(DataSource dataSource) {
      setDataSource(dataSource);
      afterPropertiesSet();
  }
  
  public JdbcTemplate(DataSource dataSource, boolean lazyInit) {
      setDataSource(dataSource);
      setLazyInit(lazyInit);
      afterPropertiesSet();
  }
  ```

* 除了默认构造函数之外，都需要提供一个数据源 DataSource 。同时，它还有set方法，依据我们之前学过的依赖注入，我们可以在 spring 配置文件中配置这些对象。

<br>

### 1.3 JdbcTemplate 在 Dao 中实现增删改查

#### 1.3.1 方式一：在 Dao 中定义 JdbcTemplate

* **AccountDaoImpl.class**

  ```java
  public class AccountDaoImpl implements AccountDao {
      
      private JdbcTemplate jdbcTemplate;
  
      public void setJdbcTemplate(JdbcTemplate jdbcTemplate) {
          this.jdbcTemplate = jdbcTemplate;
      }
  
      public Account findById(Integer id) {
          return jdbcTemplate.queryForObject("select * from account where id = ? ", new BeanPropertyRowMapper<Account>(Account.class), id);
      }
  
      public Account findByName(String name) {
          List<Account> accounts = jdbcTemplate.query("select * from account where name = ? ", new BeanPropertyRowMapper<Account>(Account.class), name);
          if (accounts.isEmpty()) {
              return null;
          }
          if (accounts.size() > 1) {
              throw new RuntimeException("结果集不唯一");
          }
          return accounts.get(0);
      }
  
      public void update(Account account) {
          jdbcTemplate.update("update account set name=?, money=? where id = ?",account.getName(), account.getMoney(), account.getId());
      }
  }
  ```

  

* **Bean.xml**

  ```xml
  <beans xmlns="http://www.springframework.org/schema/beans"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.springframework.org/schema/beans 
  http://www.springframework.org/schema/beans/spring-beans.xsd">
  
      <!-- 配置一个 dao --> 
      <bean id="accountDao" class="com.bao.dao.impl.AccountDaoImpl">
  		<!-- 注入 jdbcTemplate --> 
          <property name="jdbcTemplate" ref="jdbcTemplate"></property>
      </bean>
      
      <!-- 配置一个数据库的操作模板：JdbcTemplate --> 
      <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate"> 
          <property name="dataSource" ref="dataSource"></property>
      </bean>
      
      <!-- 配置数据源 --> 
      <bean id="dataSource"
  class="org.springframework.jdbc.datasource.DriverManagerDataSource"> 
          <property name="driverClassName" value="com.mysql.jdbc.Driver"></property> 
          <property name="url" value="jdbc:mysql:///spring_day04"></property> 
          <property name="username" value="root"></property> 
          <property name="password" value="1234"></property>
  	</bean>
  </beans>
  ```



* **存在的问题**

  * 有很多的 dao 类时，每个 dao 类都有一些重复性的代码：

    ```java
    private JdbcTemplate jdbcTemplate;
    
    public void setJdbcTemplate(JdbcTemplate jdbcTemplate) {
    	this.jdbcTemplate = jdbcTemplate;
    }
    ```

<br>

#### 1.3.2 方式二：让 Dao 继承 JdbcDaoSupport

* JdbcDaoSupport 是 spring 框架为我们提供的一个类，该类中定义了一个 JdbcTemplate 对象，我们可以
  直接获取使用，但是要想创建该对象，需要为其提供一个数据源。具体源码如下：

  ```java
  public abstract class JdbcDaoSupport extends DaoSupport {
      
      //定义对象
      private JdbcTemplate jdbcTemplate;
      
      //set 方法注入数据源，判断是否注入了，注入了就创建 JdbcTemplate
      public final void setDataSource(DataSource dataSource) {
          if (this.jdbcTemplate == null || dataSource != this.jdbcTemplate.getDataSource()) { 
              //如果提供了数据源就创建 JdbcTemplate
  			this.jdbcTemplate = createJdbcTemplate(dataSource);
  			initTemplateConfig();
  		} 
      }
      //使用数据源创建 JdcbTemplate
      protected JdbcTemplate createJdbcTemplate(DataSource dataSource) {
          return new JdbcTemplate(dataSource);
      }
      
      //当然，我们也可以通过注入 JdbcTemplate 对象
      public final void setJdbcTemplate(JdbcTemplate jdbcTemplate) {
          this.jdbcTemplate = jdbcTemplate;
          initTemplateConfig();
      }
      
      //使用 getJdbcTmeplate 方法获取操作模板对象
      public final JdbcTemplate getJdbcTemplate() {
      	return this.jdbcTemplate; 
      }
  }
  ```



* **AccountDaoImpl.class**

  ```java
  public class AccountDaoImpl extends JdbcDaoSupport implements AccountDao {
  
      @Override
      public Account findById(Integer id) {
          return getJdbcTemplate().queryForObject("select * from account where id = ? ", new BeanPropertyRowMapper<Account>(Account.class), id);
      }
  
      @Override
      public Account findByName(String name) {
          List<Account> accounts = getJdbcTemplate().query("select * from account where name = ? ", new BeanPropertyRowMapper<Account>(Account.class), name);
          if (accounts.isEmpty()) {
              return null;
          }
          if (accounts.size() > 1) {
              throw new RuntimeException("结果集不唯一");
          }
          return accounts.get(0);
      }
  
      @Override
      public void update(Account account) {
          getJdbcTemplate().update("update account set name=?, money=? ",account.getName(), account.getMoney());
      }
  }
  ```



* **bean.xml**

  ```xml
  	<!--配置Dao-->
      <bean id="accountDao" class="com.bao.dao.impl.AccountDaoImpl">
          <!--注入数据源-->
          <property name="dataSource" ref="dataSource"></property>
      </bean>
  
      <!--配置JdbcTemplate-->
      <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
          <property name="dataSource" ref="dataSource"></property>
      </bean>
  
      <!--配置数据源-->
      <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
          <property name="driverClassName" value="com.mysql.jdbc.Driver"></property>
          <property name="url" value="jdbc:mysql://localhost:3306/ssm_day05_spring?characterEncoding=utf8"></property>
          <property name="username" value="root"></property>
          <property name="password" value="1234"></property>
      </bean>
  ```

<br>

#### 1.3.3 两种实现方式的区别

* 第一种在 Dao 类中定义 JdbcTemplate 的方式，适用于所有配置方式（xml 和注解都可以）。
* 第二种让 Dao 继承 JdbcDaoSupport 的方式，注解用不了，因为无法在 JdbcDaoSupport 类中加注解。

<br>

<br>

## 2. Spring 中的事务控制

### 2.1 Spring 中事务控制的 API 介绍

#### 2.2.1 PlatformTransactionManager

* 此接口是 spring 的事务管理器，它里面提供了我们常用的操作事务的方法
  * 获取事务的信息
    * TransactionStatus getTransaction(TransactionDefinition definition)
  * 提交事务
    * void commit(TransactionStatus status)
  * 回滚事务
    * void rollback(TransactionStatus status)
* 在开发中都是使用它的实现类：
  * org.springframework.jdbc.datasource.DataSourceTransactionManager 使用 Spring JDBC 或 iBatis 进行持久化数据时使用
  * org.springframework.orm.hibernate5.HibernateTransactionManager 使用Hibernate 版本进行持久化数据时使用



#### 2.2.2 TransactionDefinition

* 它是事务的定义信息对象，有如下方法：
  * 获取事务对象名称：String getName()
  * 获取事务隔离级别：int getIoslationLevel()
    * ISOLATION_DEFAULT
    * ISOLATION_READ_UNCOMMITTED
    * ISOLATION_READ_COMMITTED：解决脏读（Oracle默认级别）
    * ISOLATION_REPEATABLE_READ：解读不可重复读 
    * ISOLATION_SERILIZABLE：解决幻读
  * 获取事务传播行为：int getPropagationBehavior()
    * REQUIRED：如果当前没有事务，就新建一个事务，如果已经存在一个事务中，加入到这个事务中。一般的选择（默认值）
    * SUPPORTS：支持当前事务，如果当前没有事务，就以非事务方式执行（没有事务）
    * MANDATORY：使用当前的事务，如果当前没有事务，就抛出异常
    * REQUERS_NEW：新建事务，如果当前在事务中，把当前事务挂起。
    * NOT_SUPPORTED：以非事务方式执行操作，如果当前存在事务，就把当前事务挂起
    * NEVER：以非事务方式运行，如果当前存在事务，抛出异常
    * NESTED：如果当前存在事务，则在嵌套事务内执行。如果当前没有事务，则执行 REQUIRED 类似的操作。
  * 获取事务超时时间：int getTimeout()
  * 获取事务是否只读：boolean isReadOnly()

<br>

### 2.2 基于 XML 的声明式事务控制

#### 2.2.1 配置步骤

1. 配置事务管理器
2. 配置事务通知
   * 此时我们需要导入事务的约束：tx 和 aop 的名称空间和约束
   * 使用 \<tx:advice> 标签配置事务通知
     * 属性：
       * id：给事务通知起一个唯一标志
       * transaction-manager：给事务通知提供一个事务管理引用
3. 配置aop中的通用切入点表达式
4. 建立事务通知和切入点表达式的对应关系
5. 在\<tx:advice>标签的内部使用 \<tx:attributes> \<tx:method>\<\tx:attributes>标签配置事务的属性：
   * isolation：
     * 用于指定事务的隔离界别。默认值是 DEFAULT，表示使用数据库的默认隔离级别。
   * propagation：
     * 用于指定事务的传播行为。默认值是 REQUIRED，表示一定会有事务（增删改选择 REQUIRED，查询方法选择 SUPPORTS）
   * read-only：
     * 用于指定事务是否只读。只有查询方法才能设置为true。默认值是false，表示读写。
   * timeout：
     * 用于指定事务超时时间，默认值是-1，表示永不超时。（数值以秒为单位）
   * rollback-for：
     * 用于指定一个异常，当发生该异常时，事务回滚，产生其他异常时，事务不回滚。没有默认值，表示任何异常都回滚。
   * no-rollback-for：
     * 用于指定一个异常，当发生该异常时，事务不回滚，产生其他异常时，事务回滚。没有默认值，表示任何异常都回滚。



#### 2.2.2 代码实现

* 业务层和持久层代码同 Spring JDBC

* pom.xml

  ```xml
      <dependency>
          <groupId>org.springframework</groupId>
          <artifactId>spring-context</artifactId>
          <version>5.0.2.RELEASE</version>
      </dependency>
      <dependency>
          <groupId>org.springframework</groupId>
          <artifactId>spring-jdbc</artifactId>
          <version>5.0.2.RELEASE</version>
      </dependency>
      <dependency>
          <groupId>org.springframework</groupId>
          <artifactId>spring-tx</artifactId>
          <version>5.0.2.RELEASE</version>
      </dependency>
      <dependency>
          <groupId>org.springframework</groupId>
          <artifactId>spring-test</artifactId>
          <version>5.0.2.RELEASE</version>
      </dependency>
      <dependency>
          <groupId>mysql</groupId>
          <artifactId>mysql-connector-java</artifactId>
          <version>5.1.6</version>
      </dependency>
      <dependency>
          <groupId>org.aspectj</groupId>
          <artifactId>aspectjweaver</artifactId>
          <version>1.8.7</version>
      </dependency>
      <dependency>
          <groupId>junit</groupId>
          <artifactId>junit</artifactId>
          <version>4.12</version>
          <scope>test</scope>
      </dependency>
  ```



* bean.xml

  ```xml
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:aop="http://www.springframework.org/schema/aop"
         xmlns:tx="http://www.springframework.org/schema/tx"
         xsi:schemaLocation="
          http://www.springframework.org/schema/beans
          https://www.springframework.org/schema/beans/spring-beans.xsd
          http://www.springframework.org/schema/tx
          https://www.springframework.org/schema/tx/spring-tx.xsd
          http://www.springframework.org/schema/aop
          https://www.springframework.org/schema/aop/spring-aop.xsd">
  
      <!--配置Service-->
      <bean id="accountService" class="com.bao.service.impl.AccountServiceImpl">
          <!--注入Dao-->
          <property name="accountDao" ref="accountDao"></property>
      </bean>
  
      <!--配置Dao-->
      <bean id="accountDao" class="com.bao.dao.impl.AccountDaoImpl">
          <!--注入数据源-->
          <property name="dataSource" ref="dataSource"></property>
      </bean>
  
      <!--配置数据源-->
      <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
          <property name="driverClassName" value="com.mysql.jdbc.Driver"></property>
          <property name="url" value="jdbc:mysql://localhost:3306/ssm_day05_spring?characterEncoding=utf8"></property>
          <property name="username" value="yifan"></property>
          <property name="password" value="byf8522479."></property>
      </bean>
  
      <!--spring中基于xml的声明事务控制配置-->
      
      <!--配置事务管理器-->
      <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
          <property name="dataSource" ref="dataSource"></property>
      </bean>
  
      <!--配置事务通知-->
      <tx:advice id="txAdvice" transaction-manager="transactionManager">
          <!--配置事务属性-->
          <tx:attributes>
              <tx:method name="*" propagation="REQUIRED" read-only="false"/>
              <tx:method name="find*" propagation="SUPPORTS" read-only="true"/>
          </tx:attributes>
      </tx:advice>
  
      <!--配置aop-->
      <aop:config>
          <!--配置切入点表达式-->
          <aop:pointcut id="pt1" expression="execution(* com.bao.service.impl.*.*(..))"/>
          <!--建立切入点表达式和事务通知的对应关系-->
          <aop:advisor advice-ref="txAdvice" pointcut-ref="pt1"></aop:advisor>
      </aop:config>
  
  </beans>
  ```



* Test.java

  ```java
  @RunWith(SpringJUnit4ClassRunner.class)
  @ContextConfiguration(locations = "classpath:bean.xml")
  public class ServiceTest {
  
      @Autowired
      private AccountService accountService;
  
      @Test
      public void testTransfer(){
          accountService.transfer("aaa","bbb",100f);
      }
  }
  ```

<br>

### 2.3 基于注解的声明式事务控制

#### 2.3.1 配置步骤

1. 配置事务管理器
2. 开启spring对注解事务的支持
3. 在需要事务支持的地方使用@Transcational注解



#### 2.3.2 代码实现

* bean.xml

  ```xml
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:aop="http://www.springframework.org/schema/aop"
         xmlns:tx="http://www.springframework.org/schema/tx"
         xmlns:context="http://www.springframework.org/schema/context"
         xsi:schemaLocation="
          http://www.springframework.org/schema/beans
          https://www.springframework.org/schema/beans/spring-beans.xsd
          http://www.springframework.org/schema/tx
          https://www.springframework.org/schema/tx/spring-tx.xsd
          http://www.springframework.org/schema/aop
          https://www.springframework.org/schema/aop/spring-aop.xsd
          http://www.springframework.org/schema/context
          https://www.springframework.org/schema/context/spring-context.xsd">
  
      <!--创建容器时要扫描的包-->
      <context:component-scan base-package="com.bao"></context:component-scan>
  
      <!--配置JdbcTemplate-->
      <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
          <!--注入数据源-->
          <property name="dataSource" ref="dataSource"></property>
      </bean>
  
      <!--配置数据源-->
      <bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
          <property name="driverClassName" value="com.mysql.jdbc.Driver"></property>
          <property name="url" value="jdbc:mysql://localhost:3306/ssm_day05_spring?characterEncoding=utf8"></property>
          <property name="username" value="yifan"></property>
          <property name="password" value="byf8522479."></property>
      </bean>
  
      <!--配置事务管理器-->
      <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
          <property name="dataSource" ref="dataSource"></property>
      </bean>
  
      <!--开启spring中注解事务的支持-->
      <tx:annotation-driven transaction-manager="transactionManager"></tx:annotation-driven>
  
  </beans>
  ```



* 业务层和持久层实现类

  ```java
  /**
   * 账户持久层接口实现类
   */
  @Repository("accountDao")
  public class AccountDaoImpl implements AccountDao {
  
      @Autowired
      private JdbcTemplate jdbcTemplate;
  
      public Account findById(Integer id) {
          return jdbcTemplate.queryForObject("select * from account where id = ? ", new BeanPropertyRowMapper<Account>(Account.class), id);
      }
      
  	.....
  }
  
  /**
   * 账户业务层实现类
   */
  @Service("accountService")
  @Transactional(propagation = Propagation.SUPPORTS, readOnly = true)
  public class AccountServiceImpl implements AccountService {
  
      @Autowired
      private AccountDao accountDao;
  
      public Account findById(Integer id) {
          return accountDao.findById(id);
      }
  
      @Transactional(propagation = Propagation.REQUIRED, readOnly = false)
      public void transfer(String sourceName, String targetName, Float money) {
          System.out.println("transfer....");
          //1.根据名称查询source账户
          Account source = accountDao.findByName(sourceName);
          //2.根据名称查询target账户
          Account target = accountDao.findByName(targetName);
          //3.source账户减钱
          source.setMoney(source.getMoney() - money);
          //4.target账户加钱
          target.setMoney(target.getMoney() + money);
          //5.更新source账户
          accountDao.update(source);
          int i = 1/0;
          //6.更新target账户
          accountDao.update(target);
      }
  }
  ```



<br>

### 2.4 完全使用注解声明事务控制

#### 2.4.1 分析

* 之前的 Bean.xml 文件中，还剩下 JDBC Template、TransactionManager 等类，但我们都无法对其进行注解的修改，所以需要自己实现这些类的功能，并添加注解，从而完全删除 xml 文件。



#### 2.4.2 代码实现

* spring 核心配置类

  ```java
  /**
   * spring的配置类，相当于bean.xml
   */
  @Configuration
  @ComponentScan("com.bao")
  @Import({JdbcConfig.class, TransactionConfig.class})
  @EnableTransactionManagement //开启spring事务注解支持
  public class SpringConfiguration {}
  ```



* 数据库连接配置类

  ```java
  /**
   * 连接数据库数据库配置类
   */
  @Configuration
  @PropertySource("JdbcConfig.properties")
  public class JdbcConfig {
  
      @Value("${jdbc.driver}") //spring的EL表达式
      private String driver;
  
      @Value("${jdbc.url}")
      private String url;
  
      @Value("${jdbc.username}")
      private String username;
  
      @Value("${jdbc.password}")
      private String password;
  
      /**
       * 创建JdbcTemplate对象
       * @param dataSource
       * @return
       */
      @Bean(name = "jdbcTemplate")
      public JdbcTemplate createJdbcTemplate(DataSource dataSource){
          return new JdbcTemplate(dataSource);
      }
  
      /**
       * 创建数据源对象
       * @return
       */
      @Bean("dataSource")
      public DataSource createDataSource(){
          DriverManagerDataSource driverManagerDataSource = new DriverManagerDataSource();
          driverManagerDataSource.setDriverClassName(driver);
          driverManagerDataSource.setUrl(url);
          driverManagerDataSource.setUsername(username);
          driverManagerDataSource.setPassword(password);
          return driverManagerDataSource;
      }
  }
  ```

  

* 事务相关配置类

  ```java
  /**
   * 事务相关的配置类
   */
  public class TransactionConfig {
  
      /**
       * 用于创建事务管理器对象
       * @param dataSource
       * @return
       */
      @Bean("transactionManager")
      public PlatformTransactionManager createTransactionManager(DataSource dataSource){
          return new DataSourceTransactionManager(dataSource);
      }
  }
  ```

  

<br>

<br>









