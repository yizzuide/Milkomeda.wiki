## 依赖版本
*1.13.0+*

## 模块说明
Echo模块是基于RestTemplate的封装，用于第三方平台请求，具有以下特点：
- 基于抽象请求层的钩子回调，每个第三方有一个请求实现类，以最少的代码实现更多地业务。
- 统一的响应数据类型，通过规范的接口适配不同的第三方平台响应字段。
- 提供签名、验签、数据加密等一条龙技术支撑以应对不同第三方平台的请求要求。
- 支持Https，支持请求并发线程池，支持请求过程日志记录，支持响应数据字段的下划线自动转驼峰（不需要你在字段上配置），你要的全都有！

> 如果你项目已经有了一个`RestTemplate`实例，并不会影响你之前实例使用方式，本模块的`RestTemplate`实例使用了特殊的bean名以区分使用。

## 核心API
### EchoResponseData<T>接口
该接口用于规范统一不同第三方的响应数据类型，不同的第三方需要有对应的适配器。

### EchoRequest抽象类
不同的第三方需要继承这个抽象类实现对应的EchoRequest，因为每个第三方平台的签名、验签等规则不一样。以下是关键请求方法：
```java
// 返回的响应字段data是个Map，使用这个方法
public EchoResponseData<Map<String, Object>> sendPostForResult(String url, Map<String, Object> map) throws EchoException;
// 返回的响应字段data是Map或List，且不需要支持下划线转驼峰，使用这个方法
public <T> EchoResponseData<T> sendPostForResult(String url, Map<String, Object> params, TypeReference<T> specType) throws EchoException;
// 返回的响应字段data是Map或List，需要支持下划线转驼峰，使用这个方法
public <T> EchoResponseData<T> sendPostForResult(String url, Map<String, Object> params, TypeReference<T> specType, boolean forceCamel) throws EchoException;
```

## 配置
在引入当前项目坐标后，需要启用Echo模块：
```java
@EnableEcho
@SpringBootApplication
public class MilkomedaDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(MilkomedaDemoApplication.class, args);
    }
}
```

在application.yml文件中配置开启模块的请求日志跟踪输出（1.13.2以上支持且默认为不输出，1.13.0默认是输出的）
```yml
# 配置是否显示跟踪日志信息（线上环境应该关闭）
milkomeda:
  show-log: true
```


## 开始使用
实现第三方平台响应数据的适配器，其中的`<T>`用于IDE的返回值类型推导，如果不理解的话，照着下面的的这么添加就行（这个泛型如果不添加，后面使用请求类调用请求方法时IDE会不开心的，顺便给你抛个黄色警告），如果响应数据字段不是接口规范的`code`、`msg`、`data`，在实现接口的**Getter**下返回对应的字段即可，如下面这样适配`errorMsg`到`msg`的例子：
```java
@Data
public class SimpleEchoResponseData<T> implements EchoResponseData<T> {
    // 以下字段对接作为对接一个第三方平台的例子，不一定适用你的情况
    private String code;
    private String errorMsg;
    private T data;

    // 如果参数的getter和接口定义不一致，可以这样适配一下，这样达到对外都是统一的
    @Override
    public String getMsg() {
        return errorMsg;
    }
}
```

> 如果第三方响应字段是`error_msg`，是定义`error_msg`还是`errorMsg`？这个可以在请求实现类调用`public <T> EchoResponseData<T> sendPostForResult(String url, Map<String, Object> params, TypeReference<T> specType, boolean forceCamel)`时可以由你选择，`forceCamel`如果传`true`，就会把所有下划线字段转驼峰风格，且支持无限级深度转换。（为了奖励楼主为开发者着想的精神，Star⭐一下吧！）

