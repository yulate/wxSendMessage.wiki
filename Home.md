Welcome to the wxSendMessage wiki!

## 使用说明
### 下载文件
在[Releases](https://github.com/yulate/wxSendMessage/releases)中直接提供我编译好的程序，卡箱即用，如果是windows系统需下载如下两个文件
- wxSendMessage.exe
- config.txt

如果在linux系统中使用需下载如下两个文件：
- wxSendMessage
- config.txt

![image](https://user-images.githubusercontent.com/53947823/187041268-f83c355c-1407-42c1-b8ff-83adb3fc95b3.png)

### 配置文件说明
该程序的核心就是config.txt配置文件，一切的数据都是从中读取，在使用程序前先需要配置好如下参数：
```
# 微信公众号测试号申请获得AppId 和 AppSecret
# 申请链接：https://mp.weixin.qq.com/debug/cgi-bin/sandbox?t=sandbox/login
AppId:
AppSecret:

# 需要发给谁这里就填谁的ID，关注注册的微信公众号即可活动
ToUserId:
# 创建好模板之后即可获得模板ID
TemplateId:

# 天行API，需要去天行官网申请
TianApi:

# 在一起的日期，如2021-12-27
LoveTime:

# 天气预报所展示的城市，如北京市
City:
```
#### AppId && AppSecret
这两个参数是微信测试号的api接口的参数，需要先去 https://mp.weixin.qq.com/debug/cgi-bin/sandbox?t=sandbox/login 中微信扫码获取，获取到填入config中即可。
![image](https://user-images.githubusercontent.com/53947823/187041426-a52d00ab-f55f-423f-94ed-46369322ce60.png)
