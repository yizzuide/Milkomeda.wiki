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
当前文档使用的版本为2.0.3，使用以下坐标安装：
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>2.0.3</version>
</dependency>
```

## 开始使用
### 启用模块
```java
@EnableComet
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```


### 请求Log输出
输出请求详细参数和返回值到日志：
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

### 自定义CometData
1. 先定义自定义业务日志数据，让其继承模块自带的`CometData`：
```java
@Data
@EqualsAndHashCode(callSuper = true)
public class ProfileCometData extends CometData {
    // 当前业务需要收集的字段
    private String uid;
}
```

2. 接着配置一个日志采集器，在这个日志采集器中可以将收集到数据存储到MySQL或ES中，以供业务分析：
```java
@Slf4j
@Configuration
public class CometConfig {
    @Autowired
    public void config(CometAspect cometAspect) {
        // 设置日志采集器
        cometAspect.setRecorder(new CometRecorder() {
            @Override
            public void onRequest(CometData prototype, String tag, HttpServletRequest request) {
                log.info("onRequest {} - {} - {}", prototype, tag, request);
                // 根据tag匹配分类，根据 prototype 实际采集日志实体，这里可以根据业务添加相应业务数据
                if (tag.equals("profile")) {
                    ProfileCometData profileCometData = (ProfileCometData) prototype;
                    String uid = String.valueOf(request.getParameter("uid"));
                    profileCometData.setUid(uid);
                }
            }

            @Override
            public Object onReturn(CometData cometData, Object returnData) {
                log.info("onReturn {}", cometData);

                // 异步将日志存储到MySQL数据库或ES

                // 这里可以修改返回值!（这里只作为例子使用，一般不要修改）
                // if (returnData instanceof ResponseEntity) {
                   // return ResponseEntity.ok("ok");
                // }
                return returnData;
            }

            @Override
            public void onThrowing(CometData cometData, Exception e) {
                log.error("onThrowing {}", cometData);
                // 异步将日志存储到MySQL数据库或ES
            }
        });
    }
}
```

3. 最后在控制器中应用，注意这里的注解上添加了`tag`和`ProfileCometData`来收集自定义业务数据：
```java
@RestController
@RequestMapping("collect")
public class CollectController {

    @RequestMapping("feature")
    @Comet(apiCode = "1.1", description = "上传用户特征", tag = "profile", prototype = ProfileCometData.class)
    public ResponseEntity<Map> feature(@RequestParam Map<String, String> params) {
        System.out.println(params);
        
        Map<String, String> map = new HashMap<>();
        map.put("code", "200");
        map.put("data", null);
        return ResponseEntity.ok(map);
    }
}
```

### 新增强大的参数转换注解
Form表单数据解析方式支持GET、POST，JSON数据解析只能是POST
```java
    @PostMapping("usage")
    // @CometParam注解提供支持接收form表单数据、JSON数据（特别适用于不知道第三方回调的方式下）
    public ResponseEntity<String> usage(@CometParam Map<String, String> params) {
        log.info("请求参数：{}", params);
        return ResponseEntity.ok("ok");
    }
```
