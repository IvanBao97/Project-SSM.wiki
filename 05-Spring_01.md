# Spring-day05

[toc]

## 1. Spring 概述

### 1.1 Spring 概念

Spring 是分层的 Java SE/EE 应用 full-stack 轻量级开源框架，以 **IoC（Inverse Of Control：反转控制）**和 **AOP（Aspect Oriented Programming：面向切面编程）**为内核，提供了展现层 Spring MVC 和持久层 Spring JDBC 以及业务层事务管理等众多的企业级应用技术，还能整合开源世界众多著名的第三方框架和类库，逐渐成为使用最多的 Java EE 企业应用开源框架。

<br>

### 1.2 Spring 优势

* **方便解耦，简化开发**
  * 通过 Spring 提供的 IoC 容器，可以将对象间的依赖关系交由 Spring 进行控制，避免硬编码所造成的过度程序耦合。用户也不必再为单例模式类、属性文件解析等这些很底层的需求编写代码，可以更专注于上层的应用。
* **AOP 编程的支持**
  * 通过 Spring 的 AOP 功能，方便进行面向切面的编程，许多不容易用传统 OOP 实现的功能可以通过 AOP轻松应付。
* **声明式事务的支持**
  * 可以将我们从单调烦闷的事务管理代码中解脱出来，通过声明式方式灵活的进行事务的管理，提高开发效率和质量。
* **方便程序的测试**
  * 可以用非容器依赖的编程方式进行几乎所有的测试工作，测试不再是昂贵的操作，而是随手可做的事情。
* **方便集成各种优秀框架**
  * Spring 可以降低各种框架的使用难度，提供了对各种优秀框架（Struts、Hibernate、Hessian、Quartz等）的直接支持。
* **降低 JavaEE API 的使用难度**
  * Spring 对 JavaEE API（如 JDBC、JavaMail、远程调用等）进行了薄薄的封装层，使这些 API 的使用难度大为降低。
* **Java 源码是经典学习范例**
  * Spring 的源代码设计精妙、结构清晰、匠心独用，处处体现着大师对 Java 设计模式灵活运用以及对 Java 技术的高深造诣。它的源代码无意是 Java 技术的最佳实践的范例。

<br>

### 1.3 Spring 体系结构

![SpringArch.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring/Day05/SpringArch.png?raw=true)

<br>

<br>

## 2. IoC 的概念和作用

### 2.1 程序的耦合

* 耦合性(Coupling)，也叫耦合度，是对模块间关联程度的度量。耦合的强弱取决于模块间接口的复杂性、调用模块的方式以及通过界面传送数据的多少。模块间的耦合度是指模块之间的依赖关系，包括控制关系、调用关系、数据传递关系。模块间联系越多，其耦合性越强，同时表明其独立性越差( 降低耦合性，可以提高其独立性)。耦合性存在于各个领域，而非软件设计中独有的，但是我们只讨论软件工程中的耦合。

* 在软件工程中，耦合指的就是就是对象之间的依赖性。对象之间的耦合越高，维护成本越高。因此对象的设计应使类和构件之间的耦合最小。软件设计中通常用耦合度和内聚度作为衡量模块独立程度的标准。划分模块的一个准则就是高内聚低耦合。

* 分类
  * **内容耦合**。当一个模块直接修改或操作另一个模块的数据时，或一个模块不通过正常入口而转入另一个模块时，这样的耦合被称为内容耦合。内容耦合是最高程度的耦合，应该避免使用之。
  * **公共耦合**。两个或两个以上的模块共同引用一个全局数据项，这种耦合被称为公共耦合。在具有大量公共耦合的结构中，确定究竟是哪个模块给全局变量赋了一个特定的值是十分困难的。
  * **外部耦合** 。一组模块都访问同一全局简单变量而不是同一全局数据结构，而且不是通过参数表传递该全局变量的信息，则称之为外部耦合。
  * **控制耦合** 。一个模块通过接口向另一个模块传递一个控制信号，接受信号的模块根据信号值而进行适当的动作，这种耦合被称为控制耦合。
  * **标记耦合** 。若一个模块 A 通过接口向两个模块 B 和 C 传递一个公共参数，那么称模块 B 和 C 之间存在一个标记耦合。
  * **数据耦合**。模块之间通过参数来传递数据，那么被称为数据耦合。数据耦合是最低的一种耦合形式，系统中一般都存在这种类型的耦合，因为为了完成一些有意义的功能，往往需要将某些模块的输出数据作为另一些模块的输入数据。
  * **非直接耦合** 。两个模块之间没有直接关系，它们之间的联系完全是通过主模块的控制和调用来实现的。
