# 项目文件夹清理 - The Implementation Plan (Decomposed and Prioritized Task List)

## [x] Task 1: 创建规划文档
- **Priority**: P0
- **Depends On**: None
- **Description**: 
  - 创建 spec.md, tasks.md, checklist.md
- **Acceptance Criteria Addressed**: AC-1, AC-2, AC-3, AC-4
- **Test Requirements**:
  - `programmatic` TR-1.1: 文档成功创建在 .trae/specs/cleanup/ 目录
- **Notes**: 已完成

## [ ] Task 2: 清理临时测试和调试文件
- **Priority**: P0
- **Depends On**: Task 1
- **Description**: 
  - 删除临时测试文件：test_print.py, debug.py
  - 删除调试相关文件
- **Acceptance Criteria Addressed**: AC-1
- **Test Requirements**:
  - `programmatic` TR-2.1: 临时测试文件被成功删除
- **Notes**: 确保保留项目核心文件

## [ ] Task 3: 清理多个方案文件和重复代码
- **Priority**: P0
- **Depends On**: Task 2
- **Description**: 
  - 删除多个方案文件：simple_fix.py, simple_fix_v2.py, final_solution.py, final_fix.py, simple_generate.py, generate_dataset.py, ultimate.py, copy_and_generate.py, check_one_folder.py, clean_all.py, reset_and_regenerate.py, reset_all.py, restore_and_build.py, verify_fixed.py, just_paper.py, download_images.py, split_dataset.py, verify_dataset.py
- **保留核心文件：garbage_classification.py**
- **Acceptance Criteria Addressed**: AC-2
- **Test Requirements**:
  - `programmatic` TR-3.1: 多个方案文件被成功删除
  - `programmatic` TR-3.2: garbage_classification.py 保留
- **Notes**: 保留项目的核心功能文件

## [ ] Task 4: 清理备份文件夹和临时文件夹
- **Priority**: P0
- **Depends On**: Task 3
- **Description**: 
  - 删除 dataset_backup/ 文件夹
  - 删除 __pycache__/ 文件夹
- **Acceptance Criteria Addressed**: AC-3
- **Test Requirements**:
  - `programmatic` TR-4.1: dataset_backup/ 和 __pycache__/ 文件夹被删除
- **Notes**: 保留 dataset/ 文件夹

## [ ] Task 5: 清理其他临时文件
- **Priority**: P1
- **Depends On**: Task 4
- **Description**: 
  - 删除 output.txt
  - 删除 dataset-resized.zip（可选，询问用户后决定）
- **Acceptance Criteria Addressed**: AC-4
- **Test Requirements**:
  - `programmatic` TR-5.1: 临时文件被清理
- **Notes**: 保留 training_history.png 和 garbage_classification_model.h5

## [ ] Task 6: 验证清理结果
- **Priority**: P1
- **Depends On**: Task 5
- **Description**: 
  - 验证核心文件完整保留
  - 验证无用文件被删除
- **Acceptance Criteria Addressed**: AC-4
- **Test Requirements**:
  - `programmatic` TR-6.1: 核心文件存在
  - `programmatic` TR-6.2: 无用文件不存在
- **Notes**: 列出保留的核心文件
