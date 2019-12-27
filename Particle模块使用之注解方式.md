## 依赖版本
*1.5.1+*

## 模块说明
Particle模块是基于Spring Data Redis的封装，提供了以下限制器支持：
- IdempotentLimiter：去重限制器
- TimesLimiter: 次数限制器
- BarrierLimiter：组合限制器，可以装配其它限制器以及执行的顺序（内部采用责任链设计模式）

该模块支持开发者根据自己的业务编写扩展的限制器，需要继承抽象类`LimitHandler`。

## 核心API
### @Limit注解
注解的使用是直接在请求方法上添加注解`@Limit`，包括了以下属性：
- name（必填）: 用于生成Redis的key的前辍名
- key（必填）: 用于获取一个有标识意义的值，并拼装在`name`后面，支持Spring EL表达式、HTTP Header取值
- expire（根据不同的限制器可选）：Redis的key过期时间，单位为秒，默认为-1，可能有的限制器不需要指定，如：次数限制器（内部有根据时间类型的自动过期机制）
- limiterBeanName（可选）：指定限制器的Bean名，默认为""，如果有值则优化级比`limiterBeanClass`高
- limiterBeanClass（可选）：指定限制器的Bean类型，默认为`IdempotentLimiter`

### Particle状态对象
在`@Limit`注解时，为了能获得限制器的当前相关状态，需要在请求方法的参数列表里添加`Particle particle`，这个会由Particle模块内部自动注入状态对象，该类有以下常用方法：
- isLimited：boolean类型，用于判断是否被限制了
- getValue：Object类型，用于获取存放在Redis的值
- getType：Class类型，用于获取当前限制器类型，只有在使用组合限制器才会用得到

## 安装
当前文档使用的版本为2.0.3，使用以下坐标安装：
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>2.0.3</version>
</dependency>

<!-- redis -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

## 开始使用
### 启用模块
```java
@EnableParticle
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

### 配置
在使用注解方式前需要一下配置限制器：
```java
@Configuration
public class ParticleConfig {
    // 去重限制器`IdempotentLimiter`框架内部配置了一份，不作为限制器链时可省略

    // 配置次数限制器
    // 一分钟限制调用3次，这个根据自己业务配置，TimesType支持的时间单位有：秒、分、时、天
    @Bean
    public TimesLimiter timesLimiter() {
        return new TimesLimiter(TimesType.MIN, 3L);
    }

    // 注意：这里的`IdempotentLimiter`需要再创建一份用于限制器链组装，防止污染框架自动注册的对象
    @Bean("linkIdempotentLimiter")
    public IdempotentLimiter linkIdempotentLimiter() {
        return new IdempotentLimiter();
    }

    // 下面配置的限制器链为：linkIdempotentLimiter -> timesLimiter
    @Bean
    public BarrierLimiter barrierLimiter(IdempotentLimiter linkIdempotentLimiter,
                                         TimesLimiter timesLimiter) {
        BarrierLimiter barrierLimiter = new BarrierLimiter();
        barrierLimiter.addLimitHandlerList(Arrays.asList(linkIdempotentLimiter, timesLimiter));
        return barrierLimiter;
    }
}
```

### Demo
下面是根据用户token来实现该方法请求去重的例子：
```java
    @RequestMapping("check2")
    // 注解的方式限制一次请求的重复调用（注：'#'为Spring EL表达式）
    // 注意：由于配置了限制器链，就有了两个去重限制器，由于框架内部根据类型查找，这里需要通过limiterBeanName指定
    @Limit(name = "user:check", key = "#token", expire = 60L, limiterBeanName = "idempotentLimiter")
    public ResponseEntity check2(String token, Particle particle/*这个状态值自动注入*/) throws Throwable {
        log.info("check2: token={}", token);
        // 判断是否被限制
        if (particle.isLimited()) {
            return ResponseEntity.status(406).body("请求勿重复请求");
        }
        // 模拟业务处理耗时
        Thread.sleep(5000);
        return ResponseEntity.ok("ok");
    }
```

`key`属性支持HTTP请求的Header取值，使用的语法：`:`，如：
```java
    @RequestMapping("check3")
    // 注解的方式限制一次请求的重复调用
    // 注意：由于配置了限制器链，就有了两个去重限制器，由于框架内部根据类型查找，这里需要通过limiterBeanName指定
    @Limit(name = "user:check", key = ":Token", expire = 60L, limiterBeanName = "idempotentLimiter")
    public ResponseEntity check3(Particle particle/*这个状态值自动注入*/) throws Throwable {
        // 判断是否被限制
        log.info("limited: {}", particle.isLimited());
        if (particle.isLimited()) {
            return ResponseEntity.status(406).body("请求勿重复请求");
        }
        
        // 模拟业务处理耗时
        Thread.sleep(5000);
        
        return ResponseEntity.ok("ok");
    }
```

使用次数限制器，只需要配置limiterBeanClass为`TimesLimiter`：
```java
    @RequestMapping("send2")
    // 注解的方式限制调用次数
    @Limit(name = "user:send", key = "#phone", limiterBeanClass = TimesLimiter.class)
    public ResponseEntity send2(String phone, Particle particle/*这个状态值自动注入*/) {
        log.info("check2: phone={}", phone);
        if (particle.isLimited()) {
            return ResponseEntity.status(406).body("超过使用次数：" + particle.getValue() + "次");
        }
        return ResponseEntity.ok("发送成功，当前次数：" + particle.getValue());
    }
```

开发者可以基于内置组合限制器`BarrierLimiter`灵活装配不同的限制器的验证执行顺序，下面的例子中使用了上面配置的`BarrierLimiter`，先限制重复请求，再限制次数：
```java
    @RequestMapping("verify2")
    @Limit(name = "user:send", key = "#phone", expire = 60L, limiterBeanClass = BarrierLimiter.class)
    public ResponseEntity verify2(String phone, Particle particle/*这个状态值自动注入*/) throws Throwable {
        log.info("verify2: phone={}", phone);
        // 判断是否被限制
        if (particle.isLimited()) {
            // 通过getType()方法判断限制器的类型
            if (particle.getType() == IdempotentLimiter.class) {
                return ResponseEntity.status(406).body("请求勿重复请求");
            } else if (particle.getType() == TimesLimiter.class) {
                return ResponseEntity.status(406).body("超过使用次数：" + particle.getValue() + "次");
            }
        }

        // 模拟业务处理耗时
        Thread.sleep(5000);
        return ResponseEntity.ok("发送成功，当前次数：" + particle.getValue());
    }
```