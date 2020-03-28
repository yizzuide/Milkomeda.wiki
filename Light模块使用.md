## 依赖版本
*1.10.2+*
> 这里要吐糟一个Nexus OSS的上传版本问题，1.10.0、1.10.1由于网络错误，新上传的就要必须递增版本才能成功。

## 模块说明
Light模块是基于Spring Data Redis的封装，用于快速缓存，支持多级缓存方案，目前支持的有：超级缓存（ThreadLocal） -> 一级缓存（内存Map） -> 二级缓存（Redis），其中一级缓存支持以下旧数据丢弃方案：
- HotDiscard：热点排行，使低频热点优先丢弃（默认）。
- TimelineDiscard：时间线排行，时间越早的数据优先丢弃。
- LazyExpire：缓存过期，轻量级过期方案，适用于缓存数据会在一定时间会被更新的情况

该模块内部所做的优化工作：
- 如果应用超级缓存（超级缓存是可选的），由于超级缓存和一级缓存在同一内存，所以内部采用了缓存池的技术，超级缓存先到一级缓存（缓存池）取，没有就创建并放入一级缓存。
- 开发者只需关心设置什么丢弃方案即可，最终这个方案需要的状态数据由模块来自动转型。

该模块支持开发者扩展自己的一级缓存丢弃方案，如果是通过排行来扩展，可以继承抽象类`SortDiscard`，更灵活的方式请实现`Discard`接口。

> 为什么只有一级缓存有数据丢弃方案？因为一级缓存会在内存中创建一个缓存池，而服务器的内存是有限的，所以不适合缓存太多。

## 安装
当前文档使用的版本为2.7.0，使用以下坐标安装：
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>2.7.0</version>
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
@EnableLight
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

### 可复用默认配置的使用例子

这里配置的是全局缓存对象的配置
```yml
milkomeda:
  light:
    # 一级缓存一小时后过期（只适用于LazyExpire策略）
    l1-expire: 3600
    # 二级缓存一天后过期
    l2-expire: 86400
    # 全局使用时间线丢弃策略
    strategy: timeline
```

服务层缓存，注解的使用仿照Spring Cache的参数使用方式，注解属性方法提供了可以覆盖全局默认配置的常用配置，如：discardStrategy、expire、onlyCacheL1、onlyCacheL2。
```java
@Service
public class OrderService {
    // 自定义缓存key
    private static final String G_KEY = "order_list";
    // 缓存60S
    private static final long DEF_EXPIRE_SECONDS = 60;

    // 这里直接使用常量缓存key，缓存数组
    @LightCacheable(value = "orders", key = G_KEY)
    public List<Map<String, Object>> findList() {
        List<Map<String, Object>> list = new ArrayList<>();
        Map<String, Object> map = new HashMap<>();
        map.put("orderId", "1111111");
        map.put("name", "小明");
        map.put("amount", "12000");
        map.put("createTime", new Date());
        list.add(map);
        return list;
    }

    /**
     * 模拟根据订单id查询
     * @param orderId  订单id
     */
    // 参数采集方式生成缓存key
    @LightCacheable(value = "order", key = "'order:' + #orderId", condition = "#orderId!=null", discardStrategy = LightDiscardStrategy.LazyExpire)
    // 调用静态方法生成缓存key
//    @LightCacheable(value = "order", key = "T(com.github.yizzuide.milkomeda.demo.light.pref.CacheKeys).ORDER.key", condition = "#orderId!=null", discardStrategy = LightDiscardStrategy.LazyExpire, expire = DEF_EXPIRE_SECONDS)
    public Order findById(String orderId) {
        log.info("正在从数据库查询：{}", orderId);
        return new Order(orderId, "小明", "1200", new Date());
    }

    // 删除缓存
    @LightCacheEvict(value = "order", key = "'order:' + #orderId")
    public void  deleteById(String orderId) {
      log.info("删除订单：{}", orderId);
    }

    // 更新缓存
    @LightCachePut(value = "order", key = "'order:' + #orderId", condition = "#orderId!=null")
    public Order updateById(String orderId) {
        return new Order(orderId, "小红", "2000", new Date());
    }
}
```

### 自定义实例配置的使用例子
如果项目中，有多个业务需要使用到缓存，而每个业务的缓存策略又是不同的，显然使用全局缓存配置是不能达到要求，下面可以直接在配置里动态添加需要添加一个缓存实例。
```yml
milkomeda:
  light:
    l1-expire: 3600
    l2-expire: 86400
    strategy: timeline
    instances:
      # 缓存实例配置，只缓存到L2并不会过期（没有配置的使用全局默认值），优先级比注解高
      sms-platform-list:
        l2-expire: -1
        only-cache-l2: true
```

使用注解缓存数据：
```java
@LightCacheable(value = "sms-platform-list", key = "'sms:' + #key")
protected SmsPlatformData getLeftHandPointer(String key) {
    return new SmsPlatformData();
}
```