* 总结
  * 耦合是影响软件复杂程度和设计质量的一个重要因素，在设计上我们应采用以下原则：如果模块间必须存在耦合，就尽量使用数据耦合，少用控制耦合，限制公共耦合的范围，尽量避免使用内容耦合。
* 内聚与耦合
  * 内聚标志一个模块内各个元素彼此结合的紧密程度，它是信息隐蔽和局部化概念的自然扩展。内聚是从功能角度来度量模块内的联系，一个好的内聚模块应当恰好做一件事。它描述的是模块内的功能联系。耦合是软件结构中各模块之间相互连接的一种度量，耦合强弱取决于模块间接口的复杂程度、进入或访问一个模块的点以及通过接口的数据。 程序讲究的是低耦合，高内聚。就是同一个模块内的各个元素之间要高度紧密，但是各个模块之间的相互依存度却要不那么紧密。
  * 内聚和耦合是密切相关的，同其他模块存在高耦合的模块意味着低内聚，而高内聚的模块意味着该模块同其他模块之间是低耦合。在进行软件设计时，应力争做到高内聚，低耦合。

<br>

### 2.2 解耦的思路

* 实际开发中
  * 编译器不依赖，运行时才依赖
* 思路
  * 使用反射来创建对象，而避免用new关键字
  * 通过读取配置文件来获取要创建的对象全限定类名

<br>

### 2.3 工厂模式解耦

* 问题

  * 在表现层和业务层的逻辑操作时，我们会通过 new 操作，新建 xxxServiceImpl 和 xxxDaoImpl 对象，这就造成了表现层和业务层对于持久层的依赖。如果此时没有持久层实现类，编译将不能通过。这种编译期依赖关系，应该在我们开发中杜绝。

    ```java
    //业务层调用持久层
    private AccountDao accountDao = new AccountDaoImpl();
    //表现层调用业务层
    AccountService accountService = new AccountServiceImpl();
    ```

    

* 解耦

  * 我们可以把三层的对象都使用配置文件配置起来，当启动服务器应用加载的时候，让一个类中的方法通过读取配置文件，把这些对象创建出来并存起来。在接下来的使用的时候，直接拿过来用就好了。那么，这个读取配置文件，创建和获取三层对象的类就是工厂。

  * 创建 properties 文件，存储需要创建的对象全限定类名

    ```properties
    accountService=com.bao.service.impl.AccountServiceImpl
    accountDao=com.bao.dao.impl.AccountDaoImpl
    ```

  * 创建 BeanFactory ，实现单例模式创建 service 和 dao 对象

    ```java
    /**
     * 创建Bean对象的工厂
     * Bean: 可重用组件
     * JavaBean：用Java语言编写的可重用组件
     *      JavaBean > 实体类
     *
     * 该类用来创建service和dao对象
     *      一：需要配置文件来配置service和dao
     *              配置内容：唯一标识 = 全限定类名(key=value)
     *      二：通过配置文件的内容，反射创建对象
     */
    public class BeanFactory {
        //定义一个Properties对象
        private static Properties props;
    
        //定义一个Map,用于存放我们要创建的对象。我们把它称之为容器
        private static Map<String,Object> beans;
    
        //使用静态代码块为Properties对象赋值
        static {
            try {
                //实例化对象
                props = new Properties();
                //获取properties文件的流对象
                InputStream in = BeanFactory.class.getClassLoader().getResourceAsStream("bean.properties");
                props.load(in);
                //实例化容器
                beans = new HashMap<String,Object>();
                //取出配置文件中所有的Key
                Enumeration keys = props.keys();
                //遍历枚举
                while (keys.hasMoreElements()){
                    //取出每个Key
                    String key = keys.nextElement().toString();
                    //根据key获取value
                    String beanPath = props.getProperty(key);
                    //反射创建对象
                    Object value = Class.forName(beanPath).newInstance();
                    //把key和value存入容器中
                    beans.put(key,value);
                }
            }catch(Exception e){
                throw new ExceptionInInitializerError("初始化properties失败！");
            }
        }
    
        /**
         * 根据bean的名称获取对象
         * @param beanName
         * @return
         */
        public static Object getBean(String beanName){
            return beans.get(beanName);
        }
    }
    ```

  * 创建 service 和 dao 调用方法

    ```java
    AccountDao accountDao = (AccountDao)BeanFactory.getBean("accountDao");
    
    AccountService as = (AccountService) BeanFactory.getBean("accountService");
    ```



<br>

### 2.4 控制反转-Inversion Of Control

* 原来：我们在获取对象时，都是采用 new 的方式，是主动的。

<img src="https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring/Day05/new.png?raw=true" alt="new.png" style="zoom:50%;" />

* 现在：我们获取对象时，同时跟工厂要，有工厂为我们查找或者创建对象，是被动的。

