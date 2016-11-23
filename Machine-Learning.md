笔记

# 目前有几大主流框架：
   符号计算构架：CNTK，MXNET，TensorFlow，Theano，
   非符号（命令式）神经网络构架：torch，caffe 

## 优缺点
　　### 非符号构架优点：
      像 torch，caffe 这样的非符号（命令式）神经网络构架的计算部分的设计非常相似。
　　根据可表达性，设计良好的命令构架也能揭露类图接口（例如 torch/nngraph）。
　　### 非符号架构缺点：
　　命令构架主要的缺点实际上在于人工优化。例如，就地操作必须要人工实现。
　　大多命令构架设计得不够好，比不上符号构架的可表达性。
　　### 符号构架优点：
　　符号构架可能可以从依赖图中自动推导优化。
　　一个符号构架可以利用更多内存复用机会，这点 MXNET 做得很好。
　　符号构架能自动计算最佳进度表。详情请参照 TensorFlow 白皮书：http://download.tensorflow.org/paper/whitepaper2015.pdf
　　### 符号构架缺点：
　　现存可用开源符号构架的表现仍逊色于命令构架。


# 基础语言和工程计算包：
Matlab, scilab，R (https://cran.r-project.org/mirrors.html)