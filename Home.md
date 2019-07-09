# Webit交易所官方API文档
* <a href="#intro">介绍</a>
* <a href="#start">开始使用</a>
* <a href="#basic">基础信息API</a>
  * <a href="#server-time">查询服务器时间</a>
  * <a href="#coin">查询可用币种</a>
  * <a href="#trade-pair">查询可用交易对</a>
* 币币行情API
  * 获取ticker数据
  * 获取最新深度明细
  * 获取最新成交明细
  * 获取K线数据
* 用户信息API
  * 获取用户资产
* 订单信息API
  * 创建订单
  * 查询我的订单
  * 查询指定订单
  * 撤销订单
  * 查询指定订单的成交记录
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
示例 Get https://www.webit.one/v2/public/server-time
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

## 2. Get /v2/public/pairs  <a name="coin">查询可用币种</a>
示例 Get https://www.webit.one/v2/public/coins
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
  data: 币种数组
~~~

## 3. Get /v2/public/pairs  <a name="trade-pair">查询可用交易对</a>
示例 Get https://www.webit.one/v2/public/pairs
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