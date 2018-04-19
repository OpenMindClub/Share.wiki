# 简明 GitHub 练级攻略 | 安人集团

GitHub 是安人集团内部协同、文档管理工具，也是开智学堂课程常用的主题讨论、作业提交工具。如果你初次接触，面对满屏难以理解的按钮，估计有些发怵；甚至查阅官方教程 [GitHub Guides](https://guides.github.com/)、[GitHub Help](https://help.github.com/)，也依然满头雾水——里头各种操作不明觉厉，更别说对接上述俩场景啊。

别怕，没那么复杂。在那俩场景下，你只需把 GitHub 当成一个特殊的**本地同步盘**（类似 Dropbox 或坚果云）+ **主题讨论平台**（类似论坛、BBS），就能应对大部分常规需求。更多高阶用法，可以先熟悉常用操作后，再按需取用。

一般来说，从初见 GitHub 到爱上 GitHub ，你会经历这三阶段：

* 第一级：存活
* 第二级：感觉良好，愈觉优雅
* 第三级：觉得更好更强更快，如虎添翼难自弃

各级别进阶标准可参考。。。表，希望这系列攻略能助你更快如鱼得水，跃入三级 ;-)

在动身前，我需要给你一套行囊：

## 行前忠告

* 使用新工具、接触新机制，不适应甚至痛苦一段时间是正常的。
* 这个时间可能是 1-2 周甚至更久，请做好心理准备和生理准备——**规律作息多运动**，提升身体尤其大脑机能。
* GitHub 蕴含很多专家级的内隐模式，学习曲线对你来说可能有点陡。但相信我，跨过后你将终身受益，发觉之前硬着头皮走出舒适区真是太明智：P


## GitHub 世界的基本概念

踏入这个世界，你得先了解一些常用概念，才不至于鸡听鸭讲满脸问号。

来，先熟悉两个你最常用的界面：

- **repository**
	- 这是 GitHub 里最基础的元素，中文一般叫做「仓库」。 GitHub 是项目生发平台，一般来说，一个仓库就是一个项目资料的基本存储单位。比如你点击。。。，这就是这个项目仓库的首页。
	- 仓库全称为 `账号/仓库名` ，比如。。。与。。。，虽然仓库名相同，但这是两个不同的仓库。。。。是谁的，。。。是谁的。
	- 你可以创建个人项目，也可以创建团队项目。也就是说，你可以把仓库建在个人账号下，也可以建在团队账号（organization）下。且这俩账号的仓库可以相互转移，看仓库全称就能判断这个仓库属于谁。
	- 仓库可以设置为公开（所有人都可以查看）或私有（有特定权限才可访问）。私有需要付费。若仓库名字后边有 `private` 标志，那就是私有库。
	- 仓库里还配套了相应项目协同模块，用法建议如下：
	  - **code**: 一般用于存放项目主要成果
	  		比如公众号仓库，会在此放在编辑的和已发布文案；课程学员仓库，会在此放自己的作业、笔记；课程研发仓库，会在此放编写的卡包等。
	 		注意：每个仓库的免费存储空间为 100M ，所以幻灯、图片等多媒体资料，建议存放在云盘中而非 code  里。有钱也别把多媒体资料放这里，会阻碍协同成员的从同步速度。

	  - **wiki**: 一般用于存放项目相关规约、指南等辅助资料
	  		wiki 其实同步到本地也是一个文件夹，和 code 的功能类似。但 wiki 模块右侧有 sidebar ，可以索引资料（包括但不限于本仓库内的资料），便于同伴取用。
	  		比如公众号仓库 wiki ，会汇总编辑手册、发布规约等常用资料；课程学员仓库 wiki ，会汇总课程表、学习指南等资料；课程研发仓库，则会汇总研发指南、协作教程等资料。
	  - **issue**: 一般用于主题讨论、追踪议题
	  		界面样式有点类似论坛，最大的好处是议题告一段落后可以关闭（close issue），以便保持主界面清爽。核心用法是持续追踪议题/任务，从发起、推进、解决到迭代等。 
			例如你在 GitHub issues 发起了一个主题讨论，大家异步交流探讨。如果问题解决，你及时回复最新进展/共识到这个 issue 下，并关闭此 issue ，形成一个良性闭环。除了探讨疑问，你还可以用 GitHub issues 发起活动征集参与者；汇集资源，分享创意；提交 Bug……
	  - **project**: 相当于看板，一个项目可以建好多张看板，还可以把 issue 引用到看板中
	  
	  当然，你也可以根据特定项目需求及[各模块的功能细节差异]()，自行决定如何使用这些模块。
	
	- **友情提示**：建议所有仓库同步到电脑本地的内容，都放在一个路径下，而非按不同主题放在不同路径。同步到本地的仓库越多，你会越发觉这样处理有多优雅。

