## 版本要求
*1.6.0+*

## 模块说明
Pillar模块用于if/else业务代码拆分，解决if/else过多且业务逻辑过长问题。

## 核心API
- `Pillar<P, R>`：单业务线需要实现的接口，`P`表示入参，`R`表示结果数据。
- `PillarExecutor<P, R>`：业务线执行器，根据业务标识符执行相应`Pillar`。

## 使用方式
先定义业务线的检举类型，需要实现`PillarType`接口：
```java
public enum TradeType implements PillarType {
    // 支付
    PAY(1, "PAY"),
    // 充值
    RECHARGE(2, "RECHARGE"),
    ;

    private Integer type;
    private String typeName;


    // 匹配的标识符
    @Override
    public Object identifier() {
        return type;
    }

    // 匹配的业务类型名
    @Override
    public String pillarType() {
        return typeName;
    }
}
```

加入一下配置：
```java
@Configuration
public class PillarConfig {

    @Autowired
    private List<Pillar<Map<String, String>, ReturnData>> pillars;

    @Bean
    public PillarExecutor<Map<String, String>, ReturnData> pillarExecutor() {
        PillarExecutor<Map<String, String>, ReturnData> pillarExecutor = new PillarExecutor<>();
        pillarExecutor.addPillarList(pillars);
        return pillarExecutor;
    }
}
```

创建几个例子中使用到的业务线：
```java
@Component
public class PayPillar implements Pillar<Map<String, String>, ReturnData> {
    // 当前业务线支持的类型
    @Override
    public String supportType() {
        return TradeType.PAY.getTypeName();
    }

    // 业务处理方法
    @Override
    public void process(Map<String, String> params, ReturnData result) {
      log.info("正在组装支付的参数：{}", params);
      log.info("调用第三方支付平台来完成支付");
        // 解析第三方支付平台的返回结果。。
        // 响应处理结果
        result.setCode("200");
        result.setSuccess(true);
    }
}

@Component
public class RechargePillar implements Pillar<Map<String, String>, ReturnData> {
    @Override
    public String supportType() {
        return TradeType.RECHARGE.getTypeName();
    }

    @Override
    public void process(Map<String, String> params, ReturnData result) {
        log.info("正在组装充值的参数：{}", params);
        log.info("调用第三方支付平台来完成充值");
        // 解析第三方支付平台的返回结果。。
        // 响应处理结果
        result.setCode("200");
        result.setSuccess(true);
    }
}
```

在控制器中的应用：
```java
@RequestMapping("pay")
public class PayController {

    @Autowired
    private PillarExecutor<Map<String, String>, ReturnData> pillarExecutor;

    /**
     * 第三方平台银行卡预支付
     * @param params type 支付类型
     * @return ReturnData
     */
    @RequestMapping("bankcardPrepay")
    public ResponseEntity<ReturnData> bankcardPrepay(@RequestParam Map<String, String> params) {
        String type = params.get("type");
        // 匹配标识符
        String pillarType = PillarRecognizer.typeOf(TradeType.values(), type);

        // 直接获得 Pillar 处理单元柱类型名
        ReturnData returnData = new ReturnData();
        if (pillarType == null) {
            returnData.setCode("400");
            returnData.setSuccess(false);
            returnData.setMsg("type 参数错误");
            return ResponseEntity.ok(returnData);
        }

        // 将 if/else 分支分流
        pillarExecutor.execute(pillarType, params, returnData);

        return ResponseEntity.ok(returnData);
    }
    
}
```