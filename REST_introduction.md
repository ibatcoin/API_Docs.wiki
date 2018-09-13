## REST API 简介

IBAT为用户提供了一套API，可以帮用户快速接入IBAT站的交易系统，实现程序化交易。

| 访问地址 | 适用站点 | 适用功能 | 适用交易对 |
|----|----|----|----|
| https://api.ibatcoin.com/u|IBATCOIN.COM  |    行情、交易    | 所有IBAT站交易中的交易对  |

通过API可以实现以下功能，所有请求基于 HTTPS 协议：

- 市场行情信息查询（K线、深度、实时成交、24小时行情）
- 账户资产信息查询
- 下单、撤单操作 
- 订单信息查询


##  请求说明

1. 访问地址

https://api.ibatcoin.com/u

2. POST请求头信息中必须声明 Content-Type:application/json;GET请求头信息中必须声明 Content-Type:application/x-www-form-urlencoded。(汉语用户建议设置 Accept-Language:zh-cn)
3. 所有请求参数请按照 API 说明进行参数封装。
4. 将封装好参数的 API 请求通过 POST 或 GET 的方式提交到服务器。
5. IBAT处理请求，并返回相应的 JSON 格式结果。
6. 请使用 https 请求。
7. 限制频率为10秒50次。

  
