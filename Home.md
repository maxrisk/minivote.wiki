## POST  获取 token

#### 参数说明
参数名 | 类型 | 必填 | 默认值 | 说明
:----- |:----:|:----:|:-----: | ------:
 code  | String | Y  |  | 用户登录凭证
 encryptedData  | String | Y  | | 包括敏感数据在内的完整用户信息的加密数据
 iv  | String | Y  |  | 加密算法的初始向量



#### 返回参数说明

参数名 | 类型 | 说明
:------- |:----: |-----------:
 access_token | String | 用户登陆令牌，请求其它接口时需在请求头中设置
 token_type  | String | 令牌类型，固定返回 bearer
 expires_in    | Number | 过期时间

##### 请求头信息

Authorization: Bearer eyJhbGciOiJIUzI1NiI...