<img src="https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring/Day05/ioc2.png?raw=true" alt="ioc2.png" style="zoom: 50%;" />

* 这种被动接收的方式获取对象的思想就是控制反转，它是 spring 框架的核心之一。
* **控制反转(IOC)**
  * 是面向对象编程中的一种设计原则，可以用来减低计算机代码之间的耦合度。 其中最常见的方式叫做依赖注入（Dependency Injection，简称DI），还有一种方式叫“依赖查找”（Dependency Lookup）。
  * 作用：削减计算机程序的耦合(解除代码中的依赖关系)。

<br>

<br>

## 3. 使用 Spring IoC 解耦

### 3.1 基于 XML 配置案例

#### 3.1.1 配置 pom 文件

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>5.0.2.RELEASE</version>
    </dependency>
</dependencies>
```

#### 3.1.2 编写 bean.xml 配置文件，让 spring 管理资源

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">
    <!--把对象的创建交给spring来管理-->
    <bean id="accountService" class="com.bao.service.impl.AccountServiceImpl"></bean>
    <bean id="accountDao" class="com.bao.dao.impl.AccountDaoImpl"></bean>
</beans>
```

#### 3.1.3 测试解耦效果

```java
public static void main(String[] args) {
    //1.获取核心容器对象
    ApplicationContext ac = new ClassPathXmlApplicationContext("bean.xml");
    
    //2.根据id获取Bean对象
    //2.1 方式一
    AccountService accountService = (AccountService) ac.getBean("accountService");
    //2.2 方式二
    AccountDao accountDao = ac.getBean("accountDao", AccountDao.class);

    System.out.println(accountService);
    System.out.println(accountDao);
}
```

<br>

### 3.2 基于 XML 的 Ioc 细节

#### 3.2.1 Spring 中工厂的类结构

![arch.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring/Day05/arch.png?raw=true)

* **ApplicationContext 的三个常用实现类**
  * ClassPathXmlApplicationContext：加载类路径下的配置文件，要求配置文件必须在类路径下（常用）
  * FileSystemXmlApplicationContext：加载磁盘任意路径下的配置文件（必须有访问权限）
  * AnnotationConfigApplication：用于读取注解创建容器
* **核心容器的两个接口**
  * ApplicationContext：单例对象适用
    * 在构建核心容器时，创建对象采用的策略是立即加载的方式。一读取完配置文件，立马创建配置的对象
  * BeanFactory：多例对象适用
    * 在构建核心容器时，创建对象采用的策略是延迟加载的方式。什么时候根据id获取对象，什么时候创建对象

<br>

#### 3.2.2 Ioc 中的 Bean 标签

* **Bean 标签**
  * 作用
    * 用于配置对象让 spring 来创建的。
    * 默认情况下它调用的是类中的无参构造函数。如果没有无参构造函数则不能创建成功。
  * 属性
    * id：给对象在容器中提供一个唯一标识。用于获取对象。
    * class：指定类的全限定类名。用于反射创建对象。默认情况下调用无参构造函数。
    * scope：指定对象的作用范围。
    * init-method：指定类中的初始化方法名称。
    * destroy-method：指定类中销毁方法名称。



* **实例化 Bean 的3种方式**

  * 使用默认构造函数创建，若此时类中没有默认构造函数，则对象无法创建

    * ```xml
      <bean id="accountService" class="com.bao.service.impl.AccountServiceImpl"></bean>
      ```

  * 使用工厂中的方法创建对象（使用某个类中的方法创建对象，并存入spring容器）

    * ```xml
      <bean id="instanceFactory" class="com.bao.factory.InstanceFactory"></bean>
      <bean id="accountService" factory-bean="instanceFactory" factory-method="getAccountService"></bean>
      ```

  * 使用工厂中的静态方法创建对象（使用某个类中的静态方法创建对象，并存入spring容器）

    * ```xml
      <bean id="accountService" class="com.bao.factory.StaticFactory" factory-method="getAccountService"></bean>
      ```



* **Bean 的作用范围**

  * scope属性取值：
    * singleton：单例（默认值）
    * prototype：多例
    * request：作用于web应用的请求范围
    * session：作用于web应用的会话范围
    * global-session：作用于集群环境的会话范围（全局会话范围），当不是集群环境时，就是session

  * global-session 理解：

    ![全局session.png](https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Spring/Day05/%E5%85%A8%E5%B1%80session.png?raw=true)

* **Bean 的生命周期**

  * 单例对象：scope="singleton"
    * 一个应用只有一个对象的实例。它的作用范围就是整个引用。
    * 生命周期：
      * 对象出生：当应用加载，创建容器时，对象就被创建了。
      * 对象活着：只要容器在，对象一直活着。
      * 对象死亡：当应用卸载，销毁容器时，对象就被销毁了。
  * 多例对象：scope="prototype"
    * 每次访问对象时，都会重新创建对象实例。
    * 生命周期：
      * 对象出生：当使用对象时，创建新的对象实例。
      * 对象活着：只要对象在使用中，就一直活着。
      * 对象死亡：当对象长时间不用时，被 java 的垃圾回收器回收了。

