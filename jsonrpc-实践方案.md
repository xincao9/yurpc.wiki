####  服务端启动

```
JsonRPCServer jsonRPCServer = JsonRPCServer.defaultJsonRPCServer();
jsonRPCServer.start();
```

#### 服务端关闭

```
jsonRPCServer.shutdown();
```

#### 服务接口定义

```
public interface SayService {

	Map<Integer, Say> perform(Map<Integer, Say> saies);
}
```

#### 服务端接口实现

```
public class SayServiceImpl implements SayService {

    @Override
    public Map<Integer, Say> perform(Map<Integer, Say> saies) {
        return saies;
    }

}
```

#### 服务注册

```
jsonRPCServer.register(new SayServiceImpl());
```

#### 消费端客户端启动

```
JsonRPCClient jsonRPCClient = JsonRPCClient.defaultJsonRPCClient();
jsonRPCClient.start();
```

#### 消费端客户端关闭

```
jsonRPCClient.shutdown();
```

#### 消费端服务调用

```
String value = RandomStringUtils.randomAscii(128);
Say say = new Say(no, value);
System.out.println(sayService.perform(Collections.singletonMap(no, say)));
```