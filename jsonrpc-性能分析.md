**机器配置**

```
macOS Mojava
处理器 2.3 GHz Intel Core i5
内存 16 GB 2133 MHz LPDDR3
网卡 千兆网卡
```
**_压测工具_**

* [jsonrpc-benchmark](https://oss.sonatype.org/service/local/repositories/releases/content/com/github/xincao9/jsonrpc-benchmark/1.2.4/jsonrpc-benchmark-1.2.4.jar)
* /dubbo/stream dubbo用来模拟计算密集型应用
* /dubbo/sleep dubbo用来模拟IO密集型应用, 提供者sleep时间为 0-50ms 的随机时间，期望值为25ms
* /jsonrpc/stream jsonrpc用来模拟计算密集型应用
* /jsonrpc/sleep jsonrpc用来模拟IO密集型应用, 提供者sleep时间为 0-50ms 的随机时间，期望值为25ms

**数据表格**

<table>
<tr>
<td>框架</td>
<td>接口</td>
<td>线程</td>
<td>链接</td>
<td>次数</td>
<td>QPS</td>
<td>吞吐量</td>
<td>平均耗时</td>
</tr>
<tr>
<td>dubbo</td>
<td>/dubbo/stream</td>
<td>2</td>
<td>16</td>
<td>1</td>
<td>6052.90</td>
<td>42.19MB</td>
<td>4.30ms</td>
</tr>
<tr>
<td>dubbo</td>
<td>/dubbo/stream</td>
<td>2</td>
<td>16</td>
<td>2</td>
<td>10332.60</td>
<td>71.97MB</td>
<td>1.69ms</td>
</tr>
<tr>
<td>jsonrpc</td>
<td>/jsonrpc/stream</td>
<td>2</td>
<td>16</td>
<td>1</td>
<td>9119.72</td>
<td>63.52MB</td>
<td>2.07ms</td>
</tr>
<tr>
<td>jsonrpc</td>
<td>/jsonrpc/stream</td>
<td>2</td>
<td>16</td>
<td>2</td>
<td>14200.14</td>
<td>98.84MB</td>
<td>1.15ms</td>
</tr>
<tr>
<td>dubbo</td>
<td>/dubbo/sleep</td>
<td>16</td>
<td>128</td>
<td>1</td>
<td>4477.63</td>
<td>17.99MB</td>
<td>28.59ms</td>
</tr>
<tr>
<td>dubbo</td>
<td>/dubbo/sleep</td>
<td>16</td>
<td>128</td>
<td>2</td>
<td>4378.68</td>
<td>17.59MB</td>
<td>29.20ms</td>
</tr>
<tr>
<td>jsonrpc</td>
<td>/jsonrpc/sleep</td>
<td>16</td>
<td>128</td>
<td>1</td>
<td>4397.55</td>
<td>17.67MB</td>
<td>29.60ms</td>
</tr>
<tr>
<td>jsonrpc</td>
<td>/jsonrpc/sleep</td>
<td>16</td>
<td>128</td>
<td>2</td>
<td>4514.74</td>
<td>18.14MB</td>
<td>28.31ms</td>
</tr>
</table>

**结论:** *jsonrpc 在计算密集型应用中性能高dubbo30%，在IO密集型应用中性能相似*
