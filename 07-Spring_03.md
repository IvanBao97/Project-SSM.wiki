# Spring-day07

[toc]

## 1. AOP的相关概念

### 1.1 AOP 概述

* 概念
  * AOP 全称是 Aspect Oriented Programming (面向切面编程)。
  * 通过预编译方式和运行期间动态代理实现程序功能的统一维护的一种技术。
  * 简单来说，它就是把程序重复的代码抽取出来，在需要执行的时候，使用动态代理的技术，在不修改源码的基础上，对已有的方法进行增强。
* 作用
  * 在程序运行期间，不修改源码对已有方法进行增强。
* 好处
  * 减少重复代码
  * 提高开发效率
  * 维护方便
* 实现方式
  * 动态代理技术

<br>

### 1.2 AOP 应用

#### 1.2.1 转账案例中问题

* 代码

  ```java
  public void transfer(String sourceName, String targetName, Float money) {
      //1.根据名称查询source账户
      Account source = accountDao.findAccountByName(sourceName);
      //2.根据名称查询target账户
      Account target = accountDao.findAccountByName(targetName);
      //3.source账户减钱
      source.setMoney(source.getMoney() - money);
      //4.target账户加钱
      target.setMoney(target.getMoney() + money);
      //5.更新source账户
      accountDao.updateAccount(source);
  
      int i = 1/0;
  
      //6.更新target账户
      accountDao.updateAccount(target);
  }
  ```

  

* 分析

  * 事务被自动控制了

  * 每调用一次 accountDao，就会使用 connection 对象的 setAutoCommit(true) 方法，此方式控制事务，如果我们每次都执行一条 sql 语句，没有问题，但是如果业务方法一次要执行多条 sql 语句，这种方式就可能出现问题。

    ![事务控制.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring/Day07/%E4%BA%8B%E5%8A%A1%E6%8E%A7%E5%88%B6.png?raw=true)

<br>

#### 1.2.2 问题解决

* 解决办法

  * 让业务层来控制事务的提交和回滚

* 代码

  * **bean.xml**

    ```xml
        <!--配置ConnectionUtils-->
        <bean id="connectionUtils" class="com.bao.utils.ConnectionUtils">
            <property name="dataSource" ref="dataSource"></property>
        </bean>
    
        <!--配置TransactionManager-->
        <bean id="transactionManager" class="com.bao.utils.TransactionManager">
            <!--注入ConnectionUtils-->
            <property name="connectionUtils" ref="connectionUtils"></property>
        </bean>
    ```

    

  * **AccountServiceImpl.class**

    ```java
    public class AccountServiceImpl implements AccountService {
    
        //需要注入的bean数据类型
        private AccountDao accountDao;
        private TransactionManager transactionManager;
    
        //使用spring创建bean的setter方法
        public void setAccountDao(AccountDao accountDao) {
            this.accountDao = accountDao;
        }
    
        public void setTransactionManager(TransactionManager transactionManager) {
            this.transactionManager = transactionManager;
        }
        
    	@Override
        public void transfer(String sourceName, String targetName, Float money) {
            try {
                //1.开启事务
                transactionManager.beginTransaction();
                //2.执行操作
    
                //2.1 根据名称查询source账户
                Account source = accountDao.findAccountByName(sourceName);
                //2.2 根据名称查询target账户
                Account target = accountDao.findAccountByName(targetName);
                //2.3 source账户减钱
                source.setMoney(source.getMoney() - money);
                //2.4 target账户加钱
                target.setMoney(target.getMoney() + money);
                //2.5 更新source账户
                accountDao.updateAccount(source);
                int i = 1/0;
                //2.6 更新target账户
                accountDao.updateAccount(target);
    
                //3.提交事务
                transactionManager.commit();
    
            } catch (Exception e) {
                //4.回滚事务
                transactionManager.rollback();
                e.printStackTrace();
            } finally {
                //5.释放连接
                transactionManager.release();
            }
    
        }
    }
    ```

    

* 新的问题

  * 通过对业务层改造，实现了事务的控制，但也产生了新的问题：业务层方法里面充斥着很多重复代码，并且业务层方法和事务控制方法耦合了。
  * 解决这个问题，需要用到动态代理的技术

