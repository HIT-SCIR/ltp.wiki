一般来讲，基于统计机器学习方法构建的自然语言处理工具通常包括两部分，即：算法逻辑以及模型。模型从数据中学习而得，通常保存在文件中以持久化；而算法逻辑则与程序对应。

ltp提供一整套算法逻辑以及模型，其中的模型包括：

| 模型名 | 说明 |
| ----- | ---- |
| cws.model | 分词模型，单文件 |
| pos.model | 词性标注模型，单文件 |
| ner.model | 命名实体识别模型，单文件 |
| parser.model | 依存句法分析模型，单文件 |
| srl_data/ | 语义角色标注模型，多文件 |

ltp_test是一个整合ltp中各模块的命令行工具。他完成加载模型，依照指定方法执行分析的功能。编译后运行，

```
[yjliu@gpu01 ltp]$ ./bin/ltp_test 
ltp_test in LTP 3.3.0 - (C) 2012-2015 HIT-SCIR
The console application for Language Technology Platform.

usage: ./ltp_test <options>

options:
  --threads arg           The number of threads [default=1].
  --last-stage arg        The last stage of analysis. This option can be used 
                          when the user onlywants to perform early stage 
                          analysis, like only segment without postagging.value 
                          includes:
                          - ws: Chinese word segmentation
                          - pos: Part of speech tagging
                          - ne: Named entity recognization
                          - dp: Dependency parsing
                          - srl: Semantic role labeling (equals to all)
                          - all: The whole pipeline [default]
  --input arg             The path to the input file.
  --segmentor-model arg   The path to the segment model 
                          [default=ltp_data/cws.model].
  --segmentor-lexicon arg The path to the external lexicon in segmentor 
                          [optional].
  --postagger-model arg   The path to the postag model 
                          [default=ltp_data/pos.model].
  --postagger-lexicon arg The path to the external lexicon in postagger 
                          [optional].
  --ner-model arg         The path to the NER model [default=ltp_data/ner.model
                          ].
  --parser-model arg      The path to the parser model 
                          [default=ltp_data/parser.model].
  --srl-data arg          The path to the SRL model directory 
                          [default=ltp_data/srl_data/].
  --debug-level arg       The debug level.
  -h [ --help ]           Show help information
```

ltp_test通过命令行参数指定分析任务与模型路径。其中，

* `segmentor-model`：指定分词模型
* `segmentor-lexicon`：指定分词词典路径
* `postagger-model`：指定词性标注模型
* `postagger-lexicon`：指定词性标注词典路径
* `parser-model`：指定依存句法分析模型
* `ner-model`：指定命名实体识别模型
* `srl-data`：指定语言角色标注模型
* `threads`：指定线程数
* `input`：指定输入文件，如果输入文件未指定或打开失败，将使用标准输入。
* `last-stage`：指定分析的最终步骤。这一参数将在**Pipeline与last-stage**中详细说明。

分析结果以xml格式显示在stdout中。关于xml如何表示分析结果，请参考**使用ltp_server**结果一节。

#### Pipeline与last-stage参数

分词、词性标注、句法分析一系列任务之间存在依赖关系。举例来讲，对于词性标注，必须在分词结果之上进行才有意。LTP中提供的5种分析之间的依赖关系如下所示：

| 任务        | 标记 | 依赖   |
| ----------- | ---- | ----- |
| 分词        | ws   | 无     |
| 词性标注     | pos  | ws    |
| 依存句法分析 | dp   | pos    |
| 命名实体识别 | ne   | pos    |
| 语义角色标注 | srl  | dp, ne |

默认情况下，LTP将进行至语义角色标注的分析。但是，对于一部分用户，某些分析并不必要。举例来讲，如果用户只需进行词性标注，则ltp_test的pipeline分析只需进行到pos，`last-stage`用来指明分析的最后状态。同时，如果`last-stage`指定为pos，句法分析、命名实体识别和语义角色标注的模型将不被加载。

## Window动态链接库

在Window下首次运行LTP会提示找不到动态链接库，这时请将编译产生的lib/*.dll拷贝到bin/Release/下，即可正常运行。

## 编码以及显示

自3.0.0及以后版本，LTP的所有模型文件均使用UTF8编码训练，故请确保待分析文本的编码为UTF8格式。

由于Windows终端采用gbk编码显示，运行ltp_test后会在终端输出乱码。您可以将标准输出重定向到文件，以UTF8方式查看文件，就可以解决乱码的问题。
