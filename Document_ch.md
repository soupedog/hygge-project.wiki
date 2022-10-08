# 简介

本项目是一个开箱即用，为 java web 应用开发提供常用的工具与模板的库，它使用起来和 ``spring-boot-starter-web`` 极其相似。

``hygge-project`` 包括下列子模块：

- hygge-commons：hygge 核心对象(包括异常、业务对象)
- hygge-commons-spring-boot：初始化 ``HyggeSpringContext``，为其他模块提供帮助
- hygge-logging：协助简化日志框架配置，并使日志对输出 json 格式记录有良好的支持
- hygge-utils： 数据的转化、校验、遍历等工具
- hygge-web-toolkit：提供 web 应用开发模板工具与网络请求工具

``hygge-web-toolkit`` 是 ``hygge-project`` 中最核心的库，它聚合了 ``hygge-commons``、``hygge-commons-spring-boot``、``hygge-logging``、``hygge-utils`` 模块。一旦您为自己的项目引入了 ``hygge-web-toolkit``，您就获取到了 ``hygge-project`` 的绝大多数特性。

***Tips：** 引入 ``hygge-web-toolkit`` 后，会自动引入 ``spring-boot-starter-web``，无需额外配置*

## 主要功能

现阶段，只需引入 ``hygge-web-toolkit`` 即可获得 ``hygge-project`` 的下列功能：

- 全局统一的语义化异常
- 自动进行日志框架配置，使应用对输出 ``json`` 格式日志有良好的支持，目前已支持的日志框架
  - logback
  - log4j
- 基于 ``RestTemplate`` 二次封装的网络请求工具，每个调用的 API 都可单独配置超时时间等参数、自动记录请求日志、提供便捷实用的语法糖
- 业务开发中经常会需要的一些数据校验、取值、遍历等工具
- 标准化的对外暴露端点模板工具
- 自动记录对外暴露端点的请求出入参日志

# 示例项目

