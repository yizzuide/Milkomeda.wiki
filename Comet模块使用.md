## 版本要求
*1.6.0+*

## 模块说明
Comet模块基于Spring MVC框架，用于打印请求数据，包括Request、Response、Exception。

## 核心API
`Comet`提供了如下配置项：
- `apiCode`: 标记接口序列号。如 ：1.1
- `description`: 接口说明。
- `requestType`: 请求类型。如：1: 前台请求（默认） 2：第三方服务器推送
- `tag`: 日志收集标签，用于特殊业务的分类，一般不用设置。
- `prototype`: 日志数据原型类，与tag 对应，用于分类收集不同的类型数据，默认为`CometData`。


## 开始使用

先看一个最简单的使用例子：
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

下面我们结合一下该模块拥有的所有功能，全面讲解其用法，先定义自定义业务日志数据，让其继承模块自带的`CometData`：
```java
@Data
@EqualsAndHashCode(callSuper = true)
public class ProfileCometData extends CometData {
    // 当前业务需要收集的字段
    private String uid;
}
```

接着配置一个日志采集器，在这个日志采集器中可以将收集到数据存储到MySQL或ES中，以供业务分析：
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
                // 异步将日志存储到MySQL数据库或ES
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

最后在控制器中应用，注意这里的注解上添加了`tag`和`ProfileCometData`来收集自定义业务数据：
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