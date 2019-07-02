## 模块说明
Light模块是基于Spring Data Redis的封装，用于快速缓存，支持多级缓存方案，目前支持的有：超级缓存（ThreadLocal） -> 一级缓存（内存Map） -> 二级缓存（Redis），其中一级缓存支持以下旧数据丢弃方案：
- HotDiscard：热点排行，使低频热点优先丢弃（默认）。
- TimelineDiscard：时间线排行，时间越早的数据优先丢弃。

该模块内部所做的优化工作：
- 如果应用超级缓存（超级缓存是可选的），由于超级缓存和一级缓存在同一内存，所以内部采用了缓存池的技术，超级缓存先到一级缓存（缓存池）取，没有再创建并放入一级缓存。
- 开发者只需关心设置什么丢弃方案即可，最终这个方案需要的状态数据由模块来自动转型，所以开发者只需要创建`Spot`(缓存数据的封装类），对于模块提供的子类型交由内部管理。

该模块支持开发者扩展自己的丢弃方案，如果是通过排行来扩展，可以继承抽象类`SortDiscard`，更灵活的方式请实现`Discard`接口。

> 为什么只有一级缓存有数据丢弃方案？因为一级缓存会在内存中创建一个缓存池，而服务器的内存是有限的，所以不适合缓存太多。

## 核心API
`Cache<V,E>`是一个接口，`LightCache<V,E>`作为默认实现的具体类，提供了存储映射型数据，`V`代表标识数据，`E`为业务数据（如：实体类POJO），缓存数据以`Spot<V, E>`封装，以下是最常用的方法：
- `void set(String key, Spot<V, E> spot)`: 设置缓存数据。
- `Spot<V, E> get(String key, Class<V> vClazz, Class<E> eClazz)`: 获取缓存数据。
- `Spot<V, E> get(String key, TypeReference<V> vTypeRef, TypeReference<E> eTypeRef)`: 支持复杂泛型的获取缓存数据。

注意：对于不同的缓存数据，key不要重复，如果重复会替换旧数据。

## 开始使用
下面通过一个实现讲解只使用一级缓存和二级缓存，先进行一下配置：
```java
    @Bean("lightCache")
    public Cache<String, Order> lightCache() {
        LightCache<String, Order> lightCache = new LightCache<>();
        // 设置一级缓存个数，默认为64
//        lightCache.setL1MaxCount(64);
        // 设置一级缓存超出后丢弃的百分比，默认为0.1
        lightCache.setL1DiscardPercent(.3F);
        // 设置丢弃策略，默认为HotDiscard（丢弃低频热点），可选TimelineDiscard（丢弃旧时间线数据）
//        lightCache.setDiscardStrategy(new TimelineDiscard<>());
        // 设置只存储到一级缓存，默认为false
//        lightCache.setOnlyCacheL1(false);
        return lightCache;
    }
```

在控制器中使用缓存（这个例子举得不是很好，订单容易变动，一般缓存一些不容易修改的数据，如：产品）：
```java
@RestController
@RequestMapping("order")
public class OrderController {

    @Resource
    private Cache<String, Order> lightCache;

    @Resource
    private OrderService orderService;

    @RequestMapping("detail")
    public Order detail(String id) {
        // 设置缓存key
        String key = "order:" + id;
        // Spot<String, Order> spot = lightCache.get(key, String.class, Order.class);
        // 使用TypeReference支持的泛型更加强大，只是在当前简单的例子看不出来，如：TypeReference<List<Page<User>>>
        Spot<String, Order> spot = lightCache.get(key, new TypeReference<String>() {}, new TypeReference<Order>() {});
        if (spot == null) {
            // 从数据库获取
            Order order = orderService.findById(id);
            spot = new Spot<>(id, order);
            lightCache.set(key, spot);
            return order;
        }
        return spot.getData();
    }
}
```
