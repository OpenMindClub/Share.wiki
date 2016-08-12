# 微吼直播+ OBS 配置教程

用于满足开智课程录屏直播需求，进行直播基本配置

## 硬软件准备

- Mac 电脑一台（OBS 录屏需要占用较大内存，清理电脑存储空间以及关闭不相关后台应用）
- OBS 下载地址:[Open Broadcaster Software - Download](https://obsproject.com/download#mac)

## 直播教程

### 1. 配置 OBS 中的录屏画面

- 在来源中新建窗口捕捉并选择特定窗口，拖动屏幕调整窗口位置至最佳状态
![](http://i4.piimg.com/567571/9041a336eb75c217.png)
![](http://i4.piimg.com/567571/f84e94feb42cc6ff.png)
![](http://i4.piimg.com/567571/e3a6bdd0a268aecf.png)

- 按如上流程,新建并选择你的音频捕捉设备，选择【默认】设置
![](http://i4.piimg.com/567571/188f616be3757838.png)
![](http://i4.piimg.com/567571/a82651331da1625c.png)

- 为了保证推流过程中画面顺畅以及方便到处，设置输出的参数
![](http://i2.piimg.com/567571/a1f826e0c0c667f8.png)


### 2. 登录微吼,开启直播间

- 登陆微吼直播官网：http://www.vhall.com/
 > 账号：openmindclub
 密码：Anren2010

- 点击【我的直播】-【新版入口】进入直播活动管理页面
![](http://i4.piimg.com/567571/6db7ad655185303e.png)

- 选择特定活动点击【发起直播】并选择【第三方推流方式】发起
![](http://i4.piimg.com/567571/1a71aa0cf6210fd7.png)
![](http://i4.piimg.com/567571/6e04db864ee6c3ec.png)

- 获取推流地址
![](http://i4.piimg.com/567571/ec2bfe91954aea61.png)

### 3. 关联微吼与 OBS

- 点击 OBS【设置】-【串流】将传流类型设置为【自定义流媒体服务器】

 ![](http://i4.piimg.com/567571/83393936adce3cc7.png)

- 将推流地址输入到 【URL】与【流秘钥】当中
![](http://i4.piimg.com/567571/4319a7674e29a84d.png)

至此，微吼直播与 OBS 就关联起来了

### 4. 正式发起直播

- 在 OBS 中【开始串流】【开始录制】
![](http://i4.piimg.com/567571/bf8c5ef4341f57fb.png)
- 在微吼直播页面点击【开始直播】即可获取直播地址
![](http://i4.piimg.com/567571/82f137459694f9d2.png)
![](http://i4.piimg.com/567571/236541e005d1bee6.png)

（注：同一个活动的直播地址是固定的）

## CHANGELOG

- 160804 余姗创建