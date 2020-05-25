# Mybatis-day04

[toc]

## 1. Mybatis 延迟加载策略

### 1.1 基本概念

* 延迟加载：就是在需要用到数据时才进行加载，不需要用到数据时就不加载数据。延迟加载也称懒加载.

* 好处：
  * 先从单表查询，需要时再从关联表去关联查询，大大提高数据库性能，因为查询单表要比关联查询多张表速度要快。

* 坏处：
  * 213123
* 使用：
  * 一对多 / 多对多：通常情况下，采用延迟加载
  * 多对一 / 一对一：通常情况下，采用立即加载

<br>

### 1.2 使用 \<assocation> & \<collection> 实现延迟加载

#### 1.2.1 account 持久层映射文件

```xml
<mapper namespace="com.bao.dao.AccountDao">
    <!--定义封装account和user的resultMap-->
    <resultMap id="accountUserMap" type="account">
        <id property="id" column="id"></id>
        <result property="uid" column="uid"></result>
        <result property="money" column="money"></result>
        <!--一对一关系映射：配置封装user的内容
        select属性指定内容：findById()方法的唯一标识
        column属性指定内容：调用该方法查询时，所需要的参数值
        -->
        <association property="user" column="uid" javaType="user" select="com.bao.dao.UserDao.findById"/>
    </resultMap>

    <!--查询所有账户,同时返回用户名和地址-->
    <select id="findAll" resultMap="accountUserMap">
        select * from account;
    </select>

    <!--根据用户id查询账户账户信息-->
    <select id="findByUid"  resultType="account">
        select * from account where uid = #{uid}
    </select>
</mapper>
```



#### 1.2.2 user 持久层映射文件

```xml
<mapper namespace="com.bao.dao.UserDao">
    <!--定义User的resultMap-->
    <resultMap id="userAccountMap" type="user">
        <id property="id" column="id"></id>
        <result property="username" column="username"></result>
        <result property="address" column="address"></result>
        <result property="sex" column="sex"></result>
        <result property="birthday" column="birthday"></result>
        <!--一对多关系映射：配置user对象中account集合的映射
		select属性指定内容：findByUid()方法的唯一标识
        column属性指定内容：调用该方法查询时，所需要的参数值
		-->
        <collection property="accounts"  column="id" ofType="account" select="com.bao.dao.AccountDao.findByUid"/>
    </resultMap>

    <!--配置查询所有用户-->
    <select id="findAll" resultMap="userAccountMap">
        select * from user;
    </select>

    <!--根据id查找用户-->
    <select id="findById" resultType="com.bao.domain.User" parameterType="java.lang.Integer">
        select * from user where id = #{uid}
    </select>
</mapper>
```



#### 1.2.3 开启 Mybatis 的延迟加载策略

* Mybatis \<settings> 标签官方文档

  ![lazyLoading.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Mybatis/Day04/lazyLoading.png?raw=true)

* 在 SqlMapConfig.xml 文件中添加延迟加载的配置

  ```xml
  <!-- 开启延迟加载的支持 -->
  <settings> 
      <setting name="lazyLoadingEnabled" value="true"/>
  	<setting name="aggressiveLazyLoading" value="false"/>
  </settings>
  ```



#### 1.2.4 编写测试类

```java
@Test
public void testFindAllAccounts(){
    List<Account> accounts = accountDao.findAll();
}

@Test
public void testFindAllUsers(){
    List<User> users = userDao.findAll();
}
```

<br>

<br>

## 2. Mybatis 缓存

### 2.1 基本概念

* 缓存(cache)：存在于内存中的临时数据
* 好处：
  * 减少和数据库的交互次数，提高执行效率
* 适用于缓存的数据：
  * 经常查询并且不经常改变的数据
  * 数据的正确与否对最终结果影响不大
    * 商品库存

