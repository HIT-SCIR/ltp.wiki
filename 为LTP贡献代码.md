## 编程风格

## 测试

### 静态检查

现阶段，LTP开发者使用cppcheck进行静态检查。
```
cppcheck --enable=all -f src/ >& cppcheck.report
```
请尽可能解决cppcheck.report中提到的performance相关的问题。

### 动态检查

现阶段，LTP开发者使用valgrind进行内存检查。

在编译并部署ltp_data之后，请运行

```
valgrind --tool=memcheck --leak-check=full ./bin/ltp_test conf/ltp.cnf srl test_data/test_utf8.txt >& valgrind.report
```

获得valgrind测试结果。

由于分词、词性标注、命名实体识别以及依存句法分析模块使用了单件模式抽取特征，测试报告中会提示这部分的内存definitely lost，可以忽略。

### Server异常返回测试

在编译并部署ltp_data之后，请运行，可以测试ltp_server是否正常工作，以及返回值是否正常。

[这个脚本](https://gist.github.com/Oneplus/673a9a61435b69401850)会向ltp_server发起不同类型（正确请求、编码错误等）。

在ltp_server运行的条件下，运行
```
python request_ltp.py
```