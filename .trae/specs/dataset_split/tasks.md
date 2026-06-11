# 数据集划分 - The Implementation Plan (Decomposed and Prioritized Task List)

## [x] Task 1: 创建数据集划分脚本
- **Priority**: P0
- **Depends On**: None
- **Description**: 
  - 创建 Python 脚本 split_dataset.py
  - 实现从 dataset/dataset-resized 读取图片的功能
  - 实现按 8:2 比例随机划分的功能（固定随机种子确保可复现）
  - 创建 train 和 test 文件夹结构
  - 实现图片复制功能
- **Acceptance Criteria Addressed**: [AC-1, AC-2, AC-3, AC-4]
- **Test Requirements**:
  - `programmatic` TR-1.1: 脚本能够成功运行不报错
  - `programmatic` TR-1.2: 脚本创建正确的文件夹结构
  - `programmatic` TR-1.3: 脚本按 8:2 比例划分图片
  - `programmatic` TR-1.4: 原始数据文件数量未变
  - `programmatic` TR-1.5: 固定随机种子，多次运行结果一致
- **Notes**: 使用 random 模块，设置 seed=42；使用 shutil.copy 复制文件

## [x] Task 2: 运行脚本并验证
- **Priority**: P0
- **Depends On**: Task 1
- **Description**: 
  - 运行 split_dataset.py 脚本
  - 验证文件夹结构和图片数量
  - 确认原始数据未被修改
- **Acceptance Criteria Addressed**: [AC-1, AC-2, AC-3]
- **Test Requirements**:
  - `programmatic` TR-2.1: 脚本执行完成无错误
  - `programmatic` TR-2.2: 检查每个类别的 train/test 图片数量比例
  - `programmatic` TR-2.3: 验证 dataset-resized 文件夹内容完整

## [ ] Task 3: 验证可复现性
- **Priority**: P1
- **Depends On**: Task 2
- **Description**: 
  - 清理 train 和 test 文件夹
  - 再次运行脚本
  - 验证两次运行结果一致
- **Acceptance Criteria Addressed**: [AC-4]
- **Test Requirements**:
  - `programmatic` TR-3.1: 两次运行后，每个类别的 train/test 图片文件列表完全一致
