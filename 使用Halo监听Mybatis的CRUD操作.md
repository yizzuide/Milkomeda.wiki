## 依赖版本
2.5.0+

## 模块说明
监听Mybatis的CURD操作，可以有以下两种技术来实现：
- Spring AOP
- Mybatis Interceptor

方案一在Spring 5.x/SpringBoot 2.x以上才支持Mapper的切面，并且切入的方法需要考虑Mapper提供的所有自定义方法，从编写来讲表达式过长，且容易漏掉的情况，最麻烦的是参数的类型多种多样导致难以采集；方案二是Mybatis提供的拦截器，不用考虑有多少Mapper业务方法，只需要关心CURD哪些类型的操作，采集的参数类型相对固定，但代码编写上相比方案一要复杂一些。

该模块基于Mybatis Interceptor封装，让SpringBoot项目接入更加方便，采用了声明式编程方案，支持前置、后置（默认）监听。

业务应用案例：
- 监听业务系统订单表的增删改，推送到风控系统
- 用户操作日志记录
- 查询关联字典id时，同时查询出字典名

## 安装
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>2.5.1</version>
</dependency>
```

## 开启模块
```java
@EnableHalo
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```


## 开始使用
```java
@Slf4j
@HaloHandler // 声明为Halo组件处理器
public class OrderHandler {
    // 可注入其它Bean
    // @Autowired
    // private RiskService riskService;

    // 前置监听
    @HaloListener(tableName = "t_order", type = HaloType.PRE)
    public void handlePre(Object param, SqlCommandType commandType) {// 散装参数方式
        // param可能是实体类型、简单数据类型、Map
        log.info("监听到【t_order】表操作：{}，参数：{}", commandType, param);
    }

    // 后置监听
    // 默认监听所有的表
    // 默认type = HaloType.POST
    @HaloListener
    public void handle(HaloMeta haloMeta) { // 推荐使用封装的参数类型
        log.info("监听到【{}】表操作：{}，参数：{}, 结果:{}", haloMeta.getTableName(), haloMeta.getSqlCommandType(),
                haloMeta.getParam(), haloMeta.getResult());
    }
}
```