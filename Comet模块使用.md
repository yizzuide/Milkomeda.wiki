## 版本要求
*1.6.0+*

## 模块说明
Comet模块基于Spring MVC框架，用于请求方法数据、业务方法数据收集，包括入参、返回数据、异常信息。

## 核心API
`Comet`提供了如下配置项：
- `apiCode`: 标记接口序列号。如 ：1.1
- `description`: 接口说明。
- `requestType`: 请求类型。如：1: 前台请求（默认） 2：第三方服务器推送
- `tag`: 日志收集标签，用于特殊业务的分类，一般不用设置。
- `prototype`: 日志数据原型类，与tag 对应，用于分类收集不同的类型数据，默认为`CometData`。

## 安装
当前文档使用的版本为2.8.0，使用以下坐标安装：
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>2.8.0</version>
</dependency>
```

## 一、接口日志打印
### 1. 启用模块
```java
@EnableComet
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

### 2. 请求方法输出日志
```java
@RestController
@RequestMapping("user")
public class UserController {
    @RequestMapping("login")
    @Comet(apiCode = "1.1", description = "用户登录")
    public ResponseEntity<Map> feature(@RequestParam Map<String, String> params) {
        System.out.println(params);
        Map<String, String> map = new HashMap<>();
        map.put("code", "200");
        map.put("data", null);
        return ResponseEntity.ok(map);
    }
}
```

## 二、统一请求日志收集到库
此功能需要与扩展模块`Collector`来使用，`Collector`模块结合了`Comet`和`Pillar`的优点，使日志收集更简单。

### 1. 开启模块
 ```java
@EnableCometCollector
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

### 2. 定义扩展元数据
```java
@Data
@EqualsAndHashCode(callSuper = true)
public class ProfileWebCometData extends WebCometData {
    private String uid;
}
```

### 3.定义收集器
```java
@Slf4j
@Component
public class ProfileAPICollector implements Collector {

    @Override
    public void prepare(CometData params) {
        ProfileWebCometData profileCometData = (ProfileWebCometData) params;
        String uid = String.valueOf(WebContext.getRequest().getParameter("uid"));
        profileCometData.setUid(uid);
        // 模拟一个日志实体，实际情况应该是一个Model类
        Map<String, Object> log = new HashMap<>();
        log.put("uid", profileCometData.getUid());
        profileCometData.setAttachment(log);
    }

    @SuppressWarnings("all")
    @Override
    public void onSuccess(CometData params) {
        // 获取实体附件
        Map<String, Object> apiLog = (Map) params.getAttachment();
        if (apiLog == null) return;
        // 异步将日志存储到MySQL数据库或ES
        log.info("正在处理成功的日志数据：{}", apiLog);
    }

    @SuppressWarnings("all")
    @Override
    public void onFailure(CometData params) {
        // 获取实体附件
        Map<String, Object> apiLog = (Map) params.getAttachment();
        if (apiLog == null) return;
        // 异步将日志存储到MySQL数据库或ES
        log.info("正在处理失败的日志数据：{}", apiLog);
    }

    @Override
    public String supportType() {
        return "PROFILE";
    }
}
```

### 4. 在方法上添加收集注解
```java
@RequestMapping("feature")
@Comet(apiCode = "1.1", name = "上传用户特征", tag = "PROFILE", prototype = ProfileWebCometData.class)
public ResponseEntity<Map<String, String>> feature(@RequestParam Map<String, String> params) {
    Map<String, String> map = new HashMap<>();
    map.put("code", "200");
    map.put("data", null);
    // throw new RuntimeException("出错了");
    return ResponseEntity.ok(map);
}
```

## 三、统一请求URL日志打印
### 1. 开启模块
 ```java
@EnableComet
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

### 2. 配置
```yml
milkomeda:
  comet:
    # 请求日志打印
    url-log:
      enable: true
      # 根据路径匹配策略
      strategy:
        -
          paths: ["/**"]
          # 匹配当前路径的输出模板
          tpl: url->{uri},userId:{uid},token:{token},method->{method},parameters->{params}
        -
          paths: ["/error/**"]
          tpl: url->{uri},method->{method}
```

### 3.解析不能识别的占位符
默认下，可以自动识别：uri、uid、method、params、token（如果有请求头的token名的key)
```java
@Slf4j
@Configuration
public class CometConfig {
    @Bean
    public CometUrlLogResolver cometUrlLogResolver() {
        return (k, request) -> {
            // UrlLog解析uid占位符
            if ("uid".equals(k)) {
                String token = request.getHeader("token");
                // 假设以前四位为用户id
                return StringUtils.isBlank(token) ? null : token.substring(0, 4);
            }
            return null;
        };
    }
}
```


## 四、Spring MVC扩展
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
