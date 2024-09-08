# 简介

- 您在为设计统一的具备高扩展性的异常系统而烦恼吗？
- 您在为没有 Rest API 请求、响应日志而烦恼吗？
- 您在为缺乏功能强大的 Http 请求工具而烦恼吗？
- 您在为琐碎又繁琐的日志系统配置而烦恼吗？
- 您在为基本数据类型间的相互转化与参数赋默认值而烦恼吗？

如果您回答，是的！那么我非常推荐使用 `hygge-project`。

| 模块组成                      | 描述                                 |
|---------------------------|------------------------------------|
| hygge-commons             | hygge 核心对象(包括异常、业务对象)              |
| hygge-commons-spring-boot | 初始化 `HyggeSpringContext`，为其他模块提供帮助 |
| hygge-logging             | 协助简化日志框架配置，并使日志对输出 json 格式记录有良好的支持 |
| hygge-utils               | 数据的转化、校验、遍历等工具                     |
| hygge-web-toolkit         | 提供 web 应用开发模板工具与网络请求工具             |

# 主要功能

`hygge-web-toolkit` 被设计成了一个 `spring-boot` 的 `starter`。它也依赖了其他库，下列的依赖将自动被引入，您无需再手动进行配置：

- Hygge-Project
	- hygge-commons
	- hygge-commons-spring-boot
	- hygge-logging
	- hygge-utils
- Third Party Dependencies
	- spring-boot-starter-web
	- spring-boot-starter-aop
	- httpclient

在您将 `hygge-web-toolkit` 引入项目后，就获得了 `hygge-project` 的下列功能：

- 全局统一的语义化异常
- 自动进行日志框架配置，使应用对输出 `json` 格式日志有良好的支持，目前已支持的日志框架
	- logback
	- log4j
- 基于 `RestTemplate` 二次封装的网络请求工具，每个调用的 API 都可单独配置超时时间等参数、自动记录请求日志、提供便捷实用的语法糖
- 业务开发中经常会需要的一些数据校验、取值、遍历等工具
- 标准化的对外暴露端点模板工具
- 自动记录对外暴露端点的请求出入参日志

# 快速开始

- 请确保您已经为项目指定了名称，否则应用将不被允许启动。
	- 例如：您需要将 `spring.application.name` 添加到 `application.properties` 里。
	  ```properties
	  spring.application.name=xxx
	  ```
- 请确保您配置了 "-parameters" 编译参数.(如果使用了大于等于 `0.0.15` 版本的 `hygge-project`)
	- 例如：对 `pom.xml` 中的 `org.apache.maven.plugins` 进行如下配置。
	    ```xml
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.10.1</version>
				<configuration>
					<compilerArgument>-parameters</compilerArgument>
					<!-- depending on your project -->
					<source>8</source>
					<!-- depending on your project -->
					<target>8</target>
				</configuration>
			</plugin>
		```

## maven 依赖

<p align="center">
  <a href="https://search.maven.org/search?q=g:io.github.soupedog%20AND%20a:hygge-web-toolkit">
    <img alt="maven" src="https://img.shields.io/maven-central/v/io.github.soupedog/hygge-web-toolkit.svg?style=flat-square">
  </a>
</p>

```xml

<dependency>
    <groupId>io.github.soupedog</groupId>
    <artifactId>hygge-web-toolkit</artifactId>
    <version>{最新的版本}</version>
</dependency>
```

`hygge-web-toolkit` 依赖了 `spring-boot` 相关组件，但并未对 `spring-boot` 版本有强制要求，您可以通过下列任意一种方式来指定特定版本：

- `<parent/>`

```xml

<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>${你的特殊 spring-boot 版本}</version>
    <relativePath/> <!-- lookup parent from repository -->
</parent>
```

- `<dependencyManagement/>`

```xml

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>${你的特殊 spring-boot 版本}</version>
        </dependency>
        <!-- 省略其他你需要指定版本的 spring boot 组件-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <version>${你的特殊 spring-boot 版本}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

## Java 版本要求

请确保您的 java 版本不低于 `Java SDK v1.8`

***Warning：** 该项目依赖 `spring-boot` 生态，如果未来 `spring-boot` 全面放弃 java 低版本，该项目也将逐步放弃对低版本 java 的支持*

## 示例项目

最基础可运行的样例工程： [web-application-example](https://github.com/soupedog/hygge-project/tree/main/web-application-example)

# 开发者参考书

## HyggeSpringContext

`HyggeSpringContext` 是 `hygge-commons-spring-boot` 模块提供的一个上下文对象，它会在 `spring-boot` 环境中自动注册与装配，该对象用于对其他 `hygge-project` 模块提供支持。

### 运行环境

需要注意的是业务语义上，`HyggeSpringContext` 定义了应用运行环境的概念，用于区分应用的运行目的。目前定义的环境分为：

- DEV(Development)：推荐用于开发职位人员本地开发阶段调试
- SIT(System Integrate Test)：推荐用于给测试职位人员测试
- UAT(Use Acceptance Test)：推荐用于包含非技术人员的测试环境
- SIM(Simulation)：推荐用于灰度发布的拟生产环境
- PROD(Production)：推荐用于生产环境

目前环境的名称不可自定义，只能取自上述五种之一。 上述五种环境优先级从上到下依次递增，低优先级环境会被高优先级环境覆盖。

#### 指定运行环境

`hygge-project` 会根据 `spring.profiles.active` 的值大小写不敏感地自动匹配并识别环境。 举例：

- 未匹配上其他任意环境时，默认为 `DEV` 运行环境
- `spring.profiles.active=my-configuration` 当前为 `DEV` 运行环境
- `spring.profiles.active=uat` 当前为 `UAT` 运行环境
- `spring.profiles.active=uat,prod` 当前为 `PROD` 运行环境

#### 推荐的配置项管理方式

```
└─resources
        ├─application.properties
        ├─application-dev.properties
        ├─application-sit.properties
        ├─application-uat.properties
        ├─application-sim.properties
        └─application-prod.properties
