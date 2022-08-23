# jmeter通过命令行动态设置线程数
```shell
jmeter -Jthread=20 -Jduration=180 -Durl=www.baidu.com -Dport=80 -n -t demo.jmx -r -l demo.jtl
exp help:
-Jthread 并发数
-Jduration 持续压测时间
```

<img width="663" alt="image" src="https://user-images.githubusercontent.com/19198365/186070044-c0b1fb64-87e9-4c2e-a5f4-336cf87c8b24.png">
