# 竞拍商城需求文档
## 1.前台业务
### 注册管理
#### 流程描述
##### 1.用户第一次进入首页，页面弹出提示框，页面元素如图 首页未登录.jpg   
##### https://github.com/glc666/JP-/blob/master/Image/%E9%A6%96%E9%A1%B5%E6%9C%AA%E7%99%BB%E5%BD%95.jpg
##### 2.提示框引导用户选择注册方式，注册方式主要分为三种：微信，QQ，手机号码 
##### 3.微信注册，调用微信登录授权接口，后台根据微信返回字段（openid,昵称），对用户进行自动注册
##### 4.QQ注册，调用QQ登录授权接口，后台根据QQ返回字段（openid,昵称），对用户进行自动注册
##### 5.手机号码注册,页面元素如图 注册页面.jpg
##### https://github.com/glc666/JP-/blob/master/Image/%E6%B3%A8%E5%86%8C%E9%A1%B5%E9%9D%A2.jpg
#### 手机号码注册接口
``` javascript
URI：/v1/user/mobileRegistration?mobile={mobile}＆smsCode= {smsCode}  
```
请求方式：**post**
请求参数：

| 参数名         | 类型        | 说明       | 是否必需 |
| ------------- |:------------- | :-----   | :-----: |
|mobile         | int           | 手机号码   | 是|
|smsCode         | int           | 验证码  | 是|

### 登录管理



### 登录管理
#### 流程描述
##### 1. 用户在登录页面输入手机号码点击【获取验证码】，在验证码输入框输入收到的验证码，点击【登录】
##### 2. 后台根据手机号码进行判断用户是否注册，
      a.如果未注册，后台自动注册，注册成功后，跳转至页面设置用户昵称，设置后进入首页
      b.如已注册，直接进入首页
##### 3. 若用户忘记密码，可通过点击“忘记密码”超链接找回。点击此链接，跳转至找回密码的页面。
#### 登录接口
``` javascript
URI：/v1/user/signin? mobile= {mobile}＆smsCode= {smsCode}  
```
请求方式：**post**
请求参数：

| 参数名         | 类型        | 说明       | 是否必需 |
| ------------- |:------------- | :-----   | :-----: |
| mobile	|int		|手机号码   |    是   |
| smsCode       |int            |手机验证码 |    是   |

### 用户充值
#### 流程描述
     a.......
#### 用户充值请求
``` javascript
URI：/v1/product/recharge? amount= {amount} 
```
请求方式：**post**
请求参数：

| 参数名         | 类型        | 说明       | 是否必需 |
| -------------  |:------------- | :-----   | :-----: |
|rechargeId		|int	 	|	充值ID	|是|
|userId			|int	 	|	用户ID	|是|
|amount			|decimal	|	充值金额|是|
|rechargeType	|int		|	充值渠道|是|
|status			|int		|	充值状态|是|
|optTime		|datetime|	|	交易时间|是|


### 用户购买
#### 流程描述
     a.......
#### 用户购买商品请求
``` javascript
URI：/v1/product/buy? productId= {productId} & count ={count}
```
请求方式：**post**
请求参数：
| 参数名         | 类型        | 说明       | 是否必需 |
| -------------  |:------------- | :-----   | :-----: |
|transactionId	|int		| 交易id	|是|
|productId		|int		| 商品id	|是|
|userId			|int		| 用户id	|是|
|count			|int		| 出价次数	|是|
|optTime		|datetime	| 交易时间	|是|

			
## 2.后台业务
### 商品发布
#### 流程描述
     a.用户在商品录入页面输入商品信息
#### 商品发布
``` javascript
URI：/v1/product/createProduct? producct = {product} 
```
请求方式：**post**
请求参数：

| 参数名         | 类型        | 说明       | 是否必需 |
| -------------  |:------------- | :-----   | :-----: |
|productId	 |int	  |商品id  |  是   |
|productName	 | String |商品名称  |  是   |
|productPrice	 |decimal |商品市场价格	  |  是   |
|purchasePrice	 |decimal |采购价格  |  是   |
|productDescribe | varchar	 |商品描述  |  是   |
|startPrice  |decimal  |起拍价格	  |  是   |
|currentPrice	 |decimal |当前价格  |  是   |
|priceIncrease	 |decimal |收益百分比	  |  是   |
|transactionPrice|decimal |成交价格	  |  是   |
|poundage |int |手续费（拍币/次）  |  是   |
|startTime |datetime |开始时间  |  是   |
|countdown |int	 |竞拍倒计时  |  是   |
|isdiffBuy |int	 |是否支持差价购买  |  是   |
|backCoin |decimal |退币比例  |  是   |
|state	 |bigint |商品状态(0:待审核，1：审核通过，2：审核未通过，3，已结束)		|  是   |