```

这样就可以利用上 `spring` 配置文件特性的同时，指定 `HyggeSpringContext` 定义的应用运行环境。

例如：

- 部署到 uat 环境 `java -jar -Dspring.profiles.active=uat app.jar`
- 部署到 prod 环境 `java -jar -Dspring.profiles.active=prod app.jar`

## hygge 异常

`hygge-project` 中定义了全局统一的异常，相关代码可参见 `hygge-commons` 模块的 `hygge.commons.exceptions` 包。

### HyggeCode

`hygge-project` 的异常均含有类属性 `HyggeCode`，以此来保留统一的异常相关信息。

```java
public interface HyggeCode {
    /**
     * code 值是否允许重复
     */
    default boolean isCodeDuplicateEnable() {
        return false;
    }

    /**
     * 是否为严重问题。
     * <p/>
     * 返回 false 通常代表是入参引发的问题，有可能通过重试自愈<br/>
     * 返回 true 时需要人工介入检查，通常无法自愈
     */
    boolean isSerious();

    /**
     * 获取已脱敏可暴露给系统外部的提示信息
     */
    String getPublicMessage();

    /**
     * 获取业务标识码
     */
    <C> C getCode();

    /**
     * 用于自由拓展的额外的信息，你可以通过该属性向 HyggeCode 的接收者传递某些信息
     */
    <E> E getExtraInfo();
}
```

- `isCodeDuplicateEnable` 用于业务标识码重复性检测，如果该方法返回 `false`，意味着该异常携带的业务标识码需要全局唯一防止重复，参见 `hygge.commons.spring.validator.impl.HyggeCodeUniqueValidator`(该功能为单机检测，无法确保分布式多个实例间保持不重)。
- `serious()` 标识该异常的严重性级别，目前只分为 `严重`、`非严重`，推荐业务语义上遵循 `true` 需要人工介入检查；`false` 已知无需人工干预修复的异常。
- `getPublicMessage()` 可对外暴露的公开异常信息。应用场景例子：如果数据库操作语句执行失败，有可能会返回具体执行的 `sql` 信息，我们可以通过该方法的返回值强制用已脱敏的 "服务器正忙，请稍后再试。" 返回给客户端。
	- 如果该方法返回 `null`：意味着该异常携带的信息是无需对外保密的，`Throwable.getMessage()` 可能会直接暴露给调用方。
	- 如果该方法返回字符串：意味着该异常携带的信息是需对外保密的，应用日志里仍会忠实记录 `Throwable` 相关内容，而客户端能感知到的信息默认为 `getPublicMessage()` 的内容。
- `getCode()` 用于指定当前异常对应的业务码，`hygge.commons.exceptions.code.GlobalHyggeCode` 是 `hygge-commons` 提供的默认业务码，您可以参照它并继承 `hygge.commons.template.definition.HyggeCode` 来实现自定义的业务码 ，例如 `100` 代表 token 无效——已过期、`101` 代表 token 无效——不存在……。业务码的数据类型并未做要求，它可以是 `Integer`、`String` 或是任何您自定义的类型。当使用了自定义类型时，请确保 `hygge.commons.constant.enums.GlobalHyggeCodeEnum` 中默认业务码为数字类型的异常的业务码被进行了覆盖。
- `getExtraInfo()` 这个方法不常用，用于令异常携带额外信息，默认均为 `null`。您可以把它当做数据容器使用，便于为异常捕获者提供一些额外信息，如果有必要的话。

### 异常清单

`hygge-project` 的异常分为两大类，运行时异常和检查型异常。有相同名称前缀的异常对应的语义是相同的，它们的区别仅仅是明确告知使用者哪些必须主动捕获并处理，而哪些不需要。

举例：
`InternalException`、`InternalRuntimeException` ，下文会称他们为 `Internal*` 异常，其他异常也可照此类推。

基于 web 应用开发场景，默认提供了下列异常

| 名称         | `isCodeDuplicateEnable()` 默认值 | `serious()` 默认值 | `getPublicMessage()` 默认值 | `getCode()` 默认值                           | 备注                                        |
|------------|-------------------------------|-----------------|--------------------------|-------------------------------------------|-------------------------------------------|
| External*  | true                          | true            | "External Server Error"  | GlobalHyggeCode.EXTERNAL_SYSTEM_EXCEPTION | 用于表示当前服务调用外部依赖发生异常                        |
| Internal*  | true                          | true            | "Internal Server Error"  | GlobalHyggeCode.SERVER_END_EXCEPTION      | 用于表示当前服务内部发生未知异常或影响服务正常运行的异常              |
| Util*      | true                          | true            | "Internal Server Error"  | GlobalHyggeCode.UTIL_EXCEPTION            | 服务端内部一些工具引发的未知异常                          |
| Light*     | true                          | false           | null                     | GlobalHyggeCode.CLIENT_END_EXCEPTION      | 用于表示当前服务因客户端而引发的错误，是当前服务正常运行时意料之内的异常      |
| Parameter* | true                          | false           | null                     | GlobalHyggeCode.UNEXPECTED_PARAMETER      | 用于表示参数校验不符合预期的某种错误，通常这种错误也是服务正常运行时意料之内的异常 |

如果您有自定义异常的需求，可以参考 `example.hygge.domain.CustomSystemCode` 先自定义业务码，再创建 `HyggeException` 、 `HyggeRuntimeException` 的实现类来自定义异常。

## 日志框架自动装配

`hygge-logging` 包会为您再次自动配置日志框架，您仅需几个配置项，即可对输出 `json` 格式日志提供良好的支持。

### 引入方式

#### logback 模式

`logback` 模式是 `hygge-web-toolkit` 的默认值，引入 `hygge-web-toolkit` 后无需额外操作。

#### log4j 模式

您需要确保项目中日志框架只存在 `log4j`，下面提供一个 `pom.xml` 参考示例

```xml

