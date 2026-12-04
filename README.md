# Academic Writing Workflow V2.2.0

用于按评分要求启动、续接和审核学术写作项目的 Codex Skill。用作业规定决定每类 AI 活动的许可，用作者判断和可追溯证据推进每道题。

## 在独立项目中使用

1. 准备一个专用的 Codex 项目目录。在该目录执行 `git init`，将本包中的 `academic-writing-workflow` 整个文件夹复制到该项目的 `.agents/skills/` 下。
2. 在该项目打开新的 Codex 会话。若用户目录已安装同名版本，可在单次会话禁用那一份。下列 PowerShell 命令适用于用户级版本安装在 `.agents/skills` 的情况。在专用项目的根目录运行。

```powershell
$userSkill = (Join-Path $env:USERPROFILE '.agents/skills/academic-writing-workflow/SKILL.md').Replace('\','/')
codex.exe -C . -c "skills.config=[{path='$userSkill',enabled=false}]"
```

3. 在技能选择器核对显示名 **Academic Writing Workflow V2.2.0** 和本项目内的路径。新项目可用 `$academic-writing-workflow 从 Stage 1 检查作业要求、评分标准和 AI 许可。` 续接时给出现行主稿、最近一次批准的决定以及未结问题。结束这一项目的会话即可结束此次独立使用。

## 七阶段

| 阶段 | 产出 |
|---|---|
| 1 作业与合规审查 | 可追溯的要求、许可与缺件 |
| 2 要求与评分矩阵 | 每题的作答动作和可检查标准 |
| 3 证据与研究 | 可定位的证据、假设和计算输入，判断 Gate A |
| 4 论证与结构设计 | 作者认可的核心判断、论证与依赖，判断 Gate B |
| 5 中文工作稿 | 在作业许可范围内逐题逐段工作，记录作者与 AI 的贡献 |
| 6 英文学术写作与审核 | 核对译写许可、语义、数字、引文及字数 |
| 7 最终文档与提交审核 | 检查实际产物和披露，判断 Gate C，交给作者完成最终确认和提交 |

轻量路径可在一条回复中完成相关的小问。完整路径用于可能改变核心结论、数值、关卡或多个章节的任务。每条路径都沿用适用的质量关卡。单个段落的日常进度可以简短，正式退出时提供完整交接。

## 示例与验证

[从作者判断开始的虚构示例](examples/author-led.md) · [版本变更](CHANGELOG.md) · [实际测试报告](TEST-REPORT.md) · [发布范围](PUBLICATION.md)

Skill 的入口、阶段操作、治理、路由与退出格式均在安装文件夹内，可单独复制使用。语言编辑仅在规则许可时使用。作者保留真实的证据、AI 使用与披露记录。