* 不适用于缓存的数据：
  * 经常改变的数据
  * 数据的正确与否对最终结果影响很大
    * 商品价格、银行汇率、股市牌价

* Mybatis中的缓存
  * 一级缓存
    * SqlSession 对象的缓存
      * 当执行查询后，查询结果会同时存入 SqlSession 提供的一块 Map 结构的区域中
      * 当调用 SqlSession 的修改，添加，删除，commit()，close()时，清空缓存
  * 二级缓存
    * SqlSessionFactory 对象的缓存，是 Mapper 映射级别的缓存
      * 由同一个 SqlSessionFactory 对象创建的 SqlSession 共享其缓存
      * 二级缓存中存储的时数据，而不是对象

![level1_level2.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Mybatis/Day04/level1_level2.png?raw=true)

<br>

### 2.2 一级缓存详解

* 流程分析：
  ![level1.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Mybatis/Day04/level1.png?raw=true)

  * 第一次发起查询用户 id 为 1 的用户信息，先去找缓存中是否有 id 为 1 的用户信息，如果没有，从数据库查询用户信息。得到用户信息，将用户信息存储到一级缓存中。
  * 如果 sqlSession 去执行 commit 操作（执行插入、更新、删除），清空 SqlSession 中的一级缓存，这样
    做的目的为了让缓存中存储的是最新的信息，避免脏读。
  * 第二次发起查询用户 id 为 1 的用户信息，先去找缓存中是否有 id 为 1 的用户信息，缓存中有，直接从缓存中获取用户信息



<br>

### 2.3 二级缓存详解

#### 2.3.1 流程分析

![level2.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Mybatis/Day04/level2.png?raw=true)

* sqlSession1 去查询用户信息，查询到用户信息会将查询数据存储到二级缓存中。
* 如果 sqlSession3 去执行相同 mapper 映射下 sql，执行 commit 提交，将会清空该 mapper 映射下的二级缓存区域的数据。
* sqlSession2 去查询与 sqlSession1 相同的用户信息，首先会去缓存中找是否存在数据，如果存在直接从缓存中取出数据。



#### 2.3.2 二级缓存的开启与关闭

1. 让Mybatis框架支持二级缓存（配置 SqlMapConfig.xml）

   ```xml
   <settings>
   	<!-- 开启二级缓存的支持 --> 
       <setting name="cacheEnabled" value="true"/>
   </settings>
   
   <!--
   cacheEnabled 的取值默认就为 true，所以这一步可以省略不配置。
   ---true 代表开启二级缓存
   ---false 代表不开启二级缓存
   -->
   ```

   

2. 让当前映射文件支持二级缓存（配置 UserDao.xml）

   ```xml
   <mapper namespace="com.itheima.dao.UserDao">
   	<!-- 开启二级缓存的支持 -->
   	<cache></cache>
   </mapper>
   
   <!--
   <cache>标签表示当前这个 mapper 映射将使用二级缓存，区分的标准就看 mapper 的 namespace 值。
   -->
   ```

   

3. 让当前操作支持二级缓存（配置 statement 的 useCache 属性）

   ```xml
   <!-- 根据 id 查询 --> 
   <select id="findById" resultType="user" parameterType="int" useCache="true">
   	select * from user where id = #{uid}
   </select> 
   
   <!--
   将 UserDao.xml 映射文件中的<select>标签中设置 useCache="true" 代表当前这个 statement 要使用二级缓存，如果不使用二级缓存可以设置为 false。
   注意：针对每次查询都需要最新的数据 sql，要设置成 useCache=false，禁用二级缓存。
   -->
   ```



#### 2.3.3 二级缓存注意事项

* 二级缓存中存放的时数据，而不是对象

  * `{"id":41, "username":"Ivan", "address":"Boston"}`
  * 因此从缓存中获取两次的对象不相同