<br>

#### 1.2.3 动态代理

##### 1.2.3.1 动态代理的特点

* 字节码随用随创建，随用随加载。
* 它与静态代理的区别也在于此。因为静态代理是字节码一上来就创建好，并完成加载。
* 装饰者模式就是静态代理的一种体现。

##### 1.2.3.2 动态代理的两种方式

* **基于接口的动态代理**

  * 提供者：JDK 官方的 Proxy 类。

  * 要求：被代理类最少实现一个接口。

  * 创建方法：使用Proxy类中的newProxyInstance方法

    * newProxyInstance方法的参数：
      * ClassLoader：类加载器
        * 用于加载代理对象的字节码，和被代理对象使用相同的类加载器。（固定写法）
      * Class[]：字节码数组
        * 用于让代理对象和被代理对象有相同方法。（固定写法）
      * InvocationHandler：接口。用于提供增强的代码
        * 用于写代理过程。一般都是该接口的实现类，通常情况下都是匿名内部类。

  * 代码

    ```java
    /**
     * 生产者接口
     */
    public interface IProducer {
        /**
         * 销售
         * @param money
         */
        public void saleProduct(Float money);
    
        /**
         * 售后
         * @param money
         */
        public void afterService(Float money);
    }
    
    /**
     * 生产者
     */
    public class Producer implements IProducer{
    
        /**
         * 销售
         * @param money
         */
        public void saleProduct(Float money){
            System.out.println("销售产品，并拿到钱：" + money);
        }
    
        /**
         * 售后
         * @param money
         */
        public void afterService(Float money){
            System.out.println("提供售后服务，并拿到钱：" + money);
        }
    }
    
    /**
     * 消费者
     */
    public class Client {
        public static void main(String[] args) {
    
            final Producer producer = new Producer();
    
            IProducer proxyProducer = (IProducer) Proxy.newProxyInstance(
                    producer.getClass().getClassLoader(),
                    producer.getClass().getInterfaces(),
                    new InvocationHandler() {
                        /**
                         * 作用：执行被代理对象的任何接口方法都会经过该方法
                         * @param proxy  代理对象的引用
                         * @param method  当前执行的方法
                         * @param args  当前执行方法所需的参数
                         * @return  和被代理对象方法有相同的返回值
                         * @throws Throwable
                         */
                        public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                            //提供增强代码
                            Object result = null;
                            //1.获取方法执行的参数
                            Float money = (Float) args[0];
                            //2.判断当前方法是不是销售
                            if("saleProduct".equals(method.getName())){
                                result = method.invoke(producer, money*0.8f);
                            }
                            return result;
                        }
                    });
    
            proxyProducer.saleProduct(10000f);
        }
    }
    ```

<br>

* **基于子类的动态代理**

  * 提供者：第三方的 CGLib，如果报 asmxxxx 异常，需要导入 asm.jar。

  * 要求：被代理类不能用 final 修饰的类（最终类）。

  * 创建方法：使用Enhancer类中的create方法

    *          create方法的参数：
               *          Class[]：字节码数组
                          *          指定被代理对象的字节码
               *          Callback：接口。用于提供增强的代码
                          *          我们一般写的都是该接口的子接口实现类：MethodInterceptor

  * 代码

    ```java
    /**
     * 生产者
     */
    public class Producer {
    
        /**
         * 销售
         * @param money
         */
        public void saleProduct(Float money){
            System.out.println("销售产品，并拿到钱：" + money);
        }
    
        /**
         * 售后
         * @param money
         */
        public void afterService(Float money){
            System.out.println("提供售后服务，并拿到钱：" + money);
        }
    }
    
    /**
     * 消费者
     */
    public class Client {
        public static void main(String[] args) {
            
            final Producer producer = new Producer();
    
            Producer cglibProducer = (Producer) Enhancer.create(producer.getClass(), new MethodInterceptor() {
                /**
                 * 执行被代理对象的任何方法都会经过该方法
                 * @param proxy
                 * @param method
                 * @param args
                 *  以上3个参数和基于接口的动态代理中invoke方法的参数一样
                 * @param methodProxy  当前执行方法的代理对象
                 * @return
                 * @throws Throwable
                 */
                @Override
                public Object intercept(Object proxy, Method method, Object[] args, MethodProxy methodProxy) throws Throwable {
                    //提供增强代码
                    Object result = null;
                    //1.获取方法执行的参数
                    Float money = (Float) args[0];
                    //2.判断当前方法是不是销售
                    if ("saleProduct".equals(method.getName())) {
                        result = method.invoke(producer, money * 0.8f);
                    }
                    return result;
                }
            });
            
            cglibProducer.saleProduct(10000f);
        }
    }
    ```