<dependencies>
    <dependency>
        <groupId>io.github.soupedog</groupId>
        <artifactId>hygge-web-toolkit</artifactId>
        <version>${hygge.version}</version>
        <exclusions>
            <exclusion>
                <artifactId>hygge-logging-logback</artifactId>
                <groupId>io.github.soupedog</groupId>
            </exclusion>
        </exclusions>
    </dependency>
    <dependency>
        <groupId>io.github.soupedog</groupId>
        <artifactId>hygge-logging-log4j</artifactId>
        <version>${hygge.version}</version>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-log4j2</artifactId>
        <version>${spring.boot.version}</version>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <version>${spring.boot.version}</version>
        <exclusions>
            <exclusion>
                <artifactId>spring-boot-starter-logging</artifactId>
                <groupId>org.springframework.boot</groupId>
            </exclusion>
        </exclusions>
    </dependency>
</dependencies>
```

### 参数列表

可以尝试自行查阅 `hygge.logging.configuration.HyggeLogConfiguration`

#### 公共配置项

| 配置项                                   | 备注                                                                                                                                                               | 默认值                                                                                                                    |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| hygge.logging.enable                  | 是否开启自动配置日志功能。`hygge-logging` 日志自动装配发生在其他常规配置方案之后，并会对已存在的日志配置进行覆盖。所以关闭 `hygge-logging` 时，您其他的日志配置将重新生效，例如 `logback.xml`                                           | `true`                                                                                                                 |
| hygge.logging.projectName             | 日志输出时的固定字符串之一，通常用于描述当前应用所属的大组别名称                                                                                                                                 | `"hygge"`                                                                                                              |
| hygge.logging.appName                 | 日志输出时的固定字符串之一，通常用于描述当前应用名称                                                                                                                                       | `${spring.application.name}`                                                                                           |
| hygge.logging.version                 | 日志输出时的固定字符串之一，通常用于描述当前应用版本号                                                                                                                                      | `"1.0.0"`                                                                                                              |
| hygge.logging.rootOverride.enable     | 用于指定非自身业务代码的日志配置是否需用 `hygge-logging` 配置的值去覆盖。若进行未覆盖，则 `hygge-logging` 不会对非自身业务代码模块的日志进行自动装配                                                                      | `true`                                                                                                                 |
| hygge.logging.scope.paths             | 用于标记哪些包是自定义的业务代码，建议指定的包路径 `hygge.*`、 `你的业务代码包路径` 。该配置项的使用方法可参考 `spring` 提供的 `logging.leve`                                                                       | 无默认值，`true` 代表激活该配置                                                                                                    |
| hygge.logging.pattern.colorful.enable | 是否开启彩色日志输出(如果控制台等视图层支持彩色的话)                                                                                                                                      | 与 `hygge` 环境有关，`DeploymentEnvironmentEnum.DEV` 为 `true`，其他环境默认为 `false`                                                |
| hygge.logging.pattern.root            | 指定非自定义业务代码日志的格式。无特殊需求时无需配置该参数，该参数会使 `hygge.logging.pattern.colorful.enable`、`hygge.logging.pattern.jsonType.enable`、`hygge.logging.pattern.converter.mode` 等参数失效 | `hygge-logging` 会根据您提供的 `hygge-logging` 配置项自动生成                                                                        |
| hygge.logging.pattern.hygge           | 指定自定义业务代码日志的格式。无特殊需求时无需配置该参数，该参数会使 `hygge.logging.pattern.colorful.enable`、`hygge.logging.pattern.jsonType.enable`、`hygge.logging.pattern.converter.mode` 等参数失效  | `hygge-logging` 会根据您提供的 `hygge-logging` 配置项自动生成                                                                        |
| hygge.logging.pattern.jsonType.enable | 日志输出是否采用 `json` 格式                                                                                                                                               | `false`                                                                                                                |
| hygge.logging.pattern.converter.mode  | 日志输出内容的转换器，处理一些特殊字符。可选值见 `hygge.logging.enums.ConverterModeEnum`                                                                                                 | 与 `hygge` 环境有关，`DeploymentEnvironmentEnum.DEV` 为 `ConverterModeEnum.DEFAULT`，其他环境默认为 `ConverterModeEnum.JSON_FRIENDLY` |
| hygge.logging.output.mode             | 日志输出目标。可选值见 `hygge.logging.enums.OutputModeEnum`                                                                                                                 | 与 `hygge` 环境有关，`DeploymentEnvironmentEnum.DEV` 为 `OutputModeEnum.CONSOLE`，其他环境默认为 `OutputModeEnum.FILE`                |

#### logback 独占配置项

| 配置项                                                 | 备注                                                                                                                       | 默认值       |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|-----------|
| hygge.logging.logback.pattern.fileNamePattern.root  | 日志输出目标为 `OutputModeEnum.FILE` 时，才需要的参数。指定非业务日志的日志文件输出完整路径。日志文件按时间滚动通过该参数指定，如： `D:\\var\\log\\root-%d{yyyy-MM-dd}.%i.log` |           |
| hygge.logging.logback.pattern.fileNamePattern.hygge | 日志输出目标为 `OutputModeEnum.FILE` 时，才需要的参数。指定业务日志的日志文件输出完整路径。日志文件按时间滚动通过该参数指定，如： `D:\\var\\log\\hygge-%d{yyyy-MM-dd}.%i.log` |           |
| hygge.logging.logback.pattern.file.maxSize          | 日志输出目标为 `OutputModeEnum.FILE` 时，才需要的参数。指定日志文件大小最大值，超出则自动新建文件滚动保存                                                         | `2MB`     |
| hygge.logging.logback.pattern.file.maxHistory       | 日志输出目标为 `OutputModeEnum.FILE` 时，才需要的参数。指定日志归档文件最大保留数量( 示例：如果配置的按月滚动 `1` 代表保留一个月，按日滚动则代表保留一天)                             | `0` 即永久保存 |

#### log4j 独占配置项

| 配置项                                      | 备注                                                               | 默认值                         |
|------------------------------------------|------------------------------------------------------------------|-----------------------------|
| hygge.logging.log4j.pattern.file.path    | 日志输出目标为 `OutputModeEnum.FILE` 时，才需要的参数。指定日志文件输出目录的路径             |                             |
| hygge.logging.log4j.pattern.file.maxSize | 日志输出目标为 `OutputModeEnum.FILE` 时，才需要的参数。指定日志文件大小最大值，超出则自动新建文件滚动保存 | `2MB`                       |
| hygge.logging.log4j.pattern.file.cron    | 日志输出目标为 `OutputModeEnum.FILE` 时，才需要的参数。指定日志文件按时间滚动的定时表达式         | `0 0 0 * * ? `   即每天的 00:00 |

## 暴露端点模板接口

`hygge-web-toolkit` 基于 `AOP` 对 `Spring-MVC` 暴露端点的标准方式进行了扩展，你仅需在常规 `Controller` 层业务代码上进行小幅度改造便可令 `hygge-web-toolkit` 特性生效。

改造要求：

- `Controller` 层业务代码类实现 `HyggeController<ResponseEntity<?>>` 接口
- 端点暴露基于下列注解之一 `@GetMapping`、`@PostMapping`、`@PatchMapping`、`@PutMapping`、`@DeleteMapping`
- 端点暴露的对应函数基于 `HyggeController` 提供的语法糖 `success()`、`fail()` 等方法对返回值进行包装

你将得到的能力：

- 被暴露端点的请求出入参自动在同一条日志中记录，包含出入参、调用总耗时等信息。记录日志不打断原业务逻辑，如果仅记录日志阶段抛出异常，端点调用方仍能正常进行业务，对异常无感知。
  ```text
  2023-02-15 23:05:28.108  INFO 1504 --- [io-8080-exec-10] h.w.u.l.d.BaseControllerLogHandler       : ControllerLog:{"type":"POST","path":"/logConfig/user/annotation","input":{"user":{"uid":"123If77rp","userName":"string","pw":"string"},"prefix":"123"},"output":{"code":200,"main":{"uid":"123If77rp","userName":"string","pw":"string"}},"cost":13}
  ```
- 每个暴露端点的 `HttpCode` 值可以通过业务代码，实时调整
- 规范化的出参数据结构，详情参见 `hygge.web.template.HyggeControllerResponse`，样例如下：
  ```json
  {
  "code": 400,
  "msg": "模拟轻量型运行时异常",
  "main": {}
  }
  ```

**Tips：** `cost` 为请求耗时(毫秒)

#### 简单基准测试

比较了编码式记录日志与基于 AOP 实现的自动记录日志耗时开销差异 ———— 无明显差别

相关代码可见 `web-application-example` 模块 `test` 目录下的 `example.hygge.controller` 包下 

|     | 原始方案耗时(ms) | HyggeAutoLog 耗时(ms) |
|-----|------------|---------------------|
| 第一次 | 7068       | 6123                |
| 第二次 | 6716       | 6234                |
| 第三次 | 6183       | 6863                |
| 第四次 | 6298       | 6822                |
| 第五次 | 6362       | 6092                |
| 平均值 | 6525.4     | 6426.8              |

### 配置项

| 配置项                                           | 备注                                     | 默认值                             |
|-----------------------------------------------|----------------------------------------|---------------------------------|
| hygge.web-toolkit.controller.log.autoRegister | 是否对 `HyggeController` 的实现类全局开启端点自动日志功能 | `true`                          |
| hygge.web-toolkit.controller.log.aspectOrder  | 端点自动日志功能基于 AOP 实现，该参数可以指定切面优先级         | `Ordered.LOWEST_PRECEDENCE - 2` |

### 调整自动日志相关代码示例

#### 为 `/testAPI` 端点禁用出入参日志，而其他端点启用

仅需单独为 `/testAPI` 端点追加 `@ControllerLog(enable = false)`，其他端点无需操作

```java

