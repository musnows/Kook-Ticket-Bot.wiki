# 本文首发于 [blog.musnow.top/posts/2556995516](https://blog.musnow.top/posts/2556995516/?utm_source=github)

本wiki更新滞后，请以👆为准。如果这个链接坏掉了，请开issue告诉我。谢谢！

注意：2024年后replit更新了免费策略，现在免费版本只允许部署静态页面了，本文所述白嫖方案已经失效（replit付费价格高于买云服务价格）

----

> 以下内容更新于 230417

教你白嫖replit部署kook的ticket机器人


# 1.前言

最近有不少老哥来找我咨询有关ticket机器人的事情，当前ticket机器人需要云服务器才能部署，有些不太友好（要钱啊！而且也不是人人都会安装python环境）

所以在这里利用[replit](https://replit.com/)和[uptimerobot](https://uptimerobot.com/)两个平台，给大家介绍一个白嫖的方法，实现部署[kook-ticket-bot](https://gitee.com/musnow/Kook-Ticket-Bot/tree/main)

> 该方法理论上支持所有使用`khl.py`框架编写的机器人！

<font color=Red>注意！</font>replit上的免费仓库，默认是**公开**的，也就是所有人都能访问到你这个仓库里面的文件，包括bot的token和日志信息！若您的ticket-bot对数据私密性要求较高，请**自购服务器**或找开发者代为部署！

# 2.准备

## 2.1 注册账户

这两个平台国内访问缓慢，如果实在进不去，就下载一个`steam++`(又称watt toolkit)

>https://gitee.com/rmbgame/SteamTools/releases/tag/2.8.6

如图，下载exe就可以了

![image-20230209182251919](https://img.musnow.top/i/2023/02/63e4c97b28c87.png)

安装打开以后，把这一堆无差别勾上，点一键加速，应该就ok了，访问会稍微快一点

![image-20230209182323805](https://img.musnow.top/i/2023/02/63e4c99abf86a.png)

随后就是注册这两个平台的账户了，应该不需要教吧（doge）

## 2.2 打开gitee/github仓库

> https://gitee.com/musnow/Kook-Ticket-Bot/tree/main/code
>
> https://github.com/musnows/Kook-Ticket-Bot

为了方便访问，我将ticket-bot在gitee也传了一份，大家打开仓库的code目录，准备拷贝代码。能使用github的，建议用GitHub（因为github的代码更加新）

## 2.3 申请kook开发者

> https://developer.kookapp.cn/app/index

到kook的开发者平台，加入官方频道申请承为开发者，获取创建bot的权限；有了权限之后，新建一个应用

![image-20230209182839605](https://img.musnow.top/i/2023/02/63e4cad5ec685.png)

![image-20230209183206514](https://img.musnow.top/i/2023/02/63e4cba500721.png)

随后进入机器人页面，复制这里的token，先保存起来，后面要用（一会再来复制也行）

![image-20230405111851618](https://img.musnow.top/i/2023/04/642ce8b96f24c.png)

进入邀请页面，给予机器人管理员权限（这样是为了方便，不然得钩一大堆）

然后复制上面的邀请链接到浏览器，邀请机器人进入你的服务器

![image-20230209183412507](https://img.musnow.top/i/2023/02/63e4cc23379a8.png)

![image-20230209183507516](https://img.musnow.top/i/2023/02/63e4cc59c0389.png)

# 3.开始部署

## 3.1 创建python

来到replit，创建仓库

![image-20230209183604137](https://img.musnow.top/i/2023/02/63e4cc934caf7.png)

选择python，然后给它取个名字

![image-20230209183621372](https://img.musnow.top/i/2023/02/63e4cca3b57b2.png)

创建之后进入这个项目

![image-20230209183745982](https://img.musnow.top/i/2023/02/63e4ccf8373da.png)

`import from github`会显示仓库不可用，所以只能手动操作了。

## 3.2 添加代码文件

进来之后是这样的页面，只有一个`main.py`，其他什么都无

![image-20230209183829907](https://img.musnow.top/i/2023/02/63e4cd2483286.png)

根据我仓库的代码，创建同名文件，并将代码复制进去

* github的代码更加新，如果能打开github，请在github复制代码：https://github.com/musnows/Kook-Ticket-Bot
* 实在打不开，再来gitee：https://gitee.com/musnow/Kook-Ticket-Bot/tree/main/code

有一个简便办法，就是在github/gitee的clone按钮中选择下载zip，然后将zip解压后，将**code**文件夹上传上去

![image-20230412213706670](https://img.musnow.top/i/2023/04/6436b4245394e.png)

## 3.3 添加配置文件

新版本的ticket机器人**会自动创建log目录下的文件**，但是config下的配置文件依旧需要您手动操作！

接下来就是更具[仓库的README](https://gitee.com/musnow/Kook-Ticket-Bot/blob/main/README.md)添加各类配置文件，本文不重复README中已有内容。

~~~python
config/config.json #机器人token配置
config/TicketConf.json # ticket配置
# 下面的文件机器人会自动创建，可以不弄
log/TicketLog.json #ticket日志
log/TicketMsgLog.json # 消息记录
log/ColorID.json # 表情回应上角色
~~~

先把如上的几个文件全部建立好，然后根据[仓库的README](https://gitee.com/musnow/Kook-Ticket-Bot/blob/main/README.md)往里面添加键值。新版本log目录下的文件，机器人会自动创建，可以不手动创建。主要配置config即可。

很多操作都需要复制ID，先在设置高级设置中开启开发者模式

![image-20230209185627493](https://img.musnow.top/i/2023/02/63e4d159b33fa.png)

下面给出一个`TicketConf.json`中需要配置的几项的样例

![image-20230209190129489](https://img.musnow.top/i/2023/02/63e4d287f32c9.png)

![image-20230209190306382](https://img.musnow.top/i/2023/02/63e4d2e8b0e74.png)

在这里重申，添加了这两个角色id之后，**必须要给予用户对应的角色**（特别是腐竹）才能操作bot的命令，否则提示权限不足

配置为文件添加完毕之后，应该是下面这样的

![image-20230209192413122](https://img.musnow.top/i/2023/02/63e4d7db5ccc3.png)

## 3.4 开始运行

>新版本已经采用logging来替换print，不再需要logDup

这个时候就可以点击顶部的run，尝试运行bot了，变成下面的样子那就是在运行了

![image-20230209190458439](https://img.musnow.top/i/2023/02/63e4d358873d0.png)

### 3.4.1 安装包

刚开始打印会提示这个，代表没有找到对应的包

![image-20230209190513475](https://img.musnow.top/i/2023/02/63e4d367a7794.png)

工具tools里面选择packges，在里面搜索khl.py

![image-20230209190529916](https://img.musnow.top/i/2023/02/63e4d37809943.png)

![image-20230209190601848](https://img.musnow.top/i/2023/02/63e4d3d2dae7e.png)

如下提示，安装成功！

![image-20230209190657593](https://img.musnow.top/i/2023/02/63e4d3cfc2cc7.png)

### 3.4.2 时区问题

运行还会有这个警告

~~~
/home/runner/tk-dev/venv/lib/python3.10/site-packages/tzlocal/unix.py:183: UserWarning: Can not find any timezone configuration, defaulting to UTC.
  warnings.warn("Can not find any timezone configuration, defaulting to UTC.")
~~~

点击显示隐藏文件

![image-20230412212614329](https://img.musnow.top/i/2023/04/6436b190f2d52.png)

打开`.replit`文件，在如下位置添加一行（然而这个时区配置没有用）

~~~bash
[env]
TZ = 'Asia/Shanghai'
# ....
~~~

再次运行，就不会有这个报错了

### 3.4.3 运行成功

在点击运行，出现如图所示的页面，那就是运行成功了！

![image-20230209190841115](https://img.musnow.top/i/2023/02/63e4d437ebe6e.png)

因为采用了webhook的链接，需要去后台填入`callback url`，填入后点击重试。如果没有红色字体报错，那就是成功了！

~~~
replit给的url/khl-wh
~~~

如果不成功，先尝试在浏览器中访问此url，看看是否出现了`405 Method Not Allowed`，如果出现了，代表程序正常运行，多点击几次重试即可。这点在README里面也有说明

![image-20230405111314195](https://img.musnow.top/i/2023/04/642ce74b99d9b.png)

现在进kook里面，先测试一下我们的bot是否在线

![image-20230209190918053](https://img.musnow.top/i/2023/02/63e4d45c3ee99.png)

测试通过！后台也打印出了日志

![image-20230209191007686](https://img.musnow.top/i/2023/02/63e4d48dd932c.png)

## 3.5 uptimeRobot

别急别急，虽然到这里已经ok了，但我们还有一个步骤要做

进入uptimeRobot，需要创建一个监控实例，来调用机器人的url，保证我们的bot不会因为replit的策略而下线过久。

![image-20230209191107440](https://img.musnow.top/i/2023/02/63e4d4c987b38.png)

点击`add new monitor`，选择http

![image-20230209191116969](https://img.musnow.top/i/2023/02/63e4d4d329cad.png)

![image-20230209191148477](https://img.musnow.top/i/2023/02/63e4d4f293359.png)

按如下所示填写

* name随便填个英文名
* url填在replit复制的链接，后面加上`/khl-wh`
* intervel是单次监控的间隔，选择5分钟（低于5分钟得收费）
* timeout默认30s不需要修改
* 两个ssl取消勾选

![image-20230209191336353](https://img.musnow.top/i/2023/02/63e4d55ecb6e0.png)

建议勾选上这个，在bot下线的时候，会向你的邮箱发送通知

![image-20230209191453032](https://img.musnow.top/i/2023/02/63e4d5ab3b849.png)

配置完毕，点击右下角的create

![image-20230209191534999](https://img.musnow.top/i/2023/02/63e4d5d51fadc.png)

这时候就会开始运行了！下方的`pause`可以暂停运行。

![image-20230209191625292](https://img.musnow.top/i/2023/02/63e4d60795e56.png)

如果你create完毕，发现是黑色的，那就点击一下`start`让他开始运行

### 解决405错误导致的down

在我replit部署机器人，使用uptimerobot的时候，遇到了下面的问题。我在uptimerobot里面填入了replit的url如下

~~~
replit给的url/khl-wh
~~~

但由于免费版本的uptimerobot仅支持head请求，而`/khl-wh`路径是只支持post请求的。由此便引发了这个问题

![image-20230416155025770](https://img.musnow.top/i/2023/04/643ba8c8dfbe5.png)

![image-20230416155139283](https://img.musnow.top/i/2023/04/643ba90b2be21.png)

> 说来奇怪，我其他三个在replit上面用webhook部署的机器人并没有出现这个问题（理论上来说应该会出现才对）不管这个，有问题我们就解决问题
>
> ![image-20230416155200347](https://img.musnow.top/i/2023/04/643ba920423bc.png)

解决办法如下，找到`main.py`，选中`Bot`，右键`jump to definition`，转到定义

![image-20230416155513114](https://img.musnow.top/i/2023/04/643ba9e145ea7.png)

或者在左侧选择`show hidden files`，进入`venv`文件夹

![image-20230416160154395](https://img.musnow.top/i/2023/04/643bab725ef05.png)

这时候便展开了隐藏的包文件，路径为

~~~
venv/lib/python3.10/site-packages/khl/bot/bot.py
~~~

![image-20230416155822038](https://img.musnow.top/i/2023/04/643baa9e19de5.png)

![image-20230416155631350](https://img.musnow.top/i/2023/04/643baa2f5b94b.png)

我们需要找的文件是

~~~
venv/lib/python3.10/site-packages/khl/receiver.py
~~~

进去之后，找到大概180行的位置，有一个

~~~python
self.app.router.add_post(self.route, on_recv)
~~~

复制如下代码替换原有，这个代码的作用是给`/khl-wh`添加get请求的支持，这样uptimerobot的head请求就不会报错了

~~~python
        async def on_root(request: web.Request):
            return web.Response(body=f"khl.py get recv!",
                            content_type='text/html',status=200)

        self.app.router.add_post(self.route, on_recv)
        self.app.router.add_get(self.route, on_root)
~~~

配置了之后，重新启动机器人，将url粘贴到浏览器，尝试访问

~~~
replit给的url/khl-wh
~~~

这时候显示的就不再是405，而是`khl.py get recv!`了，表明代码修改正确！

![image-20230416160342496](https://img.musnow.top/i/2023/04/643babde4d995.png)

这时候去看看uptimerobot，它的请求就没有出错了！

![image-20230416160241511](https://img.musnow.top/i/2023/04/643baba150f27.png)

完美解决！

# 4.下线机器人

bot有一个特殊的kill命令。执行此kill命令，可以刷新缓冲区。

避免出现数据在缓冲区中没有写入到文件，导致丢失日志or数据文件

~~~
/kill @机器人
~~~

![image-20230416160545519](https://img.musnow.top/i/2023/04/643bac5964c35.png)

**如果你想退出bot，建议使用kill命令来操作**！

# 大功告成！

现在你可以根据help去测试一下各类命令是否能正常工作啦

![image-20230209191752878](https://img.musnow.top/i/2023/02/63e4d65f0d1ba.png)

![image-20230209191808588](https://img.musnow.top/i/2023/02/63e4d66ef26cc.png)

![image-20230209192707010](https://img.musnow.top/i/2023/02/63e4d88927a1e.png)

注意，关闭ticket之后可能会出现这个报错，这是因为用户从来没有给bot发送过信息，导致bot无法用户发送私信，**忽略**此报错即可（新版本已经取消了这个报错）

![image-20230209191834582](https://img.musnow.top/i/2023/02/63e4d688ea0df.png)

因为replit是免费的，所以bot的反应可能有些迟钝，正常情况！

## 再次提醒

<font color=Red>再次提醒！</font>replit上的免费仓库，默认是**公开**的，也就是所有人都能访问到你这个仓库里面的文件，包括bot的token和日志信息！

* 为了规避token泄漏造成过大影响，建议**每隔一段时间**就上后台重置token

若您的ticket-bot对数据私密性要求较高，请**自购服务器**或找开发者代为部署！

关于自购服务器相关事项，可加入帮助服务器咨询我，我可以帮助你**配置服务器的Python基本环境**

[![khl server](https://www.kaiheila.cn/api/v3/badge/guild?guild_id=3986996654014459&style=0)](https://kook.top/gpbTwZ)

>PS：请不要误会，我不是卖服务器的，我也没有接广告😂