<br>

<br>

## 2. Spring 中的 AOP

### 2.1 Spring 中 AOP 的相关术语

* **Joinpoint(连接点)**
  * 指那些被拦截到的点。在 spring 中,这些点指的是方法,因为 spring 只支持方法类型的连接点。
* **Pointcut(切入点)**
  * 指我们要对哪些 Joinpoint 进行拦截的定义。
* **Advice(通知/增强)**
  * 指拦截到 Joinpoint 之后所要做的事情就是通知。
    * 通知的类型：前置通知, 后置通知, 异常通知, 最终通知, 环绕通知。

<img src="https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring/Day07/%E9%80%9A%E7%9F%A5%E7%9A%84%E7%B1%BB%E5%9E%8B.jpg?raw=true" alt="通知的类型.jpg" style="zoom:67%;" />

* **Introduction(引介)**
  * 引介是一种特殊的通知在不修改类代码的前提下, Introduction 可以在运行期为类动态地添加一些方法或 Field。
* **Target(目标对象)**
  * 代理的目标对象。
* **Weaving(织入)**
  * 指把增强应用到目标对象来创建新的代理对象的过程。
  * spring 采用动态代理织入，而 AspectJ 采用编译期织入和类装载期织入。
* **Proxy(代理)**
  * 一个类被 AOP 织入增强后，就产生一个结果代理类。
* **Aspect(切面)**
  * 是切入点和通知（引介）的结合。

<br>

### 2.2 基于 XML 的 AOP 配置

#### 2.2.1 环境搭建

##### 2.2.1.1 在 pom.xml 中引入解析切入点表达式的依赖

```xml
	<dependency>
        <groupId>org.aspectj</groupId>
        <artifactId>aspectjweaver</artifactId>
        <version>1.9.5</version>
    </dependency>
```



##### 2.2.1.2 创建 spring 的配置文件并导入约束

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/aop
        https://www.springframework.org/schema/aop/spring-aop.xsd">
</beans>
```



##### 2.2.1.3 配置 spring 的 ioc

```xml
<!-- 配置 service --> 
<bean id="accountService" class="com.bao.service.impl.AccountServiceImpl"
      <property name="accountDao" ref="accountDao"></property>
</bean>

<!-- 配置 dao --> 
<bean id="accountDao" class="com.bao.dao.impl.AccountDaoImpl">
    <property name="dbAssit" ref="dbAssit"></property>
</bean>

<!-- 配置数据库操作对象 --> 
<bean id="dbAssit" class="com.bao.dbassit.DBAssit"> 
    <property name="dataSource" ref="dataSource"></property>
	<!-- 指定 connection 和线程绑定 --> 
    <property name="useCurrentConnection" value="true"></property>
</bean>

<!-- 配置数据源 --> 
<bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource"> 
    <property name="driverClass" value="com.mysql.jdbc.Driver"></property> 
    <property name="jdbcUrl" value="jdbc:mysql:///spring_day02"></property> 
    <property name="user" value="root"></property> 
    <property name="password" value="1234"></property>
</bean>
```



##### 2.2.1.4 抽取公共代码制作成通知

```java
public class TransactionManager {
    //定义一个 DBAssit
    private DBAssit dbAssit ;
    
    public void setDbAssit(DBAssit dbAssit) {
    this.dbAssit = dbAssit; }
    
