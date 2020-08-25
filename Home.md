# Webit交易所官方API文档
* <a href="#intro">介绍</a>
* <a href="#start">开始使用</a>
* <a href="#basic">基础信息API</a>
  * <a href="#server-time">查询服务器时间</a>
  * <a href="#coin">查询可用币种</a>
  * <a href="#trade-pair">查询可用交易对</a>
* <a href="#market">币币行情API</a>
  * <a href="#ticker">获取ticker数据</a>
  * <a href="#depth">获取最新深度明细</a>
  * <a href="#deal">获取最新成交明细</a>
  * <a href="#k-line">获取K线数据</a>
* <a href="#user-info">用户信息API</a>
  * <a href="#balance">获取用户资产</a>
* <a href="#order">订单信息API</a>
  * <a href="#order-create">创建订单</a>
  * <a href="#order-my">查询我的订单</a>
  * <a href="#order-query">查询指定订单</a>
  * <a href="#order-cancel">撤销订单</a>
  * <a href="#order-history">查询指定订单的成交记录</a>
# <a name="intro">介绍</a>
## 欢迎使用Webit开发者文档。

webit OPEN API提供的一系列Restful风格的API接口,通过阅读此文档，您可以方便的使用webit OPEN API接入webit交易平台

# <a name="start">开始使用</a>
## 请求方式

所有的API请求使用HTTP POST方法和HTTP GET方法，并且需要附带请求头Content-Type，值为application/json; charset=utf-8.

## 认证

### 所有接口（包括回调）需要附带以下三个鉴权限参数:

| 参数      | 参数值                                       | 参数说明                        |
| :-------- | :------------------------------------------- | :------------------------------ |
| api_id    | 如：1AYDREQxQfsnNx3i                         | 创建api点击确定时会生成的api_id |
| timestamp | 如：1550202509868                            | 当前的UNIX秒                    |
| sign      | 如：37aa487d6e72851055878270e1175f6b31b83c44 | SHA1风格的签名                  |

本方案中，有两对密钥参与签名和验证：

1.应用使用secret（应用视为机密）签署API请求，该API使用应用上传的secret_key进行验证签署；

2.应用创建api时生成的api_id来验证来自于接口的回调，API使用api_id对这些进行签署。

### 签名生成步骤

sha1(sort(query + body + secret + timestamp))

签名按如下方式生成：

1.将请求参数（sign除外）以键值对的方式放入map中，记为param；

2.对param进行字典排序；

3.使用&连接param内的键值对,最后拼上secret_key，得到字符串content(示例：api_id=1AYDREQxQfsnNx3i&timestamp=1550202509868&secret_key=GjDoDopEMO2k6WXC)；

4.对content进行SHA1，得到哈希值sign；

5.请求接口时加上生成的sign发起请求。

注意：

1.若请求url中包含/public和/market的接口不传sign，那这个访问接口受management后台的系统管理-系统配置项设置-api访问限制里的公有接口访问限制次数的限制，超过这个次数以后就会报错(注：限制的是没有签名的url中包含/public和/market的所有接口)

2.除了1所述以外的接口必须上传sign，这类接口受management后台的系统管理-系统配置项设置-api访问限制里的私有接口访问限制次数的限制，超过这个次数以后就会报错(注：限制的是单个api_id单个接口)

3.timestamp - server_timestamp < 30，请求接口需传递当前时间戳参数，跟服务器当前时间戳的差距应该在30秒以内，否则会报请求已过期的错

## 响应数据结构

正确的返回:

RESPONSE

| 参数 | 参数值          | 参数说明       |
| :--- | :-------------- | :------------- |
| code | 0或者error code | 错误编码       |
| data | [ ]             | 返回的数据结构 |

```
{
  "code": "", // error code
  "data": {}  // 返回的数据结构
}
```

## 错误提示