@GetMapping("/testAPI")
@ControllerLog(enable = false)
public ResponseEntity<?> testAPI(Object requestEntity) {
    return success();
}
```

#### 为 `/testAPI` 忽略入参 `requestEntity2`

```java

@GetMapping("/testAPI")
@ControllerLog(ignoreParamNames = {"requestEntity2"})
public ResponseEntity<?> testAPI(Object requestEntity, Object requestEntity2) {
    return success();
}
```

#### 脱敏，仅记录出入参中的部分字段

```java
/**
 * 此处演示的是通过注解配置 ControllerLog 日志脱敏不展示 prefix 和 password
 * <p>
 * outputParamExpressions 中出现 "main" 是因为： {@link HyggeController#success(Object)} 默认返回的是 {@link HyggeControllerResponse} 类型，所以表达式是在访问 {@link HyggeControllerResponse} 实例
 */
@ControllerLog(
        // @HyggeExpression 优先级低于 ignoreParamNames 中指定的参数
        ignoreParamNames = {"prefix"},
        inputParamGetExpressions = {
                @HyggeExpressionForInputFunction(rootObjectName = "user", name = "change-uid", value = "uid"),
                @HyggeExpressionForInputFunction(rootObjectName = "user", name = "change-userName", value = "userName"),
//                    @HyggeExpressionForInputFunction(rootObjectName = "prefix", name = "change-prefix", value = "#this")
        },
        outputParamExpressions = {
                @HyggeExpressionForOutputFunction(name = "change-uid-response", value = "main == null ? null : main.uid"),
                @HyggeExpressionForOutputFunction(name = "change-userName-response", value = "main == null ? null : main.userName")
        }
)
@PostMapping("/logConfig/user/annotation")
public ResponseEntity<?> createUserAnnotation(@RequestBody User user,
                                              @RequestParam(value = "prefix", required = false) String prefix) {
    String randomUid = randomHelper.getRandomString(6, StringCategoryEnum.A_Z, StringCategoryEnum.a_z, StringCategoryEnum.NUMBER);

    if (parameterHelper.isNotEmpty(prefix)) {
        randomUid = prefix.concat(randomUid);
    }
    user.setUid(randomUid);

    return success(user);
}
```

注解生效前日志样例

```text
2023-02-15 23:05:28.108  INFO 1504 --- [io-8080-exec-10] h.w.u.l.d.BaseControllerLogHandler       : ControllerLog:{"type":"POST","path":"/logConfig/user/annotation","input":{"user":{"uid":"123If77rp","userName":"string","pw":"string"},"prefix":"123"},"output":{"code":200,"main":{"uid":"123If77rp","userName":"string","pw":"string"}},"cost":13}
```

注解生效后日志样例

```text
2023-02-15 23:07:17.349  INFO 1504 --- [nio-8080-exec-6] h.w.u.l.d.BaseControllerLogHandler       : ControllerLog:{"type":"POST","path":"/logConfig/user/annotation","input":{"change-uid":"string","change-userName":"string"},"output":{"change-userName-response":"string","change-uid-response":"456sB63G6"},"cost":3}
```

## 工具包

### UtilsCreator

未避免工具的重复创建与规范工具的使用，`hygge-project` 提供了单例对象 `hygge.utils.UtilsCreator` 来提供 `hygge.utils.HyggeUtil` 接口对象的构造能力。

如果您想快速获得一个 `hygge.utils.HyggeUtil` 默认实例，类似下面的代码您将会经常使用：

```java
ParameterHelper parameterHelper = UtilsCreator.INSTANCE.getDefaultInstance(ParameterHelper.class);
CollectionHelper collectionHelper = UtilsCreator.INSTANCE.getDefaultInstance(CollectionHelper.class);
```

如果您希望为自己的业务对象快速导入常见的 `hygge.utils.HyggeUtil`，减少繁琐的类内部属性定义，您可以令业务类直接继承 `hygge.web.template.HyggeWebUtilContainer` ，常用工具将以 `protect` 的方式传递给子类。

### 工具的自定义扩展

`hygge.utils.HyggeUtil` 已被有意设计为便于扩展的，通常主体功能会包含在 `hygge.utils.base` 包下，您只需继承该包下的基类，便可快速实现默认工具的大多数功能，并可根据自身要求按需重写特定方法而扩展出自定义的工具。接下来我们以 `TimeHelper` 为例，演示一下如何扩展。

假设我们部署的应用在东七区，那么我们应用展示的时间戳应以东七区为标准。又因为默认的 `TimeHelper` 指定了时区为东八区，所以我们需要自定义一个新的 `TimeHelper`

```java
import hygge.utils.base.BaseTimeHelper;

