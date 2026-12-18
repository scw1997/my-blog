# Java Web（上）


## Maven

Maven是一个**Java项目构建工具**，可以自动管理依赖关系，统一项目结构（规定哪些文件放在哪里），自动化构建，生成文档，生成测试报告等等。


### 安装

1. 下载Maven安装包：https://maven.apache.org/download.cgi    ，选择Binary zip archive中的zip版本
2. （可选）配置本地仓库路径：修改Maven安装目录下的`conf/settings.xml`文件中的`<localRepository>`标签的值为自定义的仓库路径（绝对路径）。
```xml
<localRepository>C:\Program Files\apache-maven-3.9.16\local_lib</localRepository>
```
3. （可选）配置私服仓库路径：修改Maven安装目录下的`conf/settings.xml`文件中的`<mirrors>`标签的配置项。
```xml
<mirrors>
  <mirror>
    <id>alimaven</id>
    <name>Internal Nexus Repository</name>
    <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
    <mirrorOf>central</mirrorOf> <!-- 所有仓库请求都走这里 -->
  </mirror>
</mirrors>
```
4. 配置环境变量： 新建windows系统变量`MAVEN_HOME`，值为Maven安装目录。并且将`%MAVEN_HOME%\bin`添加到PATH环境变量中去。
5. 测试安装成功：在任意目录命令行下执行`mvn -v`命令，如果安装成功，会打印Maven的版本信息。



### 配置文件
`pom.xml`是Maven的配置文件（类似前端项目中的package.json）

```xml [pom.xml]
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <!-- 1. POM 模型版本（固定为 4.0.0） -->
    <modelVersion>4.0.0</modelVersion>

    <!-- 2. 项目坐标（GAV：唯一标识一个项目） -->
    <groupId>com.example</groupId>          <!-- 当前maven项目隶属组织/公司域名倒写（如com.scw） -->
    <artifactId>my-springboot-app</artifactId> <!-- 当前maven项目名称(maven项目的模块名) -->
    <version>1.0.0</version>                <!-- 当前maven项目版本号，没有SNAPSHOT则表示默认稳定版本 -->
    <!-- SNAPSHOT表示开发版本，功能不稳定；RELEASE表示用于发布的版本，功能稳定 -->
    <!--<version>1.0.0-SNAPSHOT</version>-->  
    <!-- 3. 打包方式 -->
    <packaging>jar</packaging>              <!-- jar（默认）、war、pom（多模块） -->

    <!-- 4. 项目基本信息（可选） -->
    <name>My Spring Boot Application</name>
    <description>A demo project for learning Maven</description>
    <url>https://example.com</url>

    <!-- 5. 继承父 POM（Spring Boot 项目常用） -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
        <relativePath/> <!-- 表示父pom的相对路径。<relativePath/>表示默认从 Maven 仓库查找父 POM -->
    </parent>

    <!-- 6. 全局属性定义（用于统一管理版本、编码等） -->
    <properties>
        <java.version>17</java.version>     <!-- 指定 JDK 版本 -->
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <spring-context.version>6.1.20</spring-context.version>
    </properties>

    <!-- 7. 依赖管理（核心！） -->
    <dependencies>
        <!-- Spring Boot Web Starter -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <!-- 注意：因为继承了 spring-boot-starter-parent，所以这里可以省略 version -->
        </dependency>

        <!-- spring-context -->
        <dependency>
            <!--依赖隶属组织/公司域名倒写-->
            <groupId>org.springframework</groupId>
            <!--依赖名称-->
            <artifactId>spring-context</artifactId>
            <!--依赖版本-->
<!--            <version>6.1.20</version>-->
<!--            //引用<property>定义的属性值-->
            <version>${spring-context.version}</version>
            <scope>compile</scope>  <!--编译、测试、运行都需要-->
            <!-- 可选择排除该依赖项下属的某个依赖项-->
            <exclusions>
                <exclusion>
                    <artifactId>spring-aop</artifactId>
                    <groupId>org.springframework</groupId>
                </exclusion>
            </exclusions>
        </dependency>

        <!-- MySQL 数据库驱动 -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <scope>runtime</scope> <!-- 只在运行时需要 -->
        </dependency>

        <!-- 单元测试 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope> <!-- 仅测试时使用 -->
        </dependency>
    </dependencies>

    <!-- 8. 构建配置（插件、资源过滤等） -->
    <build>
        <plugins>
            <!-- Spring Boot Maven 插件：用于打包可执行 JAR -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>

            <!-- 编译插件（通常由父 POM 提供，这里可省略） -->
            <!--
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>17</source>
                    <target>17</target>
                </configuration>
            </plugin>
            -->
        </plugins>
    </build>

</project>
```
:::tip 说明

- 依赖管理的scope属性值： `compile`（默认，编译、测试、运行都有效）， `test`（仅测试时有效（如 JUnit））， `runtime`（测试和运行时有效，编译不需要（如 JDBC 驱动））， `provided`（编译和测试有效，但运行时由容器提供（如 Servlet API））。
- Maven会优先寻找`本地仓库`（仓库路径需要手动指定）中的依赖jar包，如果没有找到，再去`私服仓库`（公司团队搭建的私有仓库，可选的，没有设置路径则直接去中央仓库）寻找。如果私服也没有，再去`中央仓库`（由Maven维护的全球唯一仓库）寻找下载到私服仓库（如有）再下载到本地仓库中。
- Maven全球唯一仓库地址：https://mvnrepository.com/
:::

### 生命周期

Maven 将整个构建流程抽象为三套相互独立的生命周期，每套生命周期由多个有序阶段（Phase）组成。

#### 1. Clean 生命周期

用于清理项目，删除上一次构建生成的文件（如 target/ 目录）。
主要阶段：
- pre-clean：执行清理前需要完成的工作
- `clean`：`删除 target/ 目录（最常用）（终端命令：mvn clean）`
- post-clean：执行清理后需要完成的工作

#### 2. Default 生命周期

这是 Maven 最核心、最常用的生命周期，负责项目的编译、测试、打包、部署等全过程。

| 阶段                     | 作用                                                          |
|------------------------|-------------------------------------------------------------|
| validate               | 验证项目是否正确，所有必要信息是否可用                                         |
| initialize             | 初始化构建状态，例如设置属性或创建目录                                         |
| generate-sources       | 生成编译所需的源代码（如自动生成的代码）                                        |
| process-sources        | 处理源代码（如过滤资源文件）                                              |
| generate-resources     | 生成打包所需的资源文件                                                 |
| process-resources      | 复制并处理资源文件到输出目录                                              |
| `compile`              | `编译主源代码（如 src/main/java）输出class 文件（（终端命令：mvn compile）`      |
| process-classes        | 对编译后的字节码进行后处理（如字节码增强）                                       |
| generate-test-sources  | 生成测试源代码                                                     |
| process-test-sources   | 处理测试源代码                                                     |
| generate-test-resources | 生成测试资源                                                      |
| process-test-resources | 处理测试资源                                                      |
| test-compile           | 编译测试代码（如 src/test/java）                                     |
| `test`                 | `运行单元测试（终端命令：mvn test）`                                     |
| `package`              | `将编译后的代码打包成jar包（终端命令：mvn package）`                          |
| verify                 | 对包进行验证，确保质量达标                                               |
| `install`              | `将包安装到本地 Maven 仓库（通常默认为~/.m2/repository）（终端命令：mvn install）` |
| `deploy`                 | 将包部署到远程仓库（如公司 Nexus私服）                                        


#### 3. Site 生命周期
用于生成项目文档和站点（如 API 文档、报告等）。
主要阶段：
- pre-site
- site：生成项目站点文档
- post-site
- site-deploy：将站点部署到服务器
> 使用较少，除非项目需要自动生成技术文档。

:::warning 注意
- 同一套生命周期内的任意阶段执行时，都会运行前面的阶段。如运行Default生命周期的`compile`阶段，会按顺序先运行`validate`、`initialize`、`generate-sources`、`process-sources`一直到`compile`
- 不同套的生命周期是互相独立的，互不影响的。如运行Default生命周期的`compile`阶段，则不会执行Clean生命周期的任意阶段
:::

### 单元测试

单元测试是测试软件中的最小可测试单元，主要用于测试方法、函数、类等。

#### 测试方法

- 白盒测试：清楚软件内部结构和代码逻辑，用于验证代码逻辑正确性。
- 黑盒测试：不清楚软件内部结构和代码逻辑，只验证软件的功能是否正常。
- 灰盒测试：结合了白盒和黑盒测试，同时验证软件功能和代码逻辑。

软件测试阶段：
```text
单元测试（白盒） > 集成测试（灰盒） > 系统测试（黑盒） > 验收测试（黑盒）
```

#### Junit

JUnit 是 Java 中最广泛使用的单元测试框架，用于对代码中的最小可测试单元（通常是方法）进行自动化验证。

1. 在 Maven 项目中，通常在 pom.xml 中添加如下依赖（以 JUnit 5 为例）：
```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.0</version>
    <scope>test</scope>
</dependency>
```
2. 在maven项目的src/test/java/com/xxx/目录下，编写测试类与测试方法
```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {
    @Test
    void testAdd() {
        Calculator calc = new Calculator();
        //junit提供的断言方法，断言实际结果与预期结果是否相等
        assertEquals(5, calc.add(2, 3));
    }
}
```
| 注解 | 说明 |
|------|------|
| `@Test` | 标记一个测试方法 |
| `@BeforeEach` | 每个测试方法执行前运行（类似 setUp） |
| `@AfterEach` | 每个测试方法执行后运行（类似 tearDown） |
| `@BeforeAll` | 所有测试方法执行前运行一次（静态方法） |
| `@AfterAll` | 所有测试方法执行后运行一次（静态方法） |


:::tip 测试方法要求
- 使用 `@Test` 注解标记；
- 方法必须是 `public void`，且无参数；
- 方法名应具有描述性，如 testAdditionWithPositiveNumbers()。
- 避免在测试中包含业务逻辑
:::

### 多模块架构

Maven 的继承机制是其多模块工程管理的基石，它允许**子模块从父 POM 中“遗传”配置**，从而实现全局统一管控与局部灵活定制的平衡。

子模块可从父POM中继承的元素：

| 元素 | 继承行为 | 典型用途 |
| :--- | :--- | :--- |
| `<properties>` | 完全继承，子模块可覆盖同名属性 | JDK版本、编码、第三方库版本号 |
| `<dependencyManagement>` | 完全继承，子模块按需引用 | 统一锁定依赖版本，子模块无需写version |
| `<pluginManagement>` | 完全继承，子模块按需激活 | 统一插件版本和默认配置 |
| `<dependencies>` | 累积继承（⚠️ 高危） | 全局必需依赖（如日志门面、测试框架） |
| `<build><resources>` | 累积继承 | 资源目录配置 |
| `<repositories>` / `<pluginRepositories>` | 累积继承 | 私有仓库地址 |
| `<distributionManagement>` | 完全继承 | 发布仓库配置 |

以下元素仅对当前 POM 生效，不会传递给子模块：
- `<artifactId>、<name>、<description>、<url>`
- `<packaging>`
- `<prerequisites>`
- `<issueManagement>、<ciManagement>`

多模块架构目录示例：

```text
community/
├── pom.xml               # 父 POM
│
├── community-common/    # 通用模块。基础工具、统一返回、异常(无业务依赖)
│   ├── pom.xml
│   └── src/main/java/com/example/community/common/
│       ├── exception/
│       │   ├── BizException.java
│       │   └── GlobalExceptionHandler.java
│       ├── result/
│       │   ├── R.java
│       │   └── PageResult.java
│       ├── constant/
│       └── util/
|
├── community-article/    # 业务模块（文章相关）
│   ├── pom.xml
│   └── src/main/java/com/example/community/article/
│       ├── controller/ArticleController.java
│       ├── admin/AdminArticleController.java
│       ├── service/
│       ├── mapper/
│       ├── entity/
│       │   ├── Article.java
│       │   └── ArticleContent.java
│       ├── dto/
│       ├── vo/
│       └── enums/ArticleStatus.java
├── community-app-user/     # 用户端启动模块
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/community/
│       │   └── UserApplication.java
│       └── resources/
│           ├── application.yml
│           ├── application-dev.yml
│           └── application-prod.yml

```

:::code-group
```xml [顶层父POM]
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>community</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <!-- 父pom的packaging必须为pom，表示此项目仅包含配置，不包含实际的编译代码 -->
    <packaging>pom</packaging>
    <name>community</name>

    <!-- <modules>提供聚合功能，聚合就是为了“统一构建”   -->
    <!-- 通过在`父 POM 中声明 <modules>`，Maven 获得了项目的完整结构视图，能够自动计算依赖拓扑、并行调度构建任务，并提供统一的操作入口。  -->
    <!-- 此时当你在父 POM 目录下执行 mvn clean install 时，Maven 会启动反应堆（Reactor）执行以下过程：-->
    <!-- 1. 扫描：读取所有 `<module>` 声明，加载各子模块 POM。-->
    <!-- 2. 排序：根据模块间 `<dependencies>` 和 `<parent>` 关系，自动生成有向无环图的拓扑排序。你在 `<modules>` 中写的顺序仅供参考，实际构建顺序由依赖关系决定。-->
    <!-- 3. 执行：按排序结果依次（或并行）执行生命周期阶段。-->
    <!-- 如果没有modules相关配置，Maven将无法自动识别子模块。。开发者必须严格按照模块间依赖的顺序，进入每个模块单独执行 mvn install。一旦顺序错误或漏掉某个模块，后续构建就会因找不到依赖而失败。   -->
    <modules>
        <!-- module值为子模块的相对路径或GAV坐标 -->
        <module>community-common</module>
        <module>community-article</module>
        <module>community-app-user</module>
    </modules>

<!--   配置变量属性，在下方进行引用   -->
    <properties>
        <java.version>17</java.version>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>

        <spring-boot.version>3.2.5</spring-boot.version>
        <mybatis-plus.version>3.5.5</mybatis-plus.version>
        <jjwt.version>0.12.6</jjwt.version>
        <lombok.version>1.18.30</lombok.version>
        <flyway.version>10.10.0</flyway.version>
    </properties>

    <!-- 版本统一管理：子模块声明依赖时无需写版本 -->
    <dependencyManagement>
        <dependencies>
            <!-- Spring Boot BOM -->
            <!-- 注意：这里spring-boot-dependencies代表着spring boot官方的几百种依赖同时被列入管理清单            -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <!-- MyBatis-Plus（Spring Boot 3 专用 starter） -->
            <dependency>
                <groupId>com.baomidou</groupId>
                <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
                <version>${mybatis-plus.version}</version>
            </dependency>

            <!-- JJWT -->
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-api</artifactId>
                <version>${jjwt.version}</version>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-impl</artifactId>
                <version>${jjwt.version}</version>
                <scope>runtime</scope>
            </dependency>
            <dependency>
                <groupId>io.jsonwebtoken</groupId>
                <artifactId>jjwt-jackson</artifactId>
                <version>${jjwt.version}</version>
                <scope>runtime</scope>
            </dependency>

            <!-- Lombok -->
            <dependency>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </dependency>

            <!-- 内部模块：统一在这里管理版本，子模块再依赖下面这些内部模块时无需写 version -->
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>community-common</artifactId>
                <version>${project.version}</version>
            </dependency>
        
            <dependency>
                <groupId>com.example</groupId>
                <artifactId>community-article</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <!-- 子模块共用的插件版本与配置 -->
    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.apache.maven.plugins</groupId>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.13.0</version>
                    <configuration>
                        <source>${java.version}</source>
                        <target>${java.version}</target>
                        <parameters>true</parameters>
                        <annotationProcessorPaths>
                            <path>
                                <groupId>org.projectlombok</groupId>
                                <artifactId>lombok</artifactId>
                                <version>${lombok.version}</version>
                            </path>
                        </annotationProcessorPaths>
                    </configuration>
                </plugin>
                <plugin>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-maven-plugin</artifactId>
                    <version>${spring-boot.version}</version>
                </plugin>
            </plugins>
        </pluginManagement>

        <!-- 所有子模块统一使用 compiler 插件配置 -->
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```
```xml [通用模块 community-common]
<!--community-common-->

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <!-- 设置当前子模块依赖的父模块    -->
    <parent>
        <groupId>com.example</groupId>
        <artifactId>community</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <!--  父模块的 pom.xml 所在路径  -->
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>community-common</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <!-- Web 注解（@RestControllerAdvice 等），会被所有依赖方传递 -->
        <!-- 注意：这是父pom中spring-boot-dependencies中几百个依赖清单里的其中一个依赖，所以无需写版本号       -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!-- DTO 校验注解 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>
```
```xml [业务模块 community-article]
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>community</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>community-article</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <!-- 基础 -->
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>community-common</artifactId>
        </dependency>
        
        <!-- 持久化：实体注解（@TableName/@TableId/@EnumValue）和 BaseMapper -->
        <dependency>
            <groupId>com.baomidou</groupId>
            <artifactId>mybatis-plus-spring-boot3-starter</artifactId>
        </dependency>

        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>
```
```xml [启动模块 community-app-user]
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>community</artifactId>
        <version>1.0.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>community-app-user</artifactId>
    <packaging>jar</packaging>

    <dependencies>

        <dependency>
            <groupId>com.example</groupId>
            <artifactId>community-article</artifactId>
        </dependency>

        <!-- Spring Boot 启动依赖 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 只有启动模块才需要 repackage 成可执行 jar -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```
:::
:::tip 多模块架构最佳实践
- 父POM必须是纯配置（packaging=pom）
- `父POM只用dependencyManagement，子模块按需声明`：父 POM 中直接声明的 `<dependencies>` 会被所有子模块无条件继承。如果父 POM 引入了 spring-boot-starter-web，那么即使是一个纯工具类模块也会被迫携带 Web 相关依赖。这是导致项目臃肿和循环依赖的头号元凶。
- 不要多层深度继承（A>B>C>D...），配置溯源困难，修改风险高。超过两层应考虑BOM或组合模式
- 禁止子模块写version；如需特殊版本，应在父POM新增属性

:::


### 私服

企业内部的公共库、业务模块 API、定制化的第三方补丁等，绝不可能发布到公开的中央仓库。在没有私服的时代，团队只能通过邮件传 JAR 包、手动 install 到本地仓库，导致“在我机器上能跑”成为常态。

私服提供了内部构件的唯一可信发布源。

主流私服产品选型：

| 产品 | 特点 | 适用场景 |
| :--- | :--- | :--- |
| Nexus Repository OSS | 功能全面、社区活跃、支持多格式（Maven/npm/Docker等）、UI友好 | 中大型企业首选，生态最完善 |
| Artifactory OSS | 性能优异、REST API丰富、与CI集成紧密 | DevOps重度用户、多语言混合项目 |
| Apache Archiva | 轻量级、纯Java实现、配置简单 | 小型团队、仅需基础Maven代理 |
| 云厂商托管服务 | 零运维、按量付费、与云资源内网互通 | 云上原生团队、不想自建基础设施 |

