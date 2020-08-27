## Instructions（模块说明）
Comet base on Spring MVC, use for print/collect request and response log, include exception.

Comet模块基于Spring MVC框架，用于请求方法数据、业务方法数据收集，包括入参、返回数据、异常信息。

## Dependencies（依赖）
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>3.12.1</version>
</dependency>
```

## Enable with annotation（启用模块）
```java
@EnableComet
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

## Print request/response log（打印请求响应日志）
### 1. Config with `application.yml`（在Spring Boot项目的`application.yml`里配置）
```
milkomeda:
  comet:
    # Enable for read request body (defualt is false)
    # 读取body里的json数据时需要开启（默认不开启）
    enable-read-request-body: true
    # Enable for read response body (defualt is false, enable if only using `HttpServletResponse` to wirte reponse)
    # 读取Response时需要开启（默认不开启，如果使用`HttpServletResponse`来写出则需要开启）
    enable-read-response-body: true
    # Enable log impl
    # 开启统一日志打印实现
    logger:
      enable: true
      # Eanble print response (defualt is false, due to performance)
      # 开启打印响应数据（默认不开启）
      enable-response: true
      # Config print with strategy
      # 根据路径匹配策略
      strategy:
          # Match request url
          # 匹配请求路径
        - paths: ["/**"]
          # Custom print log out format what you want with template synatx, `uri`, `method`, `params` is constant value from request, `$header` is request header scope value, `$params` is request param scope value, and `uid` is custom parsing value
          # 根据你想要输出的格式自定义模板，其中`uri`, `method`, `params`为固定的请求常量值，`$header`是请求头域，`$params`是请求参数域, `uid`为自定义解析字段（看下面的第2点的自定义方式）
          tpl: url->{uri},method->{method},parameters->{params},token->{$header.token},dataId->{$params.data.id},uid->{uid}
        - paths: ["/collect/usage"]
          # Config type as reponse (defualt is request type)
          # 设置打印为响应类型（默认为请求类型）
          type: RESPONSE
          # Can be json format for logging monitor middleware, you must insert the '{}' in ""
          # 你可以定制json日志用于日志监控中间件，注意的是你必须将'{}'写在""内
          tpl: "{\"url\": \"{uri}\", \"resp\": {resp}}"
        - paths: ["/error/**"]
          tpl: url->{uri},method->{method}
```

### 2. Custom parsing value（解析不能识别的占位符）
```java
@Slf4j
@Configuration
public class CometConfig {
    @Bean
    public CometUrlLogResolver cometUrlLogResolver() {
        return (k, request) -> {
            if ("uid".equals(k)) {
                String token = request.getHeader("token");
                // Assume that the first four digits is user id, for example.
                // 假设以前四位作为用户id
                return StringUtils.isBlank(token) ? null : token.substring(0, 4);
            }
            return null;
        };
    }
}
```


## Collect request/response log（收集请求响应日志）
### `@Comet` Anonation API（`@Comet`注解API说明）
- `apiCode`: The serial number of the requested method handler, such as 1.1.（标记请求接口序列号，如：1.1）
- `description`: The description of the requested method handler.（接口说明）
- `requestType`: The request source type, 1 for api requst, 2 for third server requst.（请求类型，1: 前台请求（默认） 2：第三方服务器推送）
- `tag`: The tag is collect type to differentiate, used only to distinguish business.（日志收集标签，用于区分业务的分类，否则不用设置）
- `prototype`: The collect tag custom data, corresponds to `tag`, defualt is `CometData` class.（日志数据原型类，与tag 对应，用于分类收集不同的类型数据，默认为`CometData`）

### 1. Collect log Using anonation（日志收集之注解方式）
#### 1.1 Eanble collector (配置开启收集器)
```yml
milkomeda:
  comet:
    collector:
      enable: true
```

#### 1.2 Extend `CometData`（扩展元数据）
Optionally, you can used defualt `WebCometData`, and set log enity using `setAttachment` method.（可选，可以使用默认的`WebCometData`，然后通过`setAttachment`设置日志实体对象）
```java
@Data
@EqualsAndHashCode(callSuper = true)
public class ProfileWebCometData extends WebCometData {
    private String uid;
}
```