实现具体请求类，不要被下面大量代码吓到，这个例子是为了全面列出所有功能，你可能只用实现第一个方法就行：
```java
@Slf4j
@Component
public class SimpleEchoRequest extends EchoRequest {
    // 唯一必需实现的方法
    @Override
    protected <T> EchoResponseData<T> responseData() {
        return new SimpleEchoResponseData<>();
    }

   // 可选覆盖，如果有需要在检测响应失败后给外面调用层抛出异常以作后续业务处理时可以用到
    @Override
    protected void checkResponse(EchoResponseData responseData) throws EchoException {
        // 检测第三方返回的code是否ok
        if (!("200".equals(responseData.getCode()))) {
            log.error("SimpleEchoRequest:- response error with msg: {}, code:{}", responseData.getMsg(), responseData.getCode());
            // 抛出异常，在请求代码处可以捕获
            throw new EchoException(ErrorCode.VENDOR_RESPONSE_IS_FAIL, responseData.getMsg());
        }
    }

    // 默认使用application/json，如果对接的第三方就是json通信这个方法不用覆盖
    @Override
    protected void appendHeaders(HttpHeaders headers) {
        // 如果使用application/x-www-form-urlencoded，注解下面这行
        super.appendHeaders(headers);
        // 可以设置为application/x-www-form-urlencoded
//        headers.setContentType(MediaType.APPLICATION_FORM_URLENCODED);
    }

    // 添加统一传递参数，如appId、签名等，如是不需要可不用覆盖这个类
    @Override
    protected void signParam(Map<String, Object> inParams, Map<String, Object> outParams) {
        // 父类实现直接将 inParams 数据给到 outParams
//        super.signParam(inParams, outParams);

        // 如果设置了MediaType.APPLICATION_FORM_URLENCODED，则outParams为LinkedMultiValueMap
        /*if (outParams instanceof LinkedMultiValueMap) {
            LinkedMultiValueMap multiValueMap = (LinkedMultiValueMap) outParams;
            multiValueMap.add("appId", "1000");
            multiValueMap.add("timestamp", "2019-09-21 17:12:00");
            multiValueMap.add("version", "1.0");
            // ...
        }*/

        // 下面是签名的例子
        outParams.put("appId", "1000");
        outParams.put("version", "1.0");
        DataTypeConvertUtil.clearEmptyValue(inParams); // 去空值
        String bizContent = JSONUtil.serialize(inParams); // 序列化业务参数
        outParams.put("biz_data", bizContent);
        // 将outParams转成：name=val&name2=val2...
        String signStr = DataTypeConvertUtil.map2FormData(outParams, false);
        log.info("SimpleEchoRequest:- 原签名串：{}", signStr);

        String sign = EncryptUtil.sign(signStr, getPriKey(), EncryptUtil.SIGN_TYPE_RSA2);
        outParams.put("sign", sign);
    }

    // 用于回调的验签，如是不需要可不用覆盖这个类
    @Override
    public Map<String, Object> verifyParam(Map<String, Object> inParams) {
        String sign = (String) inParams.remove("sign");
        String signStr = DataTypeConvertUtil.map2FormData(inParams, false);
        log.info("SimpleEchoRequest:- 原验签串：{}", signStr);
        boolean isVerified = EncryptUtil.verify(signStr, sign, getParPubKey(), EncryptUtil.SIGN_TYPE_RSA2);
        if (!isVerified) {
            log.error("SimpleEchoRequest:- 验签失败，params：{}", inParams);
            return null;
        }
        return inParams;
    }

    private String getParPubKey() {
        return "MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQCa9bXW/GTqseFLWxBfnECbxaNcMTAGDojSnmwtUcPd9mwnevRguOIDbOxbSsIwDtN9bw3o16V5N+Y7iuluEHsrWhrhC9RQx6LA9h8nuTE6c1HSstgq7y+DSPvZrbou5zZnDbgP45M2LT2MXd3HaApq+Ocvg5gp11WhKRa4AgXerQIDAQAB";
    }

    private String getPriKey() {
        return "MIICdwIBADANBgkqhkiG9w0BAQEFAASCAmEwggJdAgEAAoGBAJr1tdb8ZOqx4UtbEF+cQJvFo1wxMAYOiNKebC1Rw932bCd69GC44gNs7FtKwjAO031vDejXpXk35juK6W4QeytaGuEL1FDHosD2Hye5MTpzUdKy2CrvL4NI+9mtui7nNmcNuA/jkzYtPYxd3cdoCmr45y+DmCnXVaEpFrgCBd6tAgMBAAECgYBuFRGZ6XFTnQw8uTN3iIwJXSzBCJxiIR8n6K1WwJhRbYbFwT4sHAtLfaym6gPrmgy6NhN+jvuZkpF3SSatLv4f3vwu3ToZcmi6A0LlVzFT7cMHBzMP/Ev09aa0N/j9+ykPlJH06ehkvwz/504GEDwLt2791MxWqtZJjuDNWloWQQJBAOaQ+jgUmjIkKX09/x0a8P13JezBP14UV5cZLvoRWW8XzTkfZx/rpC7irpijvcwBhi45kIg8JrIngYm5/QSkLDECQQCsDakrLtIJLenTSHmFi2KfI2EHYT0deFrK92+VDY15iE7gBQBvbiZiAKwjV33gcrtS6JTZWtxKeOAUUPTiUgc9AkEA1Gb+e6dPHZ3+sqfoWxG0rGuU/nRQQgUPY90JT8mn0BXnMxZg1CEqkR62pVtCv6svx2m0Yiy3oSuPxCcYlawAIQJAW5lORjJAGij6gsTkBagmkkjYoIAxdF4eIE7JdhZoCpr6OyQOjkSbZLOs8Yfj+Tm75zDyBiHshC2ERuyu40r+lQJBAJ+SImDYm9NLqo6hq1+FTI1apKyq8rsuQYL8IRsYAHmOGCNmHN1b/AFitHaptZXYOtiZyuEP8xP86Np8vrTUKSg=";
    }
}
```

