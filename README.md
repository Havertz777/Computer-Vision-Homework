# Computer-Vision-Homework

# HW1: 从零开始构建三层神经网络分类器 —— Fashion-MNIST 图像分类

本项目使用**纯 NumPy** 从零实现了一个三层多层感知机（MLP）分类器，在 Fashion-MNIST 数据集上完成 10 类服装图像分类任务。，完全自主实现了前向传播、反向传播、SGD 优化器、学习率衰减、L2 正则化和超参数网格搜索。

## 项目特点

- 纯 NumPy 实现手动反向传播
- 支持 ReLU / Sigmoid 激活函数切换
- 实现学习率衰减 + L2 正则化
- 网格搜索超参数（隐藏层维度、学习率、正则化强度）
- 根据验证集准确率自动保存最优模型
- 生成实验报告所需的所有可视化结果（Loss曲线、权重可视化、混淆矩阵、错例对比）

## 环境依赖
pip install numpy matplotlib seaborn scikit-learn torchvision tqdm

##  运行脚本方法：
打开 Jupyter Notebook
依次运行 HW1_FashionMNIST_MLP.py 中的 Cell：
Cell 1~5：定义函数和类
Cell 6：加载数据集
Cell 7：快速测试单模型
Cell 8：超参数网格搜索与训练（自动保存最优模型）
Cell 9：测试集评估 + 生成所有可视化文件




