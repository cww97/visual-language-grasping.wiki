# 关于model



原本的模型是一个FCN结构，全是卷积层，input和output全是图片，输出的是一个feature map

这样一共全是卷积操作的网络，无法直接把提取的文本的特征加进去

## planA

原算法在FCN输出一个feature map, 最终输出的是一个坐标和方向 $(x, y, \alpha)$，这个过程和dectection很像(output x, y, height, width四哥数字)。

那么一个比较粗暴的做法是，放弃FCN的结构，在多层卷积层之后直接全连接输出三个数字，在多层全连接中加入一次或者多次文本的feature(输出action后还可以用attention重新赋权重)。

ps: seq2seq 的 baseline 中的做法是，讲encoder最后一层的隐藏层 $h_t, c_t$ 全连接进encoder输出action，再用encoder输出的文本的feature对action attention reweight

## planB

保留一个feature map的output 结构(最后预测三个数字，连续的数字空间更大)，那么可以在前面加入文本feature。

FCN的 输入 改为 加了多个高亮区域的 feature map，输出为每个像素点的 score。在 FCN 前可以加全连接运算attention运算加入文本feature。

## PlanC

上述两种方案都改变了整体FCN的结构，如果强行保留FCN的结构的化

- 把文本feature 用一次全连接resize成卷积核的size然后进去卷积运算？
- 参考 resnet 和 densenet 使用pre的内容作为输入一样，把文本 feature resize?

感觉planC 挂不靠谱的，个人心里偏向 planB 一点，那么问题来了，前面一部分咋做呢= -=