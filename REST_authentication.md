# 安全认证
接口适用于IBAT站中所有交易对,关于APIkey申请和修改，请到“账户 - API管理”页面进行相关操作。其中AccessKey为API 访问密钥，SecretKey为用户对请求进行签名的密钥（仅申请时可见）。Pro站和HADAX站apikey通用。


**重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

## 合法请求结构
基于安全考虑，除行情API 外的 API 请求都必须进行签名运算。一个合法的请求由以下几部分组成：

* 方法请求地址 即访问服务器地址：api.ibatcoin.com，后面跟上方法名，比如api.ibatcoin.com/u/v1/order/orders。

| 参数 | 说明 | 示例     |
| ------------ | ----- | ------ |
ak|API访问秘钥|b43d71a7fab782611e4861cbc3b6|
ts|时间戳，13位长度，UTC时区|1536652163791|
signMethod|签名方法，此处使用 md5|md5|
signVersion|前面版本，此处使用 1|1|
sign|计算得出的签名||

例：
```
https://api.ibatcoin.com/u/v1/order/info?
ak=b43d71a7fab782611e4861cbc3b6
&signMethod=md5
&signVersion=1
&ts=1536652163791
&order_id=1234567890
&Signature=calculated value
```
# 签名运算
API 请求在通过 Internet 发送的过程中极有可能被篡改。为了确保请求未被更改，我们会要求用户在每个请求中带上签名（行情 API 除外），来校验参数或参数值在传输途中是否发生了更改。

### 计算签名所需的步骤：

1. 规范要计算签名的请求
在进行签名计算前，请先对请求进行规范化处理。下面以查询某订单详情请求为例进行说明

```
https://api.ibatcoin.com/u/v1/order/info?
ak=b43d71a7fab782611e4861cbc3b6
&ts=1536652163791
&signMethod=md5
&signVersion=1
&order_id=280819
```
2. 按照**ASCII码的顺序(字典序)对参数名进行排序
例如，下面是请求参数的原始顺序，进行过编码后。
```
ak=b43d71a7fab782611e4861cbc3b6
ts=1536652163791
signMethod=md5
signVersion=1
order_id=280819
```

这些参数会被排序为：
```
AccessKeyId=e2xxxxxx-99xxxxxx-84xxxxxx-7xxxx
SignatureMethod=HmacSHA256
SignatureVersion=2
Timestamp=2017-05-11T15%3A19%3A30
order-id=1234567890

ak=b43d71a7fab782611e4861cbc3b6
order_id=280819
signMethod=md5
signVersion=1
ts=1536652163791

```
按照以上顺序，将各参数使用字符’&’连接,组成要签名的字符串。
```
ak=b43d71a7fab782611e4861cbc3b6&order_id=280819&signMethod=md5&signVersion=1&ts=1536652163791
````
将要签名的字符串连接签名的秘钥（SecretKey）
```
6602a78921c068bbc6598d1c928f
```
得到
```
ak=b43d71a7fab782611e4861cbc3b6&order_id=280819&signMethod=md5&signVersion=1&ts=15366521637916602a78921c068bbc6598d1c928f
```
使用MD5加密得到签名计算结果
```
4693c1a65d970fe2d883728d61132b7c
```
将上述值作为参数sign的取值添加到 API 请求中。 将此参数添加到请求时，必须将该值进行 URI 编码。

最终，发送到服务器的 API 请求应该为：
```
https://api.ibatcoin.com/u/v1/order/info?sign=4693c1a65d970fe2d883728d61132b7c&ak=b43d71a7fab782611e4861cbc3b6&ts=1536652163791&signMethod=md5&signVersion=1&order_id=280819
```