import java.time.ZoneOffset;

public class MyTimeHelper extends BaseTimeHelper {
    @Override
    public void initZoneOffset() {
        // 默认 时区调整为东七区
        defaultZoneOffset = ZoneOffset.of("+7");
    }
}
```

如果我们想创建 `MyTimeHelper` 的实例，我们可以使用下方代码

```java
MyTimeHelper myTimeHelper = UtilsCreator.INSTANCE.createHelper(MyTimeHelper.class);
```

### hygge-utils-core

这里存放着不需要第三方依赖仅凭 JDK 本身即可实现的工具，他们将成为业务代码的好帮手。

#### ParameterHelper

用于解决参数的类型转化与简单校验，详情可参见 `hygge.utils.definitions.ParameterHelper`，其中有较为详尽的 `javadoc`。

它支持 `Object` 转化为 `String`、`Byte`、`Short`、`Integer`、`Long`、`Float`、`Double`、`BigDecimal`、`Boolean`

常见用法：

```java
public static void main() {
    ParameterHelper parameterHelper = UtilsCreator.INSTANCE.getDefaultInstance(ParameterHelper.class);

    Object target = "123";

    String stringResult;
    Integer integerResult;
    BigDecimal bigDecimalResult;

    parameterHelper.objectNotNull("score", target);

    boolean isEmpty = parameterHelper.isEmpty(target);

    stringResult = parameterHelper.string(target);

    stringResult = parameterHelper.stringNotEmpty("一个允许为空或在 6~32 闭区间的待校验的参数名称", target, 6, 32);

    stringResult = parameterHelper.stringOfNullable(target, "如果 target 为空的默认值");

    integerResult = parameterHelper.integerFormatNotEmpty("一个不可为空且只允许 6~32 闭区间的待校验的参数名称", target, 6, 32);

    integerResult = parameterHelper.integerFormatNotEmpty(target, 6, 32, "目标为空或无法转化为整数类型或不在 6~32 闭区间内的自定义异常信息");

    integerResult = parameterHelper.integerFormat(target, 6, "目标允许为空，默认为 6 却不为空且无法转化为整数类型的自定义异常信息");

    bigDecimalResult = parameterHelper.bigDecimalFormat("score", parameterHelper.string(target), 2, RoundingMode.HALF_UP);
}
```

#### CollectionHelper

用于解决容器的简洁创建与遍历，详情可参见 `hygge.utils.definitions.CollectionHelper`，其中有较为详尽的 `javadoc`。

常见用法：

```java
public static void main() {
    CollectionHelper collectionHelper = UtilsCreator.INSTANCE.getDefaultInstance(CollectionHelper.class);

    ArrayList<Object> 不定参数方式快速构造的容器 = collectionHelper.createCollection(new Object(), new Object(), new Object());
    HashSet<Object> 不定参数方式快速构造不可重复容器 = collectionHelper.createUniqueCollection(new Object(), new Object(), new Object());

    collectionHelper.collectionNotEmpty("不定参数方式快速构造的容器", 不定参数方式快速构造的容器);
    // 从一种容器中提取元素信息并生成新的元素组成新的容器未演示，本质上是语法糖，有兴趣可参考其 `javadoc`
}
```

#### TimeHelper

用于处理 UTC 毫秒级时间戳与常见字符串形式时间戳相互转化，详情可参见 `hygge.utils.definitions.TimeHelper`，其中有较为详尽的 `javadoc`。

常见用法：

```java
public static void main() {
    // DefaultTimeHelper 默认时区为 Java 运行环境时区
    TimeHelper timeHelper = UtilsCreator.INSTANCE.getDefaultInstance(TimeHelper.class);

    // UTC 毫秒级时间戳转化为如 2021-08-22T22:22:05.000+0800 的形式(未主动指定结果对应的时区时，会将结果的时区识别为默认时区)
    String stringTs = timeHelper.format(System.currentTimeMillis(), DateTimeFormatMode.DateTimeFormatModeEnum.DEFAULT_ZONE);

    // UTC 毫秒级时间戳转化为如 2020-12-3 04:18:28 的形式，字符串对应的时间戳指定为东九区时间
    stringTs = timeHelper.format(System.currentTimeMillis(), DateTimeFormatMode.DateTimeFormatModeEnum.DEFAULT, ZoneOffset.of("+9"));

    // 将 "2020-12-3 04:00:00" 认定为默认时区时间，并将其转化为 UTC 毫秒级时间戳
    long ts = timeHelper.parse("2020-12-3 04:00:00", DateTimeFormatMode.DateTimeFormatModeEnum.DEFAULT);
    // 将 "2020-12-3 04:00:00" 认定为东七区时间，并将其转化为 UTC 毫秒级时间戳
    ts = timeHelper.parse("2020-12-3 04:00:00", DateTimeFormatMode.DateTimeFormatModeEnum.DEFAULT, ZoneOffset.of("+7"));
}
```

#### RandomHelper

用于处理随机数字、字符生成，详情可参见 `hygge.utils.definitions.RandomHelper`，其中有较为详尽的 `javadoc`。

常见用法：

```java
public static void main() {
    RandomHelper randomHelper = UtilsCreator.INSTANCE.getDefaultInstance(RandomHelper.class);
    // 生成一个 1~100 闭区间的随机数
    Integer randomInteger = randomHelper.getRandomInteger(1, 100);

    // 可重复地生成四位字符(允许出现 数字、大写字母 A~Z、小写字母 a~z)
    String randomString = randomHelper.getRandomString(4, StringCategoryEnum.NUMBER, StringCategoryEnum.A_Z, StringCategoryEnum.a_z);
}
```

***Tips：** 数字 `0`，大小写字母 `O`、`o` 人的肉眼不易区分，默认的 `RandomHelper` 会将上述三种字符替换成 `2`、`X`、`x`以防止混淆*

#### RandomUniqueGenerator

用于处理全局唯一 id 的生成，默认实现的原理是 `雪花算法`

`SnowFlakeGenerator` 用 long 标识一个 id，并可以便捷地修改雪花 ID 生成模板，其模板可描述为 ：
64 位除去最左边的正负符号位，右侧可自定义的 63 位 = `(part1 + part2 + sequencePart + tsPart)
0 - part1 - part2 - sequencePart - tsPart`

详细情况请自行阅读 `hygge.utils.impl.SnowFlakeGenerator`

常见用法：

```java
RandomUniqueGenerator randomUniqueGenerator = UtilsCreator.INSTANCE.getDefaultInstance(RandomUniqueGenerator.class);
long key = randomUniqueGenerator.createKey();
```

事实上，上述方案只适合于单节点服务器，因为创建的实例初始化配置完全一致，进而会引发 id 重复，见 `hygge.utils.impl.SnowFlakeGenerator#createDefaultConfig()`。多节点部署时，只能通过带参构造方法来创建实例，为不同实例调整 `part1`、`part2` 的实际值，就像下面这样：