#### 1.3 Create Collector（定义收集器）
```java
@Slf4j
@Component
public class ProfileAPICollector implements Collector {

    @Override
    public void prepare(CometData params) {
        // Convert to truly class type
        ProfileWebCometData profileCometData = (ProfileWebCometData) params;
        String uid = String.valueOf(WebContext.getRequest().getParameter("uid"));
        profileCometData.setUid(uid);
        // Mock a log enity with map
        Map<String, Object> log = new HashMap<>();
        log.put("uid", profileCometData.getUid());
        // Cache the log enity for next `onSuccess` or `onFailure` acquire
        profileCometData.setAttachment(log);
    }

    @SuppressWarnings("all")
    @Override
    public void onSuccess(CometData params) {
        // Acquire cached log enity
        Map<String, Object> apiLog = (Map) params.getAttachment();
        if (apiLog == null) return;
        // Async wirte to mysql or es
        log.info("save success：{}", apiLog);
    }

    @SuppressWarnings("all")
    @Override
    public void onFailure(CometData params) {
        // Acquire cached log enity
        Map<String, Object> apiLog = (Map) params.getAttachment();
        if (apiLog == null) return;
        // Async wirte to mysql or es
        log.info("save fail：{}", apiLog);
    }

    @Override
    public String supportType() {
        // Set support collector what log tag to process, in accord with set `tag` on `@Comet`
        return "PROFILE";
    }
}
```

#### 1.4 Add `@Comet` on request method of controller（添加注解`@Comet`到请求方法上）
```java
@RestController
@RequestMapping("user")
public class UserController {
    @RequestMapping("feature")
    @Comet(apiCode = "1.1", name = "upload user behaviors", tag = "PROFILE", prototype = ProfileWebCometData.class)
    public ResponseEntity<Map<String, String>> feature(@RequestParam Map<String, String> params) {
        collectService.save(1, params);
        Map<String, String> map = new HashMap<>();
        map.put("code", "200");
        map.put("data", null);
        return ResponseEntity.ok(map);
    }
}
```

### 2. 日志收集之yml配置方式
### 2.1 配置
配置里字段带使用`[我是别名]`为专门定制的别名语法，用于可以自动从消息响应体获取字段相应的值，如：`error-stack[innerErrInfoDesc]`，`error-stack`为框架定制查找的字段，而`innerErrInfoDesc`是消息响应体里字段名。
```yml
milkomeda:
  comet:
    # 日志收集器
    collector:
      enable: true
      enable-tag: true
      tags:
        product-tag:
          # 错误条件：由于异常可能被 @ControllerAdvice 吞没，拦截器就获取不到异常
          failure-condition:
            # 忽略正常的响应
            ignore-code[code]: 1
            # 错误信息记录
            error-stack-msg[innerErrInfo]:
            error-stack[innerErrInfoDesc]:
          paths: ["/collect/product/*"]
```

### 2.2 创建标签收集器
```java
@Slf4j
// @CometCollectorHandler可以指定日志收集器的tag，不指定的情况下为默认的bean名，如：ProductTagCollector -> productTagCollector
@CometCollectorHandler(tag = "product-tag")
public class ProductTagCollector extends TagCollector {
    @Override
    public void prepare(CometData params) {
      log.info("prepare - {}", params);
    }

    @Override
    public void onSuccess(CometData params) {
        log.info("onSuccess - {}", params);
    }

    @Override
    public void onFailure(CometData params) {
        log.info("onFailure - {}", params);
    }
}
```

### 2.3 定义请求方法
```java
@Slf4j
@RestController
@RequestMapping("collect")
public class CollectController {
    @RequestMapping("product/click")
    public ResponseEntity<Map<String, String>> click(@RequestParam("productId") String productId) {
        log.info("用户点击了产品：{}", productId);
        Map<String, String> map = new HashMap<>();
        map.put("code", "200");
        map.put("data", null);
        // throw new RuntimeException("出错了");
        return ResponseEntity.ok(map);
    }
}
```

## Spring MVC扩展
### 强大的参数转换注解
Form表单数据解析方式支持GET、POST，JSON数据解析只能是POST
```java
    @PostMapping("usage")
    // @CometParam注解提供支持接收form表单数据、JSON数据（特别适用于不知道第三方回调的方式下）
    public ResponseEntity<String> usage(@CometParam Map<String, String> params) {
        log.info("请求参数：{}", params);
        return ResponseEntity.ok("ok");
    }
```