* 当我们在使用二级缓存时，所缓存的类一定要实现 java.io.Serializable 接口，这样就可以使用序列化
  方式来保存对象。

  ```java
  public class User implements Serializable {
      private Integer id;
      private String username;
      private Date birthday;
      private String sex;
      private String address; 
  }
  ```

<br>

<br>


## 3. Mybatis注解开发

### 3.1 常用注解说明

* @Insert：实现新增
* @Update：实现更新
* @Delete：实现删除
* @Select：实现查询
* @Result：实现结果集封装
* @Results：可以与@Result 一起使用，封装多个结果集
* @ResultMap：实现引用@Results 定义的封装
* @One：实现一对一结果集封装
* @Many：实现一对多结果集封装
* @SelectProvider：实现动态 SQL 映射
* @CacheNamespace：实现注解二级缓存的使用

<br>

### 3.2 注解实现CRUD操作

#### 3.2.1 编写 UserDao 持久层接口

```java
public interface UserDao {
    /**
     * 查询所有用户
     * @return
     */
    @Select("select * from user")
    List<User> findAll();

    /**
     * 根据id查找用户
     * @param id
     * @return
     */
    @Select("select * from user where id = #{id}")
    User findById(Integer id);

    /**
     * 保存用户
     * @param user
     */
    @Insert("insert into user(username,address,sex,birthday) values(#{username},#{address},#{sex},#{birthday})")
    void saveUser(User user);

    /**
     * 更新用户
     * @param user
     * @return
     */
    @Update("update user set username=#{username},address=#{address},sex=#{sex},birthday=#{birthday} where id =#{id} ")
    int updateUser(User user);

    /**
     * 删除用户
     * @param userId
     * @return
     */
    @Delete("delete from user where id = #{uid} ")
    int deleteUser(Integer userId);

    /**
     * 查询使用聚合函数
     * @return
     */
    @Select("select count(*) from user ")
    int findTotal();

    /**
     * 根据姓名模糊查询
     * @return
     */
    //@Select("select * from user where username like #{username}")
    @Select("select * from user where username like '%${value}%' ")
    List<User> findByUsername(String username);
}
```



#### 3.2.2 编写 SqlMapConfig 配置文件

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration
PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-config.dtd"> 

<configuration>
	<!-- 配置 properties 文件的位置 --> 
    <properties resource="jdbcConfig.properties"></properties>
	<!-- 配置别名的注册 --> 
    <typeAliases> <package name="com.itheima.domain"/></typeAliases>
	<!-- 配置环境 --> 
    <environments default="mysql">
		<!-- 配置 mysql 的环境 --> 
        <environment id="mysql">
			<!-- 配置事务的类型是 JDBC --> 
            <transactionManager type="JDBC"></transactionManager>
			<!-- 配置数据源 --> 
            <dataSource type="POOLED"> <property name="driver" value="${jdbc.driver}"/>
                <property name="url" value="${jdbc.url}"/>
                <property name="username" value="${jdbc.username}"/>
                <property name="password" value="${jdbc.password}"/>
			</dataSource>
		</environment>
	</environments>
    
	<!-- 配置映射信息 --> 
    <mappers>
        <!-- 配置 dao 接口的位置，它有两种方式
    	第一种：使用 mapper 标签配置 class 属性
    	第二种：使用 package 标签，直接指定 dao 接口所在的包
    	--> 
        <package name="com.itheima.dao"/>
	</mappers>
