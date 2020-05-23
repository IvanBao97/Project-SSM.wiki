# Mybatis-day03

[toc]

## 1.  Mybatis 连接池与事务深入

Mybatis 中也有连接池技术，但它采用的是自己的连接池技术。在 Mybatis 的 `SqlMapConfig.xml` 配置文件中，通过`<dataSource type="pooled">`来实现 Mybatis 中连接池的配置。



### 1.1 Mybatis 连接池技术

#### 1.1.1 Mybatis 中连接池的分类

Mybatis 将它自己的数据源分为三类：

* UNPOOLED ----- 采用传统获取连接的方式，虽然实现了`javax.sql.DataSource`接口，但没有使用连接池
* POOLED ----- 采用传统的`javax.sql.DataSource`规范中的连接池，mybatis中有针对规范的实现
* JNDI ----- 采用服务器提供的 JNDI 技术实现，获取DataSource对象，不同的服务器拿到的对象是不一样的



#### 1.1.2 Mybatis 中数据源的配置

我们的数据源配置就是在 SqlMapConfig.xml 文件中，具体配置如下：

```xml
<!-- 配置数据源（连接池）信息 --> 
<dataSource type="POOLED"> 
    <property name="driver" value="${jdbc.driver}"/>
	<property name="url" value="${jdbc.url}"/>
	<property name="username" value="${jdbc.username}"/>
	<property name="password" value="${jdbc.password}"/>
</dataSource>
```

MyBatis 在初始化时，根据`<dataSource>`的 type 属性来创建相应类型的的数据源 DataSource：

* `type=”POOLED”`：MyBatis 会创建 PooledDataSource 实例
* `type=”UNPOOLED”` ： MyBatis 会创建 UnpooledDataSource 实例
* `type=”JNDI”`：MyBatis 会从 JNDI 服务上查找 DataSource 实例，然后返回使用



#### 1.1.3 Mybatis 中DataSource的存取

1. MyBatis 是通过工厂模式来创建数据源 `DataSource` 对象的 MyBatis 定义了抽象的工厂接口：`org.apache.ibatis.datasource.DataSourceFactory`，通过其 `getDataSource()` 方法返回数据源`DataSource`。

   ```java
   package org.apache.ibatis.datasource;
   
   import java.util.Properties;
   import javax.sql.DataSource;
   
   /**
   * @author Clinton Begin
   */
   public interface DataSourceFactory {
       void setProperties(Properties props);
       DataSource getDataSource();
   }
   ```

2. MyBatis创建了 `DataSource` 实例后，会将其放到 `Configuration` 对象内的 `Environment` 对象中， 供

   以后使用。



#### 1.1.4 Mybatis 中连接的获取过程分析

* 当需要创建 `SqlSession` 对象并需要执行 SQL 语句时，这时候 MyBatis 才会去调用 `dataSource` 对象创建 `java.sql.Connection` 对象。也就是说，`java.sql.Connection`对象的创建一直延迟到执行SQL语句时。



* 分析：在PooledDataSource.class中存在以下过程

  <img src="https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Mybatis/Day03/pool.png?raw=true" alt="pool.png"  />



* getConnection源码

  ```java
  public Connection getConnection() throws SQLException {
      return this.popConnection(this.dataSource.getUsername(), this.dataSource.getPassword()).getProxyConnection();
  }
  
  public Connection getConnection(String username, String password) throws SQLException {
      return this.popConnection(username, password).getProxyConnection();
  }
  ```





### 1.2 Mybatis 中的事务控制

#### 1.2.1 Mybatis 中事务提交方式

Mybatis 中事务的提交方式，本质上就是调用 JDBC 的 `setAutoCommit()`来实现事务控制。

<img src="https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Mybatis/Day03/transaction.png?raw=true" alt="transaction.png" style="zoom: 67%;" />



在CUD 操作过程中，我们都要手动进行事务的提交。因为在执行时`setAutoCommit()`方法的值被设置为 false 了，所以我们在 CUD 操作中，必须通过 `sqlSession.commit()`方法来执行提交操作。



#### 1.2.2 Mybatis 自动提交事务的设置

* 为什么 CUD 过程中必须使用 `sqlSession.commit()`提交事务？
  * 因为在连接池中取出的连接，都会调用 `connection.setAutoCommit(false)`方法，这样我们就必须使用 `sqlSession.commit()`方法，相当于使用了 JDBC 中的 `connection.commit()`方法实现事务提交。

