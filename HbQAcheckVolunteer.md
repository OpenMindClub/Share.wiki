# 答疑文字整理志愿者工作手册

~ 认知写作学三期采用语音+录屏答疑，志愿者对录音速记稿件进行整理工作。本手册帮助志愿者更好地进行答疑整理工作。

## 时间节点

- 周六 阳老师答疑
- 周日 18:00 前 @余姗 将速记稿件发布在学员仓库 wiki 中并告知志愿者着手整理
- 周二 24:00 前交付 @余姗 整理合并之后的终稿

## 协作方式

- 平台：GitHub  
- 协作地址：学员仓库 wiki * [Home · OpenMindClub/Writer003 Wiki](https://github.com/OpenMindClub/Writer003/wiki)
- 协作流程
  - @余姗 新建 wiki 页面发布速记稿件并告知志愿者分工协作方式
  - 志愿者内部分工（分为作业点评和答疑整理两个部分）后在相应的 wiki 针对各自负责部分着手整理，将内容分为不同组块
  - 结合二期已有内容增补，将涉及已有组块的内容迁移更新到相应文档当中
	    - 学习习惯建议更新在此处 * [SuggestionLearningStyle · OpenMindClub/Writer003 Wiki](https://github.com/OpenMindClub/Writer003/wiki/SuggestionLearningStyle)
	    - 写作建议组块更新在此处 * [SuggestionWriting · OpenMindClub/Writer003 Wiki](https://github.com/OpenMindClub/Writer003/wiki/SuggestionWriting)
	    - 根据内容多少以及完整度划分出独立的小组块
		    - 如写作清单编制建议 * [HbWritingStyleChecklist · OpenMindClub/Writer003 Wiki](https://github.com/OpenMindClub/Writer003/wiki/HbWritingStyleChecklist)

 - 将未能按照主题迁移的部分保留到原文档，并附上已经迁移出去的内容的相应链接
	  - 如二期认知写作学1w 答疑整理 [Writer002 1wQA · shanzibnu/worknote Wiki](https://github.com/shanzibnu/worknote/wiki/Writer002-1wQA)
	  - 如二期认知写作学2w 答疑整理 [Writer002 2wQA · shanzibnu/worknote Wiki](https://github.com/shanzibnu/worknote/wiki/Writer002-2wQA)
   
- 协作规约
  - 文档命名：最终交付文档命名为 XwQA，各自建立的页面命名为 XwQAPart1/2/3
  - 修订记录修订记录增补在单个 wiki page 底部，中 CHANGLOG 部分，便于了解彼此改动点
比如 ![](http://i2.piimg.com/567571/5c483f8fc4624496.png)  
	- commit 时注明修订之处，哪怕很简要，回溯时也能知道各版本修订了什么，以便回退或版本比对，如![](http://i2.piimg.com/567571/182f34fc0e795a92.png)

## 整理要求

- 内容修订工作：
   - 准确理解内容
      - 遵循阳老师原意为第一原则，在此基础上，根据理解语句意义梳理顺畅
      - 答疑部分注意结合学员提问以及答疑后已有理解，关注相关 Issue 的更新情况
	- 划分组块
	  - 划分为4-7个大组块，如在答疑部分可以分为课程内容理解、写作建议、学习习惯建议三个大组块，重新对问题解答过程进行排序，大组块下按照具体建议分为小组快，每一个小组快重点讲解清楚一个技巧或者知识点.如* [1w线上答疑修订版本对比](https://github.com/OpenMindClub/Writer003/wiki/1wOnlineQA/_compare/1506d6704a397d0246ce988d486b6b37ede99351...d258ac67cd6d00727e706bf88ca4bfc47f42bf70
	  - 组块之间关系清晰且便于记忆
	- 优化语言表达
	  - 口头用语删去
	  - 根据写作清单精简表达 [写作清单整理 - 作业部落 Cmd Markdown 编辑阅读器](https://www.zybuluo.com/caos/note/146926)
	    - 无信息含量句子删去
       - 同义句式需合并精简
	    - 多用主动语态动词
	    - 一个段落表达一个意思，每段控制在 200~300 之间
  - 用[写匠](http://aiwriter.cn/)对文章进行优化
  - 酌情增加文采
	    - 巧用修辞
	    - 多用具体的情景描述
  - 优化内容实践案例参考：* [1w 作业点评整理内容优化前后两版本对比](https://github.com/OpenMindClub/Writer003/wiki/1wArticleReview/_compare/3ce3b2344895036e1cbfc3c4fea5da81e2425c85...4141577955a09e27bd5ad4119674e7d39b0bb37e)
- 内容检查工作
	- 针对速记稿中错别字进行修订
	- 部分内容（书籍、论文等）增加出处，如* [1w 线上答疑修订前后版本对比](https://github.com/OpenMindClub/Writer003/wiki/1wOnlineQA/_compare/1506d6704a397d0246ce988d486b6b37ede99351...d258ac67cd6d00727e706bf88ca4bfc47f42bf70)
	- 想象自己的老师，把内容讲给自己听，是否能听懂
- 建议格式：
 主题为上，不拘泥于答题顺序及解答。 最终目的是为了进行知识沉淀
 
	```
	# Xw QA（此处为标题）
	
	## 主题 1（此处为组块一，大主题下有细分子主题，则依次使用 二、三 级 标题）
	
	Q：简要概括提问者问题？并附上 issue 链接。
	
		> 引用中可添加提问者的补充内容
	
		A：阳老回应（可增补部分内容出处或其它相关内容）
	
	### 主题 2
	
	Q：
	A：
	
	### 主题 3
	
	                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           Q：
	A：
	
	```

- 最佳案例参考


	> # 2w QA 整理
	
	> ## 课程内容
	
	> Q：[最小模型、最小行动、最小故事之间的关系](https://github.com/OpenMindClub/Writer002/issues/76)
	
	> > 最小行动中卡片的拼接要遵守三个原则：空间大于时间、立体大于扁平、时间大于行动者。其中空间、时间、行动者皆为星星理论的要素，那么该怎么理解最小行动与最小故事的关系？
	
	> A：关于三者之间的关系。这个理论源头受益于大师的大师，马奇，他和西蒙是好哥们儿，他俩在马奇30岁上写了一本书叫《组织》，这本书有中文版。马奇是一位非常低调的智者，他认为人类寻找智慧有三种路径，第一种路径叫笛卡尔信徒，第二种是讲故事的人，第三类是适应者。受益于马奇，我把人类理解问题和求解的过程拆分成三种——最小模型、最小行动、最小故事，是一个这样的源头。（即阳老师的解答）

# ChangeLog

- 160726 余姗修订内容整理要求
- 160725 余姗修订
- 160406 @小靛 创建 