```java
// part1 占 4 位 part2 占 4 位 同时刻计数器占 6 位 时间戳占余下的 49 位   part1、part2 实际值均为 1
RandomUniqueGenerator randomUniqueGenerator = new SnowFlakeGenerator(1664596800000L, 4, 4, 6, 1, 1);
long key = randomUniqueGenerator.createKey();
```

### hygge-utils-json

最初的设计上有意向支持多种 `json` 序列化库，但在实际开发过程中逐渐放弃了该愿景。目前只提供了基于 `jackson` 的实现，即 `hygge-utils-json-jackson` 模块。

值得一提的是，因为 `jackson` 也是 `spring-boot-starter-web` 中默认的 `json` 处理工具，所以我们无需再引入额外的 `json` 处理工具。

#### 序列化与反序列化

```java
public static void main() {
    // 序列化结果不会保留缩进换行等信息，尽可能缩小内容大小
    JsonHelper<?> jsonHelper = UtilsCreator.INSTANCE.getDefaultJsonHelperInstance(false);
    // 序列化的结果会自动处理换行缩进，方便人来看
    JsonHelper<?> jsonHelperIndent = UtilsCreator.INSTANCE.getDefaultJsonHelperInstance(true);

    String json = jsonHelper.formatAsString(new User());

    User user = jsonHelper.readAsObject(json, User.class);

    // 反序列化有复杂泛型的对象
    TypeReference<HashMap<String, User>> classInfo = new TypeReference<HashMap<String, User>>() {
    };
    HashMap<String, User> map = jsonHelper.readAsObjectWithClassInfo("{\"key\":{\"name\":\"张三\"}}", classInfo);
}
```