    //开启事务
    public void beginTransaction() {
        try {
        	dbAssit.getCurrentConnection().setAutoCommit(false);
        } catch (SQLException e) {
        	e.printStackTrace();
        } 
    }
    //提交事务
    public void commit() {
        try {
        	dbAssit.getCurrentConnection().commit();
        } catch (SQLException e) {
        	e.printStackTrace();
        } 
    }
    //回滚事务
    public void rollback() {
        try {
        	dbAssit.getCurrentConnection().rollback();
        } catch (SQLException e) {
        	e.printStackTrace();
        } 
    }
    //释放资源
    public void release() {
        try {
        	dbAssit.releaseConnection();
        } catch (Exception e) {
        	e.printStackTrace();
        } 
    } 
}
```



#### 2.2.2 AOP 配置步骤

##### 2.2.2.1 通过\<bean>标签配置通知类

```xml
<!-- 配置通知 --> 
<bean id="txManager" class="com.bao.utils.TransactionManager"> 
    <property name="dbAssit" ref="dbAssit"></property>
</bean>
```

##### 2.2.2.2 使用 aop 标签进行 aop 配置

* **\<aop:config>**：用于声明开始 aop 的配置

* **\<aop:aspect>**：用于配置切面
  * 属性：
    * id：给切面提供一个唯一标识。
    * ref：引用配置好的通知类 bean 的 id。
* **\<aop:pointcut>**：用于配置切入点表达式。就是指定对哪些类的哪些方法进行增强。
  * 属性：
    * expression：用于定义切入点表达式。
    * id：用于给切入点表达式提供一个唯一标识
* **\<aop:before>**：用于配置前置通知。指定增强的方法在切入点方法之前执行
  * 属性：
    * method：用于指定通知类中的增强方法名称
    * ponitcut-ref：用于指定切入点的表达式的引用
    * poinitcut：用于指定切入点表达式
  * 执行时间点：
    * 切入点方法执行之前执行
* **\<aop:after-returning>**：用于配置后置通知
  * 属性：
    * method：指定通知中方法的名称。
    * pointct：定义切入点表达式
    * pointcut-ref：指定切入点表达式的引用
  * 执行时间点：
    * 切入点方法正常执行之后。它和异常通知只能有一个执行
* **\<aop:after-throwing>**：用于配置异常通知
  * 属性：
    * method：指定通知中方法的名称。
    * pointct：定义切入点表达式
    * pointcut-ref：指定切入点表达式的引用
  * 执行时间点：
    * 切入点方法执行产生异常后执行。它和后置通知只能执行一个
* **\<aop:after>**：用于配置最终通知
  * 属性：
    * method：指定通知中方法的名称。
    * pointct：定义切入点表达式
    * pointcut-ref：指定切入点表达式的引用
  * 执行时间点：
    * 无论切入点方法执行时是否有异常，它都会在其后面执行。
* **\<aop:around>**：用于配置环绕通知
  * 属性：
    * method：指定通知中方法的名称。
    * pointct：定义切入点表达式
    * pointcut-ref：指定切入点表达式的引用
  * 说明：
    * 它是 spring 框架为我们提供的一种可以在代码中手动控制增强代码什么时候执行的方式。
  * 注意：
    * 通常情况下，环绕通知都是独立使用的

```xml
<!--配置AOP-->
<aop:config>

    <!--配置切入点表达式-->
    <aop:pointcut id="pt1" expression="execution(* com.bao.service.impl.*.*(..))"/>

    <!--配置切面-->
    <aop:aspect id="txAdvice" ref="txManager">

        <!--配置前置类型，在切入点方法执行之前执行-->
        <aop:before method="beginTransaction" pointcut-ref="pt1"></aop:before>

        <!--配置后置通知，在切入点方法正常执行之后执行，它和异常通知永远只能执行一个-->
        <aop:after-returning method="commit" pointcut-ref="pt1"></aop:after-returning>

        <!--配置异常通知，在切入点方法执行产生异常之后执行，它和后置通知永远只能执行一个-->
        <aop:after-throwing method="rollback" pointcut-ref="pt1"></aop:after-throwing>

        <!--配置最终通知，无论切入点方法是否正常执行，都会在切入点方法之后执行-->
        <aop:after method="release" pointcut-ref="pt1"></aop:after>

        <!--配置环绕通知
        <aop:around method="transactionAround" pointcut-ref="pt1"></aop:around>-->

    </aop:aspect>
