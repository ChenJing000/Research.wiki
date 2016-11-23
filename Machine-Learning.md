笔记

# 目前几大主流框架：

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

## Matlab：

   多年前用过其矩阵运算的部分，安装包8G，正在下载最近的版本，收费

## scilab：

尚未接触过，与MATLAB类似，为开源软件，SCILAB也是一种科学工程计算软件，其数据类型丰富，可以很方便地实现各种矩阵运算与图形显示，能应用于科学计算、数学建模、信号处理、决策优化、线性/非线性控制等各个方面。

## R语言：

适合统计运算，几十兆安装包，免费使用 https://cran.r-project.org/mirrors.html

     MXNet例子代码包中有使用，待深入理解。

## 截止目前已完成工作：

1. 了解了一个LBP算法：http://www.cnblogs.com/yingying0907/archive/2012/11/18/2773920.html

调研并试验了一个iOS的人脸识别引擎：https://github.com/fuzheng0301/FaceRecognition

2. 还有如：中科院山世光老师开源的Seetaface人脸识别引擎

3. 了解到前端识别可选较多，如果要进行匹配，通常的做法都是将获得的特征向量扔进cnn中，后端的学习需要更多样本。有一些可用的数据库据说可用，待试验。https://github.com/betars/Face-Resources

## 下一步方向：

1. 顺着MXNet方向下去（有图像聚类分析），先要掌握R语言，做一点实验脚本

2. 顺着CNTK方向下去（有图像聚类分析）：https://github.com/Microsoft/CNTK/tree/master/Examples

3. 风控后台，如果考虑自己做，朋友建议研究GBDT(Gradient Boosting Decision Tree) 方向
