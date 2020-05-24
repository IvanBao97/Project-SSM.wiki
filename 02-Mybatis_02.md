# Mybatis-day02

[toc]

## 1. 基于代理 Dao 实现 CRUD 操作

**使用要求：**

1. 持久层接口 XxxDao 和持久层接口的映射配置 XxxMapper 必须在相同的包下
2. 持久层映射配置中 \<mapper> 标签的 namespace 属性取值必须是持久层接口的全限定类名
3. SQL 语句的配置标签 \<select>, \<insert>, \<delete>, \<update>的 id 属性必须和持久层接口的方法名相同



### 1.1 编写实体类

* User.class

  ```java
  public class User implements Serializable {
      private Integer id;
      private String username;
      private Date birthday;
      private String sex;
      private String address;
  
  	setter(){}...
      getter(){}...
      
      toString(){}...
  }
  ```

* QueryVo.class

  ```java
  /*
  通过 pojo 传递查询条件，查询条件是综合的查询条件，不仅包括用户查询条件还包括其它的查询条件（比如将用户购买商品信息也作为查询条件），这时可以使用包装对象传递输入参数。
  */
  public class QueryVo {
  
      private User user;
  
      public User getUser() {
          return user;
      }
  
      public void setUser(User user) {
          this.user = user;
      }
  }
  ```



### 1.2 编写持久层接口 UserDao 

```java
public interface UserDao {
    /**
     * 查询所有用户
     * @return
     */
    List<User> findAll();

    /**
     * 保存用户
     * @param user
     */
    void saveUser(User user);

    /**
     * 更新用户
     * @param user
     */
    void updateUser(User user);

    /**
     * 根据id删除用户
     * @param userId
     */
    void deleteUser(Integer userId);

    /**
     * 根据Id查询用户
     * @param userId
     * @return
     */
    User findById(Integer userId);

    /**
     * 根据name模糊查询用户
     * @param username
     * @return
     */
    List<User> findByName(String username);

    /**
     * 查询用户总记录数
     * @return
     */
    Integer findTotal();

    /**
     * 根据queryVo中的条件查询用户
     * 应用：当多个对象组成查询条件来进行查询
     * @param vo
     * @return
     */
    List<User> findUserByVo(QueryVo vo);
}

```



### 1.3 配置持久层映射文件 UserMapper.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.bao.dao.UserDao">

    <!--当java实体类属性名和数据库列名不同时,需要进行结果封装userMap-->
    <!--配置 查询结果的列名和实体类的属性名 property对应实体类属性名 column对应数据库列名-->
    <resultMap id="userMap" type="com.bao.domain.User">
        <!--主键字段的对应-->
        <id property="id" column="id"></id>
        <!--非主键字段的对应-->
        <result property="username" column="username"></result>
        <result property="address" column="address"></result>
        <result property="sex" column="sex"></result>
        <result property="birthday" column="birthday"></result>
    </resultMap>

<!--
resultType 属性：
	用于指定结果集的类型

parameterType 属性：
	代表参数的类型，因为我们要传入的是一个类的对象，所以类型就写类的全名称

sql 语句中使用#{}字符： 
	它代表占位符，相当于原来 jdbc 部分所学的‘?’，是用于执行语句时替换实际的数据。具体的数据是由#{}里面的内容决定的

#{}中内容的写法：
	由于我们保存方法的参数是 一个 User 对象，此处要写 User 对象中的属性名称。它用的是 ognl 表达式

ognl 表达式：
	它是 apache 提供的一种表达式语言，全称是：Object Graphic Navigation Language（对象图导航语言）它是按照一定的语法格式来获取数据的。语法格式就是使用 #{对象.对象属性}的方式
	#{user.username}它会先去找 user 对象，然后在 user 对象中找到 username 属性，并调用getUsername()方法把值取出来。但是我们在 parameterType 属性上指定了实体类名称，所以可以省略 user.，而直接写 username
