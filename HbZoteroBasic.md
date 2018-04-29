# HbZoteroBasic

Zotero 是安人集团常用的文献管理软件，可以方便地收集、组织、引用和共享文献。

## 一、注册Zotero新账号并下载

1.登陆 [Zotero](https://www.zotero.org/user/register/)，注册自己的Zotero 账号。

![](https://ws3.sinaimg.cn/large/006tNc79ly1fj8qw3xjvdj30dp05yq3a.jpg)

2.下载 [Zotero 单机版](https://www.zotero.org/download/)，也就是 Zotero Standalone. Mac、Windows 系统通用。

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8r2oyaahj30bl0avdg3.jpg)

下载之后按照默认提示一路安装。


## 二、配置Zotero

1.打开Zotero，找到[首选项]或偏好：

![](https://ws1.sinaimg.cn/large/006tNc79ly1fj8r3x50d5j305t071jrs.jpg)

在同步一栏输入前面注册的账号，这样，文献库可以同步到[Zotero]官网，请**「科学」**用网：

![](https://ws1.sinaimg.cn/large/006tNc79ly1fj8r4ta7g1j30gn0du0u4.jpg)

2.创建一个用来保存文献库的根目录，假设是：/users/ouyang/dev/zotero 

![](https://ws1.sinaimg.cn/large/006tNc79ly1fj8r9p6nfcj30gg0fd75u.jpg)

3.将默认输出格式，更改为APA第六版：

![](https://ws1.sinaimg.cn/large/006tNc79ly1fj8rc8bp7ej30gi0dkjsy.jpg)

4.如果是之前已安装，可以点击「帮助」—— 「检查更新」，更新到最新版本。


## 三、导入第一篇文献

好了，准备工作做完了。现在，让我们导入第一篇文献。Zotero支持以下六种导入方法：

>互联网自动识别：Web Translators (URL bar icon)  
手动输入：Manual Input or Edit From a bibliographic  
文件导入：format (RIS, BibTeX, MARC, etc.)  
通过标示符增加：Add by identiﬁer (DOI, ISBN, PMID)  
通过PDF元数据识别：Add PDF then Retrieve Metadata  
从网页识别：Get any Webpage with basic data  

### 导入豆瓣、维基百科、Google 学术
先让我们找找成就感，从最容易的开始。通过 Web Translators，互联网自动识别。

打开豆瓣网站，随便找一本书，让我们以前一篇文章[心智十二宫]中的[我生活的种种模式]为例，它的豆瓣网页是：

[我生活的种种模式 (豆瓣)](https://book.douban.com/subject/1065156/)

请特别注意，你的Chrome浏览器上会多出一个图书的标识！点击它，保存即可。

![](https://ws1.sinaimg.cn/large/006tNc79ly1fj8ri82sinj30go0cxgn3.jpg)

打开[Zotero]软件，我们会发现，**之前鼠标定位的子类**下面，会多出一个条目，如下图所示：

![](https://ws1.sinaimg.cn/large/006tNc79ly1fj8rivg15oj30go070mxw.jpg)

更有趣的是，[我生活的种种模式]这本书的豆瓣网址直接保存下来了，下次直接点击即可。这就是[Zotero]极其强大的 Web Translators 功能，它可以根据世界上主要的信息资讯网站，生成相应的图标，比如，豆瓣的图书就是图书的小符号，维基百科则是维基类的小图标。


同理，导入维基百科，知道学科中的牛人：

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8royy5qkj30go07mdgp.jpg)


导入 Google 学术，我们发现，这次浏览器的图标变成一个文件夹！这就意味着，有多篇文献识别出来，需要保存。

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8rpwoy8vj30go083wfr.jpg)

点击文件夹图标，然后弹出对话窗口，我们挑选一篇引用率排第一、带PDF文档的保存下来：

![](https://ws3.sinaimg.cn/large/006tNc79ly1fj8rqdpcwbj30dv09hjss.jpg)

打开 Zotero 软件，我们怒了！作为一个开源软件，它为什么能这么贴心！Google学术里面带PDF文档，刚才弹出窗口提示有PDF字眼的，它连关联PDF也关联起来了！如下图所示：

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8rrqu2zdj30go06naat.jpg)

### 导入 Endnote 数据库

好的，我们有大量的文献是使用其它文献管理软件管理的，怎么导入？以最流行、最常用的[Endnote]为例。选择File=>Export，如下图所示，记得一定要将导出风格选为：Endnote Export：

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8rybw9gfj30go0co40f.jpg)

然后，导出的文本文件，直接导入到[Zotero]中即可，更复杂的导入方法，可以参考各类教程。

### 导入PDF文档
有不少之前下载好的PDF文献，尤其是一些本来是从学术数据库下载的文献，它们支持PDF元数据功能，这样就非常省事，可以直接拖到[Zotero]中来，然后会自动将其文献信息识别出来。

如下图所示，我们将一个 PDF 文档拖到自己的项目文件夹中来，然后选择右键：[抓取 PDF 的元数据] （元数据已被抓取的 PDF 文档无此选项哦）

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8s58o7kyj30fz0d0q4o.jpg)

就自动根据PDF元数据生成相关文献信息了：

![](https://ws4.sinaimg.cn/large/006tNc79ly1fj8s6kvbu9j30f906dq3d.jpg)

## 四、初步文献检索

选中希望检索的群组名称，或者文件夹后，可以直接在 zotero 右上角的检索框进行检索。如图。

![](https://ws1.sinaimg.cn/large/006tNc79ly1fqr9b18sbmj30ux07stbd.jpg)

## 五、以 APA 格式创建引文目录

选择希望创建引文目录的文献，右键，选择 [由所选题目创建引文目录]。

![](https://ws1.sinaimg.cn/large/006tNc79ly1fqr9r90w7rj30lu0a9whq.jpg)

然后选择「APA 6th」的引文样式和「引文目录」的输入方式，选择复制到剪贴板。

![](https://ws4.sinaimg.cn/large/006tNc79ly1fqr9u31uu9j30da0m30v9.jpg)

然后打开文档，就可以把 APA 6th 格式的参考文献一键粘贴啦。

![](https://ws3.sinaimg.cn/large/006tNc79ly1fqs5um1gkdj30ex06atcp.jpg)

## CHANGELOG
- 20170428 补充第四五部分

- 20170910 王超创建（绝大部分 copy 自老阳日志）