<br>

#### 3.2.3 Spring 中的依赖注入

* **依赖注入的概念**
  * 依赖注入：Dependency Injection。它是 spring 框架核心 Ioc 的具体实现。
  * 我们的程序在编写时，通过控制反转，把对象的创建交给了 spring，但是代码中不可能出现没有依赖的情况。Ioc 解耦只是降低他们的依赖关系，但不会消除。
  * 依赖关系的管理都交给了spring维护，在当前类需要用到其他类的对象，由spring为我们提供，我们只需要在配置文件中说明。这种依赖关系的维护称之为依赖注入



* **注入的数据类型**
  * 基本类型和 String
  * 其他 bean 类型（在配置文件中或者注解配置过的 bean）
  * 复杂类型/集合类型



* **注入的方式**

  * 使用构造函数提供

    * 标签：\<constructor-arg>

      * 属性：
        * type：用于指定要注入数据的数据类型，该数据类型也是构造函数中的某个或某些参数的类型
        * index：用于指定要注入数据的给构造函数中指定索引位置的参数赋值。索引位置从0开始
        * name：用于给构造函数中指定名称的参数赋值
        * value：用于提供基本类型和String类型的数据
        * ref：用于指定其他的bean类型数据。它指的就是在spring的Ioc核心容器中出现过的bean对象

    * 优势：

      * 在获取bean对象时，注入数据时必须的操作，否则对象无法创建成功

    * 弊端：

      * 改变了bean对象的实例化方式，使我们在创建对象时，如果用不到这些数据，也必须提供

    * 实体类

      ```java
      public class AccountServiceImpl implements AccountService {
      
          //如果时经常变化的数据，并不适用于注入的方式
          private String name;
          private Integer age;
          private Date birthday;
      
          public AccountServiceImpl(String name, Integer age, Date birthday){
              this.name = name;
              this.age = age;
              this.birthday = birthday;
          }
      }
      ```

    * 配置文件

      ```xml
      <bean id="accountService" class="com.bao.service.impl.AccountServiceImpl">
              <constructor-arg name="name" value="泰斯特"></constructor-arg>
              <constructor-arg name="age" value="18"></constructor-arg>
              <constructor-arg name="birthday" ref="now"></constructor-arg>
      </bean>
      
      <!--配置一个日期对象-->
      <bean id="now" class="java.util.Date"></bean>
      ```

  

  * 使用 set 方法提供

    * 标签：\<property>
      *  属性：
        * name：用于指定注入时所调用的方法名称
        * value：用于提供基本类型和String类型的数据
        * ref：用于指定其他的bean类型数据。它指的就是在spring的Ioc核心容器中出现过的bean对象
      * 复杂类型和集合类型注入（结构相同，标签可以互换）
        * 用于给List结构集合注入的标签：list，array，set
        * 用于给map结构集合注入的标签：map，properties
    * 优势：
      * 创建对象时没有明确限制，可以直接适用默认构造函数
    * 弊端：
      * 如果某个成员必须有值，则获取对象时有可能set方法没有执行

    * 实体类

      ```java
      public class AccountServiceImpl2 implements AccountService {
      	//基本类型和String
          private String name;
          private Integer age;
          private Date birthday;
          //复杂类型和集合类型
          private String[] myStrs;
          private List<String> myList;
          private Set<String> mySet;
          private Map<String,String> myMap;
          private Properties myProps;
          
          setter(){}...
      }
      ```

    * 配置文件

      ```xml
      <bean id="accountService2" class="com.bao.service.impl.AccountServiceImpl2">
          <property name="name" value="泰斯特"></property>
          <property name="age" value="12"></property>
          <property name="birthday" ref="now"></property>
          <property name="myStrs">
              <array>
                  <value>AAA</value>
                  <value>BBB</value>
              </array>
          </property>
          <property name="myList">
              <list>
                  <value>AAA</value>
                  <value>BBB</value>
              </list>
          </property>
          <property name="mySet">
              <set>
                  <value>AAA</value>
                  <value>BBB</value>
              </set>
          </property>
          <property name="myMap">
              <map>
                  <entry key="testA" value="AAA"></entry>
                  <entry key="testB">
                      <value>BBB</value>
                  </entry>
              </map>
          </property>
          <property name="myProps">
              <props>
                  <prop key="testC">CCC</prop>
              </props>
          </property>
      </bean>
      ```

  

  * 使用注解提供

<br>