-->
    
    <!--配置查询所有用户-->
    <select id="findAll" resultMap="userMap">
        select * from user;
    </select>

    <!--保存用户-->
    <insert id="saveUser" parameterType="com.bao.domain.User">
        <!--配置插入操作后，获取插入数据的id-->
        <selectKey keyProperty="id" keyColumn="id" resultType="java.lang.Integer" order="AFTER">
            select last_insert_id();
        </selectKey>
        insert into user(username,address,sex,birthday) values(#{username},#{address},#{sex},#{birthday});
    </insert>

    <!--更新用户-->
    <update id="updateUser" parameterType="com.bao.domain.User">
        update user set username=#{username},address=#{address},sex=#{sex},birthday=#{birthday} where id=#{id};
    </update>

    <!--删除用户-->
    <delete id="deleteUser" parameterType="java.lang.Integer">
        delete from user where id = #{uid};
    </delete>

    <!--根据id查找用户-->
    <select id="findById" resultMap="userMap" parameterType="java.lang.Integer">
        select * from user where id = #{uid};
    </select>

    <!--根据name模糊查询用户-->
    <select id="findByName" resultMap="userMap" parameterType="java.lang.String">
        select * from user where username like '%${value}%'
    </select>

<!--
#{}表示一个占位符号
	通过#{}可以实现 preparedStatement 向占位符中设置值，自动进行 java 类型和 jdbc 类型转换，#{}可以有效防止 sql 注入。 #{}可以接收简单类型值或 pojo 属性值。 如果 parameterType 传输单个简单类型值，#{}括号中可以是 value 或其它名称。

${}表示拼接 sql 串
	通过${}可以将 parameterType 传入的内容拼接在 sql 中且不进行 jdbc 类型转换， ${}可以接收简单类型值或 pojo 属性值，如果 parameterType 传输单个简单类型值，${}括号中只能是 value。
-->
    
    <!--获取用户的总记录数-->
    <select id="findTotal" resultType="java.lang.Integer">
        select count(*) from user;
    </select>

    <!--根据queryVo的条件查询用户-->
    <select id="findUserByVo" resultMap="userMap" parameterType="com.bao.domain.QueryVo">
        select * from user where username like #{user.username};
    </select>
</mapper>
```



### 1.4 编写测试类

```java
public class MybatisTest {

    private InputStream inputStream;
    private SqlSession session;
    private UserDao userDao;

    @Before
    public void init() throws IOException {
        //1.读取配置文件
        inputStream = Resources.getResourceAsStream("SqlMapConfig.xml");
        //2.创建SqlSessionFactory工厂
        SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(inputStream);
        //3.使用工厂生产SqlSession对象
        session = factory.openSession();
        //4.使用SqlSession创建Dao接口的代理对象
        userDao = session.getMapper(UserDao.class);
    }

    @After
    public void destroy() throws IOException {
        //提交事务
        session.commit();

        //6.释放资源
        session.close();
        inputStream.close();
    }

    /**
     * 测试查找所有用户
     */
    @Test
    public void testFindAll() {

        //5.使用代理对象执行方法
        List<User> users = userDao.findAll();
        for(User user : users){
            System.out.println(user);
        }

    }

    /**
     * 测试保存用户
     * @throws IOException
     */
    @Test
    public void testSaveUser() throws IOException {
        User user = new User();
        user.setUsername("Mia");
        user.setAddress("Malden");
        user.setBirthday(new Date());
        user.setSex("F");

        System.out.println("Before saving : "+ user);

        //5.使用代理对象执行方法
        userDao.saveUser(user);

        System.out.println("After saving : "+ user);
    }

    /**
     * 测试更新用户
     */
    @Test
    public void testUpdateUser(){
        User user = new User();
        user.setId(49);
        user.setUsername("Ivan Bao");
        user.setAddress("150 Camden");
        user.setBirthday(new Date());
        user.setSex("M");

        //5.使用代理对象执行方法
        userDao.updateUser(user);
    }

    /**
     * 测试删除用户
     */
    @Test
    public void testDeleteUser(){
        //5.使用代理对象执行方法
        userDao.deleteUser(49);
    }

    /**
     * 测试根据id查找用户
     */
    @Test
    public void testFindById(){
        //5.使用代理对象执行方法
        User user = userDao.findById(48);
        System.out.println(user);
    }

    /**
     * 测试根据name模糊查找用户
     */
    @Test
    public void testFindByName(){
        //5.使用代理对象执行方法
        List<User> users = userDao.findByName("王");
        for (User user : users) {
            System.out.println(user);
        }

    }

    /**
     * 测试查询总记录数
     */
    @Test
    public void testFindTotal(){
        //5.使用代理对象执行方法
        Integer count = userDao.findTotal();
        System.out.println(count);

    }

    /**
     * 测试使用QueryVo作为查询条件
     */
    @Test
    public void testFindByVo(){
        QueryVo vo = new QueryVo();
        User user = new User();
        user.setUsername("%王%");
        vo.setUser(user);
        //5.使用代理对象执行方法
        List<User> users = userDao.findUserByVo(vo);
        for (User u : users) {
            System.out.println(u);
        }
    }
}
```



### 1.5 Mybatis 与 JDBC 编程的比较

* JDBC：
  * 数据库链接创建、释放频繁造成系统资源浪费从而影响系统性能，如果使用数据库链接池可解决此问题。
* Mybatis：
  * 在 SqlMapConfig.xml 中配置数据链接池，使用连接池管理数据库链接。



* JDBC：
  * Sql 语句写在代码中造成代码不易维护，实际应用 sql 变化的可能较大，sql 变动需要改变 java 代码。

* Mybatis：
  * 将 Sql 语句配置在 XXXXmapper.xml 文件中与 java 代码分离。



* JDBC：
  * 向 sql 语句传参数麻烦，因为 sql 语句的 where 条件不一定，可能多也可能少，占位符需要和参数对应。

* Mybatis：
  * 自动将 java 对象映射至 sql 语句，通过 statement 中的 parameterType 定义输入参数的类型。



* JDBC：
  * 对结果集解析麻烦，sql 变化导致解析代码变化，且解析前需要遍历，如果能将数据库记录封装成 pojo 对象解析比较方便。

* Mybatis：
  * 自动将 sql 执行结果映射至 java 对象，通过 statement 中的 resultType 定义输出结果的类型。





## 2. Mybatis参数深入

* parameterType 配置参数
  * 使用标签的 parameterType 属性来设定。该属性的取值可以是基本类型，引用类型（例如:String 类型），还可以是实体类类型（POJO 类）。同时也可以使用实体类的包装类
  * 基本类型和 String 我们可以直接写类型名称 ，也可以使用全类名 java.lang.String。
    * 原因是 Mybaits 在加载时已经把常用的数据类型注册了别名，从而我们在使用时可以不写包名

* 源码分析

  ```java
  public TypeAliasRegistry() {
      this.registerAlias("string", String.class);
      this.registerAlias("byte", Byte.class);
      this.registerAlias("long", Long.class);
      this.registerAlias("short", Short.class);
      this.registerAlias("int", Integer.class);
      this.registerAlias("integer", Integer.class);
      this.registerAlias("double", Double.class);
      this.registerAlias("float", Float.class);
      this.registerAlias("boolean", Boolean.class);
      this.registerAlias("byte[]", Byte[].class);
      this.registerAlias("long[]", Long[].class);
      this.registerAlias("short[]", Short[].class);
      this.registerAlias("int[]", Integer[].class);
      this.registerAlias("integer[]", Integer[].class);
      this.registerAlias("double[]", Double[].class);
      this.registerAlias("float[]", Float[].class);
      this.registerAlias("boolean[]", Boolean[].class);
      this.registerAlias("_byte", Byte.TYPE);
      this.registerAlias("_long", Long.TYPE);
      this.registerAlias("_short", Short.TYPE);
      this.registerAlias("_int", Integer.TYPE);
      this.registerAlias("_integer", Integer.TYPE);
      this.registerAlias("_double", Double.TYPE);
      this.registerAlias("_float", Float.TYPE);
      this.registerAlias("_boolean", Boolean.TYPE);
      this.registerAlias("_byte[]", byte[].class);
      this.registerAlias("_long[]", long[].class);
      this.registerAlias("_short[]", short[].class);
      this.registerAlias("_int[]", int[].class);
      this.registerAlias("_integer[]", int[].class);
      this.registerAlias("_double[]", double[].class);
      this.registerAlias("_float[]", float[].class);
      this.registerAlias("_boolean[]", boolean[].class);
      this.registerAlias("date", Date.class);
      this.registerAlias("decimal", BigDecimal.class);
      this.registerAlias("bigdecimal", BigDecimal.class);
      this.registerAlias("biginteger", BigInteger.class);
      this.registerAlias("object", Object.class);
      this.registerAlias("date[]", Date[].class);
      this.registerAlias("decimal[]", BigDecimal[].class);
      this.registerAlias("bigdecimal[]", BigDecimal[].class);
      this.registerAlias("biginteger[]", BigInteger[].class);
      this.registerAlias("object[]", Object[].class);
      this.registerAlias("map", Map.class);
      this.registerAlias("hashmap", HashMap.class);
      this.registerAlias("list", List.class);
      this.registerAlias("arraylist", ArrayList.class);
      this.registerAlias("collection", Collection.class);
      this.registerAlias("iterator", Iterator.class);
      this.registerAlias("ResultSet", ResultSet.class);
  }
  ```

  



## 3. Mybatis输出结果封装

### 3.1 resultType 配置结果类型

* resultType 属性可以指定结果集的类型，它支持基本类型和实体类类型。
  * 和 parameterType 属性一样，如果注册过类型别名 (Alias)，可以直接使用别名。没有注册过必须使用全限定类名。
  * 当是实体类名称是，还有一个要求，实体类中的属性名称必须和数据库中的列名保持一致，否则无法实现封装。



### 3.2 resultMap 封装结果类型

* resultMap 标签可以建立查询的列名和实体类的属性名称不一致时建立对应关系，从而实现封装。
  * 在 \<select> 标签中使用 resultMap 属性指定引用即可。
  * 同时 resultMap 可以实现将查询结果映射为复杂类型的 pojo，比如在查询结果映射对象中包括 pojo 和 list 实现一对一查询和一对多查询。

* 定义resultMap

  ```xml
  <resultMap type="com.itheima.domain.User" id="userMap"> 
      <id column="id" property="userId"/>
      <result column="username" property="userName"/>
      <result column="sex" property="userSex"/>
      <result column="address" property="userAddress"/>
      <result column="birthday" property="userBirthday"/>
  </resultMap>
  
  <!--
  <resultMap>
  	type 属性：指定实体类的全限定类名
  	id 属性：给定一个唯一标识，是给查询 select 标签引用用的。
  	<id> 标签：用于指定主键字段
  	<result> 标签：用于指定非主键字段
  		column 属性：用于指定数据库列名
  		property 属性：用于指定实体类属性名称
  -->
  ```





## 4. SqlMapConfig.xml 配置文件分析

### 4.1 \<properties> 标签配置

#### 4.1.1 方式一：在标签内补引入配置连接数据库的信息

```xml
<properties>
        property name="driver" value="com.mysql.jdbc.Driver"/>
        <property name="url" value="jdbc:mysql://localhost:3306/ssm_day01_mybatis?characterEncoding=utf8"/>
        <property name="username" value="yifan"/>
        <property name="password" value="byf8522479."/>
</properties>
```

#### 4.1.2 方式二：通过属性引用外部配置文件的信息

* classpath 下定义 `db.properties` 文件

  ```properties
  jdbc.driver=com.mysql.jdbc.Driver
  jdbc.url=jdbc:mysql://localhost:3306/eesy
  jdbc.username=root
  jdbc.password=1234
  ```

* 配置 \<properties>

  ```xml
  <!--使用resource属性-->
  <properties resource="JdbcConfig.properties"></properties>
  
  <!--使用url属性-->
  <properties url="file:\\\D:\Idea\SSM\02mybatis\src\main\resources\JdbcConfig.properties"></properties>
  ```

  * resource 属性

    * 用于指定配置文件位置，是按照类路径的写法来写，并且必须存在于类路径下

  * url 属性

    * URL (Uniform Resource Locator) 统一资源定位符,可以在网络中唯一标识一个资源位置

      * 写法：http://localhost:8080/xxx/xxx

        ​			&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;协议&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;主机 &nbsp;&nbsp;   端口   &nbsp;&nbsp;   URI

    * URI (Uniform Resource Identifier) 统一资源标识符，可以在web应用中唯一定位一个资源



### 4.2 \<typeAliases> 标签配置

```xml
<!--使用typeAliases配置别名，只能配置domain中类的别名-->
<typeAliases>
    <!--单个别名定义 type属性指定实体类全限定类名 alias属性指定别名 指定别名后，不区分大小写 -->
    <typeAlias alias="user" type="com.bao.domain.User"/>
    <!-- 批量别名定义，扫描整个包下的类，别名为类名（首字母大写或小写都可以） -->
    <package name="com.bao.domain"/>
    <package name="其它包"/>
</typeAliases>
```



### 4.3 \<environment> 标签配置

```xml
<!--配置环境-->
    <environments default="mysql">
        <!--配置mysql环境-->
        <environment id="mysql">
            <!--配置事务类型-->
            <transactionManager type="JDBC"></transactionManager>
            <!--配置数据源(连接池) 基于属性外部properties信息配置方式-->
            <dataSource type="POOLED">
                <!--配置连接数据库的基本信息-->
                <property name="driver" value="${jdbc.driver}"/>
                <property name="url" value="${jdbc.url}"/>
                <property name="username" value="${jdbc.username}"/>
                <property name="password" value="${jdbc.password}"/>
            </dataSource>
        </environment>
    </environments>
```



### 4.4 \<mapper> 标签配置

#### 4.4.1 \<mapper resource=" " />

```xml
<!--使用相对于类路径的资源-->
<mappers>
	<mapper resource="com/bao/dao/UserDao.xml"/>       
</mappers>
```

#### 4.4.2 \<mapper class=" " />

```xml
<!--使用 mapper 接口类路径-->
<mappers>       
	<mapper class="com.bao.dao.UserDao"/>
</mappers>

<!--此种方法要求 mapper 接口名称和 mapper 映射文件名称相同，且目录结构相同-->
```

#### 4.4.3 \<package name=""/>

```xml
<mappers>
    <!--package标签是用于指定dao接口所在的包，指定完成后不再需要写mapper标签了-->
	<package name="com.bao.dao"/>
</mappers>

<!--此种方法要求 mapper 接口名称和 mapper 映射文件名称相同，且目录结构相同-->
```

