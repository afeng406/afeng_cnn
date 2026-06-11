# 基于CNN的垃圾分类图像识别系统 - Product Requirement Document

## Overview
- **Summary**: 构建一个基于卷积神经网络(CNN)的垃圾分类图像识别系统，实现对纸类、塑料、玻璃、金属四类垃圾的自动分类。使用TensorFlow/Keras框架，包含数据预处理、模型训练、评估和预测的完整流程。
- **Purpose**: 解决传统人工垃圾分类效率低、成本高、易出错的问题，利用计算机视觉技术实现自动垃圾分类，提升分类效率与准确性。
- **Target Users**: 人工智能学习者、垃圾分类应用开发者、教学演示人员。

## Goals
- 实现对纸类、塑料、玻璃、金属4类垃圾的自动识别
- 构建轻量化CNN模型，可在CPU环境下正常运行
- 完成从数据预处理、模型训练到预测的完整流程
- 代码简洁易读，便于学习和理解

## Non-Goals (Out of Scope)
- 不实现复杂的Web界面
- 不实现实时摄像头识别功能
- 不包含模型部署到生产环境的代码
- 不处理超过4类垃圾的识别

## Background & Context
- 参考文档：`c:\Users\20816\Desktop\garbage_classification\文档.md`
- 技术栈：Python, TensorFlow/Keras, OpenCV, Matplotlib
- 硬件要求：Intel Core i5处理器，8GB内存，CPU训练即可
- 数据集：开源垃圾分类小型数据集，包含4个类别

## Functional Requirements
- **FR-1**: 数据预处理功能，包括图像尺寸统一(64×64)、像素归一化、数据集划分
- **FR-2**: 构建轻量化CNN模型(2层卷积+2层池化+Dropout+全连接层)
- **FR-3**: 模型训练功能，使用Adam优化器，学习率0.001，训练20轮
- **FR-4**: 模型评估功能，输出准确率和混淆矩阵
- **FR-5**: 单张图像预测功能

## Non-Functional Requirements
- **NFR-1**: 代码简洁易读，有清晰的注释
- **NFR-2**: 模型在测试集上分类准确率不低于85%
- **NFR-3**: 程序可以在Windows 10 CPU环境下正常运行

## Constraints
- **Technical**: Python, TensorFlow 2.x, OpenCV, Matplotlib
- **Business**: 仅用于学习和教学目的
- **Dependencies**: 需要用户提供训练数据集(按类别分类的文件夹结构)

## Assumptions
- 数据集按如下结构组织：
  ```
  dataset/
    train/
      paper/
      plastic/
      glass/
      metal/
    test/
      paper/
      plastic/
      glass/
      metal/
  ```
- 用户已安装Python 3.x及所需依赖库
- 使用TensorFlow的ImageDataGenerator进行数据加载

## Acceptance Criteria

### AC-1: 数据预处理功能
- **Given**: 有按类别组织的图像数据集
- **When**: 运行数据预处理代码
- **Then**: 图像被统一调整为64×64尺寸，像素归一化到0-1区间，训练集和测试集正确加载
- **Verification**: `programmatic`

### AC-2: CNN模型构建
- **Given**: 已导入TensorFlow/Keras库
- **When**: 创建模型
- **Then**: 模型包含2个卷积层、2个池化层、1个Dropout层、1个全连接层和输出层(4个类别)
- **Verification**: `programmatic`

### AC-3: 模型训练
- **Given**: 已加载数据集和构建模型
- **When**: 运行训练代码
- **Then**: 模型完成20轮训练，记录训练和验证准确率
- **Verification**: `programmatic`

### AC-4: 模型评估
- **Given**: 已训练好的模型
- **When**: 运行评估代码
- **Then**: 输出测试集准确率和混淆矩阵
- **Verification**: `programmatic`

### AC-5: 代码质量
- **Given**: 完整的Python程序
- **When**: 审查代码
- **Then**: 代码结构清晰，注释完善，易于理解
- **Verification**: `human-judgment`

## Open Questions
- [ ] 数据集的具体来源和获取方式？
- [ ] 是否需要包含示例数据或生成模拟数据的代码？
