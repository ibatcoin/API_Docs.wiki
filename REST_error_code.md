## 错误码

| 错误码  |  描述 |
|-----|-----|
| base_symbol_error |  交易对不存在 |
| base_currency_error |  币种不存在 |
| base_date_error | 错误的日期格式 |
| account_transfer_balance_insufficient_error | 余额不足无法冻结 |
| bad_argument | 无效参数 |
| api_signature_not_valid | API签名错误 |
| gateway_internal_error | 系统繁忙，请稍后再试|
|security_require_assets_password|需要输入资金密码|
|audit_failed| 下单失败|
|ad_ethereum_addresss| 请输入有效的以太坊地址|
|order_accountbalance_error| 账户余额不足|
| order_limitorder_price_error|限价单下单价格超出限制 |
|order_limitorder_amount_error|限价单下单数量超出限制 |
|order_orderprice_precision_error|下单价格超出精度限制 |
|order_orderamount_precision_error|下单数量超过精度限制|
|order_marketorder_amount_error|下单数量超出限制|
|order_queryorder_invalid|查询不到此条订单|
|order_orderstate_error|订单状态错误|
|order_datelimit_error|查询超出时间限制|
|order_update_error|订单更新出错|

code 的具体解释, 参考对应的 `errmsg`.