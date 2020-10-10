# Keras-Tokenizer
> 将了解：
* 构造参数
* 类方法
  * 文本
  * 序列
* 属性
* 更多可参考：[Keras中文文档](https://keras-cn.readthedocs.io/en/latest/)
## 构造参数

Tokenizer是一个用于向量化文本，或将文本转换为序列的类。（即单词在字典中的下标构成的列表，从1算起）

***

`keras.preprocessing.text.Tokenizer(num_words,
                                   filters,
                                   lower,
                                   split,
                                  char_level,oov_token)`

***
* num_words：None或整数，处理最大单词数量。若被设置为整数，则分词器将被限制为待处理数据集中最常见的num_words个单词
* filters：需要滤除的字符的列表或连接形成的字符串，例如标点符号。默认值为 ‘!"#$%&()*+,-./:;<=>?@[]^_`{|}~\t\n’，包含标点符号，制表符和换行符等
* lower：布尔值，是否将序列设为小写形式
* split：字符串，单词的分隔符，如空格
* char_level：如果为True，每个字符将被视为一个标记
* oov_token：如果遇到字典中不存在的单词，用oov_token赋的值填充
## 类方法
* fit_on_texts(texts)：学习出文本的字典
  * texts：要用以训练的文本序列
* texts_to_sequences(texts)：将文本序列转化为经过填充以后的一个长度相同的新数字序列
  * texts：待转为序列的文本列表
  * 返回值：序列的列表，列表中每个序列对应于一段输入文本
* pad_sequences(sequences,padding)：将数字序列进行填充

## 属性
* word_index：获得词索引