</configuration>
```



<br>

### 3.3 注解实现复杂关系映射

#### 3.3.1 复杂关系映射的注解说明

* **@Results 注解**
  * 代替的是标签\<resultMap>
  * 该注解中可以使用单个@Result 注解，也可以使用@Result 集合
    * @Results(@Result()) 或 @Results({@Result()，@Result()})
* **@Resutl 注解**
  * 代替了 \<id>标签和\<result>标签
  * @Result 中 属性介绍：
    * id 是否是主键字段
    * column 数据库的列名
    * property 需要装配的属性名
    * one 需要使用的 @One 注解 @Result( one=@One() )
    * many 需要使用的 @Many 注解 @Result( many=@Many() )
* **@One 注解（一对一）**
  * 代替了\<assocation>标签，是多表查询的关键，在注解中用来指定子查询返回单一对象。
  * @One 注解属性介绍：
    * select 指定用来多表查询的 sqlMapper
    * fetchType 会覆盖全局的配置参数 lazyLoadingEnabled。。
  * 使用格式：
    * @Result(column=" ",property="",one=@One(select=""))
* **@Many 注解（多对一）**
  * 代替了\<Collection>标签,是是多表查询的关键，在注解中用来指定子查询返回对象集合。
  * 注意：聚集元素用来处理“一对多”的关系。需要指定映射的 Java 实体类的属性，属性的 javaType（一般为 ArrayList）但是注解中可以不定义；
  * 使用格式：
    * @Result(property="",column="",many=@Many(select=""))



<br>

#### 3.3.2 注解实现一对一和一对多及加载策略

##### 3.3.2.1 编写实体类

* User.class

  ```java
  public class User implements Serializable {
      private Integer id;
      private String username;
      private String address;
      private String sex;
      private Date birthday;
      //一对多或多对多关系映射配置
      List<Account> accounts;
      
      setter(){}...
      getter(){}...
          
      toString(){}
  }
  ```

  

* Account.class

  ```java
  public class Account implements Serializable {
      private Integer id;
      private Integer uid;
      private Double money;
      //一对一或一对多关系映射配置
      private User user;    
      setter(){}...
      getter(){}...
          
      toString(){}
  }
  ```



##### 3.3.2.2 编写持久层接口

* UserDao

  ```java
  public interface UserDao {
      /**
       * 查询所有用户(延迟加载)
       * @return
       */
      @Select("select * from user")
      @Results(id = "userMap", value = {
              @Result(id = true, property = "id", column = "id"),
              @Result(property = "username", column = "username"),
              @Result(property = "address", column = "address"),
              @Result(property = "sex", column = "sex"),
              @Result(property = "birthday", column = "birthday"),
              @Result(property = "accounts", column = "id", many = @Many(select = "com.bao.dao.AccountDao.findByUid", fetchType = FetchType.LAZY))
      })
      List<User> findAll();
  
      /**
       * 根据id查找用户
       * @param id
       * @return
       */
      @Select("select * from user where id = #{id}")
      User findById(Integer id);
  }
  ```

  

* AccountDao

  ```java
  public interface AccountDao {
      /**
       * 查询所有账户信息，并且获取相关的用户信息(立即加载)
       * @return
       */
      @Select("select * from account")
      @Results(id = "accountMap", value = {
              @Result(id = true, column = "id", property = "id"), //"id = true" 设定该属性为主键
              @Result(column = "uid", property = "uid"),
              @Result(column = "money", property = "money"),
              @Result(column = "uid", property = "user", one = @One(select = "com.bao.dao.UserDao.findById", fetchType = FetchType.EAGER))
      })
      List<Account> findAll();
  
      /**
       * 根据用户id查询账户信息
       * @param uid
       * @return
       */
      @Select("select * from account where uid = #{uid}")
      List<Account> findByUid(Integer uid);
  }
  ```



<br>

### 3.4 基于注解的二级缓存

#### 3.4.1 在 SqlMapConfig 中开启二级缓存支持

```xml
<!-- 配置二级缓存 --> 
<settings>
	<!-- 开启二级缓存的支持 --> 
    <setting name="cacheEnabled" value="true"/>
</settings>
```



#### 3.4.2 在持久层接口中使用注解配置二级缓存

```java
@CacheNamespace(blocking=true) //mybatis 基于注解方式实现配置二级缓存
public interface UserDao {
    /**
     * 查询所有用户信息
     */
    @Select("select * from user")
    List<User> findALL();      
}
```