</aop:config>
```



##### 2.2.2.3 切入点表达式

* 关键字：execution(表达式)

  * 格式：访问修饰符  返回值  包名.类名.方法名（参数列表）
    * Eg：`public void com.bao.service.impl.AccountServiceImpl.saveAccount()`
      * 访问修饰符可以省略：
        * `void com.bao.service.impl.AccountServiceImpl.saveAccount()`
      * 返回值可以使用通配符，表示任意返回值
        * `* com.bao.service.impl.AccountServiceImpl.saveAccount()`
      * 包名可以使用通配符，表示任意包。有几集包，就要写几个 \*.
        * `* *.*.*.*.AccountServiceImpl.saveAccount()`
      * 包名可以使用..表示当前包及其子包
        * `* *..AccountServiceImpl.saveAccount()`
      * 类名和方法名都可以使用通配符
        * `* *..*.*()`
      * 参数列表：
        * 可以直接写数据类型：
          * 基本类型直接写名称： `int`
          * 引用类型写包名.类名：java.lang.String`
          * 可以写..：表示表示有无参数都可
    * 全通配写法：`* *..*.*(..)`
    * 实际开发写法：`* com.bao.service.impl.*.*(..)`

  ```xml
  <aop:pointcut id="cut" expression="execution(* com.bao.service.impl.*.*(..))"/>
  ```

  

##### 2.2.2.4 环绕通知配置

* 环绕通知
  * 问题：
    * 当配置了环绕通知之后，切入点方法没有执行，但通知方法执行了
  * 解决：
    * Spring框架提供了一个ProceedingJoinPoint接口，该接口有一个proceed方法
    * 该接口可以作为环绕通知的方法参数，在执行程序时，spring框架会为我们提供接口的实现类
  * spring中的环绕通知：
    * 它是spring框架提供的一种可以在代码中手动控制增强方法合适执行的方式



* 定义环绕通知方法

  ```java
  /**
   * 环绕通知
   * @param pjp
   * @return
   */
  public Object transactionAround(ProceedingJoinPoint pjp) {
      //定义返回值
      Object rtValue = null;
      
      try {
          //获取方法执行所需的参数
          Object[] args = pjp.getArgs();
          //前置通知：开启事务
          beginTransaction();
          //执行方法
          rtValue = pjp.proceed(args);
          //后置通知：提交事务
          commit();
      } catch(Throwable e) {
          //异常通知：回滚事务
          rollback();
          e.printStackTrace();
      } finally {
          //最终通知：释放资源
          release();
      }
      
      return rtValue; 
  }
  ```

  

* 配置环绕通知

  ```xml
  <aop:config> 
      <aop:pointcut expression="execution(* com.bao.service.impl.*.*(..))"
  id="pt1"/>
  	<aop:aspect id="txAdvice" ref="txManager">
  	<!-- 配置环绕通知 --> 
          <aop:around method="transactionAround" pointcut-ref="pt1"/>
  	</aop:aspect>
  </aop:config>
  ```

  

<br>

### 2.3 基于注解的 AOP 配置

#### 2.3.1 环境搭建

##### 2.3.1.1 编写 spring 的配置文件 bean.xml

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
xmlns:aop="http://www.springframework.org/schema/aop"
xmlns:context="http://www.springframework.org/schema/context"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans.xsd
http://www.springframework.org/schema/aop
http://www.springframework.org/schema/aop/spring-aop.xsd
http://www.springframework.org/schema/context
http://www.springframework.org/schema/context/spring-context.xsd">
    
    <!-- 告知 spring，在创建容器时要扫描的包 --> 
    <context:component-scan base-package="com.bao"></context:component-scan>
    
	<!-- 配置数据库操作对象 --> 
    <bean id="dbAssit" class="com.bao.dbassit.DBAssit"> 
        <property name="dataSource" ref="dataSource"></property>
		<!-- 指定 connection 和线程绑定 --> 
        <property name="useCurrentConnection" value="true"></property>
	</bean>
    
	<!-- 配置数据源 --> 
    <bean id="dataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource"> 
        <property name="driverClass" value="com.mysql.jdbc.Driver"></property>
        <property name="jdbcUrl" value="jdbc:mysql:///spring_day02"></property> 
        <property name="user" value="root"></property>
        <property name="password" value="1234"></property>
	</bean>