| 错误编码 | 错误信息                                  |
| :------- | :---------------------------------------- |
| 400      | Bad Request                               |
| 401      | Unauthorized（RFC 7235）                  |
| 403      | Forbidden                                 |
| 404      | Not Found                                 |
| 405      | Method Not Allowed                        |
| 406      | Not Acceptable                            |
| 408      | Request Timeout                           |
| 412      | Precondition Failed（RFC 7232）           |
| 415      | Unsupported Media Type                    |
| 422      | Unprocessable Entity（WebDAV；RFC 4918 ） |
| 423      | Locked（WebDAV；RFC 4918）                |
| 429      | Too Many Requests （RFC 6585)             |

## 访问限制

目前访问频率为每个API_ID每个接口`100次/10秒`, 未来会根据业务需求
调整.

# <a name="basic">基础信息API</a>
## 1. Get /v2/public/server-time  <a name="server-time">查询服务器时间</a>
示例 Get https://www.webit.one/v2/public/server-time?sign=14024e886aaade1cbd5571d9640957937fbcbe2c&api_id=1AYDREQxQfsnNx3i&timestamp=1548666107542
~~~
{
  "code": 0,
  "data": 1531722425442
}
~~~
返回值说明
~~~
  code: 返回码
  data: 当前时间戳
~~~

## 2. Get /v2/public/coins  <a name="coin">查询可用币种</a>
示例 Get https://www.webit.one/v2/public/coins?api_id=1AYDREQxQfsnNx3i&timestamp=1548665344074&sign=37aa487d6e72851055878270e1175f6b31b83c44
~~~
{
  "code": 0,
  "data": [
    "BTC",
    "ETH",
    "BCH"
  ]
}
~~~
返回值说明
~~~
  data: 币种列表
~~~

## 3. Get /v2/public/pairs  <a name="trade-pair">查询可用交易对</a>
示例 Get https://www.webit.one/v2/public/pairs?api_id=1AYDREQxQfsnNx3i&timestamp=1548660983611&sign=ed653781fec6b758c52ad689213bc781a58207d0
~~~
{
  "code": 0,
  "data": [{
    "symbol": "ETH_BTC",
    "pair_code": "zgq9mb"
    "trade_coin": "BTC",
    "price_coin": "ETH",
    "price_percision": 8,
    "trade_percision": 8
  }]
}
~~~
返回值说明
~~~
  symbol: 定价币_交易币
  pair_code: 同symbol
  trade_coin: 交易币
  price_coin: 定价币
  price_percision: 定价币精度
  trade_percision: 交易币精度
~~~

# <a name="market">币币行情API</a>
## 1. Get /v2/market/ticker/:pair_symbol  <a name="ticker">获取 ticker 数据</a>
示例 Get https://www.webit.one/v2/market/ticker/ETH_BTC?api_id=1AYDREQxQfsnNx3i&timestamp=1548661782263&sign=e36d92d019323013e4c639f2fa02485ec6fd7de1
~~~
{
  "code": 0,
  "data": {
    "asks": [
      [
        11599.23,
        0.448393
      ],
      [
        11605.37,
        0.400332
      ],
      [
        11625.15,
        0.375147
      ],
      [
        11629.07,
        0.307454
      ],
      [
        11636.49,
        0.369142
      ],
      [
        11639.66,
        0.40232
      ],
      [
        11646.25,
        0.219829
      ],
      [
        11665.07,
        0.416095
      ],
      [
        11675.90,
        0.135502
      ],
      [
        11695.42,
        0.227176
      ],
      [
        11714.72,
        0.431626
      ],
      [
        11735.29,
        0.29979
      ],
      [
        11777.93,
        0.268952
      ],
      [
        11811.23,
        0.451387
      ],
      [
        11826.08,
        0.268915
      ],
      [
        11843.57,
        0.348093
      ],
      [
        11876.12,
        0.419154
      ],
      [
        11890.03,
        0.240521
      ],
      [
        11922.04,
        0.301304
      ],
      [
        12000.00,
        0.006019
      ]
    ],
    "bids": [
      [
        11566.95,
        0.168795
      ],
      [
        11556.20,
        0.436466
      ],
      [
        11550.72,
        0.159856
      ],
      [
        11533.67,
        0.431253
      ],
      [
        11511.66,
        0.140962
      ],
      [
        11500.31,
        0.418329
      ],
      [
        11482.32,
        0.211615
      ],
      [
        11474.04,
        0.253931
      ],
      [
        11455.82,
        0.486066
      ],
      [
        11450.56,
        0.488949
      ],
      [
        11446.88,
        0.393366
      ],
      [
        11431.12,
        0.101611
      ],
      [
        11425.64,
        0.468015
      ],
      [
        11405.54,
        0.301529
      ],
      [
        11399.28,
        0.307987
      ],
      [
        11377.43,
        0.298222
      ],
      [
        11365.96,
        0.314082
      ],
      [
        11346.98,
        0.486271
      ],
      [
        11326.42,
        0.161626
      ],
      [
        11304.13,
        0.345499
      ]
    ]
  }
}
~~~
请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| pair_symbol | String | 是 |交易对(如BTC_USDT)|

