# Flash Attention SM120 支持修改说明

## 修改概述

本次修改将 Flash Attention 升级到支持 SM120 架构，同时满足以下要求：

1. ✅ 使用系统的 nvcc，不下载 NVIDIA 的工具链
2. ✅ 支持 SM120，不支持 SM80 和 SM90
3. ✅ 编译线程限制为 2

## 主要修改文件

### 1. `setup.py` (根目录)
- 修改 `cuda_archs()` 函数，默认只支持 SM120
- 修改 `append_nvcc_threads()` 函数，默认线程数改为 2
- 移除 SM80 和 SM90 的编译标志
- 更新所有源文件路径从 SM80 改为 SM120
- 提高 CUDA 版本要求到 12.0+

### 2. `hopper/setup.py`
- 修改 `nvcc_threads_args()` 函数，默认线程数改为 2
- 修改 CUDA 架构标志，只支持 SM120
- 移除 SM80 和 SM90 的源文件列表
- 添加 SM120 的源文件列表
- 修改 ninja 文件生成逻辑，支持 SM120
- 注释掉下载 nvcc 的代码，使用系统 nvcc
- 提高 CUDA 版本要求到 12.0+

### 3. `csrc/flash_attn/src/generate_kernels.py`
- 修改 SM 列表，从 SM80 改为 SM120

## 环境要求

- CUDA 12.0 或更高版本
- PyTorch 支持 CUDA 12.0+
- 系统已安装 nvcc 编译器

## 编译配置

### 环境变量设置
```bash
# 设置 CUDA 架构为 SM120
export FLASH_ATTN_CUDA_ARCHS="120"

# 设置编译线程数为 2
export NVCC_THREADS="2"

# 确保使用系统 nvcc
export CUDA_HOME="/usr/local/cuda"  # 根据实际安装路径调整
```

### 编译命令
```bash
# 编译根目录版本
python setup.py build_ext

# 编译 hopper 版本
cd hopper
python setup.py build_ext
```

## 注意事项

1. **CUDA 版本要求**: SM120 需要 CUDA 12.0+ 支持
2. **系统 nvcc**: 确保系统已正确安装 nvcc 编译器
3. **编译线程**: 默认限制为 2 个线程，避免资源占用过多
4. **向后兼容**: 此修改移除了对 SM80 和 SM90 的支持