#### 配置使用

1. 服务端仓库规划（Nexus 侧）
   私服应至少配置三类仓库，形成分层架构：
   - **Proxy（代理仓库）**：代理 Maven Central、阿里云镜像等外部源。开启缓存、设置过期策略。

   - **Hosted（宿主仓库）**：存储内部构件。通常拆分为 `releases`（正式版，禁止覆盖）和 `snapshots`（快照版，允许覆盖）。

   - **Group（聚合仓库）**：将上述仓库合并为一个统一 URL，供客户端使用。开发者只需配置这一个地址。

2. 客户端配置（maven安装路径下的`conf/settings.xml`）
    ```xml
    <settings>
        <!-- 1. 认证信息：设置访问Nexus中的用户名密码 -->
        <servers>
            <server>
                <id>nexus-releases</id>
                <username>deploy-user</username>
                <password>${env.NEXUS_PASSWORD}</password> <!-- 推荐用环境变量，避免明文 -->
            </server>
            <server>
                <id>nexus-snapshots</id>
                <username>deploy-user</username>
                <password>${env.NEXUS_PASSWORD}</password>
            </server>
        </servers>
    
        <!-- 2. 仓库镜像（默认访问releases仓库）：将所有请求重定向到私服Group仓库 -->
        <mirrors>
            <mirror>
                <id>nexus-public</id>
                <mirrorOf>*</mirrorOf> <!-- 拦截所有仓库请求 -->
                <url>https://xxx.com/repository/nexus-public/</url>
            </mirror>
        </mirrors>
    
        <!-- 3. 设置允许访问snapshots仓库 -->
        <profiles>
            <profile>
                <id>allow-snapshots</id>
                 <activation>
                    <activeByDefault>true</activeByDefault>
                </activation>
                <repositories>
                    <repository>
                        <id>nexus-public</id>
                        <url>https://xxx.com/repository/nexus-public/</url>
                        <releases>
                            <enabled>true</enabled>
                        </releases>
                        <snapshots>
                             <enabled>true</enabled>
                        </snapshots>
                    </repository>
                </repositories>
            </profile>
        </profiles>
    </settings> 
    ```
3. 发布配置（欲上传到私服的maven项目下的`pom.xml`）
    ```xml
    <distributionManagement>
        <!--  release版本的发布地址     -->
      <repository>
        <id>nexus-releases</id> <!-- 必须与settings.xml中server的id一致 -->
        <url>https://nexus.yourcompany.com/repository/maven-releases/</url>
      </repository>
       <!--  snapshot版本的发布地址     -->
      <snapshotRepository>
        <id>nexus-snapshots</id>
        <url>https://nexus.yourcompany.com/repository/maven-snapshots/</url>
      </snapshotRepository>
    </distributionManagement>
    ```
4. 执行 `mvn deploy` 即可将构建产物发布到对应仓库。
### 常见问题

#### 1. 依赖报红报错

原因：网络原因导致依赖中途下载失败或不完整

解决：通过执行名利`del /s *.lastUpdated` 批量递归删除本地缓存，重新下载依赖


## SpringBoot

Spring Boot是基于 Spring 框架的快速开发脚手架。启动时默认端口为`8080`

通过idea创建SpringBoot项目

基本请求处理示例：

:::code-group
```java [内置启动类]
//src/main/java/com/xxx/SpringbootTestApplication.java
package com.scwmaven.springboottest;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SpringbootTestApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringbootTestApplication.class, args);
    }

}

```
```java [自定义的请求处理类]
//src/main/java/com/xxx/HelloController.java
package com.scwmaven.springboottest;

import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController //表示当前类是一个请求处理类
public class HelloController {
    @RequestMapping("/hello") //表示该方法处理url为/hello的请求
    public String hello(String name) {  // 参数name表示请求query参数
        System.out.println("hello world："+name);
        return "hello world："+name;
    }
    @RequestMapping("/request") //表示该方法处理url为/request的请求
    public String request(HttpServletRequest request) {     // 参数request表示请求数据的对象
        //获取请求方式
        String method = request.getMethod();
        //获取请求url
        String url = request.getRequestURL().toString();
        //获取请求参数
        String nameQuery = request.getParameter("name");
        //获取请求协议
        String protocol = request.getProtocol();
        return method + " " + url + " " + nameQuery+protocol;

    }
    @RequestMapping("/response") //表示该方法处理url为/response的请求
    public void response1(HttpServletResponse response) throws IOException {
        //设置响应状态码
        response.setStatus(HttpServletResponse.SC_OK);
        //设置响应头
        response.setHeader("name", "scw");
        //设置响应体
        response.getWriter().write("<h1>hello</h1>");
    }
    @RequestMapping("/response1") //表示该方法处理url为/response1的请求
    //ResponseEntity为SpringBoot内部提供的类型和API,支持链式调用
    public ResponseEntity<String> response1(){
        return ResponseEntity.status(200).header("name","scw").body("<h1>hello1</h1>");
    }
}
//调用启动类的main方法启动SpringBoot项目
//然后浏览器输入对应url调试，如http://localhost:8080/hello?name=scw
```
:::
:::tip 说明
- `@RestController`表示当前类是一个请求处理类，该类中所有方法返回的数据直接作为响应数据返回给调用方（`@ResponseBody`）。如果返回数据为对象，则将`对象转为JSON`数据返回给调用方。
:::

### 三层架构

- **Controller**：控制层。用于接收请求，调用Service处理业务逻辑，并返回响应数据。
- **Service**：业务逻辑层。用于处理业务逻辑，调用Mapper（也叫DAO）层获取数据
- **Mapper**：数据访问层，也叫持久层。用于访问数据库（增删改查），获取数据

示例：根据用户ID获取用户信息

:::code-group
```java [Controller]
//获取用户信息并返回
@RestController
@RequestMapping("/users")
public class UserController {
    // 通过依赖注入获取业务层（Service层）对象实例
    @Autowired
    private UserService userService;

    //表示处理GET请求，url为/users/{id} 
    //同理还有PostMapping，PutMapping，DeleteMapping...
    @GetMapping("/{id}")
    public User getUserById(@PathVariable Long id) {
        // 获取用户信息的具体业务逻辑交给Service曾去处理
        return userService.getUserById(id);
    }
}
```
```java [Service层]
@Service
public class UserService {

    // 注入数据访问层（Mapper层）对象实例
    @Autowired
    private UserMapper userMapper;

    public User getUserById(Long id) {
        // 开始处理业务逻辑
        // 比如：这里可以加入一些业务判断，如果ID小于0则抛出异常等
        if (id <= 0) {
            throw new IllegalArgumentException("用户ID不合法");
        }
        // 数据库的相关操作交给Mapper层
        return userMapper.findById(id);
    }
}
```
```java [Mapper层]
@Mapper // 如果是 MyBatis 框架
public interface UserMapper {
    //具体的 SQL 可以在 XML 中写，或者用注解
    @Select("SELECT * FROM user WHERE id = #{id}")
    User findById(Long id);
}

```
:::

:::tip 技巧
- 异常处理：controller不写try catch，service层失败就抛异常；抛的异常统一在全局异常处理类GlobalExceptionHandler中处理
- 实体类中的数据表字段与接口入参不完全一致的处理示例
    :::code-group
    ```java [定义校验分组]
    // 公共分组：创建和更新都适用的约束
    public interface BaseGroup {}
    
    // 创建分组：继承 BaseGroup，校验时会连带校验 BaseGroup 的约束
    public interface CreateGroup extends BaseGroup {}
    
    // 更新分组：同上
    public interface UpdateGroup extends BaseGroup {}
    ```
    ```java [ 聚合 DTO]
    public class UserSaveDTO {
    
        // ===== 公共字段：创建、更新都必填 =====
        // 如果不写Groups，则它默认属于Default组，Default组的约束不会在其他分组中生效，除非显式指定{BaseGroup.class, Default.class}。所以建议所有注解显式写。
        
        @NotBlank(message = "用户名不能为空", groups = BaseGroup.class)
        @Size(min = 3, max = 20, message = "用户名长度需在 3~20 之间", groups = BaseGroup.class)
        private String username;
    
        @NotBlank(message = "邮箱不能为空", groups = BaseGroup.class)
        @Email(message = "邮箱格式不正确", groups = BaseGroup.class)
        private String email;
    
        // ===== 仅创建必填：更新时密码可选（不传表示不改密码） =====
        @NotBlank(message = "密码不能为空", groups = CreateGroup.class)
        @Size(min = 8, max = 32, message = "密码长度需在 8~32 之间", groups = BaseGroup.class)
        private String password;
    
        // ===== 仅创建需要：邮箱验证码，更新时不存在这个字段 =====
        @NotBlank(message = "邮箱验证码不能为空", groups = CreateGroup.class)
        @Pattern(regexp = "\\d{6}", message = "验证码为 6 位数字", groups = CreateGroup.class)
        private String emailCode;
    
        // ===== 可选字段：创建、更新都可传 =====
        @Size(max = 50, message = "昵称不能超过 50 字", groups = BaseGroup.class)
        private String nickname;
    
        // getters / setters 省略
    }
    ```
    ```java [controller层]
    @RestController
    @RequestMapping("/api/users")
    public class UserController {
    
        @Autowired
        private UserService userService;
    
        // 创建：触发 CreateGroup（连带 BaseGroup）校验
        @PostMapping
        public ApiResponse<Long> create(
        //必须用 @Validated（Spring 的） 而不是 @Valid，@Valid 不支持指定分组
                @Validated(CreateGroup.class) @RequestBody UserSaveDTO dto) {
            Long id = userService.create(dto);
            return ApiResponse.success(id);
        }
    
        // 更新：触发 UpdateGroup（连带 BaseGroup）校验
        @PutMapping("/{id}")
        public ApiResponse<Void> update(
                @PathVariable Long id,
                @Validated(UpdateGroup.class) @RequestBody UserSaveDTO dto) {
            userService.update(id, dto);
            return ApiResponse.success();
        }
    }
    ```
    ```java [service层]
    @Service
    public class UserService {
    
        @Autowired private UserMapper userMapper;
        @Autowired private EmailCodeService emailCodeService;
        @Autowired private PasswordEncoder passwordEncoder;
    
        // ===== 创建 =====
        @Transactional
        public Long create(UserSaveDTO dto) {
            // 1. 校验邮箱验证码（只有创建时才有这个字段）
            emailCodeService.verify(dto.getEmail(), dto.getEmailCode());
    
            // 2. 唯一性校验
            if (userMapper.existsByUsername(dto.getUsername())) {
                throw new BizException("USERNAME_EXISTS", "用户名已存在", 409);
            }
            if (userMapper.existsByEmail(dto.getEmail())) {
                throw new BizException("EMAIL_EXISTS", "邮箱已被注册", 409);
            }
    
            // 3. DTO → Entity，敏感字段由 Service 决定
            User user = new User();
            user.setUsername(dto.getUsername());
            user.setEmail(dto.getEmail());
            user.setPasswordHash(passwordEncoder.encode(dto.getPassword()));
            user.setNickname(dto.getNickname());
            user.setStatus(0);            // 不接受前端传
            user.setRole("USER");         // 不接受前端传
            user.setCreatedAt(LocalDateTime.now());
            userMapper.insert(user);
            return user.getId();
        }
    
        // ===== 更新 =====
        @Transactional
        public void update(Long id, UserSaveDTO dto) {
            // 1. 检查存在
            User existing = userMapper.selectById(id);
            if (existing == null) {
                throw new BizException("USER_NOT_FOUND", "用户不存在", 404);
            }
    
            // 2. 唯一性校验（排除自己）
            if (userMapper.existsByUsernameExcludeId(dto.getUsername(), id)) {
                throw new BizException("USERNAME_EXISTS", "用户名已存在", 409);
            }
            if (userMapper.existsByEmailExcludeId(dto.getEmail(), id)) {
                throw new BizException("EMAIL_EXISTS", "邮箱已被注册", 409);
            }
    
            // 3. 组装更新对象（只更新允许的字段）
            User update = new User();
            update.setId(id);
            update.setUsername(dto.getUsername());
            update.setEmail(dto.getEmail());
            update.setNickname(dto.getNickname());
            update.setUpdatedAt(LocalDateTime.now());
    
            // 4. 密码：只有传了才更新
            if (StringUtils.hasText(dto.getPassword())) {
                update.setPasswordHash(passwordEncoder.encode(dto.getPassword()));
            }
    
            userMapper.updateById(update);
        }
    }
    ```
  :::
### Controller获取请求参数

根据场景不同，共有以下几种方式可供选择

:::code-group
```java [@RequestParam]
//此种方式适合用于获取 GET 请求的 query 参数（?key=value）。
// GET /users?page=1&size=10&keyword=张三
@GetMapping("/users")
public List<User> listUsers(
        @RequestParam(defaultValue = "1") Integer page,
        @RequestParam(defaultValue = "10") Integer size,
        @RequestParam(required = false) String keyword) {
    // 支持默认值、是否必填等配置（不设置则默认为必填，前端请求没传参数会报错）
}

//注意：如果请求的参数名和@RequestParam中接收的形参名一致，则可省略@RequestParam
// GET /users?page=1&size=10&keyword=张三&list=1,2,3
//1,2,3这种参数形式可以用数组或者集合接收（集合接收必须使用@RequestParam，不可省略）
@GetMapping("/users")
public List<User> listUsers(
       Integer page,
        Integer size,
       String keyword,Integer[] list) {
  // 支持默认值、是否必填等配置（不设置则默认为必填，前端请求没传参数会报错）
}

// 如果参数过多，可以将参数封装成一个实体类
public class UserQuery {
  private Integer page =1;
  private Integer size = 10;
  private String keyword;
}

//...
@GetMapping("/users")
public List<User> listUsers(UserQuery query) {}
```
```java [@RequestBody]
// 这种方式适合用于获取 POST 请求的JSON格式 body 参数。
// POST /users  Body: {"name":"张三","age":25}
@PostMapping("/users")
// 注意：此方式要求body的字段名和User的属性名一致
public User createUser(@RequestBody User user ) {
  // user.name = 张三, user.age = 25
}


//通过添加注解@Valid实现对应字段的校验
// 首先需添加依赖：
//  <dependency>
//      <groupId>org.springframework.boot</groupId>
//       <artifactId>spring-boot-starter-validation</artifactId>
// </dependency>
//假如User实体类定义如下：
@Data
public class User {
    //@NotBlank只能用在字符串类型上，校验字段值不为 null 且 trim() 后长度 > 0
    @NotBlank(message = "用户名不能为空")
    @Size(min = 3, max = 20, message = "用户名长度3-20")
    private String username;

    //@NotNull用于任意类型，校验字段值不为 null
    @NotNull(message = "年龄必填")
    @Min(value = 18, message = "必须成年")
    private Integer age;

    @Email(message = "邮箱格式错误")
    private String email;

    //@NotEmpty用于字符串，集合，数组，Map,校验字段值不为 null 且长度 > 0
    @NotEmpty(message = "角色不能为空")
    private List<String> roles;
}
//则在Controller中添加@Valid进行校验，校验失败自动返回 400（可通过定义全局异常捕获类GlobalExceptionHandler来统一响应格式）
public Response  createUser(@RequestBody @Valid User user ) {
    // 走到这里说明所有字段已校验通过
    return Response.success();
}

```
```java [@PathVariable]
//此种方式适合用于获取 RESTful 风格 URL 中 {} 占位符的值。
// GET /users/1001/orders/2024
@GetMapping("/users/{userId}/orders/{orderId}")
public Order getOrder(
        @PathVariable Long userId,
       // 属性名和接收参数名不一样时
       // @PathVariable("orderId") String orderid)
        @PathVariable String orderId) {
    // userId = 1001, orderId = "2024"
}
```
```java [@RequestHeader]
//此种方式适合用于获取请求Header中的数据。

//获取单个header字段
@GetMapping("/test")
public String test(@RequestHeader("Authorization") String auth) {
    return "token: " + auth;
}

//获取多个header字段
@GetMapping("/test")
public String test(
        //@RequestHeader 默认 required = true，Header 不存在会抛 400 Bad Request。设为 false 或用 defaultValue 可避免
        @RequestHeader(value = "X-Trace-Id", required = false) String traceId,
        @RequestHeader(value = "X-Tenant", defaultValue = "default") String tenant) {
    return traceId + " / " + tenant;
}

//一次性获取所有 Header
@GetMapping("/test")
public String test(@RequestHeader HttpHeaders headers) {
    String auth = headers.getFirst("Authorization");
    List<String> accepts = headers.get("Accept");
    return auth + " | " + accepts;
}

//传统 Servlet 方式获取请求头
public String test(HttpServletRequest request) {
    // 单个值
    String auth = request.getHeader("Authorization");

    // 多个值
    Enumeration<String> accepts = request.getHeaders("Accept");

    return auth;
}
```
:::

#### 扩展：控制实体类字段的返回和接收

Spring Boot 默认用 Jackson 做 JSON 序列化，很多场景下例如我们需要控制"某实体类的某些字段不返给前端"，这涉及实体类序列化的控制，有以下几种方式：

