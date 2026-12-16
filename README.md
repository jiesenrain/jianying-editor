# jianying-editor

剪映专业版自动化编辑技能：让 AI 代理通过程序化方式生成、修改与审计剪映专业版草稿，把视频、图片、音频、字幕和贴纸等素材按时间线组装成可继续编辑的工程。

## 用途

- 根据素材与脚本自动搭建剪映草稿（时间线、轨道、片段顺序与时长）
- 添加或调整字幕、文本、贴纸、转场、滤镜和动画等效果
- 修改已有草稿，并对草稿结构做检查与审计
- 适合批量短视频、口播视频等需要重复剪辑流程的场景

技能的完整说明与操作规范见 [SKILL.md](./SKILL.md)，辅助脚本位于 `scripts/`，参考资料位于 `references/`。

## 环境要求

- **Windows** 操作系统
- 已安装**剪映专业版**（JianyingPro），草稿默认位于 `%LOCALAPPDATA%\JianyingPro\User Data\Projects\com.lveditor.draft`
- Python 3.8 或更高版本
- 建议准备 FFmpeg（素材探测与生成时可能用到）

> 本技能面向 Windows + 剪映专业版环境，不适用于剪映移动端或网页版。

## 安装

克隆本仓库：

```bash
git clone https://github.com/jiesenrain/jianying-editor.git
cd jianying-editor
```

作为 AI 技能使用时，把本仓库放入支持 Skills 的 AI 代理的技能目录，或把仓库链接发给代理让它安装：

```text
请安装这个技能：https://github.com/jiesenrain/jianying-editor
```

技能入口为仓库根目录的 `SKILL.md`，代理应先阅读它再开始操作。

## 使用

1. 准备好素材文件与剪辑需求（顺序、时长、字幕文案等）。
2. 让 AI 代理按 `SKILL.md` 的流程生成或修改剪映草稿。
3. 在剪映专业版中打开生成的草稿，检查时间线后继续编辑或导出。

## 说明

- 生成草稿前请备份重要工程，避免覆盖已有草稿。
- 剪映版本更新可能改变草稿格式，如遇兼容问题请先用副本测试。
