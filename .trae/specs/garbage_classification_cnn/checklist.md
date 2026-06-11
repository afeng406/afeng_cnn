# 基于CNN的垃圾分类图像识别系统 - Verification Checklist

- [x] 主程序文件garbage_classification.py已成功创建
- [x] 所有必需的库(tensorflow, numpy, matplotlib, cv2)已正确导入
- [x] 类别标签(paper, plastic, glass, metal)已正确定义
- [x] 数据预处理和加载模块已实现
- [x] ImageDataGenerator配置正确，图像尺寸为64x64
- [x] 像素归一化已正确设置(0-1区间)
- [x] CNN模型已构建，包含2个卷积层、2个池化层
- [x] Dropout层已添加，Dropout率为0.5
- [x] 模型编译正确，使用Adam优化器和sparse_categorical_crossentropy损失
- [x] 模型训练功能已实现，epochs=20, batch_size=32
- [x] 训练历史和模型保存功能正常
- [x] 模型评估功能已实现，能输出测试集准确率
- [x] 混淆矩阵生成功能已实现
- [x] 训练/验证准确率和损失曲线绘制功能已实现
- [x] 单张图像预测功能已实现
- [x] 代码有清晰的注释
- [x] 代码结构清晰，易于理解
- [x] 程序能在CPU环境下正常运行