返回值说明
~~~
  0.0718, 最新成交价
  0.001042, 最近一笔成交的成交量
  0.06400001, 最大买一价
  3.742438, 最大买一量
  0.07179999, 最小卖一价
  0.35899995, 最小卖一量
~~~

## 2. Get /v2/market/depth/:pair_symbol  <a name="depth">获取最新深度明细</a>
示例 Get https://www.webit.one/v2/market/depth/BTC_USDT?api_id=1AYDREQxQfsnNx3i&timestamp=1548661141116&sign=a708ecafeb92491d9e242be84e759b5d0ef307a9
~~~
{
  "code": 0,
  "data": {
    "asks": [
      [
        0.07179999,
        0.35899995,
      ]
    ],
    "bids": [
      [
        0.06400001,
        3.742438,
      ]
    ]
  }
}
~~~
请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| pair_symbol | String | 是 |交易对(如BTC_USDT)|

返回值说明
~~~
  0.07179999, 卖1价
  0.35899995, 卖1量
  0.06400001, 买1价
  3.742438, 买1量
~~~

## 3. Get /v2/market/:pair_symbol  <a name="deal">获取最新成交明细</a>
示例 Get https://www.webit.one/v2/market/ETH_BTC?api_id=1AYDREQxQfsnNx3i&timestamp=1548661601773&sign=9511df71135cb5e469dc7be51002c5a2144f6ec1
~~~
{
  "code": 0,
  "data": [{
    "id": "554fd30d-86c1-44fa-9705-f0d0c54b52ff-431222393705267213",
    "amount": 1.00000000,
    "timestamp": 15000000000,
    "side": "bid",
    "price": 0.07179999
  }]
}
~~~
请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| pair_symbol | String | 是 |交易对(如BTC_USDT)|

返回值说明
~~~
  id: 交易id
  amount: 成交量
  timestamp: 时间戳
  side: 交易方向（bid:卖 ask:买 ）
  price: 价格
~~~

## 4. Get /v2/market/klines/:resolution/:pair_symbol?from=:from&to=:to  <a name="k-line">获取K线数据</a>
示例 Get https://www.webit.one/v2/market/klines/1W/ETH_BTC?from=1548302555&to=1548388955&api_id=1AYDREQxQfsnNx3i&timestamp=1548664122968&sign=23048bd6fa7e080af51be5fbadd97fea78a9c156
~~~
{
  "code": 0,
  "msg": "",
  "data": {
      "t": [ 1527069600 ],
      "o": [ 0.00000601 ],
      "c": [ 0.000006 ],
      "h": [ 0.00000822 ],
      "l": [ 0.000006 ],
      "v": [ 4261 ],
      "s": "ok",
      "noData": false,
      "nextTime": null
  }
}
~~~
请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| resolution | String | 是 |1:1分钟,5:5分钟,15:15分钟,30:30分钟,60:60分钟,240:240分钟,1D:1天,5D:5天,1W:1星期,1M:1月 |
| pair_symbol | String | 是 |交易对(如BTC_USDT)|
| from | Long | 是 |开始时间|
| to | Long | 是 |结束时间|

返回值说明
~~~
  t: 时间
  o: 开盘价
  c: 收盘价
  h: 最高价
  l: 最低价
  v: 交易量
  s: 是否成功,
  noData: 是否无数据
