---
name: guitar-distortion-vst
description: 交互式设计并生成吉他失真类效果器（失真、过载、法兹）的 VST3 插件工程。当用户要求制作吉他失真效果器、设计过载或法兹插件、根据年代风格吉他与旋钮配置生成 VST 插件时使用。按效果类型、年代、风格、适配吉他、旋钮功能与范围、特殊效果的固定顺序访谈，确认后生成 JUCE 工程与离线验证报告。
agent_created: true
---

# Guitar distortion VST

## Overview

把模糊的效果器想法转化为明确规格，再生成可编译的 JUCE VST3 插件工程。失真类音色高度依赖设计意图，因此必须先完成访谈，禁止跳过。

## 工作流

### 阶段一：访谈（按顺序，不可跳过）

严格按以下顺序收集信息。每轮最多提 2–3 个问题，给出选项和"推荐默认"快捷路径。用户答"全部默认"时，按 references/interview-guide.md 的推荐默认值一次性填充，展示确认表后再继续。

1. 效果类型：overdrive / distortion / fuzz
2. 年代：1960s / 1970s / 1980s / 1990s / 2000s+ / 现代
3. 风格：blues / classic rock / hard rock / metal / grunge / punk / shoegaze / doom 等
4. 适配吉他：单线圈、双线圈、P90、半空心、电木吉他等
5. 旋钮数量与功能：从功能库中选择，确认每个旋钮的作用
6. 旋钮范围：每个旋钮的 min/max、曲线（linear/log）、默认值
7. 特殊效果：八度、噪声门、buffer、clean blend、中频提升等

每完成一轮，简要回显已确认内容。全部确认后展示完整规格表，请求一次最终确认。

选项含义、推荐默认值、年代/风格/吉他到 DSP 的映射、旋钮功能库与范围建议，读取 references/interview-guide.md。

### 阶段二：生成规格

把确认结果写成 JSON，结构参照 assets/spec-template.json。运行脚本校验：

python scripts/validate_spec.py <spec.json>

校验不通过时修正后重跑，不把错误规格带入代码生成。

### 阶段三：生成 VST3 工程

1. 复制 assets/juce-template/ 到输出目录。
2. 按 spec 改写 PluginProcessor.h/.cpp 中的参数布局与 DSP 链：
   - 参数数量、名称、范围、曲线、默认值必须与 spec 一致
   - 波形整形、偏置、过采样倍数按年代与效果类型选取
   - 输入滤波按适配吉他类型选取
   - 特殊效果按 spec 插入对应处理节点
3. 按 spec 改写 PluginEditor.h/.cpp 的旋钮数量与标签。
4. 改写 CMakeLists.txt 中的工程名与产品名。

JUCE 工程结构与改写要点读取 references/juce-vst3.md。失真算法、过采样、增益结构读取 references/dsp-distortion.md。

### 阶段四：离线验证

运行 scripts/verify_dsp.py，对 spec 中的波形整形配置做离线仿真，输出 THD 与混叠能量报告，写入工程目录 verification.md。若混叠能量超标，提高过采样倍数后重新验证。

### 阶段五：交付

输出工程目录、构建命令、VST3 产物路径、参数表与验证摘要。构建命令：

cmake -B build -G "<本机生成器>"
cmake --build build --config Release

## 约束

- 未完成访谈不得生成代码。
- 旋钮数量、功能、范围以用户确认为准，不自行增删；需要调整时先询问。
- 详细知识放 references/，SKILL.md 只保留流程与索引。
- 所有脚本与代码使用 ASCII 引号，文档使用中文标点。

## Resources

### scripts/
- validate_spec.py — 校验规格 JSON 的必填字段与取值范围
- verify_dsp.py — 离线仿真波形整形，输出 THD 与混叠报告

### references/
- interview-guide.md — 访谈选项、推荐默认值、设计意图到 DSP 的映射
- dsp-distortion.md — 失真算法、过采样、增益结构、DC 偏移
- juce-vst3.md — JUCE 工程结构、APVTS 参数、CMake 构建

### assets/
- spec-template.json — 规格 JSON 模板
- presets/ — 经典效果器预设
- juce-template/ — JUCE VST3 工程骨架
