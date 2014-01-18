除C++的编程接口，LTP还提供针对自然语言处理任务，基于云端的编程接口。用户可以通过使用LTP Web Service Client调用云端服务。

* 免安装：用户只需要下载LTP Web Service客户端源代码，编译执行后即可获得分析结果，无需调用静态库或下载模型文件。
* 省硬件：LTP Web Service Client几乎可以运行于任何硬件配置的计算机上，用户不需要购买高性能的机器，即可快捷的获得分析结果。
* 跨平台跨语言：LTP Web Service客户端几乎可以运行于任何操作系统之上，无论是Windows、Linux各个发行版或者Mac OS。
* 跨编程语言：时至今日，LTP Web Service Client已经提供了包括C++，Java，C#在内的编程接口，其他语言的编程接口也在开发之中。

在运算资源有限，编程语言受限的情况下，Web Service无疑是用户使用LTP更好的选择。

## 获得Web Service Client

你可以从以下链接获得最新的LTP项目源码。

* github项目托管：[https://github.com/HIT-SCIR/ltp-service](https://github.com/HIT-SCIR/ltp-service])

## 利用Web Service Client获得分析结果

### 原理

在ltp web service中，client与server之间采用http协议通信。client以post方式提交的数据到server，server将数据以xml的方式返回给client。

client在提交数据时，首先需要在http请求头部中添加用户名密码以做验证。

client提交的post请求主要有以下几个字段。

| 字段名 | 含义 |
|-------|------|
| s | 输入字符串，在xml选项x为n的时候，代表输入句子；为y时代表输入xml |
| x | 用以指明是否使用xml |
| c | 用以指明输入编码方式 |
| t | 用以指明分析目标，t可以为分词（ws）,词性标注（pos），命名实体识别（ner），依存句法分析（dp），语义角色标注（srl）或者全部任务（all） |

### Python例子

下面这个python版client的例子将介绍如何利用client获得分析结果。

#### 示例程序

	# -*- coding:utf8 -*-
	import ltpservice
	from account import username, password
	
	client = ltpservice.LTPService("%s:%s" % (username, password))
	result = client.analysis("我爱北京天安门。天安门上太阳伞。", ltpservice.LTPOption.WS)
	
	pid = 0
	for sid in xrange(result.count_sentence(pid)):
	    print "|".join([word.encode("utf8") for word in result.get_words(pid, sid)])

首先，第2行import ltpservice这个package，然后第5行实例化一个新的Service Client对象，用户名和密码被保存在这个对象中。然后第6行client发起一个请求，并指明分析目标位分词。请求结果返回并保存在一个LTML对象result中。9到10行解析这个结果。

## 理解Web Service Client结果

LTP 数据表示标准称为LTML。下图是LTML的一个简单例子：

	<?xml version="1.0" encoding=" gbk " ?>
	<xml4nlp>
	    <note sent="y" word="y" pos="y" ne="y" parser="y" wsd="y" srl="y" />
	    <doc>
	        <para id="0">
	            <sent id="0" cont="我们都是中国人">
	                <word id="0" cont="我们" wsd="Aa02" wsdexp="我_我们" pos="r" ne="O" parent="2" relate="SBV" />
	                <word id="1" cont="都" wsd="Ka07" wsdexp="都_只_不止_甚至" pos="d" ne="O" parent="2" relate="ADV" />
	                <word id="2" cont="是" wsd="Ja01" wsdexp="是_当做_比作" pos="v" ne="O" parent="-1" relate="HED">
	                    <arg id="0" type="A0" beg="0" end="0" />
	                    <arg id="1" type="AM-ADV" beg="1" end="1" />
	                </word>
	                <word id="3" cont="中国" wsd="Di02" wsdexp="国家_行政区划" pos="ns" ne="S-Ns" parent="4" relate="ATT" />
	                <word id="4" cont="人" wsd="Aa01" wsdexp="人_人民_众人" pos="n" ne="O" parent="2" relate="VOB" />
	            </sent>
	        </para>
	    </doc>
	</xml4nlp>

LTML 标准要求如下：结点标签分别为 xml4nlp, note, doc, para, sent, word, arg 共七种结点标签：

1. xml4nlp 为根结点，无任何属性值；
2. note 为标记结点，具有的属性分别为：sent, word, pos, ne, parser, wsd, srl；分别代表分句，分词，词性标注，命名实体识别，依存句法分析，词义消歧，语义角色标注；值为”n”，表明未做，值为”y”则表示完成，如pos=”y”，表示已经完成了词性标注；
3. doc 为篇章结点，以段落为单位包含文本内容；无任何属性值；
4. para 为段落结点，需含id 属性，其值从0 开始；
5. sent 为句子结点，需含属性为id，cont；id 为段落中句子序号，其值从0 开始；cont 为句子内容；
6. word 为分词结点，需含属性为id, cont；id 为句子中的词的序号，其值从0 开始，cont为分词内容；可选属性为 pos, ne, wsd, wsdexp, parent, relate；pos 的内容为词性标注内容；ne 为命名实体内容；wsd 与wsdexp 成对出现，wsd 为词义消歧内容，wsdexp 为相应的解释说明；parent 与relate 成对出现，parent 为依存句法分析的父亲结点id 号，relate 为相对应的关系；
7. arg 为语义角色信息结点，任何一个谓词都会带有若干个该结点；其属性为id, type, beg，end；id 为序号，从0 开始；type 代表角色名称；beg 为开始的词序号，end 为结束的序号；

各结点及属性的逻辑关系说明如下：

1. 各结点层次关系可以从图中清楚获得，凡带有id 属性的结点是可以包含多个；
2. 如果sent=”n”即未完成分句，则不应包含sent 及其下结点；
3. 如果sent=”y” word=”n”即完成分句，未完成分词，则不应包含word 及其下结点；
4. 其它情况均是在sent=”y” word=”y”的情况下：
	1. 如果 pos=”y”则分词结点中必须包含pos 属性；
	2. 如果 ne=”y”则分词结点中必须包含ne 属性；
	3. 如果 parser=”y”则分词结点中必须包含parent 及relate 属性；
	4. 如果 wsd=”y”则分词结点中必须包含wsd 及wsdexp 属性；
	5. 如果 srl=”y”则凡是谓词(predicate)的分词会包含若干个arg 结点；

关于web service client更多的信息请参考[https://github.com/HIT-SCIR/ltp-service](https://github.com/HIT-SCIR/ltp-service)