- **dashboard**
	- 登录个人 GitHub 账号后，点击页面顶部菜单栏最左侧的 GitHub logo ，进入 personal dashboard https://github.com/dashboard
	- 请记住如何进入这个页面。因为你会经常用到 ——  dashboard 页面是你 GitHub 的枢纽，由此你可以找到所有自己有访问权限的各类资源，请一定记住如何进入这个页面。 # 记不住就直接添加到收藏夹吧！
	- 。。。配图及图注解说

再看一些高频操作：

- fork: 一键创建项目副本。比如你看到某个项目特别好，但还想改改，就可以 fork 一份到自己的账号下，继续修改。改完后还可以申请合并到主库里。
- clone: 把仓库复制到本地
- commit: 处理
- push: 
- pull: 
- pull request:
- merge:






更多 GitHub 概念请见 [GitHub Glossary - User Documentation](https://help.github.com/articles/github-glossary/)。


## 练级准备

攻略肯定不能只看不练对吧？那请完成下述准备后再翻攻略啦：

1. 你已注册并登录自己的 GitHub 账号
2. 你有可访问的仓库，可以是自己新建一个测试仓库（[Create A Repo - User Documentation](https://help.github.com/articles/create-a-repo/)），或 fork 。。。这个示例仓库来尝试



啊哈，以上都已了然？那系好裤腰带，咱们要冲出舒适区啦——



# 第一级：存活

无论是文档管理还是作业提交，都需你把对应的文本信息，更新到相应 GitHub 仓库的合适位置。要想存活，你得先懂得如何在网页上完成常规文档的增删改查。再知道如何快速找到要用的仓库、资料，就不易迷失。如果再懂怎么知悉队友的动态及时响应，活下来就不是问题啦！

直达电梯：

。。。目录

## 能在 GitHub 网页上完成常规操作



### 增删改文档

在仓库中创建文件：

。。。

加上点击哪里能进入文件而非改动记录的截图。

### 创建文件夹

我知道你迟早发觉网页操作风险大——一不小心没保存成功，又得重来……还是本地大法好！本地如何操作？且看。。。

### 查看修改记录、添加评注

。。。详见。。。



### 及时得知队友的改动/评论动态

。。。详见

## 能快速找到要用的仓库

除了点击别人给你的地址，如何快速进入自己要用的仓库？

登录 GitHub 后，点击导航栏最左边的 GitHub logo 、进入 dashboard 页面，就可以通过切换 table 快速查看你想找的仓库啦。

。。。动图




## 能快速找到要用的文件（web 版检索）

那如何快速找到 GitHub 仓库内容？GitHub 内容可在云端查找，也可以在本地查找。至少知晓如何在网页上查阅，就能存活啦：

### 找某个仓库里的文件

进入仓库页面后，比如你现在在的这个页面，你会发现顶部导航栏有个搜索框「search」，直接在里头输入关键词，就能搜索你想查找的内容啦。还可以通过左侧菜单栏切换你想定位的类别。

。。。配图


### 找某个 org 下的文件

如果不知道自己想搜索的内容在哪个仓库，还可以直接在整个 org 下搜索：

- 方案一：进入这个 org 的主页，比如。。。直接在顶部导航栏搜索框中即可搜索
- 方案二：随便点击一个 GitHub 页面，点击导航栏最左边的 GitHub logo 进入 dashboard 页面，切换为你想搜索的 org ，即可搜索该 org 下相关内容。

。。。动图

## FAQ



### 打开 GitHub 页面是 404 怎么办？

<details>
<summary>A:</summary>

安人集团团队仓库、开智课程所用仓库是私有库，访问需要权限。 

如果你打开某个 GitHub 链接，显示 404 ，可能有两种情况： 

1. 你没**登录**自己的 GitHub **账号**
2. 你没成功**加入相应的 Team** 

如果是第一种情况，登陆你的 GitHub 账号就成，比如在微信中点开 GitHub 链接显示 404 一般都是因为没登录。

![](http://openmindclub.zoomquiet.top/share/GitHub404.jpg?imageView2/2/w/300)

如果在网络良好的环境下、登录 GitHub 账号后依然是 404，请把你的 GitHub Username 发给管理员：

- 如果你是**开智课程学员**，请发邮件到 crm@openmindclub.com ，说明「我是 XX 课程学员， GitHub 主页地址是_____ 。登录 GitHub 后无法正常访问 XX 仓库，请核查我的权限。」
- 如果你是**安人团队成员**，请联系团队 HR ，说明「我打不开 XXX 这个仓库地址，我的 GitHub 主页地址是_____ 。」  


如果连 404 都不能显示，很可能是网络问题哦。请换个稳定的网络环境再尝试访问 GitHub 地址。

</details>



### 如何解决版本冲突（fix conflict）？

### 能回退到自己想要的版本？

### 如何在 GitHub 上进行主题交流？

<details>
<summary>A:</summary>

前文已说，你可以把 GitHub 当成一个主题讨论平台。如何实现？用 GitHub issue 就好啦——你可以在 GitHub issues 发起议题，或参与已有议题。

在 GitHub issues 参与讨论时，你如果认同某条 comment ，可以点击该 comment 右上角的表情按钮，回应 大拇指/笑脸/礼花/爱心。 

如果你想回复某条 comment 展开讨论，可以用 MarkDown 格式引用你想讨论的句子，空一行后回复。 

例如： 

![](http://ww4.sinaimg.cn/large/006y8lVagw1fajdgufcrzj30j508gwgc.jpg)



GitHub issue 相较常见 BBS、论坛最大的区别是它可以 Close 和 Reopen 。 

如果你发起的议题已经讨论完毕，请及时回复（comment）最新进展/解决方案到这个 issue 下并 Close issue，有始有终，让大伙儿知道这个议题已完成；同时保持主界面清爽。


</details>


### 如何优雅使用 GitHub issues？



无论你用 issue 来做什么，都别忘了这个几个 issue 使用规则： 

#### 1. 一个 issue 只讨论一个问题 

一个 issue 发布多个问题，比如 title 为「2w 课程疑问」的 issue 下有五六个当周疑问，相较一个 issue 只讨论一个问题，你觉得哪个 issue 更便于展开讨论、追踪和后期归档？ 

#### 2. issue title 力求简短准确地描述问题 

例如「写作实践中遇到的一些问题」 VS 「如何利用积累的卡片写出一篇文章？」 ，你更倾向点开哪个 issue 参与讨论？ 

#### 3. issue 发布后不可删除，只能修改 title、正文或 close 

issue 发布 issue 后，正文依然可编辑，且没有改动记录；所以如果你 comment 后要修订内容，只需点击 comment 右上角的编辑按钮（铅笔图标）。Issue title 也可编辑，但每一次改动都会有记录。

### 如何快速找到自己想看的 Issues ？
 


如果某个仓库使用人员较多，仓库内出现大量 Issues 是正常的。

如何快速找到自己想看的 Issues ？多人协同神器 GitHub 提供了优雅的解决方案：

#### 1. 全文检索

如下图所示，你可以在 Issues 的搜索框，检索 Issues 全文内容：
	
![](http://openmindclub.zoomquiet.top/share/IssuesSearch.jpg)


#### 2. 自定义筛选

如下图所示，你还可以根据不同维度，筛选你想看的 Issues ：
	
![](http://openmindclub.zoomquiet.top/share/IssuesFilter.png)
	
甚至：
	
![](http://openmindclub.zoomquiet.top/share/IssuesSort.png)



啊哈，现在就去试试吧！ GitHub  Issues ，从此想看哪个就看哪个~

GitHub 有很多隐藏的进阶玩法，建议你在页面多多点击查看哟。


### 如何让别人快速查看 GitHub 页面某处内容？

GitHub 用多了，你可能会有这样的困扰：


- 有些 issue 很长，想让别人只看其中一个 comment ，有什么快捷方式吗？ 直接复制 comment 文字内容或截图发给对方当然 OK ，但如果对方想回应这个 comment 呢？ 
- 有些 GitHub 页面内容很多很长，想让别人快速查看某个部分的内容，有什么办法吗？

GitHub 都有优雅的解决方案——GitHub 页面隐含了非常多锚点，你一点击，便能快速定位一些内容。啥意思？你点击一下这个问题的标题，然后观察一下地址栏 URL 的变化？没错，点击一下就可以获取快速跳到这个标题位置的链接啦！这类可以快速定位页面内内容的标记就是**「锚点」**。

Issue 同理，你点击一下 issue comment 的时间（比如下图 A 的位置），会发现该页面地址末尾出现了 「#issuecomment-balabala」 ，再把此时的网页地址发给对方就可以啦：

 ![](http://openmindclub.zoomquiet.top/share/IssueAchor.jpg) 
 




### 邮箱被 GitHub 消息炸了咋办？

刚用 GitHub 不久，你可能就被 GitHub 动态提醒邮件炸得心神不宁，但又不想错过精彩主题交流、笔记提交&互评、活动报名等重要通知。咋整？

作为汇聚全球顶尖 Hacker 的平台，GitHub 必然有优雅的解决方案。

推荐参加开智课程或在安人团队工作的的你选择这个方案：

* 邮件接收 GitHub 通知，但仅收到自己参与的 Issues 消息和提到（@mention）自己的
* 以邮件会话方式收到，而非每个 Issue comment 都为单独的一封邮件
* 收到 GitHub 某仓库邮件能汇总到某个地方，空闲时可集中查阅处理，不会挤爆收件箱干扰正常工作

配置方式参见 [HbGitHubNotifyStu · OpenMindClub/Share Wiki](https://github.com/OpenMindClub/Share/wiki/HbGitHubNotifyStu) ，建议在 PC 端查看及配置。


BTW，遇到问题先找官方文档查阅一手资料是很多高手的默认习惯。入手一个新工具，先翻**官方文档**，而非查阅第三方教程，可以让自己少走很多弯路。



### 如何了解同伴们在 GitHub 上的动态？



这么多同伴都在 GitHub 上输出创造，如何能及时了解他们的动态？

看完上一个问题的解决方案，细心如你肯定已经想到——如果他们输出在 GitHub repository（仓库），进入对应的 repository 点击 `watching` 就好了嘛！

如果你只想关注几个特定同伴的动态，这么做当然 OK ，但如果你想了解所上课程、所在团队所有同伴动态，这样 watching 多累啊~

强大的 GitHub 提供了更简单的方式——查看 dashboard 里的 [News Feed - User Documentation](https://help.github.com/articles/news-feed/#organization-news-feed)：

![](http://openmindclub.zoomquiet.top/share/GitHubDashboard.jpg)

点击 GitHub 页面左上角的 GitHub 图标（上图箭头 1 位置），切换到 课程或部落仓库所在 organization （上图箭头 2&3），就可以看到相应学友们的动态啦。



如果想查看和自己相关的 Issues ，进入 dashboard > Issues 即可：

![](http://openmindclub.zoomquiet.top/share/GitHubDashboardissues.jpg)

这里还能分类查看 我创建的、指派给我的、提到我的 Issues ：
![](http://openmindclub.zoomquiet.top/share/GitHubDashboardissuesMention.jpg)

经常查看「提到自己的 Issues」，就不易错过开智的重要消息啦。

## CHANGELOG 

- 180418 闪闪创建

