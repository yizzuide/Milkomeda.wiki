## Instructions（模块说明）
Comet base on Spring MVC, used for record request and response log, include exception.

Comet模块基于Spring MVC，用于请求方法数据、业务方法数据收集，包括入参、返回数据、异常信息。

## Dependencies（依赖）
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>${milkomeda-last-version}</version>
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

## Example of Print request/response log（打印请求响应日志）
### 1. Config with `application.yml`（在Spring Boot项目的`application.yml`里配置）
```yml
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


## Example of Collect request and response log（收集请求响应日志）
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

#### 1.4 Add `@Comet` on request method of controller（添加注解`@Comet`到控制器请求方法上）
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

### 2. Example of Collect log using tag collecor（日志收集之标签收集器）
### 2.1 Add config in `application.yml`（添加配置）
The `key1[key2]` form is alias syntax in order to resolve the corresponding key, where `key1` is fixed for fromework for extract value from reponse data, such as `error-stack`, `key2` is reponse key.

配置里字段带使用`[]`为专门定制的别名语法，用于可以自动从消息响应体获取字段相应的值，如：`key1[key2]`，`key1`为框架定制查找的字段，而`key2`是消息响应体里字段名。

```yml
milkomeda:
  comet:
    collector:
      enable: true
      # Enable tag collector
      # 这种方式下需要开启
      enable-tag: true
      # Config tag list
      # 标签配置列表
      tags:
        # Add arbitrary tag name what you like
        # 添加任意的标签名
        product-tag:
          include: ["/collect/product/*"]
          # Bussiness reponse code monitor, if you use the HTTP standard code as a response, ignore it
          # 业务异常码监控，如果你使用标准的HTTP码来响应，不用配置下面的（国内一般不存在的）
          exception-monitor:
            # Ignore normal code, othes recognized as exception
            # 忽略正常的响应码
            ignore-code[code]: 0
            # Exception message and stack info extracted from [Hydrogen/Uniform] component
            # 错误信息记录，从[Hydrogen/Uniform]中提取的异常消息**innerErrInfo**和异常调用栈**innerErrInfoDesc**
            error-stack-msg[innerErrInfo]:
            error-stack[innerErrInfoDesc]:
```

### 2.2 Create tag collector（创建标签收集器）
```java
@Slf4j
// Add this annotation to correspond to the configured tag name, That is "product-tag".
// 指定日志收集器的tag，不指定的情况下为默认的bean名，如：ProductTagCollector -> productTagCollector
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

### 2.3 A request method simple（定义请求方法）
```java
@Slf4j
@RestController
@RequestMapping("collect")
public class CollectController {
    @RequestMapping("product/click")
    public ResponseEntity<Map<String, String>> click(@RequestParam("productId") String productId) {
        log.info("user click：{}", productId);
        Map<String, String> map = new HashMap<>();
        // reponse a normal bussiness code
        map.put("code", "0");
        map.put("data", null);
        return ResponseEntity.ok(map);
    }
}
```

## Advanced（高级使用）
### Request param convert anonation（参数转换注解）
Support request content-type both `multipart/form-data` and `application/json` type.

Form表单数据解析方式支持GET、POST，JSON数据解析只能是POST
```java
    @PostMapping("usage")
    public ResponseEntity<String> usage(@CometParam Map<String, String> params) {
        log.info("request params：{}", params);
        return ResponseEntity.ok("ok");
    }
```
> NOTE: If request content-type is `application/json` with POST method, must add config `milkomeda.comet.enable-read-request-body=true`

> 注意：如果请求方式是POST，content-type为`application/json`，则需要添加配置`milkomeda.comet.enable-read-request-body=true`