:::code-group
```java [@JsonProperty（推荐）]
// @JsonProperty(access = WRITE_ONLY)——"能收不能返"
// @JsonProperty(access = READ_ONLY)——"能返不能收"

//前端 POST 传 password → Jackson 能反序列化到字段（注册/登录正常）。
//后端返回 User → password 不出现在 JSON 里。

public class User {
    private String username;

    @JsonProperty(access = JsonProperty.Access.WRITE_ONLY)
    private String password;   // 反序列化能接收，序列化不输出
}

```
```java [@JsonIgnore]

//@JsonIgnore 对序列化和反序列化都生效。
// 如果你用同一个 User 接收前端传参，前端传的 password 会被静默丢弃，导致"注册/登录收不到密码"。

public class User {
    private String username;

    @JsonIgnore   // 序列化不输出，反序列化也不接收
    private String password;
}
```
```java [@JsonView]
//同一对象，不同接口输出不同字段

public class User {
    public interface PublicView {}                        // 对外
    public interface InternalView extends PublicView {}   // 内部

    private Long id;

    @JsonView(PublicView.class)
    private String username;

    @JsonView(InternalView.class)   // 只有 InternalView 才输出
    private String email;

    @JsonView(InternalView.class)
    private String phone;
}

//Controller指定视图

// 对外接口：只输出 username
@JsonView(User.PublicView.class)
@GetMapping("/users/{id}")
public User getPublic(@PathVariable Long id) { ... }

// 内部接口：输出 username + email + phone
@JsonView(User.InternalView.class)
@GetMapping("/admin/users/{id}")
public User getInternal(@PathVariable Long id) { ... }
```
```java [@JsonInclude(NON_NULL)]
//null 字段不输出

@JsonInclude(JsonInclude.Include.NON_NULL)
public class User {
    private String username;
    private String nickname;   // 为 null 时不输出
}

//也可以全局配置（application.yml）：
spring:
  jackson:
    default-property-inclusion: non_null
```
```java [VO / DTO 分离]
//方式特点：
//白名单安全：新增敏感字段不会"自动泄露"，因为 VO 里压根没有。
// 契约稳定：接口契约由 VO 定义，不随 Entity（表结构）变化。
// 校验/文档清晰：VO 只含该接口需要的字段，Swagger 文档干净。

// Entity：映射数据库，完整保留
public class User {
    private Long id;
    private String username;
    private String passwordHash;
    //默认值只在数据库插入时生效，获取时不生效    
    private Integer status=1;
    private String role;
    private LocalDateTime createdAt;
}

// VO：只含要返给前端的字段
public class UserVO {
    private Long id;
    private String username;
    // 没有 passwordHash、status、role —— 从类型层面就不存在
}

//Controller

@GetMapping("/users/{id}")
public UserVO get(@PathVariable Long id) {
    User user = userService.getById(id);
    return UserConverter.toVO(user);   // Entity → VO
}

//转换器
public class UserConverter {

    public static UserVO toVO(User user) {
        if (user == null) {
            return null;
        }
        UserVO vo = new UserVO();
        vo.setId(user.getId());
        vo.setUsername(user.getUsername());
        vo.setNickname(user.getNickname());
        vo.setCreatedAt(user.getCreatedAt());
        return vo;
    }

    public static List<UserVO> toVOList(List<User> users) {
        if (users == null || users.isEmpty()) {
            return Collections.emptyList();
        }
        return users.stream().map(UserConverter::toVO).collect(Collectors.toList());
    }
}
```
:::

### 控制反转和依赖注入

在传统的 Java 开发中，如果 A 对象需要用到 B 对象，我们通常会在 A 的代码里手动 new B()。这意味**你主动去创建和管理所有对象，对象之间高度耦合**

`控制反转 (IOC)`：将对象的创建权和控制权，从程序员手中“反转”交给 Spring 容器（IoC 容器）来管理。

`依赖注入（DI）`：对象都交给 Spring 容器管理后，当一个对象（比如 Controller）需要用到另一个对象（比如 Service）时，Spring 容器就会自动把 Service 对象“传递”或“注入”给 Controller。


:::code-group
```java [传统方式]
@RestController
public class UserController {
    // 缺点：直接在代码里 new 对象，Controller 和 UserServiceImpl 强绑定
    // 如果想换成另一个 UserService 实现，必须修改这里的源码
    private UserService userService = new UserServiceImpl(); 

    @GetMapping("/user")
    public String getUser() {
        return userService.getUser();
    }
}
```
```java [IOC+DI方式]
// 1. 定义业务接口
public interface UserService {
    String getUser();
}

// 2. 业务实现类：加上 @Service 注解，告诉 Spring 这是一个需要管理的 Bean
@Service
public class UserServiceImpl implements UserService {
    @Override
    public String getUser() {
        return "张三";
    }
}

// 3. 控制层：加上 @RestController 注解，交给 Spring 管理
@RestController
public class UserController {
    // 依赖注入：不再手动 new，而是让 Spring 自动把 UserServiceImpl 的实例注入进来
    private final UserService userService;

    // 构造器注入（Spring 官方最推荐的方式）
    // Spring 4.3+ 版本后，如果类中只有一个构造器，@Autowired 可以省略
    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/user")
    public String getUser() {
        return userService.getUser();
    }
}
```
:::

#### 依赖注入的方式

#### 1. 构造器注入（推荐）

:::code-group
```java [写法1]
@Service
public class OrderService {
    // 使用 final 关键字，保证依赖一旦注入就不可被修改
    private final UserService userService;
    private final PaymentService paymentService;

    // Spring 4.3 之后，如果类中只有一个构造器，@Autowired 可以省略
    //@AutoWired
    //构造函数
    public OrderService(UserService userService, PaymentService paymentService) {
        this.userService = userService;
        this.paymentService = paymentService;
    }
}
```
```java [写法2（推荐）]
@Service
@RequiredArgsConstructor //自动创建必须（带final或@NotNull）的构造函数（来自lombok）
public class OrderService {
    // 使用 final 关键字，保证依赖一旦注入就不可被修改
    private final UserService userService;
    private final PaymentService paymentService;

    //下面不用手动写构造函数了
}
```
:::
优点：

- **保证不可变性和线程和安全依赖**：依赖字段可以用 final 修饰
- **强制依赖明确**：对象在实例化时就必须提供所有必需的依赖
- **防止循环依赖**：如果是构造器注入的循环依赖（A依赖B，B依赖A），Spring 在启动时会直接报错
- **方便单元测试**

#### 2. Setter 注入（适用于可选依赖）

```java
@Service
public class OrderService {
    private EmailService emailService; // 可选依赖

    @Autowired(required = false) // 标注为可选，即使容器里没有这个 Bean 也不会报错
    //setter函数
    public void setEmailService(EmailService emailService) {
        this.emailService = emailService;
    }
}
```
特点：它赋予了依赖在运行时被重新配置或替换的灵活性，但无法保证依赖的不可变性。


#### 3. 字段注入（不推荐）

```java
@Service
public class OrderService {
    @Autowired // 反模式！
    private UserService userService;
}
```

此种方式虽然写起来省事，但是它存在**隐藏了类之间依赖关系（没有构造函数，不清楚依赖哪些类），无法使用 final 修饰和单元测试极其困难**等缺陷。


:::warning 注意
- 声明Bean类的四大注解要想生效必须要被组件扫描注解`@ComponentScan`注解，不过SpringBoot的启动类注解`@SpringBootApplication`已包含了该注解。所以启动类文件不可被移动到其他路径，必须和service，controller，mapper架构属于同一层级。
- `推荐使用@Resource代替@Autowired`，它属于 Java 标准规范，减少了代码与 Spring 框架的强耦合。
- 如果一个接口有多个实现类，Spring 不知道该注入哪一个时会报错。此时可以配合以下注解：

  `@Qualifier("beanName")`：指定具体的 Bean 名称进行精确注入。

  `@Primary`：在某个实现类上标注，将其设为默认首选。

  `@Resource(name=beanName)`：指定具体的 Bean 名称进行精确注入。
  :::
### Spring Bean

`Spring Bean`，SpringBoot中表示交给IOC容器管理的Bean类。

用于声明Spring Bean类的注解分类总结：

#### 1. 组件扫描类
```java
//这些注解的共同点是：标在类上，由 @ComponentScan 扫描到，直接实例化类本身。
//它们都是 @Component 的派生注解（元注解链上都有 @Component），扫描逻辑完全一致

@Component  // 通用组件（可用于Service，Mapper以及非三层架构的类，不可用于Controller层）
public class MyComponent {}

@Controller // Web 层：配合 @RequestMapping 注册处理器
public class UserController {}

@RestController // = @Controller + @ResponseBody，REST 接口
public class UserApiController {}

@Service    // 业务层（Service层）：纯语义标记，无额外技术行为
public class UserService {}

@Repository // 持久层（Mapper层）：启用持久化异常转换
public class UserRepository {}
```

:::warning 注意
- @Mapper 不是 @Component 派生：@ComponentScan 不处理它，必须靠 MyBatis 扫描器。给接口加 @Component 也无效。
:::
#### 2.配置类

- `@Configuration`：告诉 Spring IoC 容器“这个类是一个配置源”，类本身也会被注册为容器中的 Bean（被 Spring 容器实例化并管理）
- `@Bean`：通常和@Configuration配合使用，@Configuration类中被 @Bean 标记的方法返回值会被注册为容器中的 Bean。

:::code-group
```java [示例1：注册数据源]
@Configuration  // 配置类，本身是 Bean，且默认被 CGLIB 代理
public class DataSourceConfig {

    @Bean // 方法返回值注册为 Bean，方法名默认即 Bean 名
    @ConfigurationProperties(prefix = "spring.datasource")
    public DataSource dataSource() {
        // HikariDataSource 是第三方类，无法加 @Component
        return new HikariDataSource();
    }
}
```
```java [示例2：注册 Redis 客户端]
@Configuration
public class RedisConfig {

    @Bean // 方法返回值注册为 Bean，方法名默认即 Bean 名
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        // factory 由 Spring Boot 自动配置提供，这里作为方法参数注入
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template; // 典型场景：注册第三方类
    }
}
```
:::

配置类使用原则：
- 自己的类能用 @Component 扫描就优先用 @Component，别滥用 @Bean。
- 只有第三方类、需要复杂构建逻辑、需要条件化注册时，才用 @Bean。
- 配置类内 @Bean 方法互不调用时，用 @Configuration(proxyBeanMethods = false) 提升启动性能。
- @Bean 方法间调用的单例语义依赖 @Configuration 代理：@Configuration(proxyBeanMethods = false) 或把 @Bean 写在 @Component 类上，方法间调用会 new 出新实例（游离对象），破坏依赖注入一致性。


#### 重点：@Configuration vs @Component

:::code-group
```java [配置类]
//Spring 5.2 起，@Configuration 提供了 proxyBeanMethods 属性，默认为 true：

//@Configuration(proxyBeanMethods = true)  // 默认值true，走 CGLIB 代理；设为false则类似@Component

@Configuration  // 默认 proxyBeanMethods = true
public class OrderConfig {

    @Bean
    public OrderRepository orderRepository() {
        return new JpaOrderRepository();
    }

    @Bean
    public OrderService orderService() {
        // 这里调用的 orderRepository() 会被 CGLIB 拦截，
        // 返回容器中已有的单例，而不是新 new 一个
        return new OrderService(orderRepository());
    }

    // 验证：从容器拿到的和直接调用得到的是同一个实例
    @Bean
    public String demo(OrderRepository repo) {
        boolean same = repo == orderRepository();
        System.out.println("是否同一实例: " + same); // true
        return "ok";
    }
}
```
```java [被配置的类]
// ---- 被配置的类 ----
public class OrderService {
    private final OrderRepository repository;
    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
    public String placeOrder() {
        return "订单已创建，仓库：" + repository.name();
    }
}

public interface OrderRepository {
    String name();
}

public class JpaOrderRepository implements OrderRepository {
    @Override
    public String name() { return "JPA Repository"; }
}
```

:::info 解析
@Configuration 和 @Component 都能让类被容器管理，也都能让类中的 @Bean 方法被注册为 Bean。但 `@Configuration 的类在运行时会被 CGLIB 动态代理增强`，这是两者最本质的区别。

没有代理（@Component）时，配置类中 orderService() 方法里直接调用 orderRepository() 就是一次普通 Java 方法调用，会 new 出一个新的 JpaOrderRepository 实例。这个新实例不会被注册到容器，但它被 OrderService 持有——于是同一类型出现了两个对象：一个是容器管理的单例 Bean（即第一个@Bean方法orderRepository()被spring调用后返回的），另一个是脱离容器的游离实例（第二个@Bean方法中调用 orderRepository()返回的），两者都返回一个新的JpaOrderRepository实例，但 == 为 false，依赖注入拿到的并不是容器里那个，`破坏了“单例 + 依赖注入一致”的语义`。

有了 CGLIB 代理后，orderRepository() 的调用会被 BeanMethodInterceptor 拦截：先检查容器中是否已有该 Bean，有就直接返回容器里那个；没有才真正执行方法并注册。所以 orderService() 内部拿到的，和 demo() 参数注入的 repo，是同一个容器实例，== 为 true，单例语义得以保持。

`推荐用 @Configuration 而非 @Component 来写配置类`
:::



#### 3. 特殊组件类
```java
//这些注解都标注在类上，都靠组件扫描注册

@ControllerAdvice   // 全局异常处理 / 数据绑定 / 模型属性，作用于所有 Controller
public class GlobalExceptionHandler {}

@Aspect             // AOP 切面类（需配合 @EnableAspectJAutoProxy）
public class LoggingAspect {}

@ConfigurationProperties(prefix = "app.mail")  // 属性绑定类（application.yml中定义的属性映射到对应类的字段）
public class MailProperties {}
```

:::warning 注意
 - @ConfigurationProperties 不等于 Bean：它只负责属性绑定，不加 @Component 或不配合 @EnableConfigurationProperties，它不会成为 Bean。
:::

:::info 声明Bean的注解选择总结

|你的类是什么|	用什么注解|
|---|---|
|自己写的普通组件（工具类、处理器）|	@Component|
|Web 控制器|	@Controller / @RestController|
|业务服务|	@Service|
|数据访问实现类|	@Repository|
|全局异常处理 / 全局绑定|	@ControllerAdvice / @RestControllerAdvice|
|AOP 切面|	@Aspect + @Component|
|配置属性绑定类|	@ConfigurationProperties + @Component|
|第三方类要注册为 Bean|	@Configuration + @Bean|
|需要复杂构建逻辑的 Bean|	@Configuration + @Bean|
|条件化注册的 Bean|	@Bean + @ConditionalOnXxx|
|MyBatis 接口|	@Mapper + @MapperScan|
:::


:::tip 补充说明
- Spring中的bean类`默认都是单例`的，并在`项目启动时创建其实例`然后保存在IOC容器中。可通过在配置类中添加`@Scope("prototype")`注解来修改为多例模式。
 
  单例模式的Bean通常是**无状态**的即线程安全的（如Controller，Service层），需要存储状态或信息的Bean（非线程安全）需要使用多例模式。
- 给bean类设置名字，可通过`@Service("userService")或者@Bean("userService")`这样格式。没设置则默认为类名或方法名首字母小写
- 第三方Bean类（可以调用api但无法修改源码比如大多数的maven第三方依赖jar包）默认是无法使用`@Component`注解来交给IOC容器管理的，需要在`启动类`中添加`@Bean`注解
    ```java
    //启动类
    package com.scw;
    
    import org.springframework.boot.SpringApplication;
    import org.springframework.boot.autoconfigure.SpringBootApplication;
    import org.springframework.boot.web.servlet.ServletComponentScan;
    
        @SpringBootApplication
        public class MybatisTestApplication {
    
          public static void main(String[] args) {
            SpringApplication.run(MybatisTestApplication.class, args);
          }
    
          // 方法名默认作为 Bean 的名称
          //Spring 会将该方法的返回值注册为 Bean。
          @Bean
          public DruidDataSource dataSource() {
            DruidDataSource ds = new DruidDataSource();
            ds.setUrl("jdbc:mysql://localhost:3306/test");
            ds.setUsername("root");
            ds.setPassword("123456");
            // 可以灵活调用任意 setter/构造器进行初始化
            return ds;
    
        }
    
    ```
:::





### application 配置文件

`YAML` 和 `Properties` 是 Spring Boot 支持的两种核心配置格式。


:::code-group
```yaml
# 配置文件路径：src/main/resources/application.yml

spring :
  application:
    # 应用名称
    name: scrow-life-backend
  profiles:
    # 激活指定环境的profile，可选值有：dev、test、prod
    active: dev
  jackson:
    # 让controller接口返回的实体类中驼峰命名的字段转为下划线命名格式
    property-naming-strategy: SNAKE_CASE
  mail:
    # 邮箱相关服务配置
    host: smtp.qq.com
    port: 587          # TLS端口，推荐；SSL用465
    username: 1091479495@qq.com
    password: itfoqxdvpsoxfede   # ← 从环境变量注入授权码，不要明文！
    properties:
      mail.smtp.auth: true
      mail.smtp.starttls.enable: true
      mail.smtp.connectiontimeout: 15000
      mail.smtp.timeout: 15000
      mail.smtp.writetimeout: 15000
  data: # Spring Boot 2.x+ 推荐写法
    # redis配置
    redis:
      host: 192.168.100.128
      port: 6379
      password: 1234
      database: 0
  # mysql配置
  datasource:
    url: jdbc:mysql://192.168.100.128:3306/scrow-life-backend
    username: root
    password: 1234

# 邮箱验证码配置
verify-code:
  # 验证码有效期分钟
  expire-minutes: 5
  # 验证码长度
  length: 6


mybatis-plus:
  # 指定 Mapper XML 文件的位置
  mapper-locations: classpath:mapper/**/*.xml

  # 全局配置（定义全局的默认行为）
  global-config:
    db-config:
      # 全局主键策略：AUTO(数据库自增), ASSIGN_ID(雪花算法), INPUT(手动输入)
      id-type: auto
      # 逻辑删除配置（此配置是全局配置，而使用@TableLogic来定义逻辑删除是局部配置）
      # 方便控制mybatis plus查询数据时通过逻辑删除字段来过滤数据（即已经逻辑删除的数据不要查询）
      logic-delete-field: is_delete  # 逻辑删除的字段名
      logic-delete-value: 1        #  逻辑已删除时的值（默认为 1）
      logic-not-delete-value: 0    # 逻辑未删除的值（默认为 0）
      # 更新策略：not_null（默认值）只更新接口传参的非空字段
      update-strategy: not_null

  # 原生 MyBatis 配置
  configuration:
    # 开启驼峰命名自动映射（数据库 user_name 自动映射到实体 userName）
    map-underscore-to-camel-case: true
    # 开发环境打印完整 SQL 日志（生产环境建议关闭，影响性能）
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl


# 开启事务管理的底层日志
logging:
  level:
    org.springframework.jdbc.support.JdbcTransactionManager: debug
```
```properties
# 配置文件路径：src/main/resources/application.properties


# ❌ Properties：前缀重复冗长，阅读时需自行脑补层级
# 场景：嵌套层级
spring.datasource.url=jdbc:mysql://localhost:3306/mydb
spring.datasource.username=root
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5


# 场景：列表/数组配置
# ❌ Properties：索引语法繁琐，增删元素需手动调整序号
app.upload.allowed-extensions[0]=jpg
app.upload.allowed-extensions[1]=png
app.upload.allowed-extensions[2]=pdf
app.upload.max-sizes[0]=10MB
app.upload.max-sizes[1]=50MB
app.upload.max-sizes[2]=100MB
```
:::

:::warning 注意

- 新项目推荐使用`yml（yaml）格式`，yml格式比properties格式更简洁
- 如果同时存在`yml`和`properties`两种格式文件时，`properties`文件优先级更高。如果使用了`命令行参数`，则其优先级最高。
- yml格式中的字段值前面必须添加`空格`，否则会识别报错
- yml格式中的字段值以`0开头`的数值会被识别为八进制值，请修改为字符串类型。

:::

#### 参数配置化

可将一些业务代码中需要**灵活变化的参数**可配置在application.yml文件中，然后通过`@Value`注解获取参数值。

:::code-group
```yml [配置示例]
# aliyun oss对象存储配置
aliyun:
  oss:
  endpoint: oss-cn-beijing.aliyuncs.com
  access-key-id: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  access-key-secret: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```
