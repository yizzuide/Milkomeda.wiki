## 依赖版本
1.18.0+

## 安装
当前文档使用的版本为1.18.0，使用以下坐标安装：
```xml
<dependency>
  <groupId>com.github.yizzuide</groupId>
  <artifactId>milkomeda-spring-boot-starter</artifactId>
  <version>1.18.0</version>
</dependency>
```

## 开始使用
### 配置
```yml
milkomeda:
    neutron:
        # 不使用持久化（在不添加Quartz那些表数据情况下）
        serializable: false
```

### 实现
```java
@RestController
@RequestMapping("neutron")
public class NeutronController {

    private static String jobName = "neutron_rotation";

    @RequestMapping("add")
    public ResponseEntity<?> add() {
        Neutron.addJob(jobName, NeutronJob.class, "1/5 * * * * ?");
       // 动态添加实现
       // String clazzName = 从数据库读取配置的class
       // Class clazz = Class.forName(clazzName)
       // Neutron.addJob(jobName, (Class<? extends Job>)clazz, "1/5 * * * * ?")
        return ResponseEntity.status(HttpStatus.OK).build();
    }

    @RequestMapping("remove")
    public ResponseEntity<?> remove() {
        Neutron.removeJob(jobName);
        return ResponseEntity.status(HttpStatus.OK).build();
    }

    @RequestMapping("update")
    public ResponseEntity<?> update() {
        Neutron.modifyJobTime(jobName, "* * * * * ?");
        return ResponseEntity.status(HttpStatus.OK).build();
    }

}
```
