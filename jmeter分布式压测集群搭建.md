# 1. 安装JDK+Jmeter
**1. 下载JDK `https://www.jdkdownload.com/`, master/slave节点版本需统一. 环境变量设置OK.**
http://banghui.icu:4000/files/jdk-8u381-linux-x64.tar.gz

**2. 配置环境变量，修改配置文件`vi /etc/profile`，文本最后加上以下内容**
```shell
# jdk
JAVA_HOME=/usr/local/java/jdk1.8.0_181
CLASSPATH=$JAVA_HOME/lib/
PATH=$PATH:$JAVA_HOME/bin
export PATH JAVA_HOME CLASSPATH

# jmeter
export JMETER_HOME=/usr/local/apache-jmeter-5.4.1
export CLASSPATH=$JMETER_HOME/lib/ext/ApacheJMeter_core.jar:$JMETER_HOME/lib/jorphan.jar:$CLASSPATH
export PATH=$JMETER_HOME/bin:$PATH
```

**3. 环境优化**
* 配置jmeter的使用内存，根据实际[服务器](https://cloud.tencent.com/product/cvm?from=10680)和测试需求量来修改，最大为服务器内存的一半
```vi /usr/local/apache-jmeter-5.4.1/bin/jmeter```
<img width="729" alt="image" src="https://user-images.githubusercontent.com/19198365/168996947-5c8e2dee-b6fd-437e-8616-a42c3797337e.png">

_注:启动jmeter的窗口显示1G仅是提示用，无实际意义，因为实际运行时，jmeter.log日志输出的是8G内存_
```
2021-09-05 18:22:05,460 INFO o.a.j.JMeter: Max memory =8589934592
2021-09-05 18:22:05,460 INFO o.a.j.JMeter: Available Processors =8
```

***


* 优化linux内存参数，修改limits.conf文件`vi /etc/security/limits.conf`：
```shell
*  soft  nofile   102400
*  hard  nofile   102400
*  soft  nproc    65535
*  hard  nproc    65535
```
* 使之生效 `ulimit -n`

* 修改Linux内核参数，修改`vi  /etc/sysctl.conf`文件：
```shell
net.ipv4.tcp_syncookies = 0
fs.file-max = 12553500
fs.nr_open = 12453500
kernel.shmall= 1048576
kernel.shmmax = 1887436
kernel.msgmax = 65536
kernel.sysrq = 0
kernel.pid_max= 65536
net.core.netdev_max_backlog = 2000000
net.core.rmem_default = 699040
net.core.rmem_max = 50331648
net.core.wmem_default = 131072
net.core.wmem_max = 33554432
net.core.somaxconn = 65535
net.ipv4.ip_nonlocal_bind = 1
net.ipv4.tcp_max_orphans = 3276800
net.ipv4.tcp_mem = 1048576 1572864 2097152
net.ipv4.tcp_rmem = 4096 4194304 8388608
net.ipv4.tcp_wmem = 4096 4194304 8388608
net.ipv4.tcp_slow_start_after_idle = 0
net.ipv4.tcp_synack_retries = 1
net.ipv4.tcp_window_scaling = 1
vm.swappiness = 0
#TCP connection recovery
net.ipv4.tcp_max_tw_buckets = 6000000
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_tw_recycle = 1
net.ipv4.tcp_fin_timeout = 30
net.ipv4.route.max_size = 5242880
net.ipv4.ip_forward = 1
#0表示不开启检查时间错，建议设置0
net.ipv4.tcp_timestamps = 0
#开启对于TCP时间戳的支持,若该项设置为0，则下面一项设置不起作用
#TCP connection manager
net.ipv4.tcp_max_syn_backlog = 655360
net.ipv4.tcp_syn_retries = 6
net.ipv4.tcp_retries1 = 3
net.ipv4.tcp_retries2 = 6
#TCP keepalive
net.ipv4.ip_local_port_range = 1025 65534
net.ipv4.tcp_keepalive_time = 30
net.ipv4.tcp_keepalive_intvl = 30
net.ipv4.tcp_keepalive_probes = 3
```
* 使之生效`sysctl-p`

**4. jmeter分布式配置（master&slave）**
```
apache-jmeter-5.3/bin/jmeter.properties

server.rmi.ssl.disable=true      # 将false改成true，去掉前面#号
```
<img width="729" alt="image" src="https://user-images.githubusercontent.com/19198365/168998677-8568b3a5-8b72-41ce-bfa3-7764bd44bd4c.png">

* master添加负载机（这一步是添加使用Jmeter分布式需要启动的负载机，IP+端口）：

```remote_hosts=xxx.168.xxxx.2:1099,xxxx.168.xxx.3:1099,xxxx.168.xx.4:1099```
<img width="697" alt="image" src="https://user-images.githubusercontent.com/19198365/168998793-3f1f2ddd-2739-46ef-9f51-8641af9e2f81.png">


# 2. 启动服务辅助脚本
```shell
echo "启动jmeter_server服务, if存在则重启"

net_card="eth0"
ip=`ip addr show $net_card | grep -oP 'inet \K[\d.]+'`
check_process="jmeter-server"

for process in $check_process
do
    processNum=`ps -ef | grep "$process" | grep -v 'grep' | wc -l`
    processid=`ps -ef | egrep -v grep | egrep "$process" | awk '{print $2}'`
    if [ "$processNum" = "0" ];then
        ${JMETER_HOME}/bin/jmeter-server -Djava.rmi.server.hostname=$ip
    else
        for i in $processid
        do
            kill -9 $i
        done
        ${JMETER_HOME}/bin/jmeter-server -Djava.rmi.server.hostname=$ip
    fi
done

exit 0
```

# 3. run
```
nohup /opt/jmeter_server.sh > /opt/run_jmeter_server.log 2>&1 &
```

# 4. 启动jmeter
1. 先分别启动slave（所有压测机）上的服务，命令如下（多网卡需要指定ip）
```shell
nohup jmeter-server -Djava.rmi.server.hostname=172.168.xxx.2 &  #压测机IP
```

2. 启动master，执行以下命令启动jmeter
```
jmeter -r -n -t ***.jmx -l test.jtl
参数说明：
-n 非 GUI 模式 -> 在非 GUI 模式下运行 JMeter
-t 测试文件 -> 要运行的 JMeter 测试脚本文件
-l 日志文件 -> 记录结果的文件
-r 代表全部agent启动并参与测试
```

3. 如果要启动指定发压机，执行以下命令
```
jmeter -n -t ***.jmx -l test.jtl -R xxxx.168.xx,xxxx.168.xx,xxxx.168.xx
参数说明：
-n 非 GUI 模式 -> 在非 GUI 模式下运行 JMeter
-t 测试文件 -> 要运行的 JMeter 测试脚本文件
-l 日志文件 -> 记录结果的文件
-R 指定的agent启动并参与测试

jmeter -Jthread=20 -Jduration=20 -Jcount=-1 -Dprotocol=https -Durl=device.didi365.com -Dport=443 -n -t demo.jmx 
jmeter -Gthread=20 -Gduration=20 -Gcount=-1 -Dprotocol=https -Durl=device.didi365.com -Dport=443 -n -t demo.jmx -r 

exp help:
-Jthread 并发数
-Jduration 持续压测时间
-Jcount -1时，代表永远
-Dprotocol 协议
-Durl 域名
-Dport 端口
```

# 5. 批量分发的shell脚本
```shell
#!/bin/bash
yum -y install java-1.8.0-openjdk*

cat << EOF >> /etc/profile 
JAVA_HOME=/usr/local/java/jdk1.8.0_181
CLASSPATH=$JAVA_HOME/lib/
PATH=$PATH:$JAVA_HOME/bin
export PATH JAVA_HOME CLASSPATH

# jmeter
export JMETER_HOME=/usr/local/apache-jmeter-5.4.1
export CLASSPATH=$JMETER_HOME/lib/ext/ApacheJMeter_core.jar:$JMETER_HOME/lib/jorphan.jar:$CLASSPATH
export PATH=$JMETER_HOME/bin:$PATH
EOF

source /etc/profile

cat << EOF >> /etc/security/limits.conf
*  soft  nofile   102400
*  hard  nofile   102400
*  soft  nproc    65535
*  hard  nproc    65535
EOF

```
