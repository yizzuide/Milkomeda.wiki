## 依赖版本
*1.10.2+*
> 这里要吐糟一个Nexus OSS的上传版本问题，1.10.0、1.10.1由于网络错误，新上传的就要必须递增版本才能成功。

## 模块说明
Light模块是基于Spring Data Redis的封装，用于快速缓存，支持多级缓存方案，目前支持的有：超级缓存（ThreadLocal） -> 一级缓存（内存Map） -> 二级缓存（Redis），其中一级缓存支持以下旧数据丢弃方案：
- HotDiscard：热点排行，使低频热点优先丢弃（默认）。
- TimelineDiscard：时间线排行，时间越早的数据优先丢弃。

该模块内部所做的优化工作：
- 如果应用超级缓存（超级缓存是可选的），由于超级缓存和一级缓存在同一内存，所以内部采用了缓存池的技术，超级缓存先到一级缓存（缓存池）取，没有就创建并放入一级缓存。
- 开发者只需关心设置什么丢弃方案即可，最终这个方案需要的状态数据由模块来自动转型。

该模块支持开发者扩展自己的一级缓存丢弃方案，如果是通过排行来扩展，可以继承抽象类`SortDiscard`，更灵活的方式请实现`Discard`接口。

> 为什么只有一级缓存有数据丢弃方案？因为一级缓存会在内存中创建一个缓存池，而服务器的内存是有限的，所以不适合缓存太多。

## 核心API
### Cache接口
`Cache<V,E>`是一个接口，`LightCache<V,E>`作为默认实现的具体类，提供了存储映射型数据，`V`代表标识数据，`E`为业务数据（如：实体类POJO），缓存数据以`Spot<V, E>`封装，以下是最常用的方法：
- `void set(String key, Spot<V, E> spot)`: 设置缓存数据。
- `Spot<V, E> get(String key, Class<V> vClazz, Class<E> eClazz)`: 获取缓存数据。
- `Spot<V, E> get(String key, TypeReference<V> vTypeRef, TypeReference<E> eTypeRef)`: 支持复杂泛型的获取缓存数据。

### CacheHelper
这是`Cache`API接口的帮助类，提供非常方便的方法，内部自动设置设置缓存，支持简单泛型和复杂数据泛型，有以下关键方法：
```java
 // 支持一级缓存、二级缓存，参数列表：缓存实例，标识Class，数据Class，标识对象，缓存key生成器，缓存数据生成器
 <V, E> E get(Cache<V, E> cache, Class<V> vClazz, Class<E> eClazz, V id,
                                Function<V, String> keyGenerator, Function<V, E> dataGenerator);
 // 支持超级缓存、一级缓存、二缓存，参数列表：缓存实例，标识Class，数据Class，缓存key生成器，缓存数据生成器
 <V, E> E get(Cache<V, E> cache, Class<V> vClazz, Class<E> eClazz,
                                Function<V, String> keyGenerator, Function<V, E> dataGenerator);

// 下面两个方法与上面区别是替换成TypeReference
<V, E> E get(Cache<V, E> cache, TypeReference<V> vTypeRef, TypeReference<E> eTypeRef,
                                V id, Function<V, String> keyGenerator, Function<V, E> dataGenerator)

<V, E> E get(Cache<V, E> cache, TypeReference<V> vTypeRef, TypeReference<E> eTypeRef,
                                Function<V, String> keyGenerator, Function<V, E> dataGenerator)
```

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
    public Order detail(String orderId) {
//        return CacheHelper.get(lightCache, String.class, Order.class, orderId, (id) -> "order:" + id, (id) -> orderService.findById(id));
        // 使用TypeReference支持的泛型更加强大，只是在当前简单的例子看不出来，如：TypeReference<List<Page<User>>>
        return CacheHelper.get(lightCache, new TypeReference<String>() {}, new TypeReference<Order>() {}, orderId, (id) -> "order:" + id, (id) -> orderService.findById(id));
    }
}
```

下面让我们应用上超级缓存，先在应用前的作一些准备工作，我们通过Spring MVC拦截器在使用超级缓存来存储参数：
```java
@Component
public class RequestInterceptor implements HandlerInterceptor {

    @Resource
    private Cache<String, Order> lightCache;

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        String id = request.getParameter("id");
        // 根据API接口需要匹配贷款方产品id，并放置上下文数据
        if (StringUtils.hasLength(id)) {
            lightCache.set(id);
        }
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        // 此处可以不写，因为对于一级缓存的缓存池来说不需要回收，这里调用remove方法只是移除了引用而已，但为了保持开发中良好防对象泄露，可以调用一下
        lightCache.remove();
    }
}


@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Resource
    private RequestInterceptor requestInterceptor;

    // 如果有通过拦截器使用超级缓存来缓存参数，配置必需放在这个类！！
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

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(requestInterceptor).order(-1).addPathPatterns("/order/**");
    }
}
```

应用超级缓存后的使用方式：
```java
@RestController
@RequestMapping("order")
public class OrderController {

    @Resource
    private Cache<String, Order> lightCache;

    @Resource
    private OrderService orderService;

    @RequestMapping("detail2")
    public Order detail2(String orderId) {
        // 从缓存获取数据，支持超级缓存、一级缓存、二级缓存（如果使用默认配置的话）
        return CacheHelper.get(lightCache, String.class, Order.class, (id) -> "order:" + id, (id) -> orderService.findById(id));
    }
}
```