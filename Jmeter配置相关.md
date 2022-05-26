# 1. JVM设置不合理导致的流量引擎压力上不去的问题
Jmeter的JVM设置不合理，Jmeter 的默认值是1G
```
jmeter.bat or jmeter 修改配置
```
![image](https://user-images.githubusercontent.com/19198365/170518392-2b5c1935-7da5-4831-b2db-8cd5b762aa82.png)

注:启动jmeter的窗口显示1G仅是提示用，无实际意义，因为实际运行时，jmeter.log日志输出的是8G内存

```
2021-09-05 18:22:05,460 INFO o.a.j.JMeter: Max memory =8589934592
2021-09-05 18:22:05,460 INFO o.a.j.JMeter: Available Processors =8
```

# 2. jmeter阶梯式加压

**插件：Stepping Thread Group**

在做性能测试的时候，在某些场景下需要逐渐加压，这里就和大家分享下[jmeter](https://so.csdn.net/so/search?q=jmeter&spm=1001.2101.3001.7020)逐渐加压的方法！
![image](https://user-images.githubusercontent.com/19198365/170524932-bd4b0edb-d26e-4bfa-8a46-6ffe836bf22b.png)

```
this group will start：表示总共要启动的线程数；若设置为 40，表示总共会加载到 40 个线程

first，wait for：从运行之后多长时间开始启动线程；若设置为 0 秒，表示运行之后立即启动线程

then start：初次启动多少个线程；若设置为 0 个，表示初次不启动线程

next add：之后每次启动多少个线程；若设置为 2个，表示每个梯次启动 2个线程

threads every：当前运行多长时间后再次启动线程，即每一次线程启动完成之后的持续时间；若设置为2秒，每梯次启动完线程之后再运行2秒

using ramp-up：启动线程的时间；若设置为 5 秒，表示每次启动线程都持续 5 秒（和基础线程组的ramp-up一样意思）

then hold load for：线程全部启动完之后持续运行多长时间，如图：设置为30秒，表示 40个线程全部启动完之后再持续运行30 秒

finally，stop/threads every：多长时间释放多少个线程；若设置为 2个和 2秒，表示持续负载结束之后每 2秒钟释放 2个线程（设置为0则一次性全部释放）注意：线程释放过程中，线程依然在运行

运行Stepping Thread Group需要和Active Threads Over Time （用户数）、jp@gc - Response Times Over Time（响应时间）、jp@gc - Transactions per Second（TPS）三个重点关注的指标结合起来使用

打开方式：添加 —— 监听器，界面如下，后期详细介绍
```