* 如何在Mybatis中自动提交事务？

  ```java
  	private InputStream inputStream;
      private SqlSession session;
      private UserDao userDao;
  
      @Before
      public void init() throws IOException {
          //1.读取配置文件
          inputStream = Resources.getResourceAsStream("SqlMapConfig.xml");
          //2.创建SqlSessionFactory工厂
          SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(inputStream);
          //3.使用工厂生产SqlSession对象，并设置事务为自动提交
          session = factory.openSession(true);
          //4.使用SqlSession创建Dao接口的代理对象
          userDao = session.getMapper(UserDao.class);
      }
  
      @After
      public void destroy() throws IOException {
          //6.释放资源
          session.close();
          inputStream.close();
      }
  ```



## 2. Mybatis 的动态 **SQL** 语句

### 2.1 \<if> 标签

\<if>标签用于语句的判断，它的属性：

* test：必写，属性中写的是对象的属性名，如果是包装类的对象要使用 OGNL 表达式的写法



### 2.2 \<where> 标签

\<where>标签用于简化开发，省略了`where 1 = 1`语句，便于字符串的拼接



### 2.3 \<foreach> 标签

\<foreach>标签用于遍历集合，它的属性：

* collection：代表要遍历的集合元素，注意编写时不要写#{}

* open：代表语句的开始部分

* close：代表结束部分
* item：代表遍历集合的每个元素，生成的变量名
* separator：代表分隔符



### 2.4 简化编写的 SQL 片段

* 方法
  * \<sql>标签可将重复使用的 sql 语句提取出来，使用时用 \<include> 标签引用，达到 sql 重用的目的。

* 代码

  ```xml
  <!-- 抽取重复的语句代码片段 --> 
  <sql id="defaultSql">
  	select * from user
  </sql>
  
  <!-- 配置查询所有操作 --> 
  <select id="findAll" resultType="user"> 
      <include refid="defaultSql"></include>
  </select>
  
  <!-- 根据 id 查询 --> 
  <select id="findById" resultType="UsEr" parameterType="int">
      <include refid="defaultSql"></include>
  	where id = #{uid}
  </select>
  ```



### 2.5 案例

* 当传入多个 id 查询用户信息，用下边两个 sql 实现：

  ```mysql
  SELECT * FROM USERS WHERE username LIKE '%X%' AND (id = 1 OR id = 2 OR id = 3)
  
  SELECT * FROM USERS WHERE username LIKE '%X%' AND id IN (1,2,3)
  ```

* 这样我们在进行范围查询时，就要将一个集合中的值，作为参数动态添加进来。那如何进行参数的传递呢？

  * 编写 QueryVo 实体类

    ```java
    public class QueryVo {
        private User user;
        private List<Integer> ids;
    
        public User getUser() { return user; }
        public void setUser(User user) { this.user = user; }
        public List<Integer> getIds() { return ids; }
        public void setIds(List<Integer> ids) { this.ids = ids; }
    }
    ```

  * 编写 UserDao 持久层接口

    ```java
    /**
    * 根据 id 集合查询用户
    * @param vo
    * @return
    */
    List<User> findInIds(QueryVo vo);
    ```

  * 持久层 UserDao 映射配置

    ```xml
    <!-- select * from user where id in (1,2,3,4,5); -->
    
    <!-- 查询所有用户在 id 的集合之中 --> 
    <select id="findInIds" resultType="user" parameterType="queryvo">
    	<include refid="defaultSql"></include> 
        <where> 
            <if test="ids != null and ids.size() > 0"> 
                <foreach collection="ids" open="id in ( " close=")" item="uid"
    separator=",">
                    #{uid}
    			</foreach>
    		</if>
    	</where>
    </select>
    ```



## 3. Mybatis 多表查询之一对一/多对一

### 3.1 分析

* 示例：用户 User 和账户 Account
  * 一个账户 Account 只能被分配给一个用户 User
  * 一个用户 User 可以有多个账户 Account
* 需求：
  * 查询所有账户信息及所属的用户信息。
* 设计：
  * 账户信息和所属的用户信息为一对一或多对一关系。



### 3.2 代码实现

#### 3.2.1 方式一：通过使用 AccountUser 子类

定义专门的 pojo 类作为输出类型，定义了 sql 查询结果集所有的字段。此方法较为简单，企业中使用普遍。