最基础可运行的样例工程可参见 [web-application-example](https://github.com/soupedog/hygge-project/tree/main/web-application-example)

# 快速开始

请确保您已经为项目指定了名称，例如：
在 ``application.properties`` 里，您已经添加了

```properties
spring.application.name=xxx
```

## Java 版本要求

请确保您的 java 版本不低于 ``Java SDK v1.8``

***Warning：** 该项目依赖 ``spring-boot`` 生态，如果未来 ``spring-boot`` 全面放弃 java 低版本，该项目也将逐步放弃对低版本 java 的支持*

## maven 依赖

```xml
<dependency>
  <groupId>io.github.soupedog</groupId>
  <artifactId>hygge-web-toolkit</artifactId>
  <version>0.0.1</version>
</dependency>
```

``hygge-web-toolkit`` 依赖了 ``spring-boot`` 相关组件，但并未对 ``spring-boot`` 版本有强制要求，您可以通过如 ``<parent/>`` 的方式在 ``.pom`` 中来主动指定，就像下面一样

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>2.7.4</version>
  <relativePath/> <!-- lookup parent from repository -->
</parent>
```

# 开发者参考书

## HyggeSpringContext

``HyggeSpringContext`` 是 ``hygge-commons-spring-boot`` 模块提供的一个上下文对象，它会在 ``spring-boot`` 环境中自动注册与装配，该对象用于对其他 ``hygge-project`` 模块提供支持。

### 运行环境

需要注意的是业务语义上，``HyggeSpringContext`` 定义了应用运行环境的概念，用于区分应用的运行目的。目前定义的环境分为：

- DEV(Development)：推荐用于开发职位人员本地开发阶段调试
- SIT(System Integrate Test)：推荐用于给测试职位人员测试
- UAT(Use Acceptance Test)：推荐用于包含非技术人员的测试环境
- SIM(Simulation)：推荐用于灰度发布的拟生产环境
- PROD(Production)：推荐用于生产环境

目前环境的名称不可自定义，只能取自上述五种之一。 上述五种环境优先级从上到下依次递增，低优先级环境会被高优先级环境覆盖。

#### 指定运行环境

``hygge-project`` 会根据 ``spring.profiles.active`` 的值大小写不敏感地自动匹配并识别环境。 举例：

- 未匹配上其他任意环境时，默认为 ``DEV`` 运行环境
- ``spring.profiles.active=my-configuration`` 当前为 ``DEV`` 运行环境
- ``spring.profiles.active=uat`` 当前为 ``UAT`` 运行环境
- ``spring.profiles.active=uat,prod`` 当前为 ``PROD`` 运行环境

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

这样就可以利用上 ``spring`` 配置文件特性的同时，指定 ``HyggeSpringContext`` 定义的应用运行环境。

例如：

- 部署到 uat 环境 ``java -jar -Dspring.profiles.active=uat app.jar``
- 部署到 prod 环境 ``java -jar -Dspring.profiles.active=prod app.jar``

## hygge 异常

``hygge-project`` 有全局的统一异常定义，相关代码可参见 ``hygge-commons`` 模块的 ``hygge.commons.exceptions`` 包。

这些异常分为两大类，运行时异常和检查型异常。有相同名称前缀的异常都是类似的，仅仅是明确告知使用者哪些必须主动捕获并处理，而哪些不需要。

举例：
``InternalException``、``InternalRuntimeException`` ，下文会称他们为 ``Internal*`` 异常

### HyggeCode

每一个 ``hygge-project`` 定义的异常都具备返回 ``HyggeCode`` 的能力

```java
public interface HyggeCode<C, E> {
    boolean serious();
    String getPublicMessage();
    <Co> Co getCode();
    <Ex>Ex getExtraInfo();
}
```

- ``serious()`` 用于告知异常的捕获者，这个异常是可以自愈还是需要开发人员人工介入检查的，如果返回 ``false`` ，那么则认为这个异常应用正常运行时符合预期的异常，不代表应用功能不可用。
- ``getPublicMessage()`` 用于隐藏异常原始信息，并指定已脱敏可对外暴露的公开信息。应用场景例子：如果数据库操作语句执行失败，有可能会返回具体执行的 ``sql`` 信息，我们可以通过这个强制用已脱敏的 "服务器正忙，请稍后再试。" 返回给客户端。
  - 如果该方法返回 ``null``：意味着该异常携带的信息是无需对外保密的，``Throwable.getMessage()`` 可能会直接暴露给调用方。
  - 如果该方法返回字符串：意味着该异常携带的信息是需对外保密的，应用日志里仍会忠实记录 ``Throwable.getMessage()`` 内容，但对客户端暴露的信息默认为 ``getPublicMessage()`` 返回的信息。
- ``getCode()`` 用于指定当前异常对应的业务码，``hygge.commons.exceptions.code.GlobalHyggeCode`` 是 ``hygge-commons`` 提供的默认业务码，您可以参照它来实现自定义的业务码 ，例如 100 代表 token 无效——已过期、101 代表 token 无效——不存在……。 当然，"业务码" 的数据类型并未做要求，它可以是 Integer、String 或是任何您自定义的类型。
- ``getExtraInfo()`` 这个方法不常用，用于令异常可携带除字符串以外的额外信息，默认均为 ``null``。您可以把它当做 ``Context`` 容器使用，便于为异常捕获者提供一些额外信息，如果需要的话。

### 异常清单

基于 web 应用开发场景，默认提供了下列异常

| 名称    | ``serious()`` 默认值 | ``getPublicMessage()`` 默认值 | ``getCode()`` 默认值 | 备注                                        |
| --- | --- | ------ | ------ | ------------ |
| External* | true              | "External Server Error"    |          GlobalHyggeCode.EXTERNAL_SYSTEM_EXCEPTION                  | 用于表示当前服务调用外部依赖发生异常                        |
| Internal* | true              | "Internal Server Error"    |          GlobalHyggeCode.SERVER_END_EXCEPTION                  | 用于表示当前服务内部发生未知异常或影响服务正常运行的异常              |
| Util* | true              | "Internal Server Error"                       |          GlobalHyggeCode.UTIL_EXCEPTION                  | 服务端内部一些工具引发的未知异常                          |
| Light* | false             | null                       |          GlobalHyggeCode.CLIENT_END_EXCEPTION                  | 用于表示当前服务因客户端而引发的错误，是当前服务正常运行时意料之内的异常      |
| Parameter* | false             | null                       |          GlobalHyggeCode.UNEXPECTED_PARAMETER                  | 用于表示参数校验不符合预期的某种错误，通常这种错误也是服务正常运行时意料之内的异常 |

当然也您可以指定默认值之外的参数来创建异常，详情请自行查看异常的若干个构造函数。

除此之外，您可以通过继承 ``HyggeException`` 、 ``HyggeRuntimeException`` 来新建自定义的语义化异常。

## 日志框架自动装配

``hygge-logging`` 包会为您再次自动配置日志框架，您仅需几个配置项，即可对输出 ``json`` 格式日志提供良好的支持。

### 引入方式

#### logback 模式

``logback`` 模式是 ``hygge-web-toolkit`` 的默认值，引入 ``hygge-web-toolkit`` 后无需额外操作。

#### log4j 模式

您需要确保项目中日志框架只存在 ``log4j``，下面提供一个 ``pom.xml`` 参考示例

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

可以尝试自行查阅 ``hygge.logging.configuration.HyggeLogConfiguration``

#### 公共配置项

| 配置项                                   | 备注                                                                                                                                                                     | 默认值                                                                             |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| hygge.logging.enable                  | 是否开启自动配置日志功能。``hygge-logging`` 日志自动装配发生在其他常规配置方案之后，并会对已存在的日志配置进行覆盖。所以关闭 ``hygge-logging`` 时，您其他的日志配置将重新生效，例如 ``logback.xml``                                           | ``true``                                                                        |
| hygge.logging.projectName             | 日志输出时的固定字符串之一，通常用于描述当前应用所属的大组别名称                                                                                                                                       | ``"hygge"``                                                                     |
| hygge.logging.appName                 | 日志输出时的固定字符串之一，通常用于描述当前应用名称                                                                                                                                             | ``${spring.application.name}``                                                  |
| hygge.logging.version                 | 日志输出时的固定字符串之一，通常用于描述当前应用版本号                                                                                                                                            | ``"1.0.0"``                                                                     |
| hygge.logging.rootOverride.enable     | 用于指定非自身业务代码的日志配置是否需用 ``hygge-logging`` 配置的值去覆盖。若进行未覆盖，则 ``hygge-logging`` 不会对非自身业务代码模块的日志进行自动装配                                                                        | ``true``                                                                        |
| hygge.logging.scope.paths             | 用于标记哪些包是自定义的业务代码，建议指定的包路径 ``hygge.*``、 ``你的业务代码包路径`` 。该配置项的使用方法可参考 ``spring`` 提供的 ``logging.leve``                                                                     | 无默认值，``true`` 代表激活该配置                                                           |
| hygge.logging.pattern.colorful.enable | 是否开启彩色日志输出(如果控制台等视图层支持彩色的话)                                                                                                                                            | 与 ``hygge`` 环境有关，``DeploymentEnvironmentEnum.DEV`` 为 ``true``，其他环境默认为 ``false`` |
| hygge.logging.pattern.root            | 指定非自定义业务代码日志的格式。无特殊需求时无需配置该参数，该参数会使 ``hygge.logging.pattern.colorful.enable``、``hygge.logging.pattern.jsonType.enable``、``hygge.logging.pattern.converter.mode`` 等参数失效 | ``hygge-logging`` 会根据您提供的 ``hygge-logging`` 配置项自动生成                             |
| hygge.logging.pattern.hygge           | 指定自定义业务代码日志的格式。无特殊需求时无需配置该参数，该参数会使 ``hygge.logging.pattern.colorful.enable``、``hygge.logging.pattern.jsonType.enable``、``hygge.logging.pattern.converter.mode`` 等参数失效  | ``hygge-logging`` 会根据您提供的 ``hygge-logging`` 配置项自动生成                             |
| hygge.logging.pattern.jsonType.enable | 日志输出是否采用 ``json`` 格式                                                                                                                                                   | ``false`` |
| hygge.logging.pattern.converter.mode  | 日志输出内容的转换器，处理一些特殊字符。可选值见 ``hygge.logging.enums.ConverterModeEnum``                                                                                                     | 与 ``hygge`` 环境有关，``DeploymentEnvironmentEnum.DEV`` 为 ``ConverterModeEnum.DEFAULT``，其他环境默认为 ``ConverterModeEnum.JSON_FRIENDLY`` |
| hygge.logging.output.mode             | 日志输出目标。可选值见 ``hygge.logging.enums.OutputModeEnum``                                                                                                                     | 与 ``hygge`` 环境有关，``DeploymentEnvironmentEnum.DEV`` 为 ``OutputModeEnum.CONSOLE``，其他环境默认为 ``OutputModeEnum.FILE`` |

#### logback 独占配置项

| 配置项                                   | 备注                                                                                                                          | 默认值         |
|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-------------|
| hygge.logging.logback.pattern.fileNamePattern.root                  | 日志输出目标为 ``OutputModeEnum.FILE`` 时，才需要的参数。指定非业务日志的日志文件输出完整路径。日志文件按时间滚动通过该参数指定如： ``D:\\var\\log\\root-%d{yyyy-MM-dd}.%i.log`` |             |
| hygge.logging.logback.pattern.fileNamePattern.hygge                  | 日志输出目标为 ``OutputModeEnum.FILE`` 时，才需要的参数。指定业务日志的日志文件输出完整路径。日志文件按时间滚动通过该参数指定如： ``D:\\var\\log\\hygge-%d{yyyy-MM-dd}.%i.log`` |             |
| hygge.logging.logback.pattern.file.maxSize                  | 日志输出目标为 ``OutputModeEnum.FILE`` 时，才需要的参数。指定日志文件大小最大值，超出则自动新建文件滚动保存                                                          | ``2MB``     |
| hygge.logging.logback.pattern.file.maxHistory                  | 日志输出目标为 ``OutputModeEnum.FILE`` 时，才需要的参数。指定日志归档最大保留时间( 示例： ``1`` 代表保留一个月)                                                   | ``0`` 即永久保存 |

#### log4j 独占配置项

| 配置项                                   | 备注                                                                 | 默认值                           |
|---------------------------------------|--------------------------------------------------------------------|-------------------------------|
| hygge.logging.log4j.pattern.file.path                  | 日志输出目标为 ``OutputModeEnum.FILE`` 时，才需要的参数。指定日志文件输出目录的路径             |                               |
| hygge.logging.log4j.pattern.file.maxSize                  | 日志输出目标为 ``OutputModeEnum.FILE`` 时，才需要的参数。指定日志文件大小最大值，超出则自动新建文件滚动保存 | ``2MB``                       |
| hygge.logging.log4j.pattern.file.cron                  | 日志输出目标为 ``OutputModeEnum.FILE`` 时，才需要的参数。指定日志文件按时间滚动的定时表达式         | ``0 0 0 * * ? ``   即每天的 00:00 |


## 暴露端点模板接口
``hygge-web-toolkit`` 仅在 ``Spring-MVC`` 的基础上通过接口等方式，限制了端点返回值并提供了一些语法糖和常用功能注解。所以对外暴露端点和 ``Spring-MVC`` 的方式并明显不同，

在你的 ``Controller`` 层对象的基础上实现接口 ``HyggeController<ResponseEntity<?>>`` 即可

你将得到的能力：

- 标准化端点 response 风格。示例：
  
  ```json
  {
    "code": 400,
    "msg": "模拟轻量型运行时异常",
    "main": {}
   }
  ```
  
  默认提供的语法糖对应值：
  
  - ``code`` ： ``HyggeCode#getcode()``
  - ``msg`` ： ``HyggeCode#getPublicMessage()``
  - ``main`` ： 子协议 —— 即端点的实际返回对象
    详情见 ``hygge.web.template.HyggeControllerResponse``<br/>
- 自由地为端点 response 指定一个唯一对应 ``HyggeCode`` 返回给调用方
- 自由地为每个端点的不同逻辑分支指定 HttpCode
- 指定端点 response 的语法糖，参见接口内的 ``success()``、``fail()`` 方法及其重载方法
- 端点请求出入参日志自动记录。

### 端点请求出入参日志

端点请求出入参日志的特性：

- 出参、入参不应分离，它们将被记录在同一行日志中
- 记录日志不打断请求过程，记录日志失败产生的异常会自行捕获，对调用方无感知(存在某些对象是无法被序列化的)
- 支持自定义日志内容。①有相关注解用于忽略特定参数，或取特定参数的特定值 ②支持 ``HyggeLogInfoObject`` 接口

日志示例：

```text
2022-10-01 21:11:56.714  INFO 2436 --- [nio-8080-exec-1] h.w.u.l.d.BaseControllerLogHandler       : ControllerLog:{"type":"GET","path":"/testAPI","input":{"requestEntity":{},"requestEntity2":{}},"output":{"code":200,"main":{}}},"cost":14}
```

**Tips：** ``cost`` 为请求耗时(毫秒)

#### 配置项

| 配置项                                   | 备注                                                        | 默认值                           |
|---------------------------------------|-----------------------------------------------------------|-------------------------------|
| hygge.web-toolkit.controller.log.autoRegister                | 是否对 ``HyggeController>`` 的实现类开启端点自动日志功能 |              ``true``                   |

#### 注解

参见 ``hygge.web.utils.log.annotation.ControllerLog`` ，javadoc 中有详细描述，下提供常见用法示例

##### 为 ``/testAPI`` 端点禁用出入参日志，而其他端点启用

仅需单独为 ``/testAPI`` 端点追加 ``@ControllerLog(enable = false)``，其他端点无需操作

```java
@GetMapping("/testAPI")
@ControllerLog(enable = false)
public ResponseEntity<?> testAPI(Object requestEntity) {
    return success();
}
```

##### 为 ``/testAPI`` 忽略入参 ``requestEntity2``

```java
@GetMapping("/testAPI")
@ControllerLog(ignoreParamNames = {"requestEntity2"})
public ResponseEntity<?> testAPI(Object requestEntity, Object requestEntity2) {
    return success();
}
```

##### 仅记录 ``/testAPI`` 出入参中的部分字段

```java
@GetMapping("/testAPI")
@ControllerLog(
    inputParamGetExpressions = {@HyggeExpressionInfo(rootObjectName = "requestEntity", name = "key1", value = "requestEntity== null ? null : requestEntity.name")},
    outputParamExpressions = {@HyggeExpressionInfo(rootObjectName = "#root", name = "key2", value = "main == null ? null : main.info")}
)
public ResponseEntity<?> testAPI(Object requestEntity, Object requestEntity2) {
    return success(new Car(……省略若干个构造属性……));
}
```

注解生效前日志样例
```text
2022-10-01 21:11:56.714  INFO 2436 --- [nio-8080-exec-1] h.w.u.l.d.BaseControllerLogHandler       : ControllerLog:{"type":"GET","path":"/testAPI","input":{"requestEntity":{"name":"mockName"},"requestEntity2":{}},"output":{"code":200,"main":{"info":{"x":1}}}},"cost":14}
```

注解生效后日志样例
```text
2022-10-01 21:11:56.714  INFO 2436 --- [nio-8080-exec-1] h.w.u.l.d.BaseControllerLogHandler       : ControllerLog:{"type":"GET","path":"/testAPI","input":{"key1":"mockName"},"output":{"info":{"x":1}},"cost":14}
```

