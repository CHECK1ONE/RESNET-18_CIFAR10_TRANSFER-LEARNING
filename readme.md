# CIFAR-10 Transfer Learning (ResNet18 Feature Extraction)

## 实验目标
- CIFAR-10 10分类
- 使用 ImageNet 预训练 ResNet18
- 替换最后全连接层为 10 类
- 冻结除 fc 外全部参数，只训练 fc
- 训练并在测试集评估

## 安装依赖
```bash
pip install -r requirements.txt