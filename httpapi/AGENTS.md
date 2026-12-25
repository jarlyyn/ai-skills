# http 接口约定

# METHOD

所有的http请求只适用GET和POST的METHOD

* GET 纯查看语义，可缓存数据
* POST 其他请求

# url参数

只有对象的ID可以出现在url参数中

# 正文

默认JSON格式

# 结果

默认结果有以下内容

* Code int 状态码，成功为0
* Message string 消息
* Result Object或者Arra 调用结果,可为空

# 状态码
* 200 正常
* 400 请求体格式或者解析错误
* 401 需要登录或者token无效
* 403 权限不足
* 422 验证错误，需要在Result里返回验证结果
* 500 服务器错误

# 验证错误

验证错误是一个列表
* Field 字段ID
* Label 字段名
* Message 错误消息
* Code 可选，错误编号