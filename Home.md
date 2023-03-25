# 本文首发于 https://blog.musnow.top/posts/2556995516/ 

本wiki更新滞后，请以👆为准。如果这个连接坏掉了，请开issue告诉我。谢谢！

----

教你白嫖replit部署kook的ticket机器人

<!--more-->

# 1.前言

最近有不少老哥来找我咨询有关ticket机器人的事情，当前ticket机器人需要云服务器才能部署，有些不太友好（要钱啊！而且也不是人人都会安装python环境）

所以在这里利用[replit](https://replit.com/)和[uptimerobot](https://uptimerobot.com/)两个平台，给大家介绍一个白嫖的方法，实现部署[kook-ticket-bot](https://gitee.com/musnow/Kook-Ticket-Bot/tree/main)

<font color=Red>注意！</font>replit上的免费仓库，默认是**公开**的，也就是所有人都能访问到你这个仓库里面的文件，包括bot的token和日志信息！若您的ticket-bot对数据私密性要求较高，请**自购服务器**或找开发者代为部署！

# 2.准备

## 2.1 注册账户

这两个平台国内访问缓慢，如果实在进不去，就下载一个`steam++`(又称watt toolkit)

>https://gitee.com/rmbgame/SteamTools/releases/tag/2.8.6

如图，下载exe就可以了

![image-20230209182251919](https://img1.musnow.top/i/2023/02/63e4c97b28c87.png)

安装打开以后，把这一堆无差别勾上，点一键加速，应该就ok了，访问会稍微快一点

![image-20230209182323805](https://img1.musnow.top/i/2023/02/63e4c99abf86a.png)

随后就是注册这两个平台的账户了，应该不需要教吧（doge）

## 2.2 打开gitee仓库

> https://gitee.com/musnow/Kook-Ticket-Bot/tree/main/code

为了方便访问，我将ticket-bot在gitee也传了一份，大家打开仓库的code目录，准备拷贝代码（也可以下载为zip，解压后在replit选择上传文件夹）

## 2.3 申请kook开发者

> https://developer.kookapp.cn/app/index

到kook的开发者平台，加入官方频道申请承为开发者，获取创建bot的权限；有了权限之后，新建一个应用

![image-20230209182839605](https://img1.musnow.top/i/2023/02/63e4cad5ec685.png)

![image-20230209183206514](https://img1.musnow.top/i/2023/02/63e4cba500721.png)

随后进入机器人页面，复制这里的token，先保存起来，后面要用（一会再来复制也行）

![image-20230209183253285](https://img1.musnow.top/i/2023/02/63e4cbd3db568.png)

进入邀请页面，给予机器人管理员权限（这样是为了方便，不然得钩一大堆）

然后复制上面的邀请链接到浏览器，邀请机器人进入你的服务器

![image-20230209183412507](https://img1.musnow.top/i/2023/02/63e4cc23379a8.png)

![image-20230209183507516](https://img1.musnow.top/i/2023/02/63e4cc59c0389.png)

# 3.开始部署

## 3.1 创建python

来到replit，创建仓库

![image-20230209183604137](https://img1.musnow.top/i/2023/02/63e4cc934caf7.png)

选择python，然后给它取个名字

![image-20230209183621372](https://img1.musnow.top/i/2023/02/63e4cca3b57b2.png)

创建之后进入这个项目

![image-20230209183745982](https://img1.musnow.top/i/2023/02/63e4ccf8373da.png)

## 3.2 添加代码文件

进来之后是这样的页面，只有一个`main.py`，其他什么都无

![image-20230209183829907](https://img1.musnow.top/i/2023/02/63e4cd2483286.png)

点击左上角这个小按钮，创建一个新文件，命名为`keepal.py`

![image-20230209184027580](https://img1.musnow.top/i/2023/02/63e4cd99c5447.png)

复制如下代码到`keepal.py`

~~~python
# encoding: utf-8

from flask import Flask
from threading import Thread
# 初始化
app = Flask(' ')
# 设立根路径作为api调用
@app.route('/')
def home():
  text = "ticket bot online!"
  print(text)
  return text
# 开始运行，绑定ip和端口
def run():
  app.run(host='0.0.0.0',port = 8000)
# 通过线程运行
def keep_alive():
  t= Thread(target=run)
  t.start()
~~~

随后，就开始根据我仓库的代码，创建同名文件，并将代码复制进去

>github的代码更加新，如果能打开github，请在github复制代码：https://github.com/musnows/Kook-Ticket-Bot
>
>实在打不开，再来gitee：https://gitee.com/musnow/Kook-Ticket-Bot/tree/main/code

main就不用创建了，默认已经有了，直接把代码复制进去就行了；所有文件添加完毕之后，应该是下面这样的

![image-20230209185259526](https://img1.musnow.top/i/2023/02/63e4d089ce45e.png)

这样，代码就添加好了

## 3.3 添加配置文件

接下来就是更具仓库的README添加各类配置文件

~~~python
config/config.json #机器人token配置
config/TicketConf.json # ticket配置
log/TicketLog.json #ticket日志
log/TicketMsgLog.json # 消息记录
log/ColorID.json # 表情回应上角色
~~~

先把如上的几个文件全部建立好，然后根据[仓库的README](https://gitee.com/musnow/Kook-Ticket-Bot/blob/main/README.md)往里面添加键值，这里不重复README中已有内容

很多操作都需要复制ID，先在设置高级设置中开启开发者模式

![image-20230209185627493](https://img1.musnow.top/i/2023/02/63e4d159b33fa.png)

下面给出一个`TicketConf.json`中需要配置的几项的样例

![image-20230209190129489](https://img1.musnow.top/i/2023/02/63e4d287f32c9.png)

![image-20230209190306382](https://img1.musnow.top/i/2023/02/63e4d2e8b0e74.png)

在这里重申，添加了这两个角色id之后，**必须要给予用户对应的角色**（特别是腐竹）才能操作bot的命令，否则提示权限不足

配置为文件添加完毕之后，应该是下面这样的

![image-20230209192413122](https://img1.musnow.top/i/2023/02/63e4d7db5ccc3.png)

## 3.4 开始运行

开始运行前的最后一步，进入`main.py`，取消对最后两行代码的注释

![image-20230209190805189](https://img1.musnow.top/i/2023/02/63e4d41360485.png)

这个时候就可以点击顶部的run，尝试运行bot了，变成下面的样子那就是在运行了

![image-20230209190458439](https://img1.musnow.top/i/2023/02/63e4d358873d0.png)

刚开始打印会提示这个，代表没有找到对应的包

![image-20230209190513475](https://img1.musnow.top/i/2023/02/63e4d367a7794.png)

工具tools里面选择packges，在里面搜索khl.py

![image-20230209190529916](https://img1.musnow.top/i/2023/02/63e4d37809943.png)

![image-20230209190601848](https://img1.musnow.top/i/2023/02/63e4d3d2dae7e.png)

如下提示，安装成功！

![image-20230209190657593](https://img1.musnow.top/i/2023/02/63e4d3cfc2cc7.png)

在点击运行，出现如图所示的页面，那就是运行成功了！

![image-20230209190841115](https://img1.musnow.top/i/2023/02/63e4d437ebe6e.png)

现在进kook里面，先测试一下我们的bot是否在线

![image-20230209190918053](https://img1.musnow.top/i/2023/02/63e4d45c3ee99.png)

测试通过！后台也打印出了日志

![image-20230209191007686](https://img1.musnow.top/i/2023/02/63e4d48dd932c.png)

## 3.5 uptimeRobot

别急别急，虽然到这里已经ok了，但我们还有一个步骤要做

进入uptimeRobot，需要创建一个监控实例，来调用我们的`keepal`模组中的函数，保证我们的bot不会因为replit的策略而下线

![image-20230209191107440](https://img1.musnow.top/i/2023/02/63e4d4c987b38.png)

点击`add new monitor`，选择http

![image-20230209191116969](https://img1.musnow.top/i/2023/02/63e4d4d329cad.png)

![image-20230209191148477](https://img1.musnow.top/i/2023/02/63e4d4f293359.png)

按如下所示填写

* name随便填个英文名
* url填在replit复制的链接
* intervel是单次监控的间隔，选择1-5分钟都可以
* timeout默认30s不需要修改
* 两个ssl取消勾选

![image-20230209191336353](https://img1.musnow.top/i/2023/02/63e4d55ecb6e0.png)

建议勾选上这个，在bot下线的时候，会向你的邮箱发送通知

![image-20230209191453032](https://img1.musnow.top/i/2023/02/63e4d5ab3b849.png)

配置完毕，点击右下角的create

![image-20230209191534999](https://img1.musnow.top/i/2023/02/63e4d5d51fadc.png)

这时候就会开始运行了！下方的`pause`可以暂停运行。

![image-20230209191625292](https://img1.musnow.top/i/2023/02/63e4d60795e56.png)

如果你create完毕，发现是黑色的，那就点击一下`start`让他开始运行

# 4.日志文件

默认的所有打印都会打印到控制台里面，运行时间久了，replit的控制台可能无法获取到所有信息。所以我们需要对输出进行重定向

如果你需要日志文件（我建议一定要这么做！）那就需在main里面添加一部分代码

~~~python
#标准输出重定向至文件
file =  open('./log/log.txt', 'a')
sys.stdout = file 
sys.stderr = file
~~~

添加到开头`start_time`以后即可

![image-20230209201430435](https://img1.musnow.top/i/2023/02/63e4e3a4815e1.png)

现在更新了代码以后，只需要取消开头这里的注释即可

~~~python
# 标准输出重定向至文件
logDup('./log/log.txt')
~~~

![image-20230209203537248](https://img1.musnow.top/i/2023/02/63e4e89784e2b.png)

这样做还不够，bot有一个特殊的kill命令，执行此kill命令，可以刷新缓冲区，避免出现数据在缓冲区中没有写入到文件，导致丢失日志

**如果你想退出bot，建议使用kill命令来操作**！

# 大功告成！

现在你可以根据help去测试一下各类命令是否能正常工作啦

![image-20230209191752878](https://img1.musnow.top/i/2023/02/63e4d65f0d1ba.png)

![image-20230209191808588](https://img1.musnow.top/i/2023/02/63e4d66ef26cc.png)

![image-20230209192707010](https://img1.musnow.top/i/2023/02/63e4d88927a1e.png)

注意，关闭ticket之后可能会出现这个报错，这是因为用户从来没有给bot发送过信息，导致bot无法用户发送私信，**忽略**此报错即可（新版本已经取消了这个报错）

![image-20230209191834582](https://img1.musnow.top/i/2023/02/63e4d688ea0df.png)

因为replit是免费的，所以bot的反应可能有些迟钝，正常情况！

<font color=Red>再次提醒！</font>replit上的免费仓库，默认是**公开**的，也就是所有人都能访问到你这个仓库里面的文件，包括bot的token和日志信息！若您的ticket-bot对数据私密性要求较高，请**自购服务器**或找开发者代为部署！

> 你可以[fork我这次部署的bot](https://replit.com/@Aewait/ticket#keepal.py)（23-02-10）但是后续的代码更新还是需要自己操作哦！

