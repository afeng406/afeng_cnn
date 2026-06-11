# 垃圾分类CNN模型优化 - The Implementation Plan (Decomposed and Prioritized Task List)

## [ ] Task 1: 修复matplotlib中文显示警告
- **Priority**: P0
- **Depends On**: None
- **Description**: 
  - 修复matplotlib中文字体配置，消除警告
  - 支持Windows系统下的中文字体显示（使用SimHei或Microsoft YaHei等）
- **Acceptance Criteria Addressed**: AC-3
- **Test Requirements**:
  - `human-judgement` TR-1.1: 运行程序时无任何中文字体警告
  - `human-judgement` TR-1.2: 绘制的图表标签正常显示（不显示为方块）
- **Notes**: 优先修复这个问题以确保后续训练过程无警告

## [ ] Task 2: 构建更深层优化的CNN模型架构
- **Priority**: P0
- **Depends On**: None
- **Description**: 
  - 修改build_model函数，构建更深层的CNN模型
  - 添加更多卷积层，增加滤波器数量
  - 使用BatchNormalization和Dropout防止过拟合
  - 建议架构：5个卷积块，滤波器数量逐步增加（32→64→128→256→512）
- **Acceptance Criteria Addressed**: AC-1
- **Test Requirements**:
  - `programmatic` TR-2.1: 模型参数数量合理增加
  - `programmatic` TR-2.2: 模型包含BatchNormalization和Dropout层
  - `human-judgement` TR-2.3: 模型结构比原模型更深层

## [ ] Task 3: 添加学习率调度和早停机制
- **Priority**: P0
- **Depends On**: None
- **Description**: 
  - 在train_model函数中添加EarlyStopping回调
  - 添加ReduceLROnPlateau学习率调度器
  - 增加EPOCHS数量到50-100，配合早停机制
- **Acceptance Criteria Addressed**: AC-5
- **Test Requirements**:
  - `programmatic` TR-3.1: 训练代码包含EarlyStopping回调
  - `programmatic` TR-3.2: 训练代码包含ReduceLROnPlateau回调
  - `human-judgement` TR-3.3: 训练过程中学习率会根据验证损失调整

## [ ] Task 4: 优化数据增强策略
- **Priority**: P1
- **Depends On**: None
- **Description**: 
  - 增强ImageDataGenerator的数据增强策略
  - 增加旋转角度、平移范围等参数
  - 添加亮度、对比度等增强（可选）
- **Acceptance Criteria Addressed**: AC-1, AC-2
- **Test Requirements**:
  - `human-judgement` TR-4.1: 数据增强策略比原方案更丰富

## [ ] Task 5: 整合所有修改并训练模型
- **Priority**: P0
- **Depends On**: Task 1, Task 2, Task 3, Task 4
- **Description**: 
  - 将所有修改整合到garbage_classification.py
  - 运行完整训练流程
  - 验证模型准确率达到目标
- **Acceptance Criteria Addressed**: AC-2, AC-4
- **Test Requirements**:
  - `programmatic` TR-5.1: 测试集准确率达到至少0.90
  - `programmatic` TR-5.2: 模型文件garbage_classification_model.h5正常生成
  - `programmatic` TR-5.3: 模型可正常加载并进行预测
