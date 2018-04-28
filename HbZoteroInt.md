# HbZoteroInt

## Zotfile 插件的使用

### 插件安装

1.下载 Zotfile 插件，下载地址是：[ZotFile](http://zotfile.com/)，下载 xpi 后缀的插件。

2.打开Zotero的【插件】窗口，位置如下所示：

![](https://ws2.sinaimg.cn/large/006tNc79ly1fj8ticbn8gj30a3039wen.jpg)

然后添加插件：

![](https://ws2.sinaimg.cn/large/006tNc79ly1fj8tiq7amkj30go05wgmm.jpg)

然后安装好Zotfile插件。安装好了，重启Zotero

![](https://ws3.sinaimg.cn/large/006tNc79ly1fj8t2mxs0mj30go0aw401.jpg)

### 插件使用

自动重命名，如「作者名-发表年份-论文名」（不能是 top-level item，否则系统会提示你的，这时可以右键选择「重新抓取元数据」，方法见上)

调出之前创建的搜索【近7天需要阅读的PDF】或者任意一个带PDF文档的目录，=》全选=》右键=》批量更改PDF文件，这样，非常漂亮的PDF文件名就出来了！比如：

> Karpicke_Roediger_2008_The Critical Importance of Retrieval for Learning.pdf

![](https://ws2.sinaimg.cn/large/006tNc79ly1fj8wxk945oj30go09ydhh.jpg)


## zotero-scholar-citations 插件的使用

下载[zotero-scholar-citations](https://github.com/beloglazov/zotero-scholar-citations/tree/master/builds) 插件，安装过程同上。

插件使用：选择文献，点击右键，更新一下引用即可。

![](https://ws2.sinaimg.cn/large/006tNc79ly1fj8wrzj135j30640a7t9f.jpg)

该插件开发者为了避免将你条目自带的【引用次数】字段与【Google学术引用次数】冲突，所以，他将其保存在【其它】那个字段里面去了。怎么显示它？如下图所示：

![](https://ws3.sinaimg.cn/large/006tNc79ly1fj8wshp9zgj30bw0dxq4q.jpg)

勾上它就可以了。我们再重新看一下界面，哇，【Google学术引用次数】真的有了！如下图所示

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8wsru1czj30go02ut91.jpg)

不过需要特别注意的是，Google学术本身为了防止机器人，做了限制，你一次别更新太多文献了，那样，将弹出一个窗口，Google需要你填入验证码，确定你不是机器人，才能继续更新。

## 自定义搜索功能

Zotero提供了一个非常强大的自定义搜索功能。类似于自动归类的文件夹。例如：本周带全文需要阅读的学术论文 PDF

点击：我的文献库，右键，新建搜索。如下图所示：

![](https://ws2.sinaimg.cn/large/006tNc79ly1fj8sk4uqxoj304q03z74f.jpg)

创建条件，如下图所示：

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8skinm40j30go06tt9a.jpg)

诸如此类不等。总之，可以尽情发挥想象力，定制出各类自动化的搜索分类。

## 给文献加标签 & 写笔记

### 加标签

点击「标签」——点击「添加」即可

![](https://ws2.sinaimg.cn/large/006tNc79ly1fj8scgr17uj30k804pgm9.jpg)

在 Zotero 中，我们不推荐将 Tag 作为分类使用，而更多当做【印象】使用！请记住，Tag 始终会随着时间而动荡甚至走向崩溃！所以，更重要的是，你当时当下对该文档的【印象】，而不是【分类】！

### 标记文献的重要性

1.创建一个【重要文献】类似标签

![](https://ws3.sinaimg.cn/large/006tNc79ly1fj8t93cxgfj30ch098dge.jpg)

2.在界面的左下角，找到【重要文献】该标签，然后右键，对该标签指派颜色：

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8t9gpc0gj307b041glv.jpg)

3.比如红色，同时会指派快捷键，如【1】如下图所示：

![](https://ws1.sinaimg.cn/large/006tNc79ly1fj8t9ujtwqj309z04jq39.jpg)

以上操作只需要执行一次。未来就很爽了，看到好文献，直接键盘按【1】就表示喜欢。最多可分配6个数字。比如，1表示非常重要文献，2表示比较重要文献，诸如此类。

怎么判断文献重要性？

> 作者的重要性：比如【H指数】。
文献的引用次数：比如【Google学术引用次数】  
文献的学术社交媒体影响力，比如【altmetric分数】（详见「altmetric分数」）  

<br>

### 写笔记：添加笔记

![](https://ws3.sinaimg.cn/large/006tNc79ly1fj8sqam28ij30k10970ug.jpg)

Zotero现已支持用 Markdown 格式写笔记，强！步骤如下，

1）在插件中心，安装 Markdown here 插件，安装步骤如上，http://t.cn/8kxA5bG

2）重启后，找到条目，然后新建一笔记，如下图所示：

![](https://ws2.sinaimg.cn/large/006tNc79ly1fj8vnbf3vrj30go06haau.jpg)

我们开始用 Markdown 语法写笔记。这是笔记原文。

![](https://ws1.sinaimg.cn/large/006tNc79ly1fj8w92oqcrj30ej0jr77e.jpg)

按下快捷键：【ctrl+alt+m】，你用Markdown写的笔记就生成为漂亮的文档了！下图是生成效果：

![](https://ws2.sinaimg.cn/large/006tNc79ly1fj8wc06kkgj30ch0natcc.jpg)


## CHANGELOG

20170910 王超创建（绝大部分 copy 自老阳日志）

