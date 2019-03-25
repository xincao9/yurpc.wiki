**吞吐量测试**

```
macOS Mojava
处理器 2.3 GHz Intel Core i5
内存 16 GB 2133 MHz LPDDR3
网卡 千兆网卡
```

```
bogon% wrk -c 16 -t 2 -d 30s 'http://localhost:8080/stream'
Running 30s test @ http://localhost:8080/stream
  2 threads and 16 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.29ms    1.03ms  46.19ms   96.13%
    Req/Sec     6.36k     0.97k    7.84k    78.67%
  379551 requests in 30.02s, 88.03MB read
Requests/sec:  12645.19
Transfer/sec:      2.93MB
```
```
结论：网卡读写吞吐量为 88.03MB，接近于极限值 100MB
```
