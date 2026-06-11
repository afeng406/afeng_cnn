# 数据集划分 - Product Requirement Document

## Overview
- **Summary**: 将 dataset/dataset-resized 文件夹中的图片按 8:2 比例随机分配到训练集（train）和测试集（test）中，保持按类别组织的文件夹结构。
- **Purpose**: 为垃圾分类模型准备训练和测试数据，确保数据划分的随机性和类别平衡性。
- **Target Users**: 机器学习工程师和数据科学家，用于垃圾分类模型的训练和评估。

## Goals
- 将每个类别的图片按 80% 分配到 train，20% 分配到 test
- 保持图片按类别组织的文件夹结构
- 确保数据划分过程的可复现性
- 保持原始图片完整性，不删除或修改源文件

## Non-Goals (Out of Scope)
- 数据增强
- 数据预处理
- 模型训练
- 数据清洗

## Background & Context
- 原始数据位于 dataset/dataset-resized 文件夹
- 包含 4 个类别：glass, paper, plastic, metal
- 图片按类别分别放在对应文件夹中
- 项目已有相关的 Python 脚本（copy_and_generate.py, clean_all.py）可作为参考

## Functional Requirements
- **FR-1**: 读取 dataset/dataset-resized 中的所有图片
- **FR-2**: 每个类别的图片按 8:2 比例随机划分
- **FR-3**: 创建并维护 train 和 test 文件夹结构
- **FR-4**: 将图片复制（而非移动）到对应文件夹

## Non-Functional Requirements
- **NFR-1**: 数据划分具有可复现性（固定随机种子）
- **NFR-2**: 脚本执行过程中显示进度信息
- **NFR-3**: 不修改原始数据集

## Constraints
- **Technical**: 使用 Python 实现
- **Business**: 保持 8:2 的划分比例
- **Dependencies**: 无需额外依赖，使用 Python 标准库

## Assumptions
- dataset/dataset-resized 文件夹存在且包含完整的 4 个类别的图片
- 图片文件格式均为 .jpg
- 每个类别至少有 10 张图片以确保划分合理

## Acceptance Criteria

### AC-1: 文件夹结构正确创建
- **Given**: 脚本已运行完成
- **When**: 检查 dataset 文件夹结构
- **Then**: 存在 dataset/train 和 dataset/test 文件夹，每个文件夹下包含 glass, paper, plastic, metal 四个子文件夹
- **Verification**: `programmatic`

### AC-2: 图片按 8:2 比例划分
- **Given**: 脚本已运行完成
- **When**: 统计每个类别的图片数量
- **Then**: 每个类别的 train 集图片数 ≈ 80%，test 集 ≈ 20%
- **Verification**: `programmatic`

### AC-3: 原始数据未修改
- **Given**: 脚本已运行完成
- **When**: 检查 dataset/dataset-resized 文件夹
- **Then**: 原始图片文件完整，数量未变
- **Verification**: `programmatic`

### AC-4: 划分可复现
- **Given**: 多次运行脚本
- **When**: 检查 train 和 test 集中的图片
- **Then**: 每次运行划分结果一致
- **Verification**: `programmatic`

## Open Questions
- 无
