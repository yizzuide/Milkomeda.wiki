## Instructions（模块说明）
Pulsar base on Spring MVC, provide async exceute API and long-polling with `DeferedResult`.

Pulsar模块基于Spring MVC，提供的异步的API，以及基于`DeferedResult`的长轮询。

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
@EnablePulsar
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

## Config with application.yml（在Spring Boot项目的application.yml里配置）
```yml
spring:
  mvc:
    # If async request timeout, throw exception
    # 异步请求超时，超时将抛出异常
    async:
      request-timeout: 20s
  # Config async task pool (Only Support SpringBoot 2.1.0+)
  # 异步线程池（要求在 SpringBoot 2.1.0+ 版本）
  task:
    execution:
      thread-name-prefix: pulsar-
      pool:
        queue-capacity: 150
        core-size: 4
        max-size: 8
        keep-alive: 100s
```

## Example of using with `DeferredResult`（结合`DeferredResult`使用案例）
You can add `@PulsarFlow(useDeferredResult = true)` on request method, the `PulsarDeferredResult` will auto inject for you, and must return `Object` type.

通过`@PulsarFlow(useDeferredResult = true)`来使用`DeferredResult`方式，方法上参数`PulsarDeferredResult`，这个由模块内部注入，同时方法返回为`Object`。
```java
    @PulsarFlow(useDeferredResult = true)
    @GetMapping("{id:\\d+}")
    public Object getInfo(@PathVariable("id") Long id, PulsarDeferredResult pulsarDeferredResult) throws Exception {
        // Take look current thread
        log.info("findById：" + id);

        // Set DeferredResult ID for get from other where
        // 设置当前DeferredResult唯一标识，用于另一线程获取
        pulsarDeferredResult.setDeferredResultID("84735252737");
        
        // Just return null for inner proccess
        // 实际结果由DeferredResult返回，这里返回null即可
        return null;
    }
```

Mock get data from queue within other thread（模拟另一个线程从队列里取得DeferredResult后处理响应）
```java
@Component
public class QueueListener implements ApplicationListener<ContextRefreshedEvent> {

    @Override
    public void onApplicationEvent(ContextRefreshedEvent contextRefreshedEvent) {
        // Using `new Thread` just for example, the real case might be use MQ callback.
        // 使用`new Thread`仅作为一个例子，直接情况可能是在MQ回调。
        new Thread(() -> {
            while (true) {
                DeferredResult<Object> deferredResult = PulsarHolder.getPulsar().getDeferredResult("84735252737");
                if (null != deferredResult) {
                    User user = new User();
                    user.setId(1L);
                    user.setName("rose");
                    deferredResult.setResult(user);
                }
                try {
                    // Mock delay process with queue
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }).start();
    }
}
```

## Advanced（高级使用）
`DeferredResult` id can be set with Spring EL, for example:

`DeferredResult`的id可以结合Spring EL来自动设置，如下：
```java
    @PulsarFlow(useDeferredResult = true, id = "#id")
    @GetMapping("notice/{id:\\d+}")
    public Object sendNotice(@PathVariable("id") Long id) {
        log.info("sendNotice：" + id);

        // Return immediately if synchronization is required based on condition
        // 如果根据条件判断需要同步立即返回
        // return ResponseEntity.ok("OK");

        // Returning null means that the result needs to be returned asynchronously
        // 返回null就是结果需要异步返回
        return null;
    }
```

## Other API（其它API使用）
Commit an asynchronous task:

提交一个立即执行的异步任务到线程池：
```java
PulsarHolder.getPulsar().post(() -> System.out.println("pulsar"));
```