#### HyggeLogInfoObject

基于 `jackson` 我们为日志输出提供了一个特殊功能，如果 java 对象实现了 `HyggeLogInfoObject` 接口，那么在部分 `hygge-project` 组件中，该对象实例会有特殊的方法来记录日志。目前支持该功能的组件：

- 端点请求出入参日志
- HttpHelper 请求出入参日志

如果我们有下列一个 `LoginInfo` 类

```java
import hygge.commons.templates.core.HyggeLogInfoObject;
import lombok.Getter;
import lombok.Setter;

@Setter
@Getter
public class LoginInfo implements HyggeLogInfoObject {
    private String account;
    private String password;
    private long ts;

    @Override
    public String toJsonLogInfo() {
        return "{\"account\":\"" + account + "\",\"ts\":" + ts + "}";
    }
}
```

那么，它在 `JsonHelper` 等 `json` 处理工具序列化时，没有任何特殊行为，和实现 `HyggeLogInfoObject` 接口前并无区别。

但在对 `HyggeLogInfoObject` 有特殊支持的自动日志功能中，该对象在日志中的序列化结果内容将被 `toJsonLogInfo()` 的返回值替换，可以很方便地实现在日志中隐藏一些敏感属性和屏蔽一些如文件对象之类不便序列化的属性

### HttpHelper

该组件包含在 `hygge-web-toolkit` 模块中，是基于 `RestTemplate` 二次封装的网络请求工具，提供了丰富的语法糖，让您轻松应对业务开发中遇到的对外发起网络请求的场景。

特性：

