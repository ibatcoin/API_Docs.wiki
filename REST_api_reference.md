# API Reference

``` 请务必在header中设置user agent为 'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36' ```

``` symbol 规则： 基础币种+计价币种。如BTC/USDT，symbol为btcusdt；ETH/BTC， symbol为ethbtc。以此类推```

##  接口列表
| 接口数据类型 | 请求方法 | 类型     | 描述  | 需要验签  |子账号可用|
| ------------ | ----- | ------ | ----- | ----- | ----|
| 市场行情       | [GET /v1/market/kline](#get-markethistorykline-%E8%8E%B7%E5%8F%96k%E7%BA%BF%E6%95%B0%E6%8D%AE)  | GET | K线  | N |Y|
| 市场行情       | [GET /market/detail/merged](#get-marketdetailmerged-%E8%8E%B7%E5%8F%96%E8%81%9A%E5%90%88%E8%A1%8C%E6%83%85ticker)  | GET | 滚动24小时交易和最优报价聚合行情(单个symbol)  | N |Y|
| 市场行情       | [GET /market/tickers](#get-markettickers)  | GET | 全部symbol的交易行情 | N |Y|
| 市场行情       | [GET /v1/market/getDepth](#get-marketdepth-获取-market-depth-数据)  | GET | 市场深度行情（单个symbol） | N |Y|
| 市场行情       | [GET /market/trade](#get-markettrade-获取-trade-detail-数据)  | GET | 单个symbol最新成交记录 | N |Y|
| 市场行情       | [GET /market/history/trade](#get-markethistorytrade-批量获取最近的交易记录)  | GET | 单个symbol批量成交记录 | N |Y|
| 市场行情       | [GET /market/detail](#get-marketdetail-获取-market-detail-24小时成交量数据)  | GET | 滚动24小时交易聚合行情(单个symbol)  |N |Y|
| 交易品种信息       | [GET /v1/common/symbols](#get-v1commonsymbols-查询pro站支持的所有交易对及精度)  | GET | 交易品种的计价货币和报价精度  |N |Y|
| 交易品种信息       | [GET /v1/common/currencys](#get-v1commoncurrencys-查询pro站支持的所有币种)  | GET | 交易币种列表  |N |Y|
| 系统信息       | [GET /v1/common/timestamp](#get-v1commontimestamp-查询系统当前时间)  | GET | 查询当前系统时间  |N |Y|
|账户信息	|[GET /v1/account/accounts](#get-v1accountaccounts)|	GET| 查询用户的所有账户状态| Y|Y|
|账户信息	|[GET /v1/account/accounts/{account-id}/balance](#get-v1accountaccountsaccount-idbalance-查询pro站指定账户的余额)|GET|	查询指定账户余额	|Y|Y|
|交易	|[POST/v1/order/orders/place](#post-v1orderordersplace-pro站下单)|POST|	下单	|Y|Y|
|交易	|[POST/v1/order/orders/{order-id}/submitcancel](#post-v1orderordersorder-idsubmitcancel--申请撤销一个订单请求)|POST|	按order-id撤销一个订单	|Y|Y|
|交易	|[POST /v1/order/orders/batchcancel](#post-v1orderordersbatchcancel-批量撤销订单)|POST|	按order_id, 批量撤销订单（up to 50)	|Y|Y|
|交易	|[POST /v1/order/orders/batchCancelOpenOrders](#post--v1orderbatchcancelopenorders--批量取消符合条件的订单)|POST|	按订单条件批量撤销订单（up to 100)	|Y|Y|
|用户订单信息	|[GET /v1/order/orders/{order-id}](#get-v1orderordersorder-id-查询某个订单详情)|GET|根据order-id查询订单详情|Y|Y|
|用户订单信息	|[GET /v1/order/orders/{order-id}/matchresults](#get-v1orderordersorder-idmatchresults--查询某个订单的成交明细)	|GET| 根据order-id查询订单的成交明细	|Y|Y|
|用户订单信息	|[GET /v1/order/orders](#get-v1orderorders-查询当前委托历史委托)	|GET|查询用户当前委托、或历史委托订单 (up to 100)	|Y|Y|
|用户订单信息	|[GET /v1/order/matchresults](#get-v1ordermatchresults-查询当前成交历史成交)	|GET|查询用户当前成交、历史成交|Y|Y|
|用户订单信息	|[GET /v1/order/openOrders](#get-v1orderopenorders-获取所有当前帐号下未成交订单)	|GET|查询用户当前未成交订单 (up to 500)|Y|	Y|
|充提币	|[POST /v1/dw/withdraw/api/create](#post-v1dwwithdrawapicreate-申请提现虚拟币)	|POST|申请提币|	Y|N|
|充提币	|[POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel](#post-v1dwwithdraw-virtualwithdraw-idcancel-申请取消提现虚拟币)|POST| 	撤销提币申请|Y|N|
|充提币	|[GET /v1/query/deposit-withdraw](#get-v1querydeposit-withdraw-查询虚拟币充提记录)	|GET|查询充提记录|Y|N|

## K线

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/market/kline

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|symbol|交易对|是|[string]||esm_ibatcoin, tix_ibatcoin, ibatcoin_eusd ...|
|period|K线类型  默认是5|否|[string]||1, 3, 5, 10, 15, 30, 60, 120, 240, 360, 720, 1440, 10080 (单位是分钟)|

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status|请求处理结果|是|[string]||ok|
|data|KLine 数据    [时间戳,成交量,开盘价,最高价,最低价,收盘价]|是|[array]||1530412800|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        [
            1530412800,
            "1000.00000000",
            "0.00025800",
            "0.00025800",
            "0.00025800",
            "0.00025800"
        ]
    ]
}
```

**失败示例**：

```

```

## 市场深度

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/market/getDepth

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|symbol|交易对|是|[string]|||
|tradeType|买入卖出状态    1:全部  3:买入  4:卖出|是|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status||是|[string]||ok|
|data||是|[object]|||
|data>>depth|深度数据|是|[object]|||
|data>>depth>>buy|买盘[成交价,成交量]|是|[array]||0.1|
|data>>depth>>sell|卖盘[成交价,成交量]|是|[array]||0.55|

**成功示例**：

```
{
    "status": "ok",
    "data": {
        "depth": {
            "buy": [
                [
                    "0.1",
                    "1"
                ]
            ],
            "sell": [
                [
                    "0.55",
                    "100"
                ]
            ]
        }
    }
}
```

**失败示例**：
```

```


## 下单

**请求协议|请求方式**：HTTPS|POST

**接口URL**：/v1/trade/place

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|symbol|交易对|是|[string]|||
|entrustType|下单类型1:限价交易2:市价交易|是|[int]|||
|tradeType|买卖类型1:买2:卖|是|[int]|||
|price|挂单价格 , 当 市价交易 时 此字段可以不传|是|[float]||12000|
|amount|交易数量(注意:市价交易买入订单时这里表达的意思是买入需要花费主币种的数量 ,如 btc_ibatcoin 交易对,当 entrustType=2,tradeType =1 时,也就是市价交易买入,num=100 此时num表示用100个ibatcoin按当前市场价格买入btc,具体买入btc数量由后台计算得出)|是|[float]||100|

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data|订单id|是|[string]|||

**成功示例**：



```
{
    "status": "ok",
    "data": "280819"
}
```

**失败示例**：



```
{
    "status": "error",
    "errcode": "invalid_parameter",
    "errmsg": "invalid price"
}
```
## 交易品种的计价货币和报价精度

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/common/symbol

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status|请求处理结果|是|[string]||ok|
|data|数据|是|[array]|||
|data>>symbol|交易对|是|[string]||esm_ibatcoin|
|data>>trade_price_decimal|价格精度|是|[string]||4|
|data>>trade_amount_decimal|数量精度|是|[string]||4|
|data>>trade_total_decimal|总金额精度|是|[string]||8|
|data>>fee_decimal|手续费精度|是|[string]||8|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        {
            "symbol": "esm_ibatcoin",
            "trade_price_decimal": "4",
            "trade_amount_decimal": "4",
            "trade_total_decimal": "8",
            "fee_decimal": "8"
        }
    ]
}
```

**失败示例**：



```

```
## 交易币种列表

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/common/currency


**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status|请求处理结果|是|[string]||ok|
|data|数据|是|[array]||btc|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        "btc",
        "ltc",
        "eth",
        "usdt",
        "bitcny",
        "etc",
        "ibatcoin",
        "swtc",
        "tip",
        "tix",
        "bht",
        "shop",
        "esm",
        "eos",
        "eusd",
        "wicc"
    ]
}
```

**失败示例**：



```

```
## 全部symbol的交易行情

**请求协议|请求方式**：HTTPS|GET

**接口URL**：v1/market/ticker

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status|请求处理结果|是|[string]||ok|
|data|数据|是|[array]|||
|data>>symbol|交易对|是|[string]||esm_ibatcoin|
|data>>new_price|最新价|是|[string]||0.002398|
|data>>high_price|最高价|是|[string]||0.002398|
|data>>low_price|最低价|是|[string]||0.000691|
|data>>buy_price|最新买价|是|[number]||0.0024|
|data>>sell_price|最新卖价|是|[number]||0.002398|
|data>>vol|24小时成交量|是|[number]||1054.02835696|
|data>>change|涨幅百分比|是|[number]||-0.08|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        {
            "symbol": "esm_ibatcoin",
            "new_price": "0.002398",
            "high_price": "0.002398",
            "low_price": "0.000691",
            "buy_price": 0.0024,
            "sell_price": 0.002398,
            "vol": 1054.02835696,
            "change": -0.08
        }
    ]
}
```

**失败示例**：



```

```
## 单个symbol批量成交记录

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/market/trade

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|symbol|交易对|是|[string]||esm_ibatcoin, tix_ibatcoin, ibatcoin_eusd ...|
|size|查询的条数  默认是1|否|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status|请求处理结果|是|[string]||ok|
|data|数据|是|[array]|||
|data>>id|订单成交记录ID|是|[number]||220627|
|data>>deal_time|成交时间|是|[number]||1532617703|
|data>>price|价格|是|[string]||0.00239800|
|data>>amount|数量|是|[string]||100.00000000|
|data>>cash_amount|总金额|是|[string]||0.23980000|
|data>>userid|买家id|是|[number]||1607|
|data>>peerid|卖家id|是|[number]||119911|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        {
            "id": 220627,
            "deal_time": 1532617703,
            "price": "0.00239800",
            "amount": "100.00000000",
            "cash_amount": "0.23980000",
            "userid": 1607,
            "peerid": 119911
        }
    ]
}
```

**失败示例**：



```

```
## 撤销一个订单

**请求协议|请求方式**：HTTPS|POST

**接口URL**：/v1/trade/submitCancel

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|order_id|订单ID|是|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data|订单ID|是|[string]|||

**成功示例**：



```
{
    "status": "ok",
    "data": "280819"
}
```

**失败示例**：



```
{
    "status": "error",
    "errcode": "order_orderstate_error",
    "errmsg": "order_orderstate_error"
}
```
## 撤销提币申请

**请求协议|请求方式**：HTTPS|POST

**接口URL**：/v1/withdraw/cancelWithdraw

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|id|提现ID|是|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data|提现ID|是|[string]|||

**成功示例**：



```
{
    "status": "ok",
    "data": "587000"
}
```

**失败示例**：



```

```
## 查询充提币记录

**请求协议|请求方式**：HTTP|GET

**接口URL**：/v1/withdraw/queryDepositWithdraw

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|currency|币种|是|[string]|||
|type|类型|是|[string]|deposit:充币,withdraw:提币||
|fromid|查询起始 ID|否|[string]|||
|size|查询记录大小|否|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status|请求处理结果|是|[string]|ok|ok|
|data|数据|是|[array]|||
|data>>id|id|是|[number]|583|583|
|data>>type|类型 |是|[string]|deposit:充币,withdraw:提币|withdraw|
|data>>currency|币种|是|[string]|eth|eth|
|data>>tx_hash|交易哈希|是|[string]||0x464c30cd53d382f861e374807d11c30319c696c4ef5d34cd486b5360e441e8ac|
|data>>amount|数量|是|[string]||0.20000000|
|data>>address|地址|是|[string]||0xd682ea1e1490F1f862Ed9BBFD7d68bd407c7BbAa|
|data>>fee|手续费|是|[string]||0.01000000|
|data>>state|状态 0:等待处理,1:已确认,2:已发币,3.已到账,4.已拒绝,5.用户取消,6:失败|是|[number]||3|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        {
            "id": 583,
            "type": "withdraw",
            "currency": "eth",
            "tx_hash": "0x464c30cd53d382f861e374807d11c30319c696c4ef5d34cd486b5360e441e8ac",
            "amount": "0.20000000",
            "address": "0xd682ea1e1490F1f862Ed9BBFD7d68bd407c7BbAa",
            "fee": "0.01000000",
            "state": 3
        }
    ]
}
```

**失败示例**：



```

```
## 查询指定账户余额

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/account/balance

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|currency|币种     不传返回所有币种|是|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status|请求处理结果|是|[string]||ok|
|data|数据|是|[object]|||
|data>>currency|币种|是|[string]||esm|
|data>>coinAvailable|可用余额|是|[string]||2604480.00000000|
|data>>coinFreeze|冻结余额|是|[string]||0.00000000|

**成功示例**：



```
{
    "status": "ok",
    "data": {
        "currency": "esm",
        "coinAvailable": "2604480.00000000",
        "coinFreeze": "0.00000000"
    }
}
```

**失败示例**：



```

```
## 查询某个订单的成交明细

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/order/certainMatchresults

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|order_id|订单 ID|是|[string]||280819|

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data||是|[array]|||
|data>>deal_time|成交时间|是|[number]||1533025037|
|data>>deal_amount|成交数量|是|[string]||3000000.23330000|
|data>>deal_cash_amount|成交金额|是|[string]||731.01005685|
|data>>id|订单成交记录ID|是|[number]||220654|
|data>>order_id|订单 ID|是|[number]||280791|
|data>>match_id|撮合 ID|是|[number]||119911|
|data>>price|成交价格|是|[string]||0.00024367|
|data>>symbol|交易对|是|[string]||tip_ibatcoin|
|data>>source|订单来源|是|[string]||pc|
|data>>trade_type|买卖类型:1 买,2 卖|是|[number]||2|
|data>>entrust_type|下单类型: 1 限价交易,2 市价交易|是|[number]||1|
|data>>deal_fee|成交手续费|是|[string]||0.73101006|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        {
            "deal_time": 1533025037,
            "deal_amount": "3000000.23330000",
            "deal_cash_amount": "731.01005685",
            "id": 220654,
            "order_id": 280791,
            "price": "0.00024367",
            "symbol": "tip_ibatcoin",
            "source": "pc",
            "trade_type": 2,
            "entrust_type": 1,
            "deal_fee": "0.73101006",
            "match_id": 119911
        }
    ]
}
```

**失败示例**：



```
{
    "status": "error",
    "errcode": "invalid_parameter",
    "errmsg": "invalid order_id"
}
```
## 查询用户当前委托、或历史委托订单

**请求协议|请求方式**：HTTPS|POST

**接口URL**：/v1/order/orders

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|symbol|交易对|是|[string]|||
|tradeType|买卖类型:1 买,2 卖|否|[int]|||
|entrustType|下单类型: 1 限价交易,2 市价交易|否|[int]|||
|status|订单状态:tradeing 交易中,filled 已完成 canceled 已撤销|否|[string]|||
|startDate|开始日期,格式yyyy-mm-dd|否|[string]|||
|endDate|结束日期,格式yyyy-mm-dd|否|[string]|||
|limit|查询记录大小,[1-100],默认10条|否|[string]|||
|fromid|查询起始 ID|否|[string]|||
|direct|查询方向,prev 向前，next 向后|否|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data||是|[array]|||
|data>>userid|账户 ID|是|[number]||10000|
|data>>created_time|订单创建时间|是|[number]||1535010967|
|data>>deal_amount|已成交数量|是|[string]||0.00000000|
|data>>cash_amount|总金额|是|[string]||12.12345678|
|data>>deal_cash_amount|已成交总金额|是|[string]||0.00000000|
|data>>symbol|交易对|是|[string]||esm_ibatcoin|
|data>>id|订单 ID|是|[number]||280816|
|data>>source|来源 1:PC,2:app,3:api|是|[string]||pc|
|data>>state|订单状态:tradeing 交易中,filled 已完成 canceled 已撤销|是|[string]||tradeing|
|data>>trade_type|买卖类型:1 买,2 卖|是|[number]||1|
|data>>entrust_type|下单类型: 1 限价交易,2 市价交易|是|[number]||2|
|data>>amount|订单数量|是|[string]||marketPrice|
|data>>price|订单价格|是|[string]||marketPrice|
|data>>deal_fee|订单已成交手续费|是|[number]||0|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        {
            "userid": 10000,
            "created_time": 1535010967,
            "deal_amount": "0.00000000",
            "cash_amount": "12.12345678",
            "deal_cash_amount": "0.00000000",
            "symbol": "esm_ibatcoin",
            "id": 280816,
            "source": "pc",
            "state": "tradeing",
            "trade_type": 1,
            "entrust_type": 2,
            "amount": "marketPrice",
            "price": "marketPrice",
            "deal_fee": 0
        }
    ]
}
```

**失败示例**：



```

```
## 查询用户当前成交、历史成交

**请求协议|请求方式**：HTTPS|POST

**接口URL**：/v1/order/matchresults

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|symbol|交易对|是|[string]|||
|tradeType|买卖类型:1 买,2 卖|否|[string]|||
|startDate|开始日期,格式yyyy-mm-dd|否|[string]|||
|endDate|结束日期,格式yyyy-mm-dd|否|[string]|||
|limit|查询记录大小,[1-100],默认10条|否|[string]|||
|fromid|查询起始 ID|否|[string]|||
|direct|查询方向,prev 向前，next 向后|否|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data||是|[array]|||
|data>>id|订单成交记录ID|是|[number]||220627|
|data>>symbol|交易对|是|[string]||esm_ibatcoin|
|data>>price|成交价格|是|[string]||0.00239800|
|data>>deal_amount|成交数量|是|[string]||100.00000000|
|data>>deal_cash_amount|成交金额|是|[string]||0.23980000|
|data>>created_time|成交时间|是|[number]||1532617703|
|data>>trade_type|订单类型 1 买,2 卖|是|[number]||1|
|data>>order_id|订单 ID|是|[number]||280739|
|data>>match_id|撮合ID|是|[string]|||
|data>>deal_fee|成交手续费|是|[string]||0.10000000|

**成功示例**：



```
{
    "status": "ok",
    "data": [
        {
            "id": 220627,
            "symbol": "esm_ibatcoin",
            "price": "0.00239800",
            "deal_amount": "100.00000000",
            "deal_cash_amount": "0.23980000",
            "created_time": 1532617703,
            "trade_type": 1,
            "order_id": 280739,
            "match_id": null,
            "deal_fee": "0.10000000"
        }
    ]
}
```

**失败示例**：



```

```
## 查询订单详情

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/order/info

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|order_id|订单ID|是||280819|

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data||是|[object]|||
|data>>userid|账户 ID|是|[number]||1607|
|data>>symbol|交易对|是|[string]||tip_eusd|
|data>>created_time|订单创建时间戳|是|[number]||1536735096|
|data>>deal_amount|已成交数量|是|[string]||0.00000000|
|data>>deal_cash_amount|已成交总金额|是|[string]||0.00000000|
|data>>id|订单 ID|是|[number]||280819|
|data>>source|订单来源:1:PC,2:APP,3:API|是|[string]||2|
|data>>state|订单状态:tradeing 交易中,filled 已完成 canceled 已撤销|是|[string]||2|
|data>>trade_type|买卖类型:1 买,2 卖|是|[number]||1|
|data>>entrust_type|下单类型: 1 限价交易,2 市价交易|是|[number]||1|
|data>>amount|订单数量|是|[string]||1.00000000|
|data>>price|订单价格|是|[string]||0.10000000|
|data>>deal_fee|已成交手续费|是|[number]||0|

**成功示例**：



```
{
    "status": "ok",
    "data": {
        "userid": 10000,
        "symbol": "tip_eusd",
        "created_time": 1536735096,
        "deal_amount": "0.00000000",
        "deal_cash_amount": "0.00000000",
        "id": 280819,
        "source": "app",
        "state": "canceled",
        "trade_type": 1,
        "entrust_type": 1,
        "amount": "1.00000000",
        "price": "0.10000000",
        "deal_fee": 0
    }
}
```

**失败示例**：



```
{
    "status": "error",
    "errcode": "invalid_parameter",
    "errmsg": "invalid order_id"
}
```
## 滚动24小时交易和最优报价聚合行情(单个symbol)

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/market/merged

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|symbol|交易对|是|[string]||esm_ibatcoin, tix_ibatcoin, ibatcoin_eusd ...|

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|status|请求处理结果|是|[string]||ok|
|data|数据|是|[object]|||
|data>>symbol|交易对|是|[string]||esm_ibatcoin|
|data>>new_price|最新价|是|[number]||0.002398|
|data>>high_price|最高价|是|[string]||0.002398|
|data>>low_price|最低价|是|[string]||0.000691|
|data>>buy_price|最新买价|是|[number]||0.0024|
|data>>sell_price|最新卖价|是|[number]||0.002398|
|data>>vol|24H成交量|是|[number]||1054.02835696|
|data>>change|涨跌百分比|是|[string]||-0.08|
|data>>rmb_price_cny|最新价格new_price 折算成人民币的价格|是|[number]||0|

**成功示例**：



```
{
    "status": "ok",
    "data": {
        "symbol": "esm_ibatcoin",
        "new_price": 0.002398,
        "high_price": "0.002398",
        "low_price": "0.000691",
        "buy_price": 0.0024,
        "sell_price": 0.002398,
        "vol": 1054.02835696,
        "change": "-0.08",
        "rmb_price_cny": 0
    }
}
```

**失败示例**：



```

```
## 申请提币

**请求协议|请求方式**：HTTPS|POST

**接口URL**：/v1/withdraw/create

**请求参数**：

| 参数名 | 说明 | 必填 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|currency|资产类型|是|[string]|||
|addr|提现地址|是|[string]|||
|num|提币数量|是|[string]|||

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data|提现ID|是|[string]|||

**成功示例**：



```
{
    "status": "ok",
    "data": "587000"
}
```

**失败示例**：



```

```
## 系统时间戳

**请求协议|请求方式**：HTTPS|GET

**接口URL**：/v1/common/timestamp

**返回参数**：

| 参数名 | 说明 | 必含 | 类型 | 可能性 | 示例 |
| :------------ | :------------ | :------------ | :------------ | :------------ | :------------ |
|data|时间戳|是|[string]|||

**成功示例**：



```
{
    "status": "ok",
    "data": "1536719238665"
}
```

**失败示例**：



```

```
