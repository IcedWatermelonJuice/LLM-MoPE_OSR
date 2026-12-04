<p align="center"><img src="https://github.com/IcedWatermelonJuice/IcedWatermelonJuice/blob/main/FocusLab_Logo.png?raw=true" alt="FocusLab" width="360"></p>

# 📢 LLM-MoPE_OSR（即将发布）
<p align="center"><a href="README.md">English</a> · <strong>简体中文</strong></p>

<p align="center">
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB">
  <img alt="PyTorch 2.12.1" src="https://img.shields.io/badge/PyTorch-2.12.1-EE4C2C">
  <img alt="CUDA 13.0" src="https://img.shields.io/badge/CUDA-13.0-76B900">
  <img alt="Transformers 5.17.0" src="https://img.shields.io/badge/Transformers-5.17.0-DAA520">
</p>

本仓库用于复现 LLM-MoPE，一个无人机辐射源射频指纹开集识别方法。**本仓库将在论文录用后发布。**

<p align="center">
  <a href="#paper-and-citation">论文与引用</a> ·
  <a href="#requirements">环境要求</a> ·
  <a href="#data-and-downloads">数据与下载</a> ·
  <a href="#reproduction">复现</a> ·
  <a href="#repository-structure">仓库结构</a> ·
  <a href="#contact-and-links">联系方式与链接</a>
</p>

## 🎯 论文与引用
论文目前正在投稿至 TIFS，录用后将提供引用信息。

## 📜 环境要求

参考环境使用 Linux x86_64、Python 3.12 和支持 BF16 的 NVIDIA GPU。具体版本请参阅[安装指南](docs/ENVIRONMENT.md)和[依赖约束](environment/constraints.txt)。

## 🏗️ 仓库结构

- `main.py` 提供四阶段命令行接口。
- `src/llm_mope_osr/` 包含实现和 RFUAV 配置。
- `data/`、`cache/` 和 `models/` 包含下载与设置说明。
- `tests/` 包含使用合成数据的 CPU 测试。运行 `python -B -m unittest discover -s tests -v`。

## 📫 联系方式与链接

### 联系方式

- [xulai@njupt.edu.cn](mailto:xulai@njupt.edu.cn)

### 相关链接

- [学术主页](https://my.xulai.work)
- [代码仓库](https://cloud.xulai.work/Repo)
- [数据集仓库](https://cloud.xulai.work/Datasets)
- [FocusLab 项目索引](https://github.com/focuslabcode/Code)