```java [获取配置参数]
// src/main/java/com/scw/bean/AliyunOSSUtils.java
//工具bean类
public class AliyunOSSUtils {
    @Value("${aliyun.oss.endpoint}")
    private String endpoint;
    @Value("${aliyun.oss.access-key-id}")
    private String accessKeyId;
    @Value("${aliyun.oss.access-key-secret}")
    private String accessKeySecret;
}

```
:::
如果参数配置较多，还可以通过`@ConfigurationProperties`注解统一注入获取参数值。

```java
// src/main/java/com/scw/bean/AliyunOSSUtils.java
//工具bean类
@Data
@Slf4j
@Component
//此注解可直接把对应属性的值注入到当前类中,prefix为配置文件中的属性名
@ConfigurationProperties(prefix = "aliyun.oss")
public class AliyunOSSUtils {
    private String endpoint;
    private String accessKeyId;
    private String accessKeySecret;
}
```

#### 不同环境的配置文件

:::code-group
```yml [公共配置 application.yml]
# application.yml
# 存放所有环境共享的配置，以及一个安全的默认激活环境（通常为 dev）

spring:
  profiles:
    active: dev          # 默认激活 dev，本地启动无需额外参数
  application:
    name: community-app

# 公共配置示例
mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true
```
```yml [开发环境 application-dev.yml]
#  application-dev.yml
server:
  port: 8080
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/community_dev
    username: dev_user
    password: dev_password
  jpa:
    show-sql: true
mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
logging:
  level:
    com.example.community: DEBUG

```
```yml [生产环境 application-prod.yml]
#  application-prod.yml
server:
  port: 8080
spring:
  datasource:
    url: jdbc:mysql://${DB_HOST}:3306/community_prod
    username: ${DB_USER}
    password: ${DB_PASSWORD}    # 从环境变量读取
  jpa:
    show-sql: false             # 生产关闭 SQL 打印
    hibernate:
      ddl-auto: validate        # 禁止自动改表结构
logging:
  level:
    root: INFO                  # 日志级别收敛
    com.example.community: WARN
```
:::

如何配置激活Profile和环境变量：

:::code-group
```bash [场景1：命令行参数]
# 当你把项目打成 jar 包运行时，通过命令行传入：

# 方式1：JVM 系统属性 (-D)配合 Spring参数（--）
# -D后面紧跟变量key，斜杠表示续行符，当前这条命令还没结束。也可去掉写成一行

java -DDB_HOST=localhost -DDB_USER=dev_user \
     -jar app.jar --spring.profiles.active=dev

# 方式2：所有变量都使用Spring参数传入
java -jar app.jar \
  --spring.profiles.active=prod \
  --DB_HOST=prod-db.internal \
  --DB_USER=community_admin

# 方式3：在命令前设置临时环境变量 (Linux/macOS)
DB_HOST=localhost DB_USER=dev_user \
  java -jar app.jar --spring.profiles.active=dev
  
  

```
```yml [场景2：容器化部署（Docker等）]
# 第一种：Docker 运行时直接注入
docker run -d \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DB_HOST=prod-db.internal \
  -e DB_USER=community_admin \
  -e DB_PASSWORD=your_prod_password \
  community-app:latest
  
  
# 第二种：Docker Compose场景下docker-compose.yml
services:
  backend:
    image: community-app:latest
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_HOST=prod-db.internal
      - DB_USER=community_admin
      - DB_PASSWORD=${DB_PASSWORD} # 从宿主机环境或 .env 文件读取或写成具体值
      
# 第三种：K8s场景下kube.yaml
env:
  - name: SPRING_PROFILES_ACTIVE
    value: "prod"
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-secret
        key: password
```
:::
> 使用以上方式激活Profile并应用环境变量后，Spring Boot会自动加载对应的配置文件。例如，激活`dev`环境后，Spring Boot会加载`application-dev.yml`文件中的配置并自动以application.yml为公共基础配置，如有冲突，则以`application-dev.yml`中的配置为准。

:::warning 注意
- **环境变量优先级从高到低**：`命令行参数 (--xxx) ， OS 环境变量 (export / -e) ， JVM 系统属性 (-D) ，配置文件`
- **避免环境变量名冲突**：Spring 将环境变量（如 DB_HOST）映射到 db.host 属性。如果同时存在 -Ddb.host 或 --db.host，后者会覆盖前者。
- **Profile 名称一致性**：环境变量 SPRING_PROFILES_ACTIVE=prod 激活的是 application-prod.yml，必须确保文件名与值完全匹配（包括大小写和连字符）。
- **敏感信息不入库**：如数据库密码、密钥等敏感信息，不要直接写在配置文件中，应该使用环境变量或配置中心进行管理。
:::




### 处理跨域

在 Spring Boot 中处理跨域（CORS）主要有三种方式：

:::code-group
```java [全局配置类]
// 添加一个配置bean类
// 通过实现 WebMvcConfigurer 接口统一配置，自动对所有接口生效

@Configuration
public class CorsConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                //生产环境务必指定具体域名，不要用 *
                //当 allowCredentials(true) 时，allowedOrigins 不能设置为 "*"，否则浏览器会直接拒绝。必须显式列出允许的前端域名。
                // 如果需要动态匹配多个子域名，请使用 allowedOriginPatterns("https://*.your-domain.com") 代替 allowedOrigins。
                .allowedOrigins("https://your-frontend.com", "http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                // 如果前端需要携带 Cookie/Token，必须开启
                .allowCredentials(true)
                // 预检请求缓存时间（秒），减少 OPTIONS 请求次数
                .maxAge(3600);
    }
}

```
```java [CorsFilter 过滤器]
//你的项目中同时存在 JWT 拦截器、安全过滤器等组件时，CORS 配置（上面第一种方案）可能被拦截器“抢先”执行导致失效。
// 此时应使用 CorsFilter，确保跨域头在所有业务逻辑之前写入响应。

@Configuration
public class CorsFilterConfig {

   //Spring Boot 的 FilterRegistrationBean 机制会在应用启动时自动将该过滤器注册到 Servlet 容器中。
   //此后，每一个进入后端的 HTTP 请求都会自动经过这个过滤器
    @Bean
    public FilterRegistrationBean<CorsFilter> corsFilter() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOriginPatterns(List.of("https://*.your-domain.com", "http://localhost:*"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);

        FilterRegistrationBean<CorsFilter> bean = new FilterRegistrationBean<>(new CorsFilter(source));
        // 🔑 设置最高优先级，确保在 JWT/Security 过滤器之前执行
        bean.setOrder(Ordered.HIGHEST_PRECEDENCE);
        return bean;
    }
}
```

```java [@CrossOrigin 注解] 
//仅对特定 Controller 或方法生效，适合只有少数接口需要跨域的场景。

@RestController
@RequestMapping("/api/public")
@CrossOrigin(
        origins = "https://your-frontend.com",
        methods = {RequestMethod.GET, RequestMethod.POST},
        allowCredentials = "true",
        maxAge = 3600
)
public class PublicController {

    @GetMapping("/health")
    public String health() {
        return "OK";
    }
}
```
:::
:::warning 注意
如果后端已配置 CORS，Nginx 层又加了一遍 Access-Control-Allow-Origin，浏览器收到两个同名响应头会直接报错。原则是：CORS 只在网关层或后端二选一配置，不要两边都加。
:::
### 文件上传

:::code-group
```java [基本上传逻辑]
package com.scw.controller;

import com.scw.bean.RequestRes;
import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;

import java.io.File;
import java.io.IOException;

@RestController
@RequestMapping("files")
@Slf4j
public class FileController {
  @PostMapping("/upload")
  //前端必须传递formData类型的请求体
  public RequestRes upload(String name, MultipartFile file) throws IOException {
    log.info("name:{},file:{}",name,file);
    //获取文件名
    String fileName = file.getOriginalFilename();
    //保存文件到指定路径（路径文件夹必须已存在，否则报错）
    //配置UUID生成最终文件名保证唯一
    file.transferTo(new File("C:/upload/"+ UUID.randomUUID()+"-"+fileName));
    return RequestRes.success();
  }
}

```
```yml [设置文件大小限制]
# application.yml
servlet:
  multipart:
      # 最大单个文件大小
      max-file-size: 10MB
      # 最大请求大小
      max-request-size: 100MB

```
:::
### 过滤器 Filter

过滤器是`Servlet`规范中的一种组件，用于拦截请求，在请求处理之前执行。


使用示例：
:::code-group
```java [启动类]
package com.scw;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;

//开启对Servlet组件的扫描
@ServletComponentScan //[!code ++]
@SpringBootApplication
public class MybatisTestApplication {

  public static void main(String[] args) {
    SpringApplication.run(MybatisTestApplication.class, args);
  }

}

```
```java [定义filter bean类]
//src/main/java/com/scw/bean/MyFilter.java
package com.scw.bean;

import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;

import java.io.IOException;

//配置拦截路径，/* 表示拦截所有请求
package com.scw.bean;

import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import java.io.IOException;

//配置拦截路径，/** 表示拦截所有请求
@WebFilter(urlPatterns = "/**")
public class MyFilter implements Filter {
  //初始化，服务器启动时执行
  @Override
  public void init(FilterConfig filterConfig) throws ServletException {
    //调用父接口的默认具体方法
//        Filter.super.init(filterConfig);
    System.out.println("init");
  }

  //每拦截到一次请求就会执行
  @Override
  public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
    System.out.println("doFilter 拦截到了请求");
    HttpServletRequest request = (HttpServletRequest) servletRequest;
    HttpServletResponse response = (HttpServletResponse) servletResponse;
    //获取请求地址
    String reqUrl = request.getRequestURI();
    if(reqUrl.contains("/login")){
      //登录请求则不校验token
      //表示放行，将请求传递给下一个过滤器或者目标资源
      filterChain.doFilter(servletRequest,servletResponse);
      return;
    }
    //获取token
    String token = request.getHeader("token");
    if(token==null || token.isEmpty()){
      //没有token则返回错误信息
      response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
      return;
    }
    //token存在则校验token
    //校验通过则正常返回数据
    //...
    filterChain.doFilter(servletRequest,servletResponse);
  }

  @Override
  public void destroy() {
    //调用父接口的默认具体方法
//        Filter.super.destroy();
    System.out.println("destroy");
  }
}

```
:::

![过滤器链.png](/java_web_filters.png)

:::warning 注意
- 如果`doFilter`方法中执行放行逻辑后还有代码，则该代码依然会在对应请求逻辑执行完之后执行。
- 支持定义`多个过滤器`，多个过滤器按照过滤器的类名的自然顺序执行
:::

### 拦截器 Interceptor

拦截器是`SpringMVC`规范中一种组件，用于拦截请求，在请求处理之前执行（**执行过程机制大体和过滤器一致**）。

使用示例：

:::code-group
```java [定义拦截器bean类]
package com.scw.bean;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.servlet.ModelAndView;

//spring提供的拦截器则加入IOC容器管理
@Component
@Slf4j
//实现HandlerInterceptor接口
public class MyInterceptor implements HandlerInterceptor {

  /**
     * 在请求处理之前进行调用（Controller方法调用之前）
     * 返回值表示是否继续处理请求
     * true：继续处理请求
     * false：中断请求处理
     */
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        String reqUrl = request.getRequestURI();
        String token = request.getHeader("token");
        if(token == null|| token.isEmpty()){
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return false;
        }
        return  true;

    }

    /**
     * 在请求处理之后进行调用，但是在视图被渲染之前（Controller方法调用之后）
     */
    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, org.springframework.web.servlet.ModelAndView modelAndView) throws Exception {
        // TODO Auto-generated method stub
    }



    //视图渲染完毕后执行，最后执行（前后端分离项目则忽略此方法）
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        // TODO Auto-generated method stub
    }
}

```
```java [注册拦截器]
package com.scw.bean;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

//此注解表示配置类
@Configuration
@RequiredArgsConstructor
public class WebConfig implements WebMvcConfigurer {
  //依赖注入
  //注入多个则表示可定义多个拦截器
  private final MyInterceptor myInterceptor;

  @Override
  public void addInterceptors(InterceptorRegistry registry) {
    //注册拦截器并设置拦截/不拦截哪些请求
    //注册多个拦截器可通过order来控制拦截顺序,数字越小顺序越在前。
      
    //excludePathPatterns("/error)`表示 Spring Boot内部错误（如接口请求没找到404或者controller抛出异常）会内部转发到 /error（由 BasicErrorController 处理）  
    registry.addInterceptor(myInterceptor).addPathPatterns("/**").excludePathPatterns("/error,","login").order(0);
    registry.addInterceptor(xxx).addPathPatterns("/**").order(1);
  
  }
}

```
:::



#### 拦截器 vs 过滤器
![过滤器vs 拦截器.png](/java_web_filters_vs_interceptor.png)

| 维度 | 过滤器 (Filter)                                      | 拦截器 (Interceptor)                                          |
| :--- |:--------------------------------------------------|:-----------------------------------------------------------|
| 规范归属 | 属于 Java Servlet 官方规范，由 Web 容器（如 Tomcat）管理生命周期。    | 属于 Spring Framework 框架规范，由 Spring 容器管理生命周期。                |
| 执行时机 | `最早执行。位于请求进入容器后、Servlet/Controller 执行前`。           | `晚于 Filter。位于请求进入 DispatcherServlet 后、Controller 方法执行前后`。   |
| 拦截范围 | `拦截所有进入容器的 HTTP 请求（包括静态资源、JSP、HTML 等）`，粒度较粗。        | 仅拦截被 DispatcherServlet 分发的请求（`通常是 Controller 接口`），不拦截静态资源。 |
| 依赖注入 | 默认`无法直接注入 Spring Bean`，仅能操作原生的 Request/Response 对象。 | `原生支持依赖注入`，可自由获取 Spring 上下文、HandlerMethod 及 ModelAndView。    |
| 异常处理 | 抛出的异常无法被 Spring 全局异常处理器捕获，需手动写入响应。                | 抛出的异常可与 Spring 全局异常处理器无缝集成，`统一返回格式`。                         |

### Spring AOP

Spring AOP 是`Spring`提供的一种`面向切面`的编程方式，允许开发者在代码中插入切面逻辑，如**日志记录、权限验证、事务处理**等。

| 术语               | 说明                                                              |
|:-----------------|:----------------------------------------------------------------|
| 切面 (Aspect)      | 横切关注点的模块化封装，通常是一个被 `@Aspect` 注解的类。                              |
| 连接点 (Join Point) | 程序执行过程中可被拦截的点（`通常为你需要拦截的那些方法`）。Spring AOP 仅支持方法级别的连接点。          |
| 切入点 (Pointcut)   | 定义哪些连接点需要被拦截的表达式（如 `execution(* com.example.service.*.*(..))`）。 |
| 通知 (Advice)      | 在切入点匹配的方法执行前后要执行的逻辑，分为**前置、后置、返回、异常和环绕**五种类型。                   |
| 目标对象 (Target)    | 通常为你需要拦截的那些方法所属的对象。Spring 默认采用运行时动态代理。                          |

其中，通知类型分为以下几种

| 通知类型 | 注解 | 执行时机  | 能否获取返回值/异常    | 典型应用场景 |
| :--- | :--- | :--- |:--------------| :--- |
| 前置通知 | `@Before` | 目标方法执行之前 | ❌ 均不能         | 参数校验、权限检查、日志记录入参 |
| 后置通知 | `@After` | 目标方法执行之后（无论正常返回还是抛异常） | ❌ 均不能         | 资源清理、ThreadLocal 移除、关闭连接 |
| 返回通知 | `@AfterReturning` | 目标方法正常返回后 | ✅ 可获取并修改返回值   | 结果脱敏、响应格式化、缓存写入 |
| 异常通知 | `@AfterThrowing` | 目标方法抛出异常后 | ✅ 可获取异常对象     | 统一异常日志、告警通知、异常转换 |
| 环绕通知 | `@Around` | 包裹目标方法，手动控制执行前后逻辑 | ✅ 均可获取和处理     | 性能监控、事务管理、缓存命中直接返回、重试机制 |

> @Around通知需要手动调用`ProceedingJoinPoint.proceed()`方法来让原始方法执行，其他通知则不需要考虑。


示例：记录service下方法的运行时长

:::code-group

```java [定义aop切面类]
//src/main/java/com/scw/bean/RecordTimeAop.java
package com.scw.bean;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.*;
import org.springframework.stereotype.Component;

@Slf4j
@Aspect
@Component
public class RecordTimeAop {

  //使用@PointCut将重复的切入表达式提取出来
  
  //拦截service下的所有方法
  @Pointcut("execution(* com.scw.service.*.*(..))")
  public void pc(){}

  //拦截所有带 @LogExecutionTime 注解的方法
  @Pointcut("@annotation(com.example.annotation.LogExecutionTime)")
  public void logPointcut() {}

  //监听service下的所有方法
  //使用提取的公共PointCut
  @Around("pc()")
  public Object recordTime(ProceedingJoinPoint pjp) throws Throwable{
    //获取原始方法的对象
    Object target = pjp.getTarget();
    //获取原始方法的所属类名
    String className = target.getClass().getName();
    //获取原始方法名
    String methodName = pjp.getSignature().getName();
    //获取原始方法的参数
    Object[] args = pjp.getArgs();


    //记录方法执行的开始时间
    long start = System.currentTimeMillis();
    log.info("记录方法执行时间");

    //执行原始方法
    Object result = pjp.proceed();

    //记录方法执行的结束时间
    long end = System.currentTimeMillis();
    log.info("方法执行耗时：{}ms",end-start);

    return result;
  }

  @Before("pc()")
  public void before(JoinPoint joinPoint){
    log.info("原始方法执行前");
    //获取原始方法的对象
    Object target = joinPoint.getTarget();
    //获取原始方法的所属类名
    String className = target.getClass().getName();
    //获取原始方法名
    String methodName = joinPoint.getSignature().getName();
    //获取原始方法的参数
    Object[] args = joinPoint.getArgs();


  }

  @Around("logPointcut()")
  public void after(){
    log.info("原始方法执行后执行（无论是否出现异常）");
  }

  @AfterReturning("execution(* com.scw.service.*.*(..))")
  public void afterReturning(){
    log.info("原始方法执行后执行（出现异常则不执行）");
  }

  @AfterThrowing("execution(* com.scw.service.*.*(..))")
  public void afterThrowing(){
    log.info("原始方法执行后出现异常时执行");
  }
}


```
```java [@LogExecutionTime自定义注解]
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogExecutionTime {
    String value() default "";
}
```
```xml [添加aop依赖]
<!--pom.xml-->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```
:::

:::warning 注意
- 当定义了多个切面时，如果是目标方法前执行的通知方法，则切面类字母排名靠前的先执行；如果是目标方法后执行的通知方法，则切面类字母排名靠后的先执行。

  可通过在切面类上添加`@Order(n)`注解来指定执行顺序。如果是目标方法前执行的通知方法，则n小的先执行；如果是目标方法后执行的通知方法，则n大的先执行。
- 切入点表达式中`*`表示单个独立的任意字符，`..`表示多个连续的任意字符
:::

  
### 事务

Spring 会在`Service层`方法入口（使用`@Transactional`）开启事务，正常返回时 commit，抛出指定异常时 rollback。开发者无需关心 SqlSession 的获取与释放。

基本用法
:::code-group
```java [添加@Transactional注解]
@Service
public class TransferService {

