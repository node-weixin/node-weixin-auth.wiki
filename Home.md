Welcome to the node-weixin-auth wiki!

1. 关于**accessToken**的管理

对于每个`app`配置对象所对应的`access Token`，`node-weixin-auth`接口在调用`determine`方法成功后
 1. 会在`回调函数`里返回对应的`access Token`. 用于客户自己保存使用
 2. 会将`access Token`保存在`app.auth.accessToken`中, 用于库本身的使用，同时也可以为客户使用。
