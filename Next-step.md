
# 思考：

  技术除了为业务发展正常开展提供稳定可靠的支持，在有时间的情况下未来可专注于但不限于以下方向：

## 1.后台的用户画像和风险数据分析

  借助成熟的机器学习算法结合自己的业务特点，看能否有可以较快使用或在较短时间内能定制化成功的软件模块。
     
  方法一是直接使用他方提供的服务，通过API访问，存在问题一是数据安全问题；二是对方提供服务是否稳定，如果出现故障我们无法干预和调整；三是定制化的范围不大；

  方法二是使用诸如MXNet、CNTK之类的开源代码自行部署和调整，都在可控范围；

## 2.前端和移动端的用户体验改进

  移动端可以加入一些带识别功能的算法，减少用户的输入过程，另外也可以学习支付宝类的面部识别对安全有一定辅助作用，纯识别代码可以放在前端，匹配算法需要后台加入机器学习模块

  也有一些商用的后台可以直接付费使用,如：

  Face++:  http://www.faceplusplus.com.cn/api-overview/

  Sky biometry: https://skybiometry.com/demo/face-grouping/

  优点是方便使用，存在风险同上。

  OpenCV是开源的计算机视觉库，知乎上推荐可以试验，看了一些应该主要侧重在边缘、轮廓检测。

## 3.机器学习的使用场景，各种场景适用算法；

## 4.实践使用语言

## 5.实用工具集的使用

----------------------------
下面是调研技术细节和进展

##  目前机器学习主流框架：

符号计算构架：CNTK，MXNET，TensorFlow，Theano，

非符号（命令式）神经网络构架：torch，caffe 

###  优缺点

#### 非符号构架优点：

像 torch，caffe 这样的非符号（命令式）神经网络构架的计算部分的设计非常相似。

根据可表达性，设计良好的命令构架也能揭露类图接口（例如 torch/nngraph）。

#### 非符号构架缺点：

命令构架主要的缺点实际上在于人工优化。例如，就地操作必须要人工实现。

大多命令构架设计得不够好，比不上符号构架的可表达性。

#### 符号构架优点：

符号构架可能可以从依赖图中自动推导优化。

一个符号构架可以利用更多内存复用机会，这点 MXNET 做得很好。

符号构架能自动计算最佳进度表。详情请参照 TensorFlow 白皮书：http://download.tensorflow.org/paper/whitepaper2015.pdf

#### 符号构架缺点：

现存可用开源符号构架的表现仍逊色于命令构架。


## 基础语言和工程计算包：

### Matlab：

多年前用过其矩阵运算的部分，安装包8G，正在下载最近的版本，收费需破解

### scilab：

尚未接触过，与MATLAB类似，为开源软件，SCILAB也是一种科学工程计算软件，其数据类型丰富，可以很方便地实现各种矩阵运算与图形显示，能应用于科学计算、数学建模、信号处理、决策优化、线性/非线性控制等各个方面。

### R语言：

适合统计运算，几十兆安装包，免费使用 https://cran.r-project.org/mirrors.html

MXNet支持，例子代码包中有使用，待深入理解。

## 截止目前已完成工作：

1.LBP算法原理：http://www.cnblogs.com/yingying0907/archive/2012/11/18/2773920.html

LBP算法的Matlab代码：http://blog.csdn.net/kuaitoukid/article/details/8643253

安装并试验了一个iOS的人脸识别引擎：https://github.com/fuzheng0301/FaceRecognition

另外还有如下引擎可以试验：

中科院山世光老师开源的Seetaface人脸识别引擎

使用webface人脸数据集以及DeepID网络，通过Caffe训练出模型参数，得到LFW二分类的人脸识别: https://github.com/hqli/face_recognition 

2.了解到移动端识别引擎可选较多，获取不是问题，接下来要进行下一步匹配，通常的做法都是将获得的特征向量扔进cnn中，因此学习需要更多样本。有一些可用的数据库据说可用，待试验。https://github.com/betars/Face-Resources

## 下一步方向：

1. 顺着MXNet方向下去（有图像聚类分析），先要掌握R语言，做一点实验脚本

2. 顺着CNTK方向下去（有图像聚类分析）：https://github.com/Microsoft/CNTK/tree/master/Examples

3. 风控后台，如果考虑自己做，朋友建议研究GBDT(Gradient Boosting Decision Tree) 方向