* 编写实体类 Account 和子类 AccountUser

  * Account.class

    ```java
    public class Account implements Serializable {
        private Integer id;
        private Integer uid;
        private Double money;
        
        setter(){}...
        getter(){}...
            
        toString(){}...
    }
    ```

  * AccountUser.class

    ```java
    //继承Account类，从而能获取Account类中的属性
    public class AccountUser extends Account implements Serializable {
    	private String username;
    	private String address;
        
        setter(){}...
        getter(){}...
            
        //要包含账户信息同时还要包含用户信息    
        public String toString(){
            return super.toString() + 
                " AccountUser [username=" + username + ", address=" + address + "]";
        }
    }
    ```

  

* 编写持久层 AccountDao 接口

  ```java
  public interface AccountDao {
      /**
      * 查询所有账户，同时获取账户的所属用户名称以及它的地址信息
      * @return
      */
      List<AccountUser> findAll();
  }
  ```

  

* 配置 AccountDao.xml 文件（已完成别名配置）

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE mapper 
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd"> 
  
  <mapper namespace="com.itheima.dao.AccountDao">
  <!-- 配置查询所有操作--> 
      <select id="findAll" resultType="accountuser">
  		select a.*,u.username,u.address from account a,user u where a.uid =u.id;
  	</select> 
  </mapper>
  <!--注意，此时既要同时获取User和Account中的信息，所以resultType属性指定为accoutuser-->
  ```

  

* 编写测试类

  ```java
  @Test
  public void testFindAll() {
      //6.执行操作
      List<AccountUser> accountusers = accountDao.findAll();
      for(AccountUser au : accountusers) {
      System.out.println(au);
  } }
  ```



#### 3.2.2 方式二：在 User 和 Account 实体类中建立关系

使用 resultMap，定义专门的 resultMap 用于映射一对一查询结果。

* 修改 Account 类

  ```java
  public class Account implements Serializable {
      private Integer id;
      private Integer uid;
      private Double money;
      // 一对一 or 多对一：定义User类，完成实体类之间的关系配置
      private User user;
      
      setter(){}...
      getter(){}...
          
      toString(){}...
  }
  ```

  

* 修改 AccountDao 接口中的方法

  ```java
  public interface AccountDao {
      /**
  	 * 查询所有账户，同时获取账户的所属用户名称以及它的地址信息
  	 * @return
  	 */
      List<Account> findAll();
  }
  
  /*
  注意：第二种方式，将返回值改 为了 Account 类型。
  因为 Account 类中包含了一个 User 类的对象，它可以封装账户所对应的用户信息。
  */
  ```

  

* 修改 AccountDao.xml 配置文件

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE mapper 
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd"> 
  
  <mapper namespace="com.itheima.dao.AccountDao">
  	<!-- 建立对应关系，指定主表account的属性 --> 
      <resultMap type="account" id="accountMap"> 
          <id column="aid" property="id"/>
  		<result column="uid" property="uid"/>
  		<result column="money" property="money"/>
  	<!-- 完成一对一或多对一关系配置，指定从表user的属性 --> 
          <association property="user" javaType="user"> 
              <id column="id" property="id"/>
  			<result column="username" property="username"/>
  			<result column="sex" property="sex"/>
  			<result column="birthday" property="birthday"/>
  			<result column="address" property="address"/>
  		</association>
  	</resultMap> 
      
      <select id="findAll" resultMap="accountMap">
          select u.*,a.id as aid,a.uid,a.money from account a,user u where a.uid =u.id;
  	</select>
  </mapper>
  ```

  

* 修改测试方法

  ```java
  @Test
  public void testFindAll() {
      List<Account> accounts = accountDao.findAll();
      for(Account au : accounts) {
      System.out.println(au);
      System.out.println(au.getUser());
  } }
  ```





## 4. Mybatis 多表查询之一对多

### 4.1 分析

* 示例：用户 User 和账户 Account
  * 一个账户 Account 只能被分配给一个用户 User
  * 一个用户 User 可以有多个账户 Account
* 需求：
  * 查询所有用户信息及用户关联的账户信息。
* 设计：
  * 用户信息和他的账户信息为一对多关系，并且查询过程中如果用户没有账户信息，此时也要将用户信息查询出来，我们想到了左外连接查询比较合适。



### 4.2 代码实现

