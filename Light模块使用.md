## 模块说明
Light模块是基于Spring Data Redis的封装，用于快速缓存，一级缓存（内存）支持以下旧数据丢弃方案：
- HotDiscard：热点排行，使低频热点优先丢弃
- TimelineDiscard：时间线排行，时间越早的数据优先丢弃

该模块支持开发者扩展自己的丢弃方案，如果是通过排行来扩展，可以继承抽象类`SortDiscard`，更灵活的方式请实现`Discard`接口。

> 为什么只有一级缓存有数据丢弃方案？因为每个服务运行的内存有限，过早的旧数据浪费内存，而二级缓存支持分布式扩展

## 核心API之LightCache
`LightCache<V,E>`提供了存储映射型数据，`V`代表视图数据，`E`为业务数据（如：实体类POJO），如果开发者只需要存储业务数据，可设置为`LightCache<?, Entity>`，设置缓存数据通过`set("key", new Spot<>(entity实例))`。
- `void set(String key, Spot<V, E> spot)`: 设置缓存数据。
- `Spot<V, E> get(String key)`: 获取缓存数据。

注意：对于不同的缓存数据，key不要重复，如果重复会替换旧数据。

## 开始使用
下面是一个带视图数据的使用，先进行一下配置（该模块没有自动注册，因为缓存的数据类型需要开发者提供）：
```java
@Configuration
public class Config {
    @Bean
    public LightCache<Pillar<Map<String, String>, ReturnData>, PayEntity> lightCache() {
        LightCache<Pillar<Map<String, String>, ReturnData>, PayEntity> lightCache = new LightCache<>();
        // 设置一级缓存个数，默认为64
//        lightCache.setL1MaxCount(64);
        // 设置一级缓存超出后丢弃的百分比，默认为0.1
//        lightCache.setL1DiscardPercent(0.1F);
        // 设置丢弃策略，默认为HotDiscard（丢弃低频热点），可选TimelineDiscard（丢弃旧时间线数据）
        lightCache.setDiscardStrategy(new TimelineDiscard<>());
        // 只存储到一级缓存，默认为false
//        lightCache.setOnlyCacheL1(false);
        return lightCache;
    }
}
```

带视图数据的缓存使用方式：
```java
    Spot<Pillar<Map<String, String>, ReturnData>, PayEntity> spot = lightCache.get(type);
    if (spot == null) {
       // 这里使用了Pillar模块，用于业务if/else分流，如果不能理解就当作Object理解就行
       Pillar<Map<String, String>, ReturnData> pillar = pillarExecutor.getPillars(pillarType).get(0);
       // 模拟从数据库查找
       PayEntity payEntity = payService.get(type);
       spot = new Spot<>(pillar, payEntity);
       lightCache.set(type, spot);
    }
// 业务就可以使用spot的业务数据了
```

下面的部分代码来自真实业务，只缓存业务数据，用于SaaS服务下合作平台的信息匹配，配置如下：
```java
@Configuration
public class Config {
    // 给这个注册的Bean取个名，这样可以针对不同的业务匹配不同的缓存实例
    @Bean("productAPILightCache")
    public LightCache<?, APIProduct> productAPILightCache() {
        return new LightCache<>();
    }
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


