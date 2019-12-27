## 版本要求
*1.16.0+*

## 模块说明
Pulsar模块基于Spring MVC框架，用于请求推迟响应、快速超时返回，封装以下两个技术：
- `WebAsyncTask`：在控制器请求方法使用异步线程运行，并释放服务器的请求线程（默认，然而很少使用）。
- `DeferredResult`：该方式在返回数据上更加灵活，不会在控制器请求方法开启新线程，也会释放服务器的请求线程，使用案例如：携程开源的`Apollo `。

## 安装
当前文档使用的版本为2.0.3，使用以下坐标安装：
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>2.0.3</version>
</dependency>
```

## 配置
1. 开启模块
```java
@EnablePulsar
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

2. 配置异步线程池，最新版直接使用Spring自带的线程池配置
```yml
spring:
  mvc:
    # Pulsar模块异步超时
    async:
      request-timeout: 20s
  # Pulsar模块异步线程池（Async异步任务线程池，SpringBoot 2.1.0+在这里配置）
  task:
    execution:
      thread-name-prefix: pulsar-
      pool:
        queue-capacity: 150
        core-size: 8
        max-size: 12
        keep-alive: 100s
```

3. 配置回调设置
```java
@Configuration
public class PulsarConfig {
    // 配置请求超时、错误回调
    @Autowired
    public void configPulsar(Pulsar pulsar) {
        pulsar.setTimeoutCallback(() -> HttpBody.error(500, "请求超时，请换一个姿式重试..."));
        pulsar.setErrorCallback((t) -> {
            log.error("pulsar asyncRun throw error: {}", t.getMessage(), t);
            return HttpBody.error(500, t.getMessage());
        });
    }
}
```

## 开始使用

通过`@PulsarFlow`来使用`WebAsyncTask`，注意方法返回值是`Object`（这是由于Spring MVC会请求返回类型做检验的原因）：
```java
// 使用默认的 WebAsyncTask 方式
    @PulsarFlow
    @GetMapping("login")
    public Object /* 这里的返回值必需为Object */ login(String username) throws Exception {
        User user = new User();
        user.setId(1L);
        user.setName(username);
        // 查看当前线程：pulsar-1
        log.info("login user: {}", username);

        // 模拟耗时处理
//        Thread.sleep(2000);
        return user;
    }
```

通过`@PulsarFlow(useDeferredResult = true)`来使用`DeferredResult`方式，同样方法返回为`Object`, 并在方法上添加参数`PulsarDeferredResult pulsarDeferredResult`，这个由模块内部注入，需要调用`setDeferredResultID`方法来设置标识，下面是一个模拟从消息队列获取数据并返回的例子：
```java
    // DeferredResult方式需要注入PulsarDeferredResult
    @PulsarFlow(useDeferredResult = true)
    @GetMapping("{id:\\d+}")
    public Object /* 这里的返回值必需为Object */ getInfo(@PathVariable("id") Long id, PulsarDeferredResult pulsarDeferredResult) throws Exception {
        // 当前线程main
        log.info("findById：" + id);

        // 设置当前DeferredResult唯一标识，用于另一线程（在QueueListener类）获取
        pulsarDeferredResult.setDeferredResultID(/*RandomStringUtils.random(8)*/"84735252737");

        // 实际结果由DeferredResult返回，这里返回null即可
        return null;
    }
```

以下是模拟从消息队列来获得数据并响应：
```java
@Component
public class QueueListener implements ApplicationListener<ContextRefreshedEvent> {

    @Override
    public void onApplicationEvent(ContextRefreshedEvent contextRefreshedEvent) {
        // 模拟另一个线程从队列里取得DeferredResult后处理响应
        new Thread(() -> {
            while (true) {
                DeferredResult<Object> deferredResult = PulsarHolder.getPulsar().getDeferredResult("84735252737");
                if (null != deferredResult) {
                    // 模拟超时
                    /*try {
                        Thread.sleep(6000);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }*/

                    User user = new User();
                    user.setId(1L);
                    user.setName("rose");
                    deferredResult.setResult(user);
                }

                try {
                    // 延时处理
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }).start();
    }
}
```

另外`DeferredResult`方式支持通过`id`的EL表达式来设置`DeferredResultID`：
```java
 // 支持EL表达式设置DeferredResultID
     @PulsarFlow(useDeferredResult = true, id = "#id")
    @GetMapping("notice/{id:\\d+}")
    public Object /* 这里的返回值必需为Object */ sendNotice(@PathVariable("id") Long id) {
        log.info("sendNotice：" + id);

        log.info("pulsarHolder: {}", PulsarHolder.getPulsar());
        log.info("errorCallback: {}", PulsarHolder.getErrorCallback());

        // 直接返回响应
//        return ResponseEntity.ok("OK");

        // 延迟返回响应方式
        return PulsarHolder.defer(() -> ResponseEntity.ok("OK"), id);
    }
```