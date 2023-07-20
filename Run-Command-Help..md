# jmeter通过命令行动态设置线程数
```shell
jmeter -Jthread=20 -Jduration=20 -Jcount=-1 -Dprotocol=https -Durl=device.didi365.com -Dport=443 -n -t demo.jmx -r -l demo.jtl
exp help:
-Jthread 并发数
-Jduration 持续压测时间
-Jcount -1时，代表永远
-Dprotocol 协议
-Durl 域名
-Dport 端口
```
使用-J -D在运行前动态设置属性，可以用来控制测试计划的执行，在非GUI方式运行时还是比较方便的。自然性能测试自动化时我们可以利用这些命令行参数来动态指定属性，不用再修改脚本了。

<img width="800" alt="image" src="https://user-images.githubusercontent.com/19198365/186079530-43c70431-4e09-459e-a6c2-fa49ebf2b1f4.png">

```shell
若分布式执行
[在 JMeter 分布式压测中，如果您想要在远程机器上使用命令行参数，您需要使用 -G 而不是 -J。-J 仅用于本地 JMeter 属性，而 -G 用于定义要发送到所有远程服务器的 JMeter 属性]

jmeter -Gthread=20 -Gduration=20 -Gcount=-1 -Dprotocol=https -Durl=device.didi365.com -Dport=443 -n -t demo.jmx -r -l demo.jtl
exp help:
-Jthread 并发数
-Jduration 持续压测时间
-Jcount -1时，代表永远
-Dprotocol 协议
-Durl 域名
-Dport 端口

```