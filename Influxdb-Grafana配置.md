# docker方式
**1. docker-compose  安装influxdb及grafana**
```
mkdir influxdb
chmod 775 -R influxdb
```

```
version: "3.0"
services:
  influxdb:
    container_name: influxdb
    image: influxdb:1.8.3
    volumes:
      - ./influxdb:/var/lib/influxdb:z
      - /etc/localtime:/etc/localtime
    ports:
      - 8086:8086
    environment:
      - INFLUXDB_ADMIN_ENABLED=true 
      - INFLUXDB_ADMIN_USER=${INFLUXDB_ADMIN_USER:-root}
      - INFLUXDB_ADMIN_PASSWORD=${INFLUXDB_ADMIN_PASSWORD:-root}
      - INFLUXDB_DB=jmeter
      - INFLUXDB_HTTP_LOG_ENABLED=false
      - INFLUXDB_REPORTING_DISABLED=true
      - INFLUXDB_USER=${INFLUXDB_USER:-test}
      - INFLUXDB_USER_PASSWORD=${INFLUXDB_USER_PASSWORD:-test}
    restart:
      always

  grafana:
    container_name: grafana
    image: grafana/grafana:7.5.2
    volumes:
      - ./grafana:/var/lib/grafana
      - /etc/localtime:/etc/localtime
    ports:
      - 3000:3000
    restart:
      always
    links:
      - influxdb
```

**2. 进入容器,创建数据库**
```
docker exec -it influxdb /bin/bash

influx
create database jmeter
show databases
```

**3. grafana设置并运行**

<img width="663" alt="image" src="https://user-images.githubusercontent.com/19198365/169003759-760a6874-ea94-4ea1-9e60-8d90bf14be29.png">
<img width="657" alt="image" src="https://user-images.githubusercontent.com/19198365/169003795-67466243-3d33-43a2-b3c3-ef4ad88db92c.png">
<img width="615" alt="image" src="https://user-images.githubusercontent.com/19198365/169003854-e49d8c14-c09d-4c25-8cc9-61192d9e0918.png">

* 导入jmeter仪表

<img width="387" alt="image" src="https://user-images.githubusercontent.com/19198365/169003936-bed70f56-e512-4d17-921c-4913c5cc334b.png">

* 也可以到grafana官网寻找模板，在导入模板处输入需要模板的Downlosds编号即可
```
https://grafana.com/grafana/dashboards

https://grafana.com/grafana/dashboards/?search=jmeter
5496
```

<img width="738" alt="image" src="https://user-images.githubusercontent.com/19198365/169004385-2e03c06f-76ea-46c1-9f41-b613c8e654fb.png">
