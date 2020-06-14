# Maven-day12

[toc]

## 1. Maven 基础回顾

### 1.1 Maven 介绍

* 基本概念：
  * Maven 是一个项目管理工具，它包含了一个项目对象模型 (POM：Project Object Model)，一组标准集合，一个项目生命周期 (Project Lifecycle)，一个依赖管理系统 (Dependency Management System)，和用来运行定义在生命周期阶段 (phase) 中插件 (plugin) 目标 (goal) 的逻辑。

* 优势：
  * 节省磁盘空间
  * 可以一键构建
  * 可以跨平台
  * 应用在大型项目时可以提高开发效率

<br>

### 1.2 Maven 的使用

* **Maven 的常用命令**
  * compile
    * maven 工程的编译命令，作用是将 src/main/java 下的文件编译为 class 文件输出到 target 目录下。
  * test
    * maven 工程的测试命令。mvn test 会执行 src/test/java 下的单元测试类。
  * clean
    * maven 工程的清理命令，执行 clean 会删除 target 目录及内容。
  * package
    * maven 工程的打包命令，对于 java 工程执行 package 打成 jar 包，对于 web 工程打成 war包。
  * install
    * maven 工程的安装命令，执行 install 将 maven 打成 jar 包或 war 包发布到本地仓库。



* **Maven 指令的生命周期**
  * maven 对项目构建过程分为三套相互独立的生命周期，请注意这里说的是“三套”，而且“相互独立”，这三套生命周期分别是：
    * Clean Lifecycle：在进行真正的构建之前进行一些清理工作。
    * Default Lifecycle：构建的核心部分，编译，测试，打包，部署等等。
    * Site Lifecycle：生成项目报告，站点，发布站点。



* **Maven 的概念模型**
  * 项目对象模型 (Project Object Model)
    * 一个 maven 工程都有一个 pom.xml 文件，通过 pom.xml 文件定义项目的坐标、项目依赖、项目信息、插件目标等。
  * 依赖管理系统 (Dependency Management System)
    * 通过 maven 的依赖管理对项目所依赖的 jar 包进行统一管理。
  * 项目生命周期 (Project Lifecycle)：

    * 使用 maven 完成项目的构建，项目构建包括：清理、编译、测试、报告、打包、部署这几个过程，maven 将这些过程规范为一个生命周期。
  * 一组标准集合：
    * maven 将整个项目管理过程定义一组标准，比如：通过 maven 构建工程有标准的目录结构，有标准的生命周期阶段、依赖管理有标准的坐标定义等。
  * 插件(plugin)目标(goal)：
    * maven 管理项目生命周期过程都是基于插件完成的。



* **pom.xml 坐标标签**
  * \<project > ：文件的根节点 .
  * \<modelversion > ： pom.xml 使用的对象模型版本
  * \<groupId > ：项目名称，一般写项目的域名
  * \<artifactId > ：模块名称，子项目名或模块名称
  * \<version > ：产品的版本号
    * snapshot 为快照版本即非正式版本
    * release 为正式发布版本
  * \<packaging > ：打包类型
    * jar：执行 package 会打成 jar 包
    * war：执行 package 会打成 war 包
    * pom ：用于 maven 工程的继承，通常父工程设置为 pom
  * \<name > ：项目的显示名，常用于 Maven 生成的文档。
  * \<description > ：项目描述，常用于 Maven 生成的文档
  * \<dependencies> ：项目依赖构件配置，配置项目依赖构件的坐标
  * \<build> ：项目构建配置，配置编译、运行插件等。

<br>

<br>

## 2. Maven 私服

### 2.1 Maven 仓库

* Maven 仓库分为 3 种：

  * 本地仓库
  * 远程仓库（私服）
  * 中央仓库

* 公司在自己的局域网内搭建自己的远程仓库服务器，称为私服，私服服务器即是公司内部的 maven 远程仓库，每个员工的电脑上安装 maven 软件并且连接私服服务器，员工将自己开发的项目打成 jar 并发布到私服服务器，其它项目组从私服服务器下载所依赖的构件（jar）。

  <img src="https://github.com/IvanBao97/SSM-SpringMVC-Spring-Mybatis/blob/master/SSM_Note_Img/Maven/Day12/sifu.png?raw=true" alt="sifu.png" style="zoom:50%;" />

<br>

### 2.2 搭建私服环境

* **Nexus 入门介绍**

  * Nexus 是 Maven 仓库管理器，通过 nexus 可以搭建 maven 仓库，同时 nexus 还提供强大的仓库管理功能，构件搜索功能等。

* **Nexus 配置文件**

  ```properties
  # Jetty section
  application-port=8081 # nexus 的访问端口配置
  application-host=0.0.0.0 # nexus 主机监听配置(不用修改)
  nexus-webapp=${bundleBasedir}/nexus # nexus 工程目录
  nexus-webapp-context-path=/nexus # nexus 的 web 访问路径
  # Nexus section
  nexus-work=${bundleBasedir}/../sonatype-work/nexus # nexus 仓库目录
  runtime=${bundleBasedir}/nexus/WEB-INF # nexus 运行程序目录
  ```

* **Nexus 仓库类型**
  * hosted
    * 宿主仓库，部署自己的 jar 到这个类型的仓库，包括 releases 和 snapshot 两部分，Releases 公司内部发布版本仓库、 Snapshots 公司内部测试版本仓库
  * proxy
    * 代理仓库，用于代理远程的公共仓库，如 maven 中央仓库，用户连接私服，私服自动去中央仓库下载 jar 包或者插件。
  * group
    * 仓库组，用来合并多个 hosted/proxy 仓库，通常我们配置自己的 maven 连接仓库组。
  * virtual
    * 兼容 Maven1 版本的 jar 或者插件

