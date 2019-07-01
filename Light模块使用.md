## 模块说明
Light模块是基于Spring Data Redis的封装，用于快速缓存，一级缓存（内存）支持以下旧数据丢弃方案：
- HotDiscard：热点排行，使低频热点优先丢弃
- TimelineDiscard：时间线排行，时间越早的数据优先丢弃

该模块支持开发者扩展自己的丢弃方案，如果是通过排行来扩展，可以继承抽象类`SortDiscard`，更灵活的方式请实现`Discard`接口。

> 为什么只有一级缓存有数据丢弃方案？因为一级缓存会在内存中创建一个缓存池，而服务器的内存是有限的，所以不适合缓存太多。

## 核心API
`Cache<V,E>`是一个接口，`LightCache<V,E>`作为默认实现的具体类，`LightCache<V,E>`提供了存储映射型数据，`V`代表标识数据，`E`为业务数据（如：实体类POJO），以下是最常用的方法：
- `void set(String key, Spot<V, E> spot)`: 设置缓存数据。
- `Spot<V, E> get(String key, Class<V> vClazz, Class<E> eClazz)`: 获取缓存数据。

如果开发者只需要存储业务数据，可设置为`LightCache<?, Entity>`，设置缓存数据通过`set("key", new Spot<>(entity实例))`。

注意：对于不同的缓存数据，key不要重复，如果重复会替换旧数据。

## 开始使用
先来看一个带标识数据的使用，先进行一下配置（该模块没有自动注册，因为缓存的数据类型需要开发者提供）：
```java
    @Bean("lightCache")
    public LightCache<String, Order> lightCache() {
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

在控制器中使用的例子：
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

下面是一个不带标识数据的例子，部分来自真实的业务，同样先配置：
```java
    @Bean("productAPILightCache")
    public LightCache<?, APIProduct> lightCache() {
        return new LightCache<>();
    }
```

接下来通过产品标识，获取SaaS服务下的其它平台信息：
```java
    // 使用@Resource能通过字段名找到bean名为productAPILightCache
    @Resource
    private LightCache<?, APIProduct> productAPILightCache;

    public APIProduct getProduct(Long platformProductId) {
        String key = "platform:product:{PRODUCTID}".replace("{PRODUCTID}",platformProductId.toString());
        // 直接尝试从内存获取
        Spot<?, APIProduct> spot = productAPILightCache.get(key);
        if (spot != null) {
            return spot.getData();
        }

        // 从数据库查询
        APIProduct productAPI = productAPIService.queryByProductId(platformProductId);
        if (productAPI == null) {
            log.info("ProductOrderAPI:- 平台产品id={}，在我方数据库中未找到记录", platformProductId);
            throw new SdException(SdErrorCode.RECORD_IS_NOT_EXISTS, "该平台产品未在我方库中录入，查询失败！");
        }
        // 缓存方式： 一级缓存（内存，默认缓存64个，超出时使用热点旧数据丢弃策略） -> 二级缓存（Redis）
        productAPILightCache.set(key, new Spot<>(productAPI));
        return productAPI;
    }
```