* 改写 User 实体类

  ```java
  public class User implements Serializable {
      private Integer id;
      private String username;
      private Date birthday;
      private String sex;
      private String address;
      //一对多：定义Account类集合，完成实体类之间的关系配置
      private List<Account> accounts;
      
      setter(){}...
      getter(){}...
          
      toString(){}...
  }
  ```

  

* 持久层 UserDao 接口中加入查询方法

  ```java
  public interface UserDao(){
      /**
      * 查询所有用户，同时获取出每个用户下的所有账户信息
      * @return
      */
      List<User> findAll();
  }
  
  ```

  

* 配置 UserDao.xml 映射文件

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <!DOCTYPE mapper 
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd"> 
  
  <mapper namespace="com.itheima.dao.UserDao"> 
      <!-- 建立对应关系，指定主表user的属性 -->
      <resultMap type="user" id="userMap"> 
          <id column="id" property="id"></id> 
          <result column="username" property="username"/>
          <result column="address" property="address"/>
          <result column="sex" property="sex"/>
          <result column="birthday" property="birthday"/>
  		<!-- collection 是用于建立一对多中集合属性的对应关系,
  		ofType 用于指定集合元素的数据类型--> 
          <collection property="accounts" ofType="account"> 
              <id column="aid" property="id"/>
  			<result column="uid" property="uid"/>
  			<result column="money" property="money"/>
  		</collection>
  	</resultMap>
      
  	<!-- 配置查询所有操作 --> 
      <select id="findAll" resultMap="userMap">
  	select u.*,a.id as aid ,a.uid,a.money from user u left outer join account a on u.id =a.uid
  	</select>
  </mapper>
  ```

  * \<collection>
    * 部分定义了用户关联的账户信息。表示关联查询结果集

  * property = *"accounts"：*
    * 关联查询的结果集存储在 User 对象的上哪个属性。

  * ofType = *"account"：*
    * 指定关联查询结果集中的对象类型即List中的对象类型。此处可以使用别名，也可使用全限定名。



* 编写测试方法

  ```java
  @Test
  public void testFindAll() {
      //6.执行操作
      List<User> users = userDao.findAll();
      for(User user : users) {
      System.out.println("-------每个用户的内容---------");
      System.out.println(user);
      System.out.println(user.getAccounts());
  } }
  ```





## 5. Mybatis 多表查询之多对多

### 5.1 分析

* 示例：用户 User 和角色 Role

  * 一个用户 User 可以有多个角色 Role
  * 一个角色 Role 可以配赋予多个用户 User

* 需求：

  * 实现查询所有对象并且加载它所分配的用户信息。

* 设计：

  查询角色我们需要用到Role表，但角色分配的用户的信息我们并不能直接找到用户信息，而是要通过中

  间表(Mapping Table)才能关联到用户信息。



![many2many.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Mybatis/Day03/many2many.png?raw=true)



### 5.2 代码实现

#### 5.2.1 User 到 Role 的多对多关系

* 分析SQL语句

  ```mysql
  # 需求：查询所有用户，如果该用户有角色，则展示相关角色信息，若没有角色，则只展示用户信息
  # 分析：采用左外连接查询 left outer join
  
  select r.id as rid, r.role_name, r.role_desc, u.* 
  from `user` u
  left outer join `user_role` ur on u.id = ur.uid
  left outer join `role` r on r.id = ur.rid
  ```

  

* 编写 User 实体类

  ```java
  public class User implements Serializable {
      private Integer id;
      private String username;
      private Date birthday;
      private String sex;
      private String address;
      //多对多的关系映射：一个用户可以具备多个角色
      private List<Role> roles;
  	
      setter(){}...
      getter(){}...
          
      toString(){}
  }
  ```

  

* 编写UserDao 持久层接口

  ```java
  public interface UserDao {
      /**
       * 查询所有用户,同时获取到用户下的所有账户
       * @return
       */
      List<User> findAll();
  }
  ```

  

* 编写UserDao.xml 映射文件

  ```xml
  <?xml version="1.0" encoding="UTF-8" ?>
  <!DOCTYPE mapper
          PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
          "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
  
  <mapper namespace="com.bao.dao.UserDao">
  
      <!--定义User的resultMap-->
      <resultMap id="userAccountMap" type="user">
          <id property="id" column="id"></id>
          <result property="username" column="username"></result>
          <result property="address" column="address"></result>
          <result property="sex" column="sex"></result>
          <result property="birthday" column="birthday"></result>
          <!--配置角色信息的映射-->
          <collection property="roles" ofType="role">
              <id property="roleId" column="rid"></id>
              <result property="roleName" column="role_name"></result>
              <result property="roleDesc" column="role_desc"></result>
          </collection>
      </resultMap>
  
      <!--配置查询所有用户-->
      <select id="findAll" resultMap="userAccountMap">
          select r.id as rid, r.role_name, r.role_desc, u.* from user u
          left outer join user_role ur on u.id = ur.uid
          left outer join role r on r.id = ur.rid
      </select>
  
      <!--根据id查找用户-->
      <select id="findById" resultType="com.bao.domain.User" parameterType="java.lang.Integer">
          select * from user where id = #{uid}
      </select>
  
  
  </mapper>
  ```

  

* 编写测试类

  ```java
  public class UserTest {
  
      private InputStream inputStream;
      private SqlSession session;
      private UserDao userDao;
  
      @Before
      public void init() throws IOException {
          //1.读取配置文件
          inputStream = Resources.getResourceAsStream("SqlMapConfig.xml");
          //2.创建SqlSessionFactory工厂
          SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(inputStream);
          //3.使用工厂生产SqlSession对象,并设置事务为自动提交
          session = factory.openSession(true);
          //4.使用SqlSession创建Dao接口的代理对象
          userDao = session.getMapper(UserDao.class);
      }
  
      @After
      public void destroy() throws IOException {
          //6.释放资源
          session.close();
          inputStream.close();
      }
  
      /**
       * 一对多：测试查询所有用户，同时包含其账户信息
       */
      @Test
      public void testFindAll(){
          List<User> users = userDao.findAll();
          for (User user : users) {
              System.out.println(user);
          }
      }
  
  }
  ```



#### 5.2.2 Role 到 User 的多对多关系

* 分析SQL语句

  ```mysql
  # 需求：查询所有角色，如果该角色有被赋予用户，则展示相关用户信息，若没有被赋予，则只展示角色信息
  # 分析：采用左外连接查询 left outer join
  
  select r.id as rid, r.role_name, r.role_desc, u.* 
  from `role` r
  left outer join `user_role` ur on r.id = ur.rid
  left outer join `user` u on u.id = ur.uid
  ```

  

* 编写 Role 实体类

  ```java
  public class Role implements Serializable {
  	private Integer roleId;
  	private String roleName;
      private String roleDesc;
  	//多对多的关系映射：一个角色可以赋予多个用户
  	private List<User> users;
      
      setter(){}...
      getter(){}...
          
      toString(){}
  }
  ```

  

* 编写RoleDao 持久层接口

  ```java
  public interface RoleDao {
      /**
      * 查询所有角色
      * @return
      */
      List<Role> findAll();
  }
  ```

  

* 编写RoleDao.xml 映射文件

  ```xml
  <?xml version="1.0" encoding="UTF-8" ?>
  <!DOCTYPE mapper
          PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
          "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
  
  <mapper namespace="com.bao.dao.RoleDao">
  
      <!--配置role表的resultMap（注意实体类的字段名和数据库的column名不同）-->
      <resultMap id="roleMap" type="role">
          <id property="roleId" column="rid"></id>
          <result property="roleName" column="role_name"></result>
          <result property="roleDesc" column="role_desc"></result>
          <!--配置用户信息的映射-->
          <collection property="users" ofType="user">
              <id property="id" column="id"></id>
              <result property="username" column="username"></result>
              <result property="sex" column="sex"></result>
              <result property="address" column="address"></result>
              <result property="birthday" column="birthday"></result>
          </collection>
      </resultMap>
  
      <!--查询所有角色，并展示赋予的用户信息-->
      <select id="findAll" resultMap="roleMap">
          select r.id as rid, r.role_name, r.role_desc, u.* from role r
          left outer join user_role ur on r.id = ur.rid
          left outer join user u on u.id = ur.uid
      </select>
  
  </mapper>
  ```

  

* 编写测试类

  ```java
  	/**
       * 一对多：测试查询所有用户，同时包含其账户信息
       */
      @Test
      public void testFindAll(){
          List<Role> roles = roleDao.findAll();
          for (Role role : roles) {
              System.out.println(role);
          }
  
      }
  ```



