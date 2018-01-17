Welcome to the goalgoal wiki!

### 小程序开发中的一些坑
* 最初想在app.js中维护一个全局的openId,但是wx.login是异步的，之前没有意识到，因为在本地开发时，接口很快返回了，此后在app.js中封装了一个promise, 其他页面在onload时去获取openId
* 页面左上角的返回按钮。  必须使用wx.navigateTo({url:''})来跳转，才可以显示这个返回按钮，用redirectTo是没有的
* wx.request做POST请求时，必须增加这个配置：
```
    header:{
        "content-type":'application/x-www-form-urlencoded'
    },
```
* 本地用IDE开发时，获取用户授权wx.getSetting时，通常返回的authSetting是空的。应该是IDE的bug,导致后续无法进行下去