~~~

# <a name="user-info">用户信息API</a>
## 1. Get /v2/members/user-balances  <a name="balance">获取用户资产</a>
示例 Get https://www.webit.one/v2/members/user-balances?api_id=1AYDREQxQfsnNx3i&timestamp=1548408669619&sign=7512bf7f9dcc5ceb3a4d436ebf47b139ae39c752
~~~
{
  "code": 0,
  "data": [{
    "symbol": "BTC",
    "amounts": 0,
    "frozen": 0
  }]
}
~~~

返回值说明
~~~
  symbol: 币种
  amounts: 资产总量
  frozen: 冻结资产
~~~

# <a name="order">订单信息API</a>
## 1. Post /v2/orders/:type  <a name="order-create">创建订单</a>
示例 Post https://www.webit.one/v2/orders/asks?sign=5df3d05d1608199794cb9e2b4796104cd58c364f&timestamp=1548665077675&api_id=1AYDREQxQfsnNx3i
~~~
{
    "code": 0,
    "msg": "",
    "data": {
        "orderId": "293474758824050688",
        "orderKey": "a617ea72ec1d2de4c7bdf530d3a458a81aaa5867"
    }
}
~~~

请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| pairSymbol | String | 是 |交易对（如：BTC_USDT） |
| price | BigDecimal | 是 |价格|
| quantity | BigDecimal | 是 |数量|

请求示例
~~~
{
	"pairSymbol": "BTC_USDT",
	"price": 0.01,
	"quantity": 10
}
~~~

返回值说明
~~~
  orderId: 订单id
  orderKey: 订单key
~~~

## 2. Get /v2/orders  <a name="order-my">查询我的订单</a>
示例 Get https://www.webit.one/v2/orders?api_id=1AYDREQxQfsnNx3i&timestamp=1548659805873&sign=78d2ac41dfe927715dfca683b7998eecfcea1e77&pairSymbol=BTC_USDT&states=0&size=10
~~~
{
    "code": 0,
    "msg": "",
    "data": {
        "empty": false,
        "currentIndexSuffix": "xxx",
        "content":[
            {
                "id": 760332,
                "orderId": "287231550456610816",
                "orderKey": "0b8f73ef4aeb2b630942ca0b1cc7a04f6cd0ecfc",
                "memberId": 9443,
                "memberKey": "wKUA1gjENmY37P62ALwSGr1GodO4B0Rc",
                "usr": "luoyuling@xstar.io",
                "orderType": 1,
                "pairCode": "QEPGyX",
                "tradeCoinKey": "IopJI6vaaGNRZH63OrgF9daJVEGwK9l6",
                "priceCoinKey": "shZ2ztiK2yVgYohXUP6QCayaqXZxFgfw",
                "priceType": 0,
                "price": 1,
                "quantity": 10,
                "lastQuantity": 10,
                "orderStatus": -1,
                "createdAt": 1548647803813
            }
        ]
     } 
  }
~~~

请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| pairSymbol | String | 是 |交易对（如：BTC_USDT） |
| states | Short[] | 否 |订单状态(0:待成交 10:部分成交 20:全部成交 30:部分成交撤销 40:撤销 -1:失败)|
| orderType | Short | 否 |订单类型(0:买 1:卖)|
| size | Integer | 否 |分页数量|
| currentIndexSuffix | String | 否 |当前索引前缀，第一次请求会返回此值，下一次请求传递改值|

返回值说明
~~~
  id: 数据库主键
  orderId: 订单id
  orderKey: 订单key
  memberId: 用户id
  memberKey: 用户key
  usr: 用户名
  orderType: 订单类型（0:卖 1:买）
  pairCode: 交易编码
  tradeCoinKey: 交易币key
  priceCoinKey: 定价币key
  priceType: 价格类型 0:限价 1:市价
  price: 价格
  quantity: 数量
  lastQuantity: 剩余数量
  orderStatus: 订单状态
  createdAt: 创建时间
~~~

