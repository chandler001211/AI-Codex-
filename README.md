# AI/Codex-Driven Public Health Research Workflow

## 项目简介

本项目展示了一个基于 AI Agent / Codex 的公共卫生科研自动化工作流，覆盖从研究问题拆解、文献检索、数据清洗、统计建模、结果可视化到论文写作辅助的完整流程。

该工作流主要面向公共卫生、流行病学和医学统计研究场景，尤其适用于非计算机专业背景的研究者进行规范化、可复现的数据分析。

## Project Overview

This repository demonstrates an AI/Codex-driven workflow for public health research. The workflow supports literature retrieval, data cleaning, statistical modeling, visualization, and manuscript drafting.

The goal is to improve research efficiency, reproducibility, and transparency in epidemiological and public health studies.

---

## 核心痛点

传统公共卫生研究中常见问题包括：

1. 文献检索和检索式构建耗时较长；
2. 数据清洗、变量编码和异常值处理重复性强；
3. 统计建模对非编程背景研究者存在门槛；
4. 论文方法学描述、结果解释和图表说明容易不规范；
5. 分析流程难以复现。

本项目通过 AI Agent / Codex 将上述流程拆解为多个模块，并通过提示词、R 代码和标准化文件结构实现半自动化处理。

---

## 工作流设计

本项目包含以下核心模块：

### 1. 研究问题拆解与文献检索

AI Agent 根据研究主题自动扩展关键词，辅助构建 PubMed、Web of Science、Embase、CNKI 等数据库检索策略，并生成纳入排除标准。

### 2. 文献筛选与信息提取

AI Agent 根据 PRISMA、JBI 或 CONSORT 等规范，辅助整理研究对象、暴露因素、结局指标、研究设计和偏倚风险评价内容。

### 3. 数据清洗与变量处理

Codex / AI 辅助生成 R 代码，用于完成：

- 数据导入；
- 缺失值识别；
- 异常值检测；
- 变量重编码；
- 分类变量转换；
- 数据字典整理。

### 4. 统计建模

根据研究设计自动生成或辅助生成统计分析代码，包括：

- 描述性统计；
- 分组比较；
- Logistic 回归；
- 广义线性模型；
- 亚组分析；
- 敏感性分析；
- 模型结果可视化。

### 5. 结果输出与论文写作辅助

AI Agent 根据模型结果辅助生成：

- 统计结果解释；
- 图表标题和图注；
- 方法学描述；
- 论文初稿结构；
- 讨论部分写作框架。

---

## 应用场景

本工作流已用于以下公共卫生科研场景的探索：

1. 全国高校大学生干眼症患病率 Meta 分析；
2. 孕产妇妊娠风险特征与母婴结局关联研究；
3. 公共数据库挖掘与宏基因组数据分析流程设计；
4. 临床试验文献方法学评价与 CONSORT 清单应用；
5. 疫苗管理法与公共卫生案例分析辅助写作。

---

## 技术栈

- AI Agent
- Codex
- ChatGPT
- R
- tidyverse
- gtsummary
- ggplot2
- broom
- readr
- dplyr
- PRISMA workflow
- Reproducible research structure

---

## Repository Structure

```text
.
├── docs/          # Workflow documentation and screenshots
├── prompts/       # AI/Codex prompt templates
├── data/          # Simulated or de-identified datasets
├── R/             # Reproducible R scripts
├── outputs/       # Tables, figures, and model outputs
└── examples/      # Example use cases
