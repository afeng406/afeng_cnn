# 垃圾分类模型优化 - Product Requirement Document

## Overview
- **Summary**: 优化当前垃圾分类CNN模型，替换为更强的网络结构并修复中文显示警告问题，目标提升准确率。
- **Purpose**: 解决当前模型准确率只有约60%的问题，使用更先进的CNN架构提升分类性能，并解决matplotlib中文显示警告。
- **Target Users**: 项目开发者、机器学习工程师

## Goals
- 替换当前简单CNN为更强的网络结构（如ResNet或更深层的CNN）
- 显著提升模型准确率（目标至少80%以上）
- 修复matplotlib中文显示警告
- 保持代码简洁易读

## Non-Goals (Out of Scope)
- 不更换深度学习框架（保持TensorFlow/Keras）
- 不重新制作数据集
- 不进行模型量化或部署优化

## Background & Context
- 当前模型是一个简单的2层CNN，准确率仅约60%
- 数据集包含4类垃圾：paper, plastic, glass, metal
- 训练集每类约240张，测试集每类约60张
- matplotlib绘图时出现中文显示警告
- 使用TensorFlow/Keras框架

## Functional Requirements
- **FR-1**: 实现更深层或更先进的CNN模型架构
- **FR-2**: 修复matplotlib中文显示问题
- **FR-3**: 保持原有训练和评估流程不变
- **FR-4**: 保存优化后的模型

## Non-Functional Requirements
- **NFR-1**: 模型准确率显著提升（至少80%）
- **NFR-2**: 训练时间合理，无严重过拟合
- **NFR-3**: 无中文显示警告

## Constraints
- **Technical**: 保持TensorFlow/Keras框架，使用现有数据集
- **Business**: 无需额外数据收集
- **Dependencies**: TensorFlow, Keras, matplotlib, scikit-learn, opencv

## Assumptions
- 现有数据集质量良好
- 硬件资源足够训练更深层的网络
- 可以使用Keras内置的预训练模型或构建更深层的网络

## Acceptance Criteria

### AC-1: 更强的CNN模型实现
- **Given**: 代码已修改
- **When**: 查看build_model函数
- **Then**: 模型结构比原模型更深层或使用更先进的架构
- **Verification**: `programmatic`
- **Notes**: 至少有4个卷积块或使用ResNet-like结构

### AC-2: 准确率显著提升
- **Given**: 模型训练完成
- **When**: 在测试集上评估
- **Then**: 测试集准确率达到80%以上
- **Verification**: `programmatic`

### AC-3: 中文显示警告修复
- **Given**: 运行完整训练流程
- **When**: 绘制训练历史图表
- **Then**: 无中文显示警告，中文标签正确显示
- **Verification**: `human-judgment`

### AC-4: 模型可正常保存和加载
- **Given**: 训练完成
- **When**: 保存并重新加载模型
- **Then**: 模型文件正常生成，可正常预测
- **Verification**: `programmatic`

## Open Questions
- [ ] 具体使用哪种更强的架构？（建议：更深层的CNN或ResNet18/34）