下面是使用的例子：
```java
@Slf4j
@RestController
public class EchoController {

    @Resource
    private EchoRequest simpleEchoRequest;

    // 模拟一个第三方平台开户接口
    @RequestMapping("/echo/account/open")
    public ResponseEntity<Map<String, Object>> openAccount(@RequestBody Map<String, Object> params) {
        log.info("接收调用方参数：{}", params);
        Map<String, Object> data = new HashMap<>();
        // 第三方平台根据我们提供的公钥验签（如果是第三方平台回调我们的接口验签需要使用第三方提供的公钥，验签方式相同）
        Map<String, Object> map = simpleEchoRequest.verifyParam(params);
        if (map == null) {
            data.put("code", "403");
            data.put("error_msg", "验签失败");
            data.put("data", null);
        } else {
            data.put("code", "200");
            data.put("error_msg", "");
            data.put("data", new HashMap<String, Object>(){
                private static final long serialVersionUID = -7494033976315538458L;
                {
                    put("order_id", "12343243434324324");
                }});
        }
        return ResponseEntity.ok(data);
    }

    // 请求第三方平台开户接口
    @RequestMapping("/test/echo/account/open")
    public ResponseEntity<Map<String, Object>> requestOpenAccount() {
        Map<String, Object> reqParams = new HashMap<>();
        reqParams.put("uid", "1101");
        reqParams.put("name", "yiz");
        reqParams.put("id_no", "14324357894594483");

        try {
            // 发送请求，内部会进行签名
            // TypeReference比用xxx.class在泛型的支持上要强得多，IDE也会智能检测匹配成功
            // 如果第三方的data是一个json数组，可以传new TypeReference<List<Map<String, Object>>>() {}，返回结果用EchoResponseData<List<Map<String, Object>>>接收
            EchoResponseData<Map<String, Object>> responseData = simpleEchoRequest.sendPostForResult("http://localhost:8091/echo/account/open", reqParams, new TypeReference<Map<String, Object>>() {}, true);
            log.info("responseData: {}", responseData);
        } catch (EchoException e) {
            log.error("请求第三方开户接口出错：{}", e.getMessage());
            // 出错的业务处理。。。
        }

        Map<String, Object> data = new HashMap<>();
        data.put("code", "200");
        data.put("error_msg", "");
        return ResponseEntity.ok(data);
    }
}
```