</beans>
```



##### 2.3.1.2 使用注解配置业务层和持久层代码

```java
@Service("accountService")
public class AccountServiceImpl implements IAccountService {
    @Autowired
    private IAccountDao accountDao;
	...
}

@Repository("accountDao")
public class AccountDaoImpl implements IAccountDao {
    @Autowired
    private DBAssit dbAssit ; 
}
```



<br>

#### 2.3.2 AOP 配置过程

##### 2.3.2.1 使用注解配置通知类

```java
@Component("txManager")
@Aspect //表明当前类是一个切面类
public class TransactionManager {
    //定义一个 DBAssit
    @Autowired
    private DBAssit dbAssit ; 
    ...
}
```



##### 2.3.2.2 使用注解配置增强的方法

* **@Before**
  * 作用：
    * 把当前方法看成是前置通知。
  * 属性：
    * value：用于指定切入点表达式，还可以指定切入点表达式的引用。
* **@AfterReturning**
  * 作用：
    * 把当前方法看成是后置通知。
  * 属性：
    * value：用于指定切入点表达式，还可以指定切入点表达式的引用
* **@AfterThrowing**
  * 作用：
    * 把当前方法看成是异常通知。
  * 属性：
    * value：用于指定切入点表达式，还可以指定切入点表达式的引用
* **@After**
  * 作用：
    * 把当前方法看成是最终通知。
  * 属性：
    * value：用于指定切入点表达式，还可以指定切入点表达式的引用

```java
//开启事务
@Before("execution(* com.bao.service.impl.*.*(..))")
public void beginTransaction() {
    try {
    	dbAssit.getCurrentConnection().setAutoCommit(false);
    } catch (SQLException e) {
    	e.printStackTrace();
    } 
}

//提交事务
@AfterReturning("execution(* com.bao.service.impl.*.*(..))")
public void commit() {
    try {
    	dbAssit.getCurrentConnection().commit();
    } catch (SQLException e) {
    	e.printStackTrace();
    } 
}

//回滚事务
@AfterThrowing("execution(* com.bao.service.impl.*.*(..))")
public void rollback() {
    try {
    	dbAssit.getCurrentConnection().rollback();
    } catch (SQLException e) {
    	e.printStackTrace();
    } 
}

//释放资源
@After("execution(* com.bao.service.impl.*.*(..))")
public void release() {
    try {
    	dbAssit.releaseConnection();
    } catch (Exception e) {
    	e.printStackTrace();
    } 
}
```



##### 2.3.2.3 在 spring 配置文件中开启 spring 对注解 AOP 的支持

```xml
<!--开启spring对注解aop的支持-->
<aop:aspectj-autoproxy></aop:aspectj-autoproxy>
```



##### 2.3.2.4 环绕通知和切入点表达式的注解配置

* @Around
  * 作用：
    * 把当前方法看成是环绕通知。
  * 属性：
    * value：用于指定切入点表达式，还可以指定切入点表达式的引用。
* @Pointcut
  * 作用：
    * 指定切入点表达式
  * 属性：
    * value：指定表达式的内容

```java
/**
* 环绕通知
* @param pjp
* @return
*/
@Around("pt1()")//注意：千万别忘了写括号
public Object transactionAround(ProceedingJoinPoint pjp) {
    //定义返回值
    Object rtValue = null;
    try {
        //获取方法执行所需的参数
        Object[] args = pjp.getArgs();
        //前置通知：开启事务
        beginTransaction();
        //执行方法
        rtValue = pjp.proceed(args);
        //后置通知：提交事务
        commit();
    } catch(Throwable e) {
        //异常通知：回滚事务
        rollback();
    	e.printStackTrace();
    } finally {
        //最终通知：释放资源
        release();
    }
    return rtValue; 
}
```



##### 2.3.2.5 完全不使用 XML 的配置方式

```java
@Configuration
@ComponentScan(basePackages="com.bao")
@EnableAspectJAutoProxy
public class SpringConfiguration {}
```



