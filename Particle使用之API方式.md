首先，根据使用需要注册组件
```java
@Configuration
public class ParticleConfig {
    // 配置次数限制器
    @Bean
    public TimesLimiter timesLimiter() {
        // 一分钟限制调用3次
        return new TimesLimiter(TimesType.MIN, 3L);
    }
    // 配置过滤链限制器，IdempotentLimiter为去重限制器，内部已经自动注册了
    @Bean
    public BarrierLimiter barrierLimiter(IdempotentLimiter idempotentLimiter, TimesLimiter timesLimiter) {
        BarrierLimiter barrierLimiter = new BarrierLimiter();
        barrierLimiter.addLimitHandlerList(Arrays.asList(idempotentLimiter, timesLimiter));
        return barrierLimiter;
    }
}
```

在控制器中注入使用的组件：
```java
    @Autowired
    private IdempotentLimiter idempotentLimiter;
    @Autowired
    private TimesLimiter timesLimiter;
```

使用代码级别的调用方式
```java
    @RequestMapping("check")
    public ResponseEntity check(String token) throws Throwable {
        // 使用内置的方法限制一次请求的重复调用
        return idempotentLimiter.limit(token, 60L, (particle) -> {
            // 判断是否被限制
            if (particle.isLimited()) {
                return ResponseEntity.status(406).body("请求勿重复请求");
            }
            // 模拟业务处理耗时
            Thread.sleep(5000);
            return ResponseEntity.ok("ok");
        });
    }
    
    @RequestMapping("send")
    public ResponseEntity send(String phone) throws Throwable {
        // 使用内置的方法限制调用次数
        return timesLimiter.limit(phone, (particle) -> {
            if (particle.isLimited()) {
                return ResponseEntity.status(406).body("超过使用次数：" + particle.getValue() + "次");
            }
            return ResponseEntity.ok("发送成功，当前次数：" + particle.getValue());
        });
    }
```
方法嵌套调用的组合方式
```java
    @RequestMapping("verify")
    public ResponseEntity verify(String phone) throws Throwable {
        // 先检查请求重复
        return idempotentLimiter.limit(phone, 60L, (particle) -> {
            // 判断是否被限制
            if (particle.isLimited()) {
                return ResponseEntity.status(406).body("请求勿重复请求");
            }

            // 再限制次数
            return timesLimiter.limit(phone, (p) -> {
                if (p.isLimited()) {
                    return ResponseEntity.status(406).body("超过使用次数：" + p.getValue() + "次");
                }
                // 模拟业务处理耗时
                Thread.sleep(5000);

                return ResponseEntity.ok("发送成功，当前次数：" + p.getValue());
            });
        });
    }
```