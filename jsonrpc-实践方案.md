###  服务端启动

`JsonRPCServer jsonRPCServer = JsonRPCServer.defaultJsonRPCServer();`

`jsonRPCServer.start();`

### 服务端关闭

`jsonRPCServer.shutdown();`

### 服务接口定义

`public interface SayService {`

	`Map<Integer, Say> perform(Map<Integer, Say> saies);`
`}`

### 服务端接口实现

`public class SayServiceImpl implements SayService {`

    `@Override`
    `public Map<Integer, Say> perform(Map<Integer, Say> saies) {`
        `return saies;`
    `}`

`}`

### 服务注册

`jsonRPCServer.register(new SayServiceImpl());`