# 配置 GitBook 简易指南  

本指南适用于开智学堂的课程学员，用 GitBook 输出课程相关笔记和作业。配置 GitBook 之前，你需要：   
 
- [ ] 已注册 GitHub 账号，熟悉 GitHub 的基本操作（比如修订 GitHub 仓库文件内容并同步）。
- [ ] 已进入你所参加课程的 GitHub 仓库。  
	
本指南大纲：
 
- 为什么要用 GitBook？
- GitBook 简单配置教程
- 其它

 
## 为什么要用 GitBook？  

用作品说话，是开智学堂元范儿。学习不只是刷卡片、看视频、读文章，输出你的作品，用文字记录你的经验和感悟，教三个月前的自己学这门技能，「用输出倒逼输入」是更好的学习方法。

GitBook 是呈现你作品的好工具。你可用 Markdown 来编排内容，借助  Git 追踪记录你的改动，稍加配置，就能自动发布到 GitBook 上，形成界面漂亮的电子书。快来动手写一本关于本次课程的小书吧！  

## GitBook 简单配置教程  

以开智学堂「认知写作学」课程为例，为大家演示如何配置自己的 GitBook。  

### 第一步：Fork 课程仓库

进入课程主仓库中，点击右上角的 Fork，选择自己的头像，添加到个人仓库中。这一步的作用，相当于把课程组做好的书目纲要复制到自己的仓库中，你只需填充内容就好。  

![](http://i4.piimg.com/567571/5d128bbb96318d47.png)  
![](http://i4.piimg.com/567571/2f0f33bb36c0d9a9.png)

### 第二步：登陆 GitBook  

注册/登录 [GitBook](https://www.gitbook.com/), 使用 GitHub 账号登录。  

![](http://i4.piimg.com/567571/37767ecb7b4b689c.png)    

### 第三步：创建 GitBook 
1. 添加你的第一本书，点击`Create or import your first book`。    

2. 选择第 `GitHub`，并点击`Link to your GitHub`  

	![](http://i4.piimg.com/567571/1b80b32ae18e32a6.png)  

3. 点击后可能会跳转到上一步添加书籍的页面，重新点击 `Create or import your first book`，选择 `GitHub`。注意，因为课程仓库为 `Private` 属性, 所以 Fork 后的个人仓库也是 `Private`，因此需要点击 `Grant permissions to private repositories` 获取权限。  
	![](http://i4.piimg.com/567571/5fb007e113e530f4.png)    

4. 获取权限之后，在列表中就可以找到之前 Fork 的课程仓库了。      

	![](http://i4.piimg.com/567571/743db2c8b8d8416d.png)  

5. 选好仓库之后，可以自行修改 Title。最后点击下方`Create Book`。  
	![](http://i4.piimg.com/567571/4b9984907b0a3f7f.png)

6. 就这样配置成功啦！你可以点击 `Edit` 来自由编辑内容，点击 `Read` 可以看到图书网页版，点击 `PDF/ePub/Mobi` 则可以下载相应格式到本地。   
	![](http://i4.piimg.com/567571/43b765958b1fff01.png)
	
现在，你可以在 GitHub 网页/客户端更新你的个人仓库， GitBook 会同时更新。若你在 GitBook 网页端更新你的笔记或作业, GitHub 仓库也会同时更新。

### 如何添加新内容？    

如果你在 GitHub 上添加了新的 MarkDown 文档，需要在 `SUMMARY.md` 中添加新加入文档的路径，这样才能建立目录和新内容的链接，GitBook 的书籍目录才会显示新内容。例如，你在 chapter01 新添加 `new.md` 文档，此时 GitBook 的目录中并不能看到这篇文档。按下图修改 `SUMMARY.md` 之后，就可以了。`SUMMARY.md` 是整本书的目录，增删书籍内容时，不要忘记修改这个文档。    
 
![22](https://cloud.GitHubusercontent.com/assets/14840170/13889970/2f2fff48-ed84-11e5-9d11-9a0696e3395c.png)


## 给 GitBook 添加评论功能  

如果想要获取他人对自己书籍的反馈，那么你可以选择添加评论功能。有两种实现方法：  

### 1. Disqus  

Disqus 较为稳定且美观，但必须科学上网才能使用。使用方法：  

1. 首先在 [disqus.com](http://disqus.com/) 中注册一个账号，登入之后在[此页面](https://disqus.com/profile/signup/?next=/admin/create/)注册一个Disqus页面，记住 `.disqus.com` 之前空白处填写的用户名（shortName）。  
2. 修改你 GitHub 仓库中的 book.json 文件。你只需要把下面的 `your_short_name` 替换成之前注册 Disqus 页面时 `.disqus.com` 前的用户名。

	```json
	{
    "plugins": ["disqus"],
    "pluginsConfig": {
        "disqus": {
            "shortName": "your_short_name"
        }
    }
	```  
	
	配置完成后，回到你的 GitBook，每个内容页下方就会出现 Disqus 评论区。  
	
### 2.多说 
   
多说的好处是速度较快，但没有 Disqus 美观稳定。  

1. 登陆[多说 - 社会化评论系统](http://duoshuo.com/)，点击首页的 “我要安装”，创建一个站点。  
2. 修改仓库文件 book.json 

	```json
	{
		"plugins": [
      "duoshuo"
	  ],
	  "pluginsConfig": {
      "duoshuo": {
          "short_name": "用户名",
          "theme": "default"
       }
	  }
	}
	```  

## 更多内容  

以上只是简单的配置指南，如果你遇到更多问题，或者想进一步探索 Gitbook，请参考 [GitBook 官方指南](https://help.gitbook.com/)。  

期待见到你的第一本 GitBook！



## CHANGLOG  

- 160815 闪闪修订措辞
- 160803 李长宸创建


