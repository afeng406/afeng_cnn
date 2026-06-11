# 垃圾分类CNN模型优化 - Product Requirement Document

## Overview
- **Summary**: 优化当前垃圾分类CNN模型，将准确率从约0.6提升到至少0.9，并修复中文显示警告问题。
- **Purpose**: 解决当前模型性能不足的问题，使用更深层和优化的CNN架构提升分类准确率，同时解决matplotlib绘图时的中文警告。
- **Target Users**: 项目开发者、机器学习工程师

## Goals
- 构建更深层和优化的CNN模型架构
- 将测试集准确率提升到至少90% (0.9)
- 完全修复matplotlib中文显示警告
- 保持现有Python 3.11环境不变
- 保持代码简洁易维护

## Non-Goals (Out of Scope)
- 不更换深度学习框架（保持TensorFlow/Keras）
- 不重新收集或标注数据集
- 不进行模型量化或部署优化
- 不改变数据集结构

## Background & Context
- 当前模型是一个简单的3层CNN，测试准确率仅约60%
- 数据集包含4类垃圾：paper（纸）、plastic（塑料）、glass（玻璃）、metal（金属）
- 训练集每类约240张，测试集每类约60张
- matplotlib绘图时出现中文字体警告，显示为方块
- 使用TensorFlow/Keras框架，Python 3.11环境

## Functional Requirements
- **FR-1**: 实现更深层、优化的CNN模型架构
- **FR-2**: 修复matplotlib中文显示问题，消除警告
- **FR-3**: 保持原有训练、评估和预测流程不变
- **FR-4**: 保存优化后的模型到garbage_classification_model.h5
- **FR-5**: 添加学习率调度和早停机制以提升训练效果

## Non-Functional Requirements
- **NFR-1**: 测试集准确率达到至少90% (0.9)
- **NFR-2**: 训练过程稳定，无严重过拟合
- **NFR-3**: 无任何中文显示警告
- **NFR-4**: 训练时间合理（可接受在现有硬件上运行）

## Constraints
- **Technical**: 保持TensorFlow/Keras框架，使用Python 3.11，使用现有数据集
- **Business**: 无需额外数据收集或标注
- **Dependencies**: TensorFlow>=2.10.0,<2.16.0, Keras, matplotlib, scikit-learn, opencv-python, numpy

## Assumptions
- 现有数据集质量良好，可支持更高准确率
- 当前硬件资源足够训练更深层的网络
- 可以通过优化模型架构、增加训练轮数、使用数据增强等方法达到目标

## Acceptance Criteria

### AC-1: 更深层优化的CNN模型实现
- **Given**: build_model函数已修改
- **When**: 查看模型结构
- **Then**: 模型比原结构更深，包含更多卷积块，且使用了BatchNormalization和Dropout等优化技术
- **Verification**: `programmatic`

### AC-2: 准确率达到90%以上
- **Given**: 模型训练完成
- **When**: 在测试集上评估
- **Then**: 测试集准确率达到至少0.90
- **Verification**: `programmatic`

### AC-3: 中文显示警告完全修复
- **Given**: 运行完整训练流程
- **When**: 绘制训练历史图表
- **Then**: 无任何中文字体警告，标题和标签正确显示（若使用中文）
- **Verification**: `human-judgment`

### AC-4: 模型可正常保存和加载
- **Given**: 训练完成
- **When**: 保存并重新加载模型
- **Then**: 模型文件garbage_classification_model.h5正常生成，可正常加载并进行预测
- **Verification**: `programmatic`

### AC-5: 训练过程使用优化技术
- **Given**: 训练模型时
- **When**: 查看训练代码
- **Then**: 包含学习率调度、早停机制等优化技术
- **Verification**: `programmatic`

## Open Questions
- [ ] 是否需要增加图像尺寸（当前是64x64）？