- 可自动记录请求出入参日志
- 足够小的配置项隔离粒度，您可以为每个单独的网络请求配置独立的配置项，去调整网络超时时间、出入参日志类型等

#### 配置项

| 配置项                                                      | 备注                                                                                                                                | 默认值                               |
|----------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|-----------------------------------|
| hygge.utils.httpHelper.default.autoRegister              | 是否自动将 `HttpHelper` 默认实例注册到 `Spring` ，以便您通过 `@Autowired` 等方式获取 `HttpHelper` 实例。详情可见 `hygge.web.config.HttpHelperAutoConfiguration` | `true`                            |
| hygge.utils.httpHelper.default.ignoreSSL                 | 若未明确指定网络请求相关配置项时，将使用默认配置。默认是否忽略 `https` 请求证书校验                                                                                    | `false`                           |
| hygge.utils.httpHelper.default.logType                   | 若未明确指定网络请求相关配置项时，将使用默认配置。默认自动日志的类型，可选项见 `hygge.web.utils.http.configuration.inner.HttpLogType`                                    | `HttpLogType.NO_RESPONSE_HEADERS` |
| hygge.utils.httpHelper.default.connection.connectTimeOut | 若未明确指定网络请求相关配置项时，将使用默认配置。默认的连接创建超时时间                                                                                              | `10S`                             |
| hygge.utils.httpHelper.default.connection.readTimeOut    | 若未明确指定网络请求相关配置项时，将使用默认配置。默认的请求读取超时时间                                                                                              | `60S`                             |
| hygge.utils.httpHelper.default.connection.maxTotal       | 若未明确指定网络请求相关配置项时，将使用默认配置。该 `HttpHelper` 实例最大并发请求数                                                                                 | `400`                             |
| hygge.utils.httpHelper.default.connection.maxPerRoute    | 若未明确指定网络请求相关配置项时，将使用默认配置。该 `HttpHelper` 实例单个域下最大并发请求数                                                                             | `200`                             |

#### 使用示例

下方提到的 `YourRequestEntity.class`、`ApiResponse.class` 是简单的 `POJO`，根据您的业务随时变更

```java
import hygge.domain.RestApiRequest;
import hygge.domain.RestApiResponse;
import hygge.web.utils.http.bo.HttpResponse;
import hygge.web.utils.http.configuration.HttpHelperRequestConfiguration;
import hygge.web.utils.http.configuration.inner.HttpLogType;
import hygge.web.utils.http.impl.DefaultHttpHelper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.util.LinkedMultiValueMap;
import org.springframework.util.MultiValueMap;

/**
 * @author Xavier
 * @date 2023/1/12
 */
@Component
public class RestClient {
    @Autowired
    private DefaultHttpHelper httpHelper;

    public void requestGetApi() {
        HttpResponse<Void, RestApiResponse> responseTemp = httpHelper.get("https://www.testapi.com", RestApiResponse.class);

        if (responseTemp.isSuccess()) {
            // 如果 HTTP Status Code 是 200
            RestApiResponse response = responseTemp.getData();

        } else {
            // 如果 HTTP Status Code 不是 200
        }
    }

    public void requestPostApi() {
        HttpResponse<RestApiRequest, RestApiResponse> responseTemp = httpHelper.post("https://www.testapi.com",
                httpHelper.newHeaderWithBasicAuth("name", "password", MediaType.APPLICATION_JSON),
                new RestApiRequest(),
                RestApiResponse.class);

        if (responseTemp.expected(HttpStatus.OK, HttpStatus.ACCEPTED)) {
            // 如果 HTTP Status Code 是 200/202 的任意一种
            RestApiResponse response = responseTemp.getData();
        } else {
            // 如果 HTTP Status Code 不是 200/202 的任意一种
        }
    }

    public void requestWithConfiguration() {
        // 改接口关闭出入参日志，忽略 https 证书验证，连接、读取超时时间均为 1 s
        HttpHelperRequestConfiguration configuration = new HttpHelperRequestConfiguration(HttpLogType.NONE, true, 1000, 1000);

        HttpResponse<RestApiRequest, RestApiResponse> responseTemp = httpHelper.sendRequest(configuration, "https://www.testapi.com",
                HttpMethod.PUT,
                httpHelper.newDefaultHeaders(),
                new RestApiRequest(),
                String.class,
                RestApiResponse.class);
    }

    public void downloadFile() {
        HttpResponse<Void, byte[]> response = httpHelper.sendRequest(null, "https://www.testapi/test.png", HttpMethod.GET, httpHelper.newDefaultHeaders(), null, byte[].class, byte[].class);
    }

    public void uploadFile() {
        MultiValueMap<String, Object> requestBody = new LinkedMultiValueMap<>();
        // requestBody 赋值过程省略，和 RestTemplate resource 方式完全一致

        // 改接口关闭出入参日志，忽略 https 证书验证，连接、读取超时时间均为 1 s
        HttpHelperRequestConfiguration configuration = new HttpHelperRequestConfiguration(HttpLogType.NONE, true, 1000, 1000);

        HttpResponse<MultiValueMap<String, Object>, RestApiResponse> responseTemp = httpHelper.sendRequest(configuration, "https://www.testapi.com", HttpMethod.POST, httpHelper.newDefaultHeaders(), requestBody, String.class, RestApiResponse.class);
    }
}
```