    @Autowired
    private AccountMapper accountMapper;

    // @Transactional在方法运行之前开启事务，方法运行结束之后根据执行情况 commit 或 rollback    
    // rollbackFor（可选）表示定义哪些异常触发rollback回滚，这里设置所有异常都触发rollback
    @Transactional(rollbackFor = Exception.class)
    public void transfer(Long fromId, Long toId, BigDecimal amount) {
        //减去转账人余额        
        accountMapper.decreaseBalance(fromId, amount);
        
        // 模拟业务校验
        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("转账金额必须大于0");
        }
        //增加收款人余额
        accountMapper.increaseBalance(toId, amount);
    }
}

```
```yml [开启事务日志]
# application.yml

# 开启事务管理的底层日志
logging:
    level:
        org.springframework.jdbc.support.JdbcTransactionManager: debug
```
:::

#### 事务传播

Spring 事务传播行为（Propagation Behavior）解决的核心问题是：**当一个事务方法B被另一个事务方法A调用时，事务方法B应该如何进行事务管理**？

Spring 在 TransactionDefinition 接口中定义了 7 种传播行为，分为三大类：

1. 支持当前事务类

| 传播行为          | 含义                                                        | 典型场景 |
|:--------------|:----------------------------------------------------------| :--- |
| `REQUIRED (默认)` | `如果当前方法的调用者存在事务，则加入其事务（调用者(A)事务发生回滚则当前方法(B)也回滚）；否则新建一个事务` | `绝大多数业务 Service 方法` |
| SUPPORTS      | 如果当前存在事务，则加入；否则以非事务方式运行                                   | 只读查询、日志记录等不强制要求事务的操作 |
| MANDATORY     | 如果当前存在事务，则加入；否则抛出异常                                       | 该方法必须运行在事务中，不允许独立调用 |

2. 不支持当前事务类

| 传播行为 | 含义                                                          | 典型场景 |
| :--- |:------------------------------------------------------------| :--- |
| `REQUIRES_NEW` | `无论当前方法的调用者是否存在事务，始终创建一个全新的独立事务（即调用者(A)的事务发生回滚则不影响当前方法(B)）` | `审计日志、消息发送记录（主事务回滚不影响它）` |
| NOT_SUPPORTED | 挂起当前事务，以非事务方式执行                                             | 耗时长的非关键操作，避免长时间占用事务连接 |
| NEVER | 以非事务方式执行，如果当前存在事务则抛出异常                                      | 明确禁止在事务中调用的操作 |

3. 嵌套事务类

| 传播行为 | 含义 | 典型场景 |
| :--- | :--- | :--- |
| NESTED | 如果当前存在事务，则在嵌套事务内执行（Savepoint）；否则等同于 REQUIRED | 批量处理中单条失败不影响整体，但整体回滚时嵌套也回滚 |


示例：财务转账操作，要求无论是否成功，都记录转账日志
```java
@Service
public class TransferService {

    @Autowired private AuditLogService auditLogService;

    @Transactional(rollbackFor = Exception.class)
    public void transfer(Long from, Long to, BigDecimal amount) {

        // 创建审计日志（审计日志类中事务使用了REQUIRES_NEW）
        auditLogService.recordTransferAttempt(from, to, amount);
        
        // 减去转账人余额
        accountMapper.decreaseBalance(from, amount);
        // 增加收款人余额
        accountMapper.increaseBalance(to, amount);
        //发生异常
        if (someBusinessCheck()) {
            throw new BusinessException("校验失败"); 
            // ← 主事务回滚，但审计日志已持久化（因为审计日志是独立事务）
        }
 
    }
}

//审计日志类
@Service
public class AuditLogService {
    //REQUIRES_NEW表示审计日志独立提交，不受主事务回滚影响
    @Transactional(propagation = Propagation.REQUIRES_NEW, rollbackFor = Exception.class)
    public void recordTransferAttempt(Long from, Long to, BigDecimal amount) {
        auditLogMapper.insert(new AuditLog("TRANSFER_ATTEMPT", from, to, amount));
    }
}
```

:::warning 注意实现
- @Transactional可用于Service层的`方法，类（表示此类所有方法都要开启事务），接口（表示实现此接口的所有类的方法都要开启事务）`
- 默认情况下，@Transactional`只会在出现运行时异常（RuntimeException）时回滚事务`，但可以通过设置属性`rollbackFor`来指定哪些异常触发回滚。
:::

### 全局异常处理

Spring Boot的接口发生异常时会有内置返回报错格式，但希望可以跟接口成功时的返回格式一致，便于统一风格。

在 Spring Boot 中，全局异常处理器的核心机制是 `@ControllerAdvice + @ExceptionHandler`。它基于 AOP 思想，将散落在各个 Controller 中的 try-catch 逻辑抽离到统一位置，实现异常处理与业务代码的彻底解耦。

```java
package com.scw.controller;


import com.scw.bean.RequestRes;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.MissingServletRequestParameterException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import java.util.stream.Collectors;
//全局异常处理的类文件可以放在bean类文件夹下
//此注解表示定义全局异常处理类，并自动序列化返回值
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {
  // 参数校验异常（@Valid / @Validated）
  @ExceptionHandler(MethodArgumentNotValidException.class)
  @ResponseStatus(HttpStatus.BAD_REQUEST)
  public RequestRes handleValidation(MethodArgumentNotValidException e) {
    String msg = e.getBindingResult().getFieldErrors().stream()
            .map(f -> f.getField() + ": " + f.getDefaultMessage())
            .collect(Collectors.joining("; "));
    return RequestRes.error(msg,400);
  }

  // ✅ 缺失请求参数
  @ExceptionHandler(MissingServletRequestParameterException.class)
  @ResponseStatus(HttpStatus.BAD_REQUEST)
  public RequestRes handleMissingParam(MissingServletRequestParameterException e) {
    return RequestRes.error("缺少必要参数: " + e.getParameterName(),400 );
  }

  // ✅ 兜底异常（最低优先级）
  @ExceptionHandler(Exception.class)
  @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
  public RequestRes handleUnknown(Exception e) {
    log.error("未预期异常", e);  // ⚠️ 完整堆栈只在这里打印
    return RequestRes.error("系统繁忙，请稍后重试",500);
  }
}
```

### 日志

#### Java内置日志系统（JUL）

日志信息级别从高到低为：**SEVERE > WARNING > INFO > CONFIG > FINE > FINER > FINEST**

:::code-group
```java [基本使用]

import java.util.logging.Logger;
import java.util.logging.Level;

public class Main {
    //创建一个日志记录器，命名可选择类名或包名
    private static final Logger logger = Logger.getLogger(Main.class.getName());//或com.xx.xxx

    public  static void main(String[] args) {
        logger.log(Level.SEVERE,"Starting operation...");
        try {
            // some logic
        } catch (Exception e) {
            //默认情况下，日志输出级别为INFO。所以SEVERE,WARNING，INFO才会输出信息，其他不会输出
            logger.warning("Operation failed");
            logger.severe("Operation failed");
            logger.info("Operation failed");
        }
    }
}
```
```java [调整日志级别]
import java.util.logging.*;

public class Main {
    public static void main(String[] args) {
        Logger logger = Logger.getLogger(Main.class.getName());

        // 获取控制台处理器（ConsoleHandler）
        ConsoleHandler handler = new ConsoleHandler();
        handler.setLevel(Level.FINE); // 设置处理器级别为 FINE

        // 设置 Logger 的级别
        logger.setLevel(Level.FINE);

        // 移除默认的 handler
        logger.setUseParentHandlers(false);
        logger.addHandler(handler);

        // 测试日志
        logger.info("INFO 日志");
        logger.fine("FINE 日志");     // 现在FINE级别消息也会打印了！
        logger.finer("FINER 日志");
    }
}
```
:::

:::tip 技巧
- 修改日志级别时，必须同时设置 Logger 和 Handler 的级别才能生效。
- 开发阶段可设置日志级别为`FINE`(替换System.out.print)，便于调试。生产环境则设置为`INFO` 或 `WARNING`。
  :::

#### SLF4J + Logback(主流推荐)

SLF4J + Logback 是 Java 生态中事实上的日志标准组合。理解它们的关系是正确使用的前提：

`SLF4J`：日志门面（Facade），只定义 API，不实现任何日志功能。

`Logback`：日志实现（Implementation），由 SLF4J 作者亲自开发，天生无缝对接。

日志级别从低到高：**TRACE < DEBUG < INFO < WARN < ERROR < FATAL**

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class UserService {
  //声明 Logger
  // 推荐：使用当前类作为 logger 名称
  private static final Logger log = LoggerFactory.getLogger(UserService.class);
  //Lombok 用户可直接用 @Slf4j 注解替代上面这行代码
  
  //日志级别与输出
  //用{}表示占位符
  log.trace("方法入参: userId={}", userId);      // 最细粒度调试，使用较少
  log.debug("查询结果: {}", result);             // 开发调试
  log.info("用户创建成功: userId={}", userId);   // 关键业务流程
  log.warn("缓存未命中, 降级查库: key={}", key); // 潜在问题
  log.error("订单支付失败: orderId={}", orderId, e); // 异常+堆栈
}
```
:::warning 注意
- 核心原则：代码中永远只依赖 SLF4J API，绝不直接引用 Logback 类。这样未来切换实现（如换到 Log4j2）时，业务代码零修改。
- Spring Boot Starter Web 已内置 spring-boot-starter-logging（包含 SLF4J + Logback），无需额外添加
  :::

#### logback配置文件

Spring Boot 推荐使用`logback-spring.xml`（而非 logback.xml），以支持 `<springProfile>` 等扩展标签

配置模板示例（以Spring Boot项目为例）

```xml
<!--src/main/resources/logback-spring.xml-->
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <!-- 引用 Spring Boot 默认配置（包含 CONSOLE_LOG_PATTERN 等变量） -->
  <include resource="org/springframework/boot/logging/logback/defaults.xml"/>

  <property name="LOG_PATH" value="./logs"/>
  <property name="APP_NAME" value="my-service"/>

  <!-- 设置日志通过控制台输出（开发环境） -->
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <!--设置日志输出的格式：%d表示时间，%thread表示线程名，%-5level表示日志级别（使用5位宽度），%logger{36}表示日志记录器的名称（最多显示36位，超过则自动简化），%msg表示日志消息，%n表示换行符 -->         -->
      <pattern> %d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
      <!--            <pattern>${CONSOLE_LOG_PATTERN}</pattern>-->
    </encoder>
  </appender>

  <!-- 设置日志通过文件输出 + 滚动策略 -->
  <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>${LOG_PATH}/${APP_NAME}.log</file>
    <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
      <!-- 设置日志文件名格式，%d{yyyy-MM-dd}表示按天滚动，%i表示日志文件编号 -->
      <fileNamePattern>${LOG_PATH}/${APP_NAME}.%d{yyyy-MM-dd}.%i.gz</fileNamePattern>
      <maxFileSize>100MB</maxFileSize>      <!-- 单文件上限，超过则滚动到新文件 -->
      <maxHistory>30</maxHistory>           <!-- 保留天数 -->
      <totalSizeCap>10GB</totalSizeCap>     <!-- 总大小上限 -->
    </rollingPolicy>
    <encoder>
      <pattern>${FILE_LOG_PATTERN}</pattern>
    </encoder>
  </appender>

  <!-- 异步写入（生产必配，避免IO阻塞业务线程） -->
  <appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
    <queueSize>1024</queueSize>
    <discardingThreshold>0</discardingThreshold> <!-- 队列满时不丢弃 -->
    <neverBlock>true</neverBlock>                <!-- 永不阻塞调用线程 -->
    <appender-ref ref="FILE"/>
  </appender>

  <!-- 按环境区分日志配置 -->
  <!--  开发环境-->
  <springProfile name="dev">
    <!--  设置日志级别（大于等于此级别的日志才会被输出）    -->
    <root level="INFO">
      <appender-ref ref="STDOUT"/>
    </root>
  </springProfile>
  <!--  生产环境-->
  <springProfile name="prod">
    <!--  设置日志级别（大于等于此级别的日志才会被输出）    -->
    <root level="INFO">
      <!-- 引用上面的通过异步写入输出的配置         -->
      <appender-ref ref="ASYNC_FILE"/>
    </root>
    <!-- 降低框架噪音 -->
    <logger name="org.springframework" level="WARN"/>
    <logger name="com.zaxxer.hikari" level="WARN"/>
  </springProfile>
</configuration>
```
配置日志模板后还需`激活profile环境`来触发配置中`<springProfile>`标签所对应环境的配置，共有三种激活方式：
:::code-group
```yaml [1.application.yml（开发环境）]
# 用于配置开发环境默认值
# src/main/resources/application.yml
spring :
  profiles:
    active: dev
```
```bash [2.命令行参数（生产环境）]
# 在启动命令中指定，优先级最高，无需修改任何配置文件或代码。

# 方式一：--spring.profiles.active
java -jar my-service.jar --spring.profiles.active=prod

# 方式二：-D JVM 系统属性
java -Dspring.profiles.active=prod -jar my-service.jar

# 同时激活多个 Profile（逗号分隔）
java -jar my-service.jar --spring.profiles.active=prod,monitoring
```
```bash [3.环境变量（容器化部署）]
# Linux/Mac 环境变量（注意：点号替换为下划线并大写）
export SPRING_PROFILES_ACTIVE=prod
java -jar my-service.jar

# Docker
docker run -e SPRING_PROFILES_ACTIVE=prod my-service:latest

# K8s Deployment
env:
  - name: SPRING_PROFILES_ACTIVE
    value: "prod"
```
:::
:::warning 日志使用注意
- **禁止字符串拼接（应使用占位符代替）**，如：`log.info("用户创建成功: userId={}", userId);`）：使用了字符串则无论当前日志级别是否开启都会执行字符串拼接，导致性能下降
- **异常日志不要使用toString()**：此举会丢失堆栈信息，并且 异常对象必须作为最后一个独立参数（如：`log.error("订单支付失败: orderId={}", orderId, e);`）
- **生产环境必须用 `AsyncAppender`**
  :::

### Swagger

在SpringBoot中使用Swagger方便生成和管理 API 文档

:::code-group
```xml [1.添加依赖]
<!--pom.xml-->
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.2.0</version> <!-- 请使用最新版本 -->
</dependency>
```
```java [2.controller中使用]
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.tags.Tag;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/users")
//使用注解来丰富 API 文档的描述信息
@Tag(name = "用户管理", description = "用户的增删改查接口") // 接口分组
public class UserController {

    @GetMapping("/{id}")
    @Operation(summary = "获取用户详情", description = "根据用户ID查询详细信息") // 接口描述
    public User getUser(
            @Parameter(description = "用户ID") @PathVariable Long id) { // 参数描述
        // 业务逻辑...
        return new User();
    }
}
```

启动项目后，访问 `localhost:8080/swagger-ui.html`或类似路径，即可看到自动生成的交互式 API 文档。

:::

### ThreadLocal

在 Spring 框架中，ThreadLocal是线程的局部变量，而是`为每个使用它的线程提供独立、隔离的专属变量副本`，具有线程隔离性。

主要用于在同一个线程/请求中，进行数据共享。


#### 场景1：Web 请求链路中的用户上下文传递

问题：在一个 HTTP 请求中，Controller、Service、Mapper 等多个层级都需要用到当前登录用户的 ID。如果通过方法参数层层传递，代码会非常臃肿且耦合度高。

解决：利用 ThreadLocal 作为“全局变量”，在同一线程内任意位置直接获取。

```java
// 1. 封装一个专门管理上下文的 Holder工具 类
public class UserContextHolder {
    // 声明为 static final，避免重复创建
    private static final ThreadLocal<LoginUser> USER_HOLDER = new ThreadLocal<>();

    public static void setUser(LoginUser user) { USER_HOLDER.set(user); }
    public static LoginUser getUser() { return USER_HOLDER.get(); }
    
    // ⚠️ 核心防线：用完必须清理
    public static void clear() { USER_HOLDER.remove(); } 
}

// 2. 在拦截器类中统一设置和清理（结合你之前了解的 Interceptor）
public class AuthInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, ...) {
        // 解析 Token，将用户信息存入 ThreadLocal
        LoginUser user = tokenService.parseToken(request.getHeader("Authorization"));
        UserContextHolder.setUser(user); 
        return true;
    }

    @Override
    public void afterCompletion(...) {
        // 请求处理完毕后，强制清理，防止线程池复用导致的数据串用或内存泄漏
        UserContextHolder.clear(); 
    }
}

// 3. 业务层直接使用，无需传参
@Service
public class OrderService {
    public void createOrder(OrderRequest req) {
        // 直接从 ThreadLocal 拿到当前用户
        LoginUser currentUser = UserContextHolder.getUser(); 
        System.out.println("下单用户: " + currentUser.getUsername());
    }
}
```

#### 场景2：支撑声明式事务管理（保证连接一致性）

问题：Spring 的 @Transactional 注解是如何做到让同一个事务内的多条 SQL 使用同一个数据库连接的？

解决：Spring 内部大量使用了 TransactionSynchronizationManager，其底层就是基于 ThreadLocal。

```java
// 模拟 Spring 事务管理的简化流程
//效果：无论你在 Service 层调用多少次 Mapper，只要还在同一个事务方法内，拿到的都是 beginTransaction 时绑定的那个唯一连接。
public class TransactionManager {
    // Spring 内部真实存在的一个 ThreadLocal Map，用于绑定资源
    private static final ThreadLocal<Map<Object, Object>> resources = new ThreadLocal<>();

    // 开启事务时：从连接池获取连接，并绑定到当前线程
    public static void beginTransaction(DataSource ds) {
        Connection conn = ds.getConnection();
        Map<Object, Object> map = resources.get();
        if (map == null) { map = new HashMap<>(); resources.set(map); }
        
        map.put(ds, conn); // 将连接缓存起来
    }

    // 执行 Mapper 操作时：优先从 ThreadLocal 获取连接，而不是重新去连接池拿
    public static Connection getConnection(DataSource ds) {
        Map<Object, Object> map = resources.get();
        return (Connection) map.get(ds); 
    }

    // 事务提交/回滚后：释放连接并清理 ThreadLocal
    public static void commitOrRollback() {
        // ... 提交或回滚逻辑 ...
        resources.remove(); // ⚠️ 事务结束，必须清理！
    }
}

```

#### 场景3：解决非线程安全工具类的并发问题
问题：SimpleDateFormat 不是线程安全的。如果在多线程下共用一个实例会导致日期解析错乱；但如果每次格式化都 new SimpleDateFormat()，又会带来巨大的对象创建开销。

