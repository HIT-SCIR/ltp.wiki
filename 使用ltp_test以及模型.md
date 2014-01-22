一般来讲，基于统计机器学习方法构建的自然语言处理工具通常包括两部分，即：算法逻辑以及模型。模型从数据中学习而得，通常保存在文件中以持久化；而算法逻辑则与程序对应。

ltp提供一整套算法逻辑以及模型，其中的模型包括：

| 模型名 | 说明 |
| ----- | ---- |
| cws.model | 分词模型，单文件 |
| pos.model | 词性标注模型，单文件 |
| ner.model | 命名实体识别模型，单文件 |
| parser.model | 依存句法分析模型，单文件 |
| srl_data/ | 语义角色标注模型，多文件 |

ltp_test是一个整合ltp中各模块的命令行工具。他完成加载模型，依照指定方法执行分析的功能。ltp_test加载的模型通过配置文件指定。配置文件的样例如下：

	segmentor-model = ltp_data/cws.model
	postagger-model = ltp_data/pos.model
	parser-model = ltp_data/parser.model
	ner-model = ltp_data/ner.model
	srl-data = ltp_data/srl_data

其中，

* segmentor-model项指定分词模型
* postagger-model项指定词性标注模型
* parser-model项指定依存句法分析模型
* ner-model项指定命名实体识别模型
* srl-data项指定语言角色标注模型

ltp_test的使用方法如下：

	./bin/ltp_test [配置文件] [分析目标] [待分析文件]

分析结果以xml格式显示在stdout中。关于xml如何表示分析结果，请参考理解Web Service Client结果一节。

## Window动态链接库

在Window下首次运行LTP会提示找不到动态链接库，这时请将编译产生的lib/*.dll拷贝到bin/Release/下，即可正常运行。

## 编码以及显示

自3.0.0及以后版本，LTP的所有模型文件均使用UTF8编码训练，故请确保待分析文本的编码为UTF8格式。

由于Windows终端采用gbk编码显示，运行ltp_test后会在终端输出乱码。您可以将标准输出重定向到文件，以UTF8方式查看文件，就可以解决乱码的问题。
