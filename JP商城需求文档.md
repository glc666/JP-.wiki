# 竞拍商城需求文档
## 1.前台业务
### 登录管理
#### 流程描述
##### 1. 用户在登录页面输入手机号码点击【获取验证码】，在验证码输入框输入收到的验证码，点击【登录】
##### 2. 后台根据手机号码进行判断用户是否注册，
      a.如果未注册，后台自动注册，注册成功后，跳转至页面设置用户昵称，设置后进入首页
      b.如已注册，直接进入首页
      3. 若用户忘记密码，可通过点击“忘记密码”超链接找回。点击此链接，跳转至找回密码的页面。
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
			
## 2.后台业务
### 商品发布
#### 流程描述
     a.用户在商品录入页面输入商品名称
#### 商品发布
``` javascript
URI：/v1/product/createProduct? producct = {product} 
```
请求方式：**post**
请求参数：
| 参数名         | 类型        | 说明       | 是否必需 |
| ------------- |:------------- | :-----   | :-----: |
|productId			|int	 	    |商品id				 |  是   |
|productName		|	varchar		|商品名称			 |  是   |
|productPrice		|decimal		|商品市场价格		 |  是   |
|purchasePrice		|decimal		|采购价格			 |  是   |
|productDescribe	|	varchar		|商品描述			 |  是   |
|startPrice			|decimal		|起拍价格			 |  是   |
|currentPrice		|decimal		|当前价格			 |  是   |
|priceIncrease		|decimal		|加价幅度			 |  是   |
|poundage			|int			|手续费（拍币/次）	 |  是   |
|startTime			|datetime		|开始时间			 |  是   |
|countdown			|int			|竞拍倒计时			 |  是   |
|isdiffBuy			|int			|是否支持差价购买	 |  是   |
|backCoin			|decimal		|退币比例			 |  是   |
|state				|bigint			|商品状态(0:待审核，1：审核通过，2：审核未通过，3，已结束)		|  是   |