解决方案：使用 ThreadLocal 为每个线程分配独立的格式化实例。
```java
public class DateUtils {
    // 每个线程独享一个 SimpleDateFormat 实例
    private static final ThreadLocal<SimpleDateFormat> SDF_HOLDER = 
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));

    public static String format(Date date) {
        try {
            // 获取当前线程专属的实例，绝对线程安全
            return SDF_HOLDER.get().format(date);
        } finally {
            // 最佳实践：用完即清
            SDF_HOLDER.remove(); 
        }
    }
}
```
>注：JDK8+ 环境下推荐使用原生线程安全的 DateTimeFormatter，但此场景非常适合用来理解 ThreadLocal 隔离变量的思想

:::warning ThreadLocal使用注意
- `必须显式调用 remove()`：用完即清是唯一可靠的防线。强烈建议配合 try-finally 结构块使用，确保无论业务逻辑是否抛出异常，都能执行清理操作：
- `声明为 static final`：避免在方法内部反复创建 ThreadLocal 实例，延长其生命周期，减少哈希冲突。
- `警惕异步任务丢失上下文`：如果你在 Controller 里设置了 UserContext，然后**调用了 @Async 异步方法或提交了线程池任务，子线程是无法获取父线程的 ThreadLocal 数据的**。遇到这种跨线程场景，需要使用阿里开源的 TransmittableThreadLocal (TTL) 来替代。
:::

### 起步依赖原理

#### 1. 依赖聚合

Starter 本质上是一个“功能导向”的依赖包。**它将某个特定功能模块所需的所有相关依赖（包括 Spring 核心库、第三方工具类以及默认配置）打包在一起**。

例如，当你需要构建 Web 应用时，无需手动引入 spring-webmvc、嵌入式 Tomcat、Jackson（JSON处理）等多个依赖并确保它们兼容，只需引入一个 spring-boot-starter-web，即可获得该功能模块的完整支持，实现开箱即用。


#### 2. 统一版本管理机制

在使用 Starter 时，开发者通常会继承 `spring-boot-starter-parent`。这个父项目并不直接提供代码，而是引入了底层的 spring-boot-dependencies。

在这个底层文件中，通过 `<properties>` 标签对项目中常用的技术框架（如 Tomcat、ActiveMQ、AspectJ 等）进行了`严格的版本号统一管理`。这意味着当你在项目中引入由 Spring Boot 管理的 Starter 或依赖时，不需要再手动指定版本号，从根本上避免了 JAR 包之间的版本冲突。

### 自动配置原理

自动配置：Spring Boot项目启动时，一些配置类，Bean对象就**自动存入了IOC容器管理中**，不需要我们手动声明，简化了开发，省去繁琐配置。


#### 自动配置常见实现方案

:::code-group

```java [方案1：@ComponentScan]
//场景：从外引入的第三方包（包含多个bean类）将其自动交给Spring IOC容器（此时添加@Component注解是不行的，因为还缺少组件扫描配置）
//启动类
package com.scw;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.ComponentScan;

@SpringBootApplication
//默认会扫描与启动类同级目录下的包，如果还需要扫描其他包，则需要添加 @ComponentScan配置扫描路径（此时默认扫描路径会失效）
//别忘了还要在第三方包bean类添加@Component注解
@ComponentScan(basePackages = {"com.scw","com.xxx"}) //[!code ++]
public class MybatisTestApplication {

    public static void main(String[] args) {
        SpringApplication.run(MybatisTestApplication.class, args);
    }

}

```
```java [方案2：@Import]
//启动类
package com.scw;

import com.scw.bean.WebConfig;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Import;

@SpringBootApplication
//@Import可导入普通类，配置类（@Configuration）。导入后会被Spring注入到IOC容器种

@Import({WebConfig.class,XXX.class}) //[!code ++]

public class MybatisTestApplication {

    public static void main(String[] args) {
        SpringApplication.run(MybatisTestApplication.class, args);
    }

}


//此外，还可以通过@Import导入ImportSelect接口的实现类来实现批量导入（返回一个类名的数组）
//示例：ImportSelector实现类
public class MyImportSelector implements ImportSelector {
    @Override
    public String[] selectImports(AnnotationMetadata importingClassMetadata) {
        return new String[]{"com.scw.bean.WebConfig"};
    }
}


//上面这些方式需要开发者知道要导入的依赖类名来完成自动配置，对开发人员来说不友好。客观来讲，这些信息应该是依赖的提供者更加清楚。
// 所以一般依赖的提供者可以通过自定义`@EnableXXX` 注解来封装上面这些@Import注解。
// 示例：自定义@EnableXXX注解来封装@Import注解来导入依赖类名
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Import(MyImportSelector.class)
public @interface EnableMyAutoConfig {}
```
:::

#### SpringBoot自动配置实现方案

```java
//@SpringBootApplication是启动类的注解，其源码如下

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Inherited
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan(excludeFilters = { @Filter(type = FilterType.CUSTOM, classes = TypeExcludeFilter.class),
        @Filter(type = FilterType.CUSTOM, classes = AutoConfigurationExcludeFilter.class) })
public @interface SpringBootApplication {
    //....
}

```

:::tip 详细分析
- **@Target(ElementType.TYPE) / @Retention(RetentionPolicy.RUNTIME) / @Documented / @Inherited**

  这四个注解为修饰注解的源注解，不用过多关注

- **@SpringBootConfiguration**

  此注解封装了@Configurations说明其为配置类，可声明第三方@Bean类。所以**启动类本质上也是一个配置类**。

- **@EnableAutoConfiguration**

  此注解表示开启自动配置开关，里面封装了`@Import(AutoConfigurationImportSelector.class)`注解来导入依赖类名。

  其中`AutoConfigurationImportSelector`实现了@ImportSelector来批量导入依赖类。利用 Spring Factories 机制，扫描所有 jar 包中 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`（2.7版本之前为META-INF/spring.factories） 配置文件，获取文件中定义的自动配置类从而导入到Spring IOC容器中。

  但是这些自动配置类并非全都会被自动导入。每个自动配置类上都标注了各种条件注解（基于`@Condition`父注解派生），这种注解可加在方法或类上，先判断类的条件符合，再判断方法的条件符合才导入该方法返回的Bean）

  比如：**@ConditionalOnClass(name="xxx")**（当前环境中有对应字节码文件才导入），**@ConditionalOnMissingBean**（当前环境中没有对应 Bean 才导入），**@ConditionalOnProperty(name=xxx,havingValue=yyy)**（application配置文件有对应属性和值才导入）。
  
- **@ComponentScan**

  此注解用于扫描组件，并加入到Spring容器中

:::

Spring Boot 的自动配置的本质：

> 根据你 classpath 下引入的依赖（JAR包），结合条件注解，自动推断并注册相关的 Bean 到 IoC 容器中，从而免去繁琐的手动 XML 或 Java Config 配置。


#### 自定义Starter

在实际开发中，经常会定义一些公共组件，提供给各个项目团队使用。而在SpringBoot的项目中，一般会将这些公共组件封装为SpringBoot 的starter(包含了起步依赖和自动配置的功能)。

![spring-boot-starter](/spring_boot_starter.png)

> 引入依赖时只需引入starter,而autoconfigure会默认被starter引入

自定义Starter示例步骤：

场景：假设我们要为公司内部的短信服务封装一个 Starter，让其他同事只需引入依赖 + 写两行配置就能发短信。

1. **创建starter模块**：在Maven项目中新建一个Module（基于spring-boot）,设置好artifactId（即包名，例如sms-spring-boot-starter）和公司名称，无需添加其他依赖，创建后只保留pom.xml文件即可。
2. **创建configure模块**：同理再新建一个Module（基于spring-boot），设置好artifactId（例如sms-spring-boot-starter-autoconfigure），无需添加其他依赖，创建后只保留pom.xml文件和src文件夹即可。
3. **引入模块依赖**：在starter模块中添加configure模块的依赖，并在configure模块中添加所需依赖（如aliyun-oss相关依赖）。
4. **编写属性配置+核心业务类**：在configure模块中的src/main/java/com/xxx下创建相关java类文件，并实现核心业务逻辑。
    :::code-group
     ```java [定义属性类]
     //这里定义的属性字段是用于其他项目引用你的starter时在application.yml配置
     //@ConfigurationProperties用于配置属性名称结构   
     @ConfigurationProperties(prefix = "corp.sms")
     public class SmsProperties {
       /** 短信网关地址 */
       private String endpoint;
       /** API密钥 */
       private String apiKey;
       /** 发送超时时间(秒) */
       private int timeout = 5;
  
       // getter/setter 省略...
     }
    ```
    ```java [核心业务类]
    //定义提供给使用者的功能类，注意不能加@Component
   public class SmsService {
     private final SmsProperties properties;

     public SmsService(SmsProperties properties) {
        this.properties = properties;
     }

     public void send(String phone, String content) {
        System.out.println("向 " + phone + " 发送短信: " + content 
            + " [网关:" + properties.getEndpoint() + "]");
     }
   }
    ```
    :::
5. **编写自动配置类**：创建SmsAutoConfiguration类，并添加相关必要注解。
    ```java
    //src/main/java/com/xxx/SmsAutoConfiguration.java
    @AutoConfiguration  // Spring Boot 3.x 专用注解，2.x 用 @Configuration
    @ConditionalOnClass(SmsService.class)      // classpath 下有 SmsService 才生效
    @EnableConfigurationProperties(SmsProperties.class) // 绑定 yml 属性
    @ConditionalOnMissingBean(SmsService.class) // 用户没自己定义时才兜底创建
    public class SmsAutoConfiguration {
    
        @Bean
        public SmsService smsService(SmsProperties properties) {
            return new SmsService(properties);
        }
    }
    ```
6. **编写imports配置文件**：在configure模块的resources下创建META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
    ```txt
    //注册相关自动配置类
    com.example.sms.SmsAutoConfiguration
    ```
7. **在其他项目使用你的Starter**
   :::code-group
    ```xml [引入依赖]
    <!-- 1. 引入你的 Starter -->
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>sms-spring-boot-starter</artifactId>
        <version>1.0.0</version>
    </dependency>
    ```
    ```yml [配置依赖属性] 
     # application.yml
    corp:
      sms:
        endpoint: https://sms-api.corp.com
        api-key: sk-xxxxx
    ```
    ```java [注入使用]
    @Autowired
    private SmsService smsService;
    ```
   :::

:::warning 自定义starter注意事项
- 永远加 `@ConditionalOnMissingBean`：把控制权留给使用者。如果别人想用自己的实现替换你的默认 Bean，你的自动配置必须能优雅退让。
- 业务类不要加 `@Component`：避免自动扫描（虽然因为路径限制，大部分情况下不会扫描到），导致重复注册
:::
### 对比Spring MVC

Spring MVC 是 Spring Framework 的一个模块，用于构建 Web 应用。

Spring Boot 并不是 Spring MVC 的替代品，而是：
- 内置了 Spring MVC（通过 spring-boot-starter-web）；
- 自动配置了 DispatcherServlet、ViewResolver、MessageConverters 等组件；
- 无需手动写 web.xml 或 spring-mvc.xml。
>依赖关系：Spring Boot →（自动集成）→ Spring MVC →（依赖）→ Spring Core


| 维度 | Spring MVC（传统方式） | Spring Boot |
|------|------------------------|-------------|
| 配置方式 | 需手动配置 XML（如 `web.xml`, `spring-mvc.xml`）或 Java Config | 零配置：自动配置 + `application.properties/yml` |
| 服务器部署 | 需部署到外部 Tomcat、Jetty 等 Servlet 容器 | 内嵌 Tomcat/Jetty/Undertow，直接 `java -jar` 运行 |
| 依赖管理 | 需手动添加所有 JAR 包（Spring Core、MVC、AOP 等） | 通过 Starter 依赖（如 `spring-boot-starter-web`）一键引入全套 Web 支持 |
| 开发效率 | 配置繁琐，启动慢 | 快速启动，约定优于配置 |
| 适用场景 | 老项目维护、需要精细控制配置 | 新项目开发、微服务、快速原型 |

> Tomcat 是一个开源的 Java Web 服务器和Servlet 容器，其核心职责是接收 HTTP 请求



## JDBC

JDBC（Java Database Connectivity）是 Java 官方提供的一套统一数据库访问接口（API）。

在实际的企业级开发中，我们通常会使用 MyBatis、JPA（Hibernate）等成熟的框架来操作数据库，但这些框架的底层依然是`基于 JDBC` 封装的。

基本示例：

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class JdbcDemo {
    public static void main(String[] args) {
        // 数据库连接信息（包含时区、字符集等关键配置）
        String url = "jdbc:mysql://localhost:3306/your_database?serverTimezone=Asia/Shanghai&characterEncoding=utf8mb4&useSSL=false";
        String username = "root";
        String password = "your_password";
        //        
        String sql = "SELECT id, username, email FROM users WHERE id > ?";

        // 使用 try-with-resources 自动管理资源（Connection, PreparedStatement, ResultSet）
        try (Connection conn = DriverManager.getConnection(url, username, password);
             // 创建 PreparedStatement使用预编译SQL
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            
            // 设置占位符（?）参数（索引从 1 开始）
            pstmt.setInt(1, 0);

            // 执行查询并获取结果集
            try (ResultSet rs = pstmt.executeQuery()) {
                // 遍历结果集
                while (rs.next()) {
                    int id = rs.getInt("id");
                    String name = rs.getString("username");
                    String email = rs.getString("email");
                    System.out.println("ID: " + id + ", Name: " + name + ", Email: " + email);
                }
            }
        } catch (SQLException e) {
            // 捕获并处理 SQL 异常
            e.printStackTrace();
        }
        // 代码块结束后，rs, pstmt, conn 会被自动按顺序关闭
    }
}
```

:::warning 注意
- `永远使用数据库连接池`：数据库链接的创建和释放开销非常大，使用数据库连接池可以有效解决这个问题。
- `永远使用PreparedStatement（预编译），杜绝 SQL 注入，并且支持缓存性能更高`
  :::code-group

  ```java [静态SQL]
  // ⚠️ 危险示范：仅用于理解原理，生产环境绝对禁止！
  String username = "admin' OR '1'='1"; // 模拟恶意用户输入
  String sql = "SELECT * FROM users WHERE username = '" + username + "'";
  
  try (Connection conn = DriverManager.getConnection(url, user, pwd);
  Statement stmt = conn.createStatement();
  ResultSet rs = stmt.executeQuery(sql)) { // 每次执行都重新编译
      while (rs.next()) {
          System.out.println(rs.getString("username"));
      }
  }
  // 最终执行的SQL变成了: SELECT * FROM users WHERE username = 'admin' OR '1'='1'
  // 数据库将其解析为可执行命令，导致所有用户数据被查出
  ```
  ```java [预编译SQL]
  // ✅ 安全示范：推荐的标准写法
  String username = "admin' OR '1'='1"; // 同样的恶意输入
  String sql = "SELECT * FROM users WHERE username = ?"; // SQL结构固定，?是占位符
  
  try (Connection conn = DriverManager.getConnection(url, user, pwd);
  PreparedStatement pstmt = conn.prepareStatement(sql)) { // 发送SQL到数据库预编译
  
      pstmt.setString(1, username); // 参数作为纯数据绑定，不参与SQL解析
      try (ResultSet rs = pstmt.executeQuery()) {
          while (rs.next()) {
              System.out.println(rs.getString("username"));
          }
      }
  }
  // 数据库将 'admin' OR '1'='1' 视为一个完整的字符串值去匹配
  // 不会解析为SQL命令，彻底杜绝注入；且相同结构的SQL可复用执行计划
  ```
  :::




## MyBatis

MyBatis 是一款优秀的`持久层（Mapper/Dao层）`框架，它避免了几乎所有的 JDBC 代码和设置参数、获取结果集的过程。用于`简化JDBC`的开发

### 准备工作

1. 使用Idea创建SpringBoot项目，并勾选`Mybatis FrameWork`和`Mysql Driver`等依赖
2. 配置`src/main/resources/application.yml`,添加如下数据库配置内容：
```yml
# 配置数据库链接信息
# mysql配置
spring:
    datasource:
      url: jdbc:mysql://[ip]:[端口]/[数据库名称]
      username: [用户名] #通常为root
      password: [密码]

# 配置 MyBatis 的日志输出（可选）
mybatis:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
```

### 基本使用

需求：查询数据库中所有的用户数据

:::code-group
```java [User实体类]
//src/main/java/com/xxx/user/User.java
package com.scw.user;

import lombok.AllArgsConstructor;
import lombok.Data;


@Data
@AllArgsConstructor

public class User {
  private Integer id;
  private String name;
  private String password;
  private String email;
  private Integer age;
  private Gender gender;
  private LocalDateTime createdAt;
  private LocalDateTime updatedAt;

}

```
```java [User Controller]
//src/main/java/com/xxx/controller/UserController.java
package com.scw.controller;

import com.scw.bean.RequestRes;
import com.scw.bean.User;
import com.scw.service.UserService;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
//设置处理请求的url公共路径
@RequestMapping("/users")
public class UserController {

  private final UserService userService;

  public UserController(UserService userService) {
    this.userService = userService;
  }

  @GetMapping
  public RequestRes getUserList() {
    List<User> data =  userService.getUserList();

    return RequestRes.success(data);
  }
  //表示处理url地址为/users/delete
  @PostMapping("/delete")
  public RequestRes deleteUser(@RequestBody User user) {
    //注意：如果前端传的id是字符串数字"1",这里就不会拦截报错，直接转换为int
    Integer id = user.getId();
    // 通过CollectionUtils.isEmpty()可以对字段进行空值校验（同时校验null和空集合）
    //等价于 xxx==null  || xxx.size()==0
    if(id==null){
      return RequestRes.error("id不能为空",-1);
    }
    userService.deleteUser(user.getId());
    return RequestRes.success();
  }
  @PostMapping("/add")
  public RequestRes addUser(@RequestBody User user) {
    int gender = user.getGender();
    if(gender!=0 && gender!=1){
      return RequestRes.error("性别错误",-1);
    }
    userService.addUser(user);
    return RequestRes.success();
  }
  @PostMapping("/update")
  public RequestRes updateUser(@RequestBody  User user) {
    //注意：如果前端传的id是字符串数字"1",这里就不会拦截报错，直接转换为Integer
    Integer id = user.getId();
    int gender = user.getGender();
    
    if(id==null){
      return RequestRes.error("id不能为空",-1);
    }
    if(gender!=0 && gender!=1){
      return RequestRes.error("性别错误",-1);
    }
    userService.updateUser(user);
    return RequestRes.success();

  }
  @GetMapping("/get")
  public RequestRes getUserByIdAndName(Integer id, String name) {
    User data =  userService.getUserByIdAndName(id,name);
    return RequestRes.success(data);
  }
}

```
```java [User Service]
//src/main/java/com/xxx/service/UserService.java
package com.scw.service;

import com.scw.bean.User;
import com.scw.mapper.UserMapper;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class UserService  {
    private final UserMapper userMapper;
    //依赖注入
    public UserService(UserMapper userMapper){
        this.userMapper = userMapper;
    }

    public List<User> getUserList() {
        return  userMapper.finAllUser();
    }
    public void deleteUser(Integer id) {
        userMapper.deleteUserById(id);
    }
    public void addUser(User user) {
        userMapper.addUser(user);
    }
    public void updateUser(User user) {
        userMapper.updateUser(user);
    }
    public User getUserByIdAndName(Integer id, String name) {
        return  userMapper.findUserByIdAndName(id,name);
    }
}

```
```java [Mapper层查询数据库的接口类]
//src/main/java/com/xxx/mapper/UserMapper.java
package com.scw.mapper;

import com.scw.user.User;
import org.apache.ibatis.annotations.*;

import java.util.List;

//程序运行时会自动创建UserMapper接口的实现类对象实例（代理对象），并自动注入到IOC容器中
@Mapper //
public interface UserMapper {
  @Select("select * from users")
  public List<User> finAllUser();

  @Delete("delete from users where id=#{id}")
  public void deleteUserById(Integer id);

  //这里的各个参数取的是传递过来的user对象的对应key的属性值
  //@Options用于告诉MyBatis，插入数据后，将主键值回填到user对象中（即作为方法的返回值），keyProperty指定回填的属性名
  @Options(useGeneratedKeys = true, keyProperty = "id")
  @Insert("insert into users(name,password,email,age,gender) values (#{name},#{password},#{email},#{age},#{gender})")
  public void addUser(User user);

  //这里的各个参数取的是传递过来的user对象的对应key的属性值
  @Update("update users set name=#{name},password=#{password},email=#{email},age=#{age},gender=#{gender} where id=#{id}")
  public void updateUser(User user);

  //通过id和name查询用户
  @Select("select * from users where id=#{id} and name=#{name}")
  //需要传递多个参数的情况下，这里通过@Param给参数命名用于匹配
  //public User findUserByIdAndName(@Param("id") Integer id, @Param("name") String name);
  
  //如果是基于SpringBoot官方骨架的项目，则不需要添加@Param,编译时会保留形参名
  public User findUserByIdAndName(Integer id, String name);
}


```

