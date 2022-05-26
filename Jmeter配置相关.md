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





