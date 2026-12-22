guitar-distortion-vst
交互式设计并生成吉他失真类效果器（失真 / 过载 / 法兹）VST3 插件工程的 WorkBuddy skill。
它先问清楚你想要什么样的效果器，再产出可编译的 JUCE 工程 —— 而不是直接给一段通用代码。
为什么需要它
失真音色高度依赖设计意图：同样叫「失真」，1980 年代 TS808 风格的中频过载和 1990 年代金属高增益是两种完全不同的 DSP 配置。这个 skill 把「效果类型 → 年代 → 风格 → 适配吉他 → 旋钮 → 特殊效果」这条决策链固化成访谈流程，确认后再生成工程。
核心能力
- 按固定顺序访谈 7 项设计参数，每轮最多 2–3 个问题
- 支持「全部默认」快速路径，按推荐值一次性填充并展示确认表
- 按年代、风格、吉他类型自动映射 DSP 配置
- 生成 JUCE VST3 工程：APVTS 参数、8x 过采样、tanh 波形整形、DC 阻断、干湿混合
- 离线验证 THD / 混叠 / DC 偏移，输出 verification.md
- 内置 TS808 / Big Muff / Rat 三个经典预设
安装
克隆到用户级 skill 目录（所有项目可用）：
git clone https://github.com/715134480-art/guitar-distortion-vst.git ~/.workbuddy/skills/guitar-distortion-vst
Windows 用户将 ~ 替换为 %USERPROFILE%，例如：
git clone https://github.com/715134480-art/guitar-distortion-vst.git "C:/Users/<用户名>/.workbuddy/skills/guitar-distortion-vst"
也可以直接下载仓库 zip，解压后把整个文件夹放到上述路径。目录名必须保持 guitar-distortion-vst，与 SKILL.md 中的 name 一致。
使用
直接说一句话触发，例如：
- 「帮我做一个吉他失真效果器 VST 插件」
- 「按 1970 年代 Big Muff 风格做一个 fuzz，4 个旋钮，带 clean blend，输出 VST3」
随后会按顺序访谈：
顺序
项目
示例
1
效果类型
overdrive / distortion / fuzz
2
年代
1960s / 1980s / 1990s / 现代
3
风格
blues / classic rock / metal / shoegaze
4
适配吉他
单线圈 / 双线圈 / P90 / 半空心
5
旋钮数量与功能
Drive / Tone / Level / Bias / Mix
6
旋钮范围
最小值、最大值、曲线、默认值
7
特殊效果
八度、噪声门、clean blend、中频提升
确认后生成工程，并输出构建命令与验证摘要。
输出
生成的 JUCE 工程结构：
<项目名>/
├── CMakeLists.txt
└── Source/
    ├── PluginProcessor.h / .cpp
    └── PluginEditor.h / .cpp
构建：
cmake -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
VST3 产物通常位于 build/dist/<ProductName>_artefacts/Release/VST3/。
仓库结构
guitar-distortion-vst/
├── SKILL.md                    访谈与生成工作流
├── references/
│   ├── interview-guide.md      访谈选项、默认值、设计到 DSP 的映射
│   ├── dsp-distortion.md       波形整形、过采样、增益结构、DC 偏移
│   └── juce-vst3.md            JUCE 工程结构与构建要点
├── scripts/
│   ├── validate_spec.py        规格 JSON 校验
│   └── verify_dsp.py           离线 THD / 混叠 / DC 验证
└── assets/
    ├── spec-template.json      规格 JSON 模板
    ├── presets/                TS808 / Big Muff / Rat 预设
    └── juce-template/          JUCE VST3 工程骨架
环境要求
- CMake 3.15+、C++17 编译器
- 首次构建需联网，CMake 会自动拉取 JUCE 8.0.4
- 支持 VST3 的 DAW 用于试听
验证状态
默认规格（distortion / 1980s / classic rock / 单线圈 / 3 旋钮）离线验证结果：
指标
结果
THD（2–10 次谐波）
0.0184
非谐波能量占比
0.0000
DC 偏移
0.000000
skill 结构已通过 quick_validate.py，打包已通过 package_skill.py。
当前限制
- 仅覆盖失真、过载、法兹；不含调制、延迟、混响
- 仅输出 VST3，不含 AU / AAX
- 不直接交付编译好的 .vst3 二进制，需在本机构建
