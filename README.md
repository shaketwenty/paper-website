# Paper Website · 论文展示网页

一个把研究论文做成可交互展示网页的 Codex Skill。用论文原图讲清方法，点击标注定位模块，按需展开原文、公式和基线对比。默认交付可在浏览器离线打开的单文件 HTML。

A Codex skill for building interactive paper showcases with annotated figures, equation details, and experiment comparisons.

## 示例 · Attention Is All You Need

[下载单文件 HTML](https://github.com/shaketwenty/paper-website/raw/refs/heads/main/examples/attention-is-all-you-need.html) · [查看源码](examples/attention-is-all-you-need.html) · [论文原文](https://arxiv.org/abs/1706.03762v7)

下载后用浏览器打开，即可离线查看 Transformer 的架构标注、注意力公式和翻译实验。首页的曲面与热力图展示同一组示意权重。

![论文展示页首页，右侧用曲面和热力图展示一个注意力头](examples/attention-overview.png)

在「注意力实验室」选中 `sat`，再打开因果遮罩。右侧三个位置被遮住后，`cat` 的权重从 46.5% 升至 77.5%。这里使用教学数据，页面的「原图解读」展示论文图 3 和图 4 中的真实样例。

![注意力实验室，矩阵中选中了 sat，右侧显示各词的权重](examples/attention-lab.png)

## 安装

1. 点击本仓库的 **Code → Download ZIP** 并解压，找到内层的 `paper-website` 文件夹。
2. 把这个文件夹整体复制到项目的 `.agents/skills/`。如果希望所有项目都能使用，复制到用户主目录的 `.agents/skills/`。Windows 上对应 `%USERPROFILE%\.agents\skills\`。
3. 确认安装后的路径以 `.agents/skills/paper-website/SKILL.md` 结尾。回到 Codex，在技能选择器里搜索「论文展示网页」，或直接输入 `$paper-website`。如果技能没有出现，请重启 Codex。

[Codex 官方技能文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 使用示例

**从论文生成网页**

> $paper-website 根据我附上的论文 PDF 做一个中文展示网页。用论文原图讲解方法，给关键模块加编号定位和公式入口，展示主要实验结果。输出为单文件 HTML。

**更新现有网页**

> $paper-website 在现有网页的实验结果后加入期刊版新增的两张图和解读。标注图号及来源，并从对应的方法步骤链接过去。

提供论文 PDF 或 Codex 能读取的路径即可开始。需要比较时，可以附上基线论文。编辑时也请提供现有网页。

## 技能文件

- [SKILL.md](paper-website/SKILL.md) 规定证据核对、网页制作和验证流程。
- [网页设计参考](paper-website/references/website-patterns.md) 包含图文联动、模块详情、对比和实验解读模式。
- [图像查看器](paper-website/assets/figure-viewer.html) 提供适应窗口、缩放、拖动和键盘操作。

[MIT 许可证](LICENSE)适用于本仓库的技能说明和组件。用该技能制作网页时，论文原图和文本仍遵循各自的授权。