```java [全局JSON序列化异常捕捉类]
//src/main/java/com/xxx/controller/GlobalExceptionHandler.java
package com.scw.controller;

import com.scw.bean.RequestRes;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

//添加此注解则会自动全局生效，捕获Controller层的JSON序列化异常（捕捉后不会进入Controller层业务代码）
@RestControllerAdvice
public class GlobalExceptionHandler {

  @ExceptionHandler(HttpMessageNotReadableException.class)
  public RequestRes handleJsonParseError(HttpMessageNotReadableException ex) {
//        String message = ex.getMessage();
    return RequestRes.error("请求参数格式错误: " + ex.getMostSpecificCause().getMessage(), -1);
  }
}


```
```java [测试类]
//src/test/java/com/xxx/mapper/xxxApplicationTests.java

package com.scw;

import com.scw.mapper.UserMapper;
import com.scw.user.Gender;
import com.scw.user.User;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;

import java.util.List;

@SpringBootTest
class MybatisTestApplicationTests {
  private final UserMapper userMapper;
  //依赖注入
  @Autowired
  public MybatisTestApplicationTests(UserMapper userMapper) {
    this.userMapper = userMapper;
  }
  @Test
  public void testFindAllUser() {
    List<User> userList = userMapper.finAllUser();
    userList.forEach(System.out::println);
  }
  @Test
  public void testDeleteUser(Integer id) {
    userMapper.deleteUserById(id);
  }
  @Test
  public void addUser() {
    User user = new User(null,"scw3","123456","test@qq.com",18, Gender.FEMALE,null,null);
    userMapper.addUser(user);
  }
  @Test
  public void updateUser() {
    User user = new User(3,"scw3333","1234563333","test@qq.com",18, Gender.FEMALE,null,null);
    userMapper.updateUser(user);
  }
  @Test
  public void getUserByIdAndName() {
    User user = userMapper.findUserByIdAndName(3,"scw3333");
    System.out.println(user);
  }

}


```
:::


:::warning 注意
- 日期时间类的字段推荐使用`LocalDateTime`类型（Java 8 java.time 提供，线程安全 ），如果使用String则无法进行解析运算等操作。
- MyBatis中关于实体类Enum（如MALE/FEMALE）与数据库数据类型（0|1）的映射转换问题解决：
  ```properties
  # src/main/resources/application.properties
  
  # 例如实体类中某个字段类型为Gender（MALE,FEMALE），数据库中存储的是0|1
  # MyBatis 默认使用 EnumTypeHandler 来处理枚举映射，它的策略是 按枚举名称匹配（即数据库存的是 "MALE" → 匹配 Gender.MALE）就会匹配不上

  # 配置 MyBatis 枚举类型为按序号映射
  mybatis.configuration.default-enum-type-handler=org.apache.ibatis.type.EnumOrdinalTypeHandler
  ```
- `MyBatis中SQL参数永远使用#{...}而不是${...}`。前者的内容会被替换`?`并生成预编译SQL，而后者会直接拼接SQL，可能会导致SQL注入漏洞。  
- MyBatis中SQL中如果在`引号里（如like '%${name}%'）使用了#{}被替换成?`，那么直接变成了字符串形式的`?`则后续占位符参数无法匹配，此时需要使用`concat` 函数拼接字符串。
  ```sql
  -- 错误
  SELECT * FROM t_user WHERE name LIKE '%${name}%'
  -- 正确
  SELECT * FROM t_user WHERE name LIKE concat('%',#{name},'%')
  ```
- 当实体类字段（通常为驼峰命名 userName）与数据库列名（通常为下划线命名 user_name）不一致时，MyBatis 无法自动完成映射，导致查询结果中对应字段为 null，解决方案(任选一种)：

  :::code-group
  ```sql [1.sql使用as别名]
   SELECT user_name AS userName, 
             create_time AS createTime
      FROM t_user 
      WHERE id = #{id}
  ```
  ```java [2.使用@Results注解]
  @Select("SELECT u_nm, crt_tm FROM t_user WHERE id = #{id}")
  @Results({
      @Result(column = "u_nm", property = "userName"),
      @Result(column = "crt_tm", property = "createTime")
  })
  User selectUser(Long id);
  ```
  
  ```yml [3.开启自动映射]
  # application.yml (Spring Boot)
  # 注意：仅限于 user_name ↔ userName 这种标准的下划线转驼峰关系
  mybatis:
    configuration:
      map-underscore-to-camel-case: true
  ```
  :::


### 数据库连接池

数据库连接池是个负责分配，管理数据库链接的容器，基于标准`DataSource`接口。

> SpringBoot默认使用`Hikari`数据库连接池，无需配置

作用：

- 它允许应用程序重复使用一个现有的数据库链接，而不是新建一个，有效提升访问效率。
- 释放空闲时间超过最大空闲时间的链接，避免因为没有释放而引起的数据库链接遗漏


示例：在SpringBoot中配置`Druid`数据库连接池

:::code-group
```xml [添加依赖]
<!--pom.xml-->
<dependency>
  <groupId>com.alibaba</groupId>
  <artifactId>druid-spring-boot-starter</artifactId>
  <version>1.1.21</version>
</dependency>
```
```properties [修改mybatis配置文件]
# 配置文件路径：src/main/resources/application.properties


# 切换数据库连接池
spring.datasource.type=com.alibaba.druid.pool.DruidDataSource
```
:::

### XML映射配置

MyBatis 的 XML 映射文件是其核心灵魂，它将`SQL 语句与 Java 方法解耦`，提供了比注解更强大的动态 SQL 能力和结果集映射灵活性。

XML文件规则：
:::tip 规则
- XML文件名称与Mapper接口名称一致，并且放置`相同包`下
- XML文件的`namespace`属性与Mapper接口的全限定名一致
- XML文件中的SQL语句的`id`与Mapper接口方法名以及返回类型一致
:::

示例：

:::code-group
```xml [XML映射配置文件]
<!--src/main/resources/com/scw/mapper/UserMapper.xml-->


<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "https://mybatis.org/dtd/mybatis-3-mapper.dtd">


<!--nampespace值为对应接口类的路径-->
<mapper namespace="com.scw.mapper.UserMapper">
    <select id="finAllUser" resultType="com.scw.user.User">
        select * from users
    </select>
    <delete id="deleteUserById">
        delete from users where id=#{id}
    </delete>
    <insert id="addUser">
        insert into users(name,password,email,age,gender) values (#{name},#{password},#{email},#{age},#{gender})
    </insert>
    <update id="updateUser">
        update users set name=#{name},password=#{password},email=#{email},age=#{age},gender=#{gender} where id=#{id}
    </update>
</mapper>

<!--还可以自定义结果映射（当mapper的返回数据类型不止一个实体类时可以 使用）-->
<!--id表示结果映射的id，用于resultMap字段的值；type表示要添加到定义的哪个bean类-->
<resultMap id="userResultMap" type="com.scw.user.User">
  <id property="id" column="id"/>
  <result property="name" column="name"/>
  <result property="password" column="password"/>
  <result property="email" column="email"/>
  <result property="age" column="age"/>
  <result property="gender" column="gender"/>
  <collection property="posts" ofType="com.scw.post.Post">
    <id property="id" column="id"/>
    <result property="title" column="title"/>
    <result property="content" column="content"/>
  </collection>
</resultMap>
```
```java [Mapper接口]
//src/main/java/com/scw/mapper/UserMapper.java
package com.scw.mapper;

import com.scw.user.User;
import org.apache.ibatis.annotations.*;

import java.util.List;

//程序运行时会自动创建UserMapper接口的实现类对象实例（代理对象），并自动注入到IOC容器中
@Mapper //
public interface UserMapper {
    //注释掉此注解，与XML映射文件只能二选一
    //@Select("select * from users")
    public List<User> finAllUser();

    //注释掉此注解，与XML映射文件只能二选一
    //@Delete("delete from users where id=#{id}")
    public void deleteUserById(Integer id);

    //注释掉此注解，与XML映射文件只能二选一
    //@Insert("insert into users(name,password,email,age,gender) values (#{name},#{password},#{email},#{age},#{gender})")
    public void addUser(User user);

    //注释掉此注解，与XML映射文件只能二选一
//    @Update("update users set name=#{name},password=#{password},email=#{email},age=#{age},gender=#{gender} where id=#{id}")
    public void updateUser(User user);

    //注释掉此注解，与XML映射文件只能二选一
    //@Select("select * from users where id=#{id} and name=#{name}")
    public User findUserByIdAndName(Integer id, String name);
}

```
:::

可通过修改SpringBoot配置来修改默认XML映射配置文件的路径（例如不想跟mapper接口在同一个包下，或者想把XML映射文件放在其他地方），示例如下：
```properties
# 配置文件路径：src/main/resources/application.properties

mybatis.mapper-locations=classpath:com/scw/mapper/*.xml
```

> 推荐IDEA插件：MyBatisX（用于XML映射文件和Mapper接口的快速跳转）


### 动态SQL
MyBatis 的动态 SQL 是其最强大的特性之一，它允许你根据传入参数的值，在`运行时动态拼接 SQL 语句`。这彻底解决了传统 JDBC 中手动拼接字符串带来的繁琐与安全风险。


:::code-group
```xml [if]
<!--用于按需拼接 WHERE 子句或 SET 字段。-->
<select id="searchUsers" resultType="User">
    SELECT * FROM users
    WHERE status = 'ACTIVE'
    <if test="name != null and name != ''">
        AND name LIKE CONCAT('%', #{name}, '%')
    </if>
    <if test="email != null">
        AND email = #{email}
    </if>
</select>
```
```xml [where]
<!-- 解决 <if> 拼接时多余的 AND/OR 问题。-->
<!--当内部有内容时才生成 WHERE 关键字，并自动去除开头的 AND/OR。-->
<select id="findOrders" resultType="Order">
    SELECT * FROM orders
    <where>
        <if test="userId != null">AND user_id = #{userId}</if>
        <if test="status != null">AND status = #{status}</if>
        <if test="startDate != null">AND created_at >= #{startDate}</if>
    </where>
</select>
```
```xml [set]
<!--用于 UPDATE 语句，自动处理末尾多余的逗号，且只更新非空字段。-->
<update id="updateUser">
    UPDATE users
    <set>
        <if test="name != null">name = #{name},</if>
        <if test="email != null">email = #{email},</if>
        <if test="phone != null">phone = #{phone},</if>
        updated_at = NOW()  <!-- 固定更新的字段放在最后，无需逗号 -->
    </set>
    WHERE id = #{id}
</update>
```
```xml [choose]
<!-- 等价于 Java 的 switch-case，只会命中一个分支。-->
<select id="sortBy" resultType="Product">
    SELECT * FROM products
    ORDER BY
    <choose>
        <when test="sortField == 'price'">price ASC</when>
        <when test="sortField == 'sales'">sales_count DESC</when>
        <otherwise>created_at DESC</otherwise>
    </choose>
</select>
```
```xml [foreach]
<!--常用于 IN 查询和批量插入/更新。-->
<!-- IN 查询 -->
<select id="findByIds" resultType="User">
    SELECT * FROM users
    WHERE id IN
    <foreach collection="ids" item="id" open="(" separator="," close=")">
        #{id}
    </foreach>
</select>

<!-- 批量插入 -->
<insert id="batchInsert">
    INSERT INTO users (name, email) VALUES
    <foreach collection="list" item="user" separator=",">
        (#{user.name}, #{user.email})
    </foreach>
</insert>
```
```xml [bind]
<!--将 OGNL 表达式的结果绑定为变量，避免重复计算-->
<select id="fuzzySearch" resultType="User">
    <bind name="pattern" value="'%' + keyword + '%'" />
    SELECT * FROM users WHERE name LIKE #{pattern}
</select>

```
:::

:::warning 动态sql注意事项

-  对于数值类型（Integer/Long），判断空值只需判断 != null；对于 String 类型，则务必加上 `!= ''` 检查
  ```sql
  <!-- ❌ 危险：如果 name 是空字符串 ""，仍会拼入 SQL -->
  <if test="name != null">
  
  <!-- ✅ 安全：同时排除 null 和空字符串 -->
  <if test="name != null and name != ''">
  ```
- `<where>` 去除OR 开头的坑：
    ```sql
    <!-- ⚠️ 如果只有第二个 if 命中，生成: WHERE OR status = ? （语法错误）-->
    <where>
        <if test="name != null">name = #{name}</if>
        <if test="status != null">OR status = #{status}</if>
    </where>
    
    ```
:::




## MybatisPlus

MyBatis-Plus 并不是 MyBatis 的替代品，而是它的一个增强工具包。它们的关系可以简单概括为：“**只做增强，不做改变**”。

MyBatis-Plus **完全兼容 MyBatis 的所有特性和配置**，你可以把它理解为给 MyBatis 穿上了一套“神装”，在不改变原有底层逻辑的前提下，帮你干掉大量重复的体力活。


### 基本使用

1. 添加依赖：

```xml
<!--pom.xml-->
<!--使用mybatis-plus-boot-starter代替mybatis-spring-boot-starter-->
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
    <version>3.5.17</version> <!-- 或 3.5.16 -->
</dependency>

<!--        <dependency>-->
<!--            <groupId>org.mybatis.spring.boot</groupId>-->
<!--            <artifactId>mybatis-spring-boot-starter</artifactId>-->
<!--            <version>3.0.5</version>-->
<!--        </dependency>-->

```
:::warning 注意
- spring boot 4.x版本需要使用**mybatis-plus-spring-boot4-starter**，3.x则需要**mybatis-plus-spring-boot3-starter**。2.x及以下则使用**mybatis-plus-boot-starter**。`版本不兼容项目启动可能报错`
:::

2. 修改**Mapper**里接口写法改为继承BaseMapper（mybatis plus提供），无需编写SQL

:::code-group
```java [mybatis plus写法]
// 1. 继承 BaseMapper
public interface UserMapper extends BaseMapper<User> {
}

//调用时直接调用mybatis plus内置的多种通用 CRUD 方法，如
// userMapper.selectById(123); 
// userMapper.updateById(user);
// userMapper.deleteById(123);
```
```java [mybatis写法]
// 1. 定义接口
public interface UserMapper {
    @Select("SELECT * FROM user WHERE id = #{id}")
    User selectById(Long id);
}
// 调用：userMapper.selectById(123);
```
:::


### 常用注解

:::code-group
```java [@TableName]
// @TableName用于指定实体类对应的数据库表名。
//当实体类的名称（如 User）与数据库表名（如 sys_user）不一致时，必须使用此注解。

import com.baomidou.mybatisplus.annotation.TableName;

// 指定该实体类对应数据库中的 sys_user 表
@TableName("sys_user")
public class User {
    // ...
}
```
```java [@TableId]
// @TableId用于标识实体类中的主键字段，并配置主键的生成策略。
// 常见的主键策略 (IdType)：
// IdType.AUTO：数据库 ID 自增（需数据库表设置自增）。
// IdType.ASSIGN_ID：默认策略，使用雪花算法生成全局唯一的 Long 类型 ID，非常适合分布式系统。
// IdType.INPUT：手动输入主键（由开发者在插入前自行赋值，例如关联表的Id）。

import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;

public class User {
    // 标记为主键，并指定使用数据库自增策略
    @TableId(type = IdType.AUTO)
    private Long id;
}
```
```java [@TableField]
// @TableField用于处理实体类字段与数据库列的映射关系，是最灵活的注解。
//解决字段名不一致、字段不存在、查询时排除字段等问题。 
//字段名不一致：使用 value 属性指定数据库列名。
//非数据库字段：使用 exist = false 排除该字段，避免框架在生成 SQL 时将其包含进去。
//敏感字段：使用 select = false，在执行默认的 selectList 等查询时，自动忽略该字段（如密码）。

import com.baomidou.mybatisplus.annotation.TableField;

public class User {
    private Long id;

    // 场景1：实体类字段名(name)与数据库列名(user_name)不一致
    @TableField("user_name")
    private String name;

    // 场景2：该字段仅用于业务逻辑，数据库中不存在对应的列
    @TableField(exist = false)
    private String temporaryToken;

    // 场景3：密码属于敏感字段，默认查询时不返回
    @TableField(select = false)
    private String password;
}
```
```java [@TableLogic]
// @TableLogic用于标识逻辑删除字段。
// 在删除数据时，不执行物理删除（DELETE），而是执行更新操作（UPDATE），将状态字段标记为已删除。配置后，MyBatis-Plus 会自动在查询和删除的 SQL 中追加逻辑删除的条件。

import com.baomidou.mybatisplus.annotation.TableLogic;

public class User {
    private Long id;

    // 标记为逻辑删除字段，0表示未删除，1表示已删除
    @TableLogic(value = "0", delval = "1")
    private Integer deleted;
}
```
```java [@EnumValue]
// @EnumValue用于枚举类中，指定存入数据库的具体值。
//当实体类的某个字段是枚举类型时，告诉框架是将枚举的 name() 存入数据库，还是存入枚举类中自定义的某个属性（如 code）。

import com.baomidou.mybatisplus.annotation.EnumValue;
import com.fasterxml.jackson.annotation.JsonValue;
import lombok.Getter;

@Getter
public enum ArticleStatus {

    DRAFT(0, "草稿"),
    PUBLISHED(1, "已发布"),
    OFFLINE(2, "已下架"),
    DELETED(3, "已删除");

    @EnumValue          // 告诉 MyBatis-Plus：数据库里存这个值
    private final int code;

    @JsonValue          // 告诉 Jackson：API 返回时序列化为这个值
    private final String label; //或者code

    ArticleStatus(int code, String label) {
        this.code = code;
        this.label = label;
    }
}

//实体类字段使用Enum类型
public class Article {
    private Long id;
    private String title;

    // 直接用枚举，不用 Integer
    private ArticleStatus status;

    // 可选：如果想让数据库默认值也生效，配 @TableField
    // @TableField("status")
    // private ArticleStatus status;
}
//业务代码相关示例：
// 判断
if (article.getStatus() == ArticleStatus.PUBLISHED) {
        // 只有已发布才允许评论
        }
// 赋值
article.setStatus(ArticleStatus.OFFLINE);

// 遍历所有状态给前端下拉框
ArticleStatus[] all = ArticleStatus.values();
```

