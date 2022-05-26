# 遇到的错误码
## 1、 SocketTimeoutException错误
**原因：**
SocketTImeoutException是由于测试工具设置了一定的超时时间，超过超时时间就会断开连接并抛出此异常。出现此异常是因为接口长时间未返回导致的，需要开发排查接口长时间未有返回的原因。

**例子：**
![image](https://user-images.githubusercontent.com/19198365/170519644-cedfbf94-91b2-4d91-80ea-4d7823776c86.png)
![image](https://user-images.githubusercontent.com/19198365/170519674-47178493-52a6-4ca9-b75f-f92e2c9ce502.png)

## 2、 ConnectTimeoutException错误
**原因：**
偶发的网络错误。如果错误不多，比如少于0.1%，则可以认为是正常网络丢包现象。如果多于0.1%或者更多，则需要分析下有无必现的网络问题。

**例子：**
压测到瓶颈的时候，出现了1个ConnectTImeout的错误，此错误可以忽略。
![image](https://user-images.githubusercontent.com/19198365/170519806-83a8c7f4-18fe-4749-85d7-f97450dfd5ba.png)

## 3、 500错误
**原因：**
服务器内部错误。此错误是最为常见的错误，一般压测到瓶颈时最常出现。需要开发去分析代码是否存在错误。

**例子：**
出现大量500错误，经过分析，是因为代码出现问题
![image](https://user-images.githubusercontent.com/19198365/170519857-017b9f73-1348-46fd-9d1f-20756d42b104.png)
![image](https://user-images.githubusercontent.com/19198365/170519879-62492f9e-5c52-4fdd-81df-a7912ba86dce.png)

## 4、401错误
**原因：**
鉴权失败错误。此错误在压测当中最常见的是因为token失效或者鉴权失败导致，需要重新生成token或者联系业务方确认鉴权方法。

5、404错误
**原因：**
网页不存在错误。此错误在接口测试中，最常见的错误是因为path或者IP写错了，或者参数格式不对，可以跟开发和业务方进行确认请求是否正确。

## 6、503错误
**原因：**
一般是由于网关限流导致的。可以检查压测环境的网关限流配置，是否配置过低，触发503。同时也需要检查现网的网关限流配置，是否跟压测环境配置一致，确认压测环境能够真实反映现网的情况。

**例子：**
![image](https://user-images.githubusercontent.com/19198365/170519913-af76b381-4aab-4fab-86ac-bceb8d295ba6.png)
![image](https://user-images.githubusercontent.com/19198365/170519941-b843521a-333e-4c96-ab03-e031853015f4.png)


## 7、504错误
**原因：**
错误码的含义是网关超时。一般是因为接口返回超时，需要查实现逻辑，是否有慢查询，是否有堵塞的代码逻辑等。

**例子：**
![image](https://user-images.githubusercontent.com/19198365/170519980-d55e517c-4e79-4a6d-bb3c-8cbd35b49730.png)
由于中海的数据库uuid没有加索引，导致大量慢查询引发大量504.
![image](https://user-images.githubusercontent.com/19198365/170519996-56aaeddf-e7af-4cae-b78e-32c637dd4fbd.png)
加入索引以后，504错误情况大为减少