## 3. Get /v2/orders/:order_id  <a name="order-query">查询指定订单</a>
示例 Get https://www.webit.one/v2/orders/287231550456610816?api_id=1AYDREQxQfsnNx3i&sign=bed7f35ef5a66576b800d21baf055cbcd1bdeebe&timestamp=1548666282214
~~~
{
    "code": 0,
    "msg": "",
    "data": {
        "id": 760332,
        "orderId": "287231550456610816",
        "orderKey": "0b8f73ef4aeb2b630942ca0b1cc7a04f6cd0ecfc",
        "memberId": 9443,
        "memberKey": "wKUA1gjENmY37P62ALwSGr1GodO4B0Rc",
        "usr": "luoyuling@xstar.io",
        "clientId": "api",
        "orderType": 1,
        "pairCode": "QEPGyX",
        "tradeCoinKey": "IopJI6vaaGNRZH63OrgF9daJVEGwK9l6",
        "priceCoinKey": "shZ2ztiK2yVgYohXUP6QCayaqXZxFgfw",
        "priceType": 0,
        "price": 1,
        "quantity": 10,
        "lastQuantity": 10,
        "orderStatus": -1,
        "matched": false,
        "createdAt": 1548647803813,
        "lastModifiedAt": 1548647803813,
        "version": 287231550662131712
    }
}
~~~

请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| order_id | String | 是 |订单id|

返回值说明
~~~
  id: 数据库主键
  orderId: 订单id
  orderKey: 订单key
  memberId: 用户id
  memberKey: 用户key
  usr: 用户名
  orderType: 订单类型（0:卖 1:买）
  pairCode: 交易编码
  tradeCoinKey: 交易币key
  priceCoinKey: 定价币key
  priceType: 价格类型 0:限价 1:市价
  price: 价格
  quantity: 数量
  lastQuantity: 剩余数量
  orderStatus: 订单状态
  createdAt: 创建时间
~~~

## 4. Post /v2/orders/:order_id/cancellation  <a name="order-cancel">撤销订单</a>
示例 Post https://www.webit.one/v2/orders/293474758824050688/cancellation?api_id=1AYDREQxQfsnNx3i&sign=e85aa08f46e206815540e043bff3398a42fad312&timestamp=1548648157096
~~~
{
    "code": 0,
    "msg": "",
    "data": {}
}
~~~

请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| order_id | String | 是 |订单id|

返回值说明
~~~
  无
~~~

## 5. Get /v2/orders/:order_id/trade-histories  <a name="order-history">查询指定订单的成交记录</a>
示例 Get https://www.webit.one/v2/orders/293474758824050688/trade-histories?api_id=1AYDREQxQfsnNx3i&sign=2716543e64c5b75c4417098d82ca3623647abfc3&timestamp=1548661409339&pageNum=0&pageSize=50
~~~
{
    "code": 0,
    "msg": "",
    "data": [
        {
            "id": 968563,
            "tradeId": "293474759973294080",
            "orderId": "293474758824050688",
            "memberId": 9443,
            "memberUsr": "luoyuling@xstar.io",
            "fee": 0,
            "pairCode": "vKBqM7",
            "orderType": 1,
            "tradeCoinKey": "fPDTBsMLo0g5lqyHZuqYbPCX33Gp7X2y",
            "priceCoinKey": "33n8epTp82xnQGYgGvvqT6Ifp5FoWU3o",
            "price": 1.3,
            "quantity": 10,
            "createdAt": 1550136300866
        }
    ]
}
~~~

请求参数

| 参数名 | 参数类型 |必填| 参数说明 |
| :--- | :------- | :------- | :------------- |
| order_id | String | 是 |订单id|
| pageNum | Integer | 是 |第几页|
| pageSize | Integer | 是 |每页显示多少条|

返回值说明
~~~
  id: 数据库主键
  tradeId: 交易id
  orderId: 订单id
  memberId: 用户id
  memberUsr: 用户名
  fee: 手续费
  pairCode: 交易对编码
  orderType: 订单类型（0:卖 1:买）
  pairCode: 交易编码
  orderType: 交易币key
  priceCoinKey: 定价币key
  tradeCoinKey: 交易币key
  price: 价格
  quantity: 数量
  createdAt: 创建时间
~~~