:::

### 常用配置

```yml
# application.yml

mybatis-plus:
  # 1. 指定 Mapper XML 文件的位置
  mapper-locations: classpath:mapper/**/*.xml

  # 2. 实体类包路径（配置后，在 XML 中写 SQL 时可以直接用类名代替全限定名）
  type-aliases-package: com.example.entity

  # 3. 全局配置（定义全局的默认行为）
  global-config:
    db-config:
      # 全局主键策略：AUTO(数据库自增), ASSIGN_ID(雪花算法), INPUT(手动输入)
      id-type: assign_id
      # 逻辑删除配置（此配置是全局配置，而使用@TableLogic来定义逻辑删除是局部配置）
      logic-delete-field: deleted  # 逻辑删除的字段名
      logic-delete-value: 1        #  逻辑已删除时的值（默认为 1）
      logic-not-delete-value: 0    # 逻辑未删除的值（默认为 0）
      # 表名前缀（如数据库表是 t_user，实体类是 User，配置后会自动映射）
      table-prefix: t_
      # 更新策略：not_null（默认值）只更新非空字段
      update-strategy: not_null

  # 4. 原生 MyBatis 配置
  configuration:
    # 开启驼峰命名自动映射（数据库 user_name 自动映射到实体 userName）
    map-underscore-to-camel-case: true
    # 开发环境打印完整 SQL 日志（生产环境建议关闭，影响性能）
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl

```
### 条件构造器

在 MyBatis-Plus 中，条件构造器（Wrapper）是用来`动态拼接 SQL 中 WHERE 条件`的一套强大工具。 通过它，你可以用 Java 代码链式调用的方式，轻松构建复杂的查询、更新和删除条件，从而避免手写大量 XML。


条件构造器主要分为两大阵营：**Query/Update Wrapper**（基于字符串）和 **Lambda Wrapper**（基于方法引用）。

#### Query/Update Wrapper

:::code-group
```java [QueryWrapper（查询）]
// 需求：查询名字里带 "o" 且存款大于等于 1000 元的用户，只返回 id、username、balance 字段
QueryWrapper<User> queryWrapper = new QueryWrapper<>();
queryWrapper.select("id", "username", "balance") // 指定查询的列，避免 SELECT * 带来的性能开销
            .like("username", "o")                // 模糊查询：username LIKE '%o%'
            .ge("balance", 1000);                 // 大于等于：balance >= 1000

List<User> users = userMapper.selectList(queryWrapper);



// 需求：查询年龄大于 20 岁的用户，按年龄降序排列，只取前 10 条
QueryWrapper<User> queryWrapper = new QueryWrapper<>();
queryWrapper.gt("age", 20)
            .orderByDesc("age")
            .last("LIMIT 10"); // 注意：last() 会直接拼接在 SQL 末尾，需防范 SQL 注入风险

List<User> users = userMapper.selectList(queryWrapper);
```
```java [UpdateWrapper（更新）]
// 需求：将 id 为 1、2、4 的用户，余额扣减 200
UpdateWrapper<User> updateWrapper = new UpdateWrapper<>();
updateWrapper.in("id", Arrays.asList(1L, 2L, 4L)) // WHERE id IN (1, 2, 4)
             .setSql("balance = balance - 200");  // SET balance = balance - 200

// 注意：第一个参数传 null，表示不需要实体类提供更新值，全部由 Wrapper 的 setSql 决定
userMapper.update(null, updateWrapper);
```

:::

#### LambdaWrapper

:::code-group
```java [LambdaQueryWrapper（查询）]
// 需求：查询年龄大于 18 岁，且用户名包含 "张" 的用户
LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
wrapper.ge(User::getAge, 18)
       .like(User::getUsername, "张");
List<User> users = userMapper.selectList(wrapper);


// 需求：查询 (年龄 < 20 且 邮箱为空) 或者 状态为 1 的用户
LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
wrapper.and(w -> w.lt(User::getAge, 20).isNull(User::getEmail))
       .or()
       .eq(User::getStatus, 1);
```
```java [LambdaUpdateWrapper（更新）]
// 将年龄大于 20 岁，且状态为 0 的用户，状态更新为 1，并将积分加 10
LambdaUpdateWrapper<User> wrapper = new LambdaUpdateWrapper<>();
wrapper.gt(User::getAge, 20)
       .eq(User::getStatus, 0)
       .set(User::getStatus, 1)
       .setSql("points = points + 10"); // 支持直接写 SQL 片段
userMapper.update(null, wrapper); // 第一个参数传 null，表示所有更新字段由 Wrapper 决定
```

:::

**踩坑示例：查询用户名或者邮箱与前端传递过来的username匹配并且密码与传递过来的password匹配的用户**

错误写法：
```java
//错误写法
 w.eq(User::getUsername, username) // [!code error]
                       .or()  // [!code error]
                       .eq(User::getEmail, username) // [!code error]
                       .eq(User::getPassword, password); // [!code error]
// 对应sql：WHERE username = 'alice' OR email = 'alice' AND password = 'xxx'
// 由于 SQL 中 AND 优先级高于 OR，实际语义是：WHERE username = 'alice' OR (email = 'alice' AND password = 'xxx')
// 这意味着用用户名登录时，密码条件完全不生效！只要用户名存在，随便什么密码都能查到记录。


//正确写法：
wrapper.and(w -> w.eq(User::getUsername, username)  //[!code ++]
                  .or()                             //[!code ++]
                  .eq(User::getEmail, username))    //[!code ++]
       .eq(User::getPassword, password);            //[!code ++]
       
//对应sql：WHERE (username = 'alice' OR email = 'alice') AND password = 'xxx'
//括号把 OR 组包成整体，再和密码做 AND，语义正确：用户名或邮箱匹配，且密码正确。
```

:::tip 最佳实践
日常开发中，强烈推荐`使用Lambda系列而不是Query系列`，因为它可以避免字段名写错导致的编译期无法发现的 Bug。
:::

### 自定义SQL
在Mybatis中，我们可以通过使用 @Select/Update等注解或者XML 文件来自定义SQL。

在MybatisPlus中，我们可以把复杂的主体 SQL（如多表 JOIN）写在 XML 或注解里，把灵活的 WHERE 条件交给 Wrapper 去动态拼接。

:::code-group
```java [Mapper接口]
//  Mapper 接口中定义方法
@Mapper
public interface UserMapper extends BaseMapper<User> {
    
    // 自定义更新方法
    // @Param(Constants.WRAPPER) 是固定写法，等价于 @Param("ew")。不这样写，XML 中的 ${ew.customSqlSegment} 会找不到对象而报错
    void updateSalaryByRequest(@Param(Constants.WRAPPER) LambdaUpdateWrapper<User> wrapper, 
                               @Param("amount") int amount);

    // 自定义多表联查方法
    @Select("SELECT u.*, d.dept_name FROM user u LEFT JOIN dept d ON u.dept_id = d.id ${ew.customSqlSegment}")
    List<UserVO> selectUserWithDept(@Param(Constants.WRAPPER) QueryWrapper<User> wrapper);
}
```
```xml [xml映射文件]
<!--以自定义的updateSalaryByRequest方法为例-->
<update id="updateSalaryByRequest">
    UPDATE user 
    SET salary = salary + #{amount}
    <!-- 固定写法：自动拼接 Wrapper 生成的 WHERE 条件，必须使用 ${} 而不是 #{} -->
<!--  这里的ew.customSqlSegment相当lambdaUpdateWrapper生成 的 WHERE条件 -->
    ${ew.customSqlSegment}
</update>
```
```java [service层调用]
@Service
public class UserService {
    @Autowired
    private UserMapper userMapper;

    public void testCustomUpdate() {
        // 1. 构建 Wrapper 条件（比如：给 id 为 1, 2, 3 的用户涨薪 1000）
        LambdaUpdateWrapper<User> wrapper = new LambdaUpdateWrapper<>();
        wrapper.in(User::getId, Arrays.asList(1L, 2L, 3L));
        
        // 2. 调用自定义方法
        userMapper.updateSalaryByRequest(wrapper, 1000);
    }
}
```
:::
### IService
IService 是 MyBatis-Plus 对业务层（Service）CRUD 操作的通用封装。
通过继承 IService 接口和它的实现类 ServiceImpl，你可以直接获得大量开箱即用的方法，从而避免在每个 Service 里重复编写基础的增删改查逻辑。

#### 基本使用

前提配置：

:::code-group
```java [1.自定义 Service 接口]
import com.baomidou.mybatisplus.extension.service.IService;
import com.example.entity.User;

// 继承 IService，获得通用的 CRUD 方法
// 泛型 T 是你操作的实体类。
public interface UserService extends IService<User> {
    // 这里可以定义你自己特有的业务方法
}
```
```java [2.自定义 Service 实现类]
import com.baomidou.mybatisplus.extension.service.impl.ServiceImpl;
import com.example.mapper.UserMapper;
import com.example.entity.User;
import org.springframework.stereotype.Service;

//自定义 Service 实现类，继承 ServiceImpl<M, T> 并实现自定义接口
@Service
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {
    // 这里可以实现自定义的业务方法
    // ServiceImpl 内部已经自动注入了 UserMapper，可以通过 getBaseMapper() 方法直接调用
}
```
:::

调用示例（在Controller 或其他 Service 中直接注入 UserService 并调用以下方法）：

:::code-group
```java [基础增删改查]
@Autowired
private UserService userService;

// 插入一条记录
User user = new User();
user.setName("张三");
user.setAge(25);
userService.save(user);

// 根据 ID 查询
User userFromDb = userService.getById(1L);

// 根据 ID 更新
userFromDb.setAge(26);
userService.updateById(userFromDb);

// 根据 ID 删除
userService.removeById(1L);
```
```java [批量操作]
// 批量插入（默认每 1000 条提交一次事务，避免内存溢出）
List<User> userList = new ArrayList<>();
userList.add(new User("李四", 20));
userList.add(new User("王五", 22));
userService.saveBatch(userList);

// 批量更新
userService.updateBatchById(userList);

// 批量删除
userService.removeByIds(Arrays.asList(1L, 2L, 3L));
```
```java [自动判断保存或更新]
// saveOrUpdate方法会根据实体类的主键 ID 进行判断：
// 如果 ID 存在则执行更新，如果 ID 不存在则执行插入

User user = new User();
user.setId(10L); // 如果数据库有 ID 为 10 的记录则更新，没有则插入
user.setName("赵六");
userService.saveOrUpdate(user);
```

```java [结合 Wrapper 条件构造器]
// 查询年龄大于 20 岁的用户列表
LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
wrapper.gt(User::getAge, 20);
List<User> users = userService.list(wrapper);

// 删除年龄大于 20 岁的用户
userService.remove(wrapper);
```
:::

:::warning IService使用注意
- `IService<T>`、`ServiceImpl<M, T>` 以及你的 Mapper 接口 `BaseMapper<T>` 中的泛型 T 必须完全相同。
- saveBatch、updateBatchById 等方法内部已经加了事务 `@Transactional` 注解。但如果你在自定义的 Service 方法中调用了它们，且该方法包含其他数据库操作，务必在你的自定义方法上加上 @Transactional(rollbackFor = Exception.class)，确保批量操作失败时能够整体回滚。
:::

### JSON处理

当数据库表中某个字段的类型为JSON（包含多层嵌套的数组对象）时，例如示例：
```json
[
  {"province": "广东", "city": "深圳", "detail": "科技园路 1 号", "isDefault": true},
  {"province": "湖南", "city": "长沙", "detail": "麓谷大道 9 号", "isDefault": false}
]
```
在 Java 实体中，是没有JSON这种类型的，只能写为String（本质是json格式的字符串）。

你希望这个字段被直接映射为 `List<AddressDTO>`，而不是在代码里手动 `ObjectMapper.readValue`来去处理。

MyBatis-Plus 通过类型处理器（TypeHandler）来实现 Java 对象与数据库 JSON 字符串之间的自动转换。

:::code-group
```java [实体类配置]
@Data
@TableName(value = "user", autoResultMap = true) // ⭐ 关键，必须开启
public class User {

    private Long id;
    private String name;
    
    //将数据库对应的addressList字段自动处理成List<AddressDTO>类型
    @TableField(value = "address_list", typeHandler = JacksonTypeHandler.class)
    private List<AddressDTO> addressList;
}
```
```java [实体类AddressDTO]
@Data
public class AddressDTO {
    private String province;
    private String city;
    private String detail;
    private Boolean isDefault;
}
```
:::
然后当写入或查询时：

:::code-group
```java [写入]
//插入时，JacksonTypeHandler 会自动把 List<AddressDTO> 序列化为 JSON 字符串，写入 address_list 列。

User user = new User();
user.setName("张三");
user.setAddressList(List.of(addressDTO1, addressDTO2));
userMapper.insert(user);
```
```java [查询]
//自动反序列化

User user = userMapper.selectById(1L);
// user.getAddressList() 直接得到 List<AddressDTO>，而不是 JSON 字符串
```
:::


### 分页插件

前提配置：创建相关配置类

```java
import com.baomidou.mybatisplus.annotation.DbType;
import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor;
import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class MybatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        // 添加分页插件，并指定你的数据库类型（例如 MySQL）
        PaginationInnerInterceptor paginationInterceptor = new PaginationInnerInterceptor(DbType.MYSQL);
        
        // 可选：设置单页最大记录数，防止恶意大页查询拖垮数据库
        paginationInterceptor.setMaxLimit(500L);
        
        interceptor.addInnerInterceptor(paginationInterceptor);
        return interceptor;
    }
}
```

配置完成后，你就可以在 Service 层或 Controller 层进行分页查询:

```java
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;
import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    @Autowired
    private UserMapper userMapper;

    public Page<User> getUserPage(int pageNum, int pageSize, String keyword) {
        // 1. 创建分页对象，页码从 1 开始
        Page<User> page = new Page<>(pageNum, pageSize);
        
        // 2. 构建查询条件（可选）
        LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
        if (keyword != null && !keyword.isEmpty()) {
            wrapper.like(User::getUsername, keyword);
        }
        
        // 3. 执行分页查询(使用内置selectPage方法)
        Page<User> resultPage = userMapper.selectPage(page, wrapper);
        
        return resultPage;
    }
}
```


### 原理机制

1. 当 Spring Boot 项目启动时，MyBatis-Plus 会自动扫描所有标注了 `@TableName` 的实体类。
2. 利用 Java 的`反射机制`（如 Class.forName() 和 getDeclaredFields()），MyBatis-Plus 会读取实体类的类名、字段名、字段类型以及`@TableId`、`@TableField` 等注解信息。
3. 将这些元数据封装成一个核心的 TableInfo 对象。这个对象记录了表名、主键策略、字段与数据库列的映射关系等。
4. 当你定义一个接口继承 BaseMapper 时，MyBatis-Plus 会利用 JDK` 动态代理`（MapperProxy）为这个接口生成代理对象。
5. 在应用启动时，MyBatis-Plus 的 SQL 注入器会拦截 `BaseMapper` 中的通用方法（如 insert、selectById、update 等）。它根据之前解析好的 TableInfo 和内置的 SQL 模板，动态拼装出完整的 SQL 语句（例如 SELECT * FROM user WHERE id = ?）。
6. 这些动态生成的 SQL 会被封装成 MyBatis 底层的 MappedStatement 对象，并直接注册到 MyBatis 的 Configuration 中。因此，当你调用 userMapper.selectById(1L) 时，MyBatis 就能直接找到对应的 SQL 去执行，完全不需要 XML 文件。
7. 分页、乐观锁、多租户等高级功能，都是基于 MyBatis 的`插件机制（拦截器链）`实现的：
   :::info 分页原理
   当你执行分页查询时，PaginationInnerInterceptor（分页拦截器）会在 SQL 真正执行前拦截它。它会根据你传入的分页参数，自动在原有 SQL 后面追加 LIMIT 语句（针对 MySQL），并额外执行一条 COUNT 语句来获取总条数。
   :::
8. 在编写复杂查询时，我们常使用 lambdaQuery().eq(User::getAge, 18) 这样的代码，这里用到了`条件构造器`和`Lambda`表达式：
   :::info 条件构造器原理
   MyBatis-Plus 利用了 Java 8 的 LambdaMetafactory，将你传入的 User::getAge 方法引用反向解析为 SerializedLambda 对象。

   从中提取出对应的属性名（如 age），再结合 TableInfo 中的映射关系，将其转换为数据库列名（如 age 或 user_age），最终拼装成安全的、防 SQL 注入的 WHERE 条件片段。
   :::
:::tip 总结概括
MyBatis-Plus 在启动时通过`反射`摸清了你的表结构，通过`动态代理`和 `SQL 注入器`帮你写好了基础的 CRUD 代码，最后通过`拦截器`帮你处理分页、逻辑删除等复杂逻辑

:::

### 选型建议
Mybatis-Plus适合绝大多数中小型项目、后台管理系统，或者业务逻辑中 80% 都是`单表增删改查`（CRUD）的场景。

当遇到`多表复杂关联查询`、复杂报表统计，或者对 SQL 性能有极致要求的高并发核心链路时，保留原生 MyBatis 写法，直接在 Mapper XML 中手写原生 SQL 依然是最清晰、最可控的选择。

