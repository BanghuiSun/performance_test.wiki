# Beanshell 请求,并提取json
```java
import java.net.URI;
import org.apache.http.client.methods.CloseableHttpResponse;
import org.apache.http.client.methods.*;
import org.apache.commons.text.StringEscapeUtils;
import org.apache.http.client.utils.URIBuilder;
import org.apache.http.impl.client.CloseableHttpClient;
import org.apache.http.impl.client.HttpClients;
import org.apache.http.util.EntityUtils;
import org.apache.http.entity.StringEntity;
import java.util.*;
import org.apache.http.NameValuePair;
import org.apache.http.message.BasicNameValuePair;
import org.apache.http.client.entity.UrlEncodedFormEntity;
//解密
import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;
import org.apache.commons.codec.binary.Base64;
// 处理json
import org.json.*;

log.info("---login start---${LOGIN_EMAIL}");
// 创建Httpclient对象
CloseableHttpClient httpclient = HttpClients.createDefault();
// 参数
String payload = "{\n    \"email\": \"${LOGIN_EMAIL}\",\n    \"code\": \"${LOGIN_CODE}\",\n    \"type\": \"login\",\n    \"codeType\": \"login\",\n    \"lang\": \"zh-CN\"\n}";
// 定义请求的参数
URI uri = new URIBuilder()
                .setScheme("https")
                .setHost("api-test.newcornerstone.org.cn")
                .setPath("/bsa/basic-test/user-api/userApi/api/emailLogin")
                // .setPort() // int类型端口
                .build();
// 创建http请求
HttpPost request = new HttpPost(uri);
request.setHeader("Content-type", "application/json");

request.setEntity(new StringEntity(StringEscapeUtils.unescapeJava(payload)));
log.info("---login request url---" + uri.toString());
//response 对象
CloseableHttpResponse response = null;

response = httpclient.execute(request);

String content = "";
// 判断返回状态是否为200
if (response.getStatusLine().getStatusCode() == 200) {
    String content = EntityUtils.toString(response.getEntity(), "UTF-8");
    log.info("---login response---" + content);

// 解密
public class AesUtilDes {

    private final static String gcm256algorithm = "AES/GCM/PKCS5Padding";
    public static String AESGCMDecrypt(String content, String keyStr) {
        return AESGCMDecrypt(content, keyStr, null);
    }
    public static String AESGCMDecrypt(String content, String keyStr, String ivStr) {

        try {
            byte[] message = Base64.decodeBase64(content);
            GCMParameterSpec ivSpec = new GCMParameterSpec(128, message, 0, 16);
            SecretKey secretKey = new SecretKeySpec(Base64.decodeBase64(keyStr), "AES");
            Cipher cipher = Cipher.getInstance(gcm256algorithm);
            cipher.init(Cipher.DECRYPT_MODE, secretKey, ivSpec);
            byte[] ret = cipher.doFinal(message, 16, message.length - 16);
            return new String(ret);
        }  catch (Exception e) {
            System.out.println("解密失败, error: {}" + e);
        }
        return content;
    }
}

// 解密的key
String key = "";
// 解密
String response_data = AesUtilDes.AESGCMDecrypt(content, key);

// 处理json
//获取获取请求的返回值
//日志打印获取请求的返回值
log.info("---login response(decrypt)---" + response_data);
JSONObject response = new JSONObject(response_data);
Object data = "";
data = response.getJSONObject("Response");
String token = data.get("Data").toString();
log.info("---login response(extract token)---" + token);
vars.put("TOKEN", token);
}

```