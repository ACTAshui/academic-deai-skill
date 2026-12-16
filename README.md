# 学术写作去 AI 味 · academic-deai

一个用于中英文论文和科研报告的 Codex Skill。它根据作者批注和上下文修改套话、过度自辩和数字堆砌，保留研究条件、关键数据和例外。

[查看完整指令](skills/academic-deai/SKILL.md) · [阅读 7 组改写示例](skills/academic-deai/references/examples.md) · [下载 Skill 压缩包](https://github.com/ACTAshui/academic-deai-skill/releases/latest/download/academic-deai.zip)

## 看一处修改

**原稿**

> 需要特别强调的是，本研究并无意声称新方法在所有环境中均具有优势。对于干燥试样，新方法的平均绝对误差由基线的 0.8 mm 降至 0.5 mm。在浸水试样上，两种方法均为 0.9 mm。总体而言，新方法表现出卓越的优越性。

**改稿**

> 在干燥试样上，新方法将平均绝对误差从 0.8 mm 降至 0.5 mm。浸水后，两种方法的平均绝对误差均为 0.9 mm。

这组虚构数据里，浸水结果决定了结论的适用范围。把它写清楚，开头的辩解和结尾的评价就都可以删掉。

## 安装

把下面这句话发给 Codex。

```text
请用 $skill-installer 从 https://github.com/ACTAshui/academic-deai-skill/tree/main/skills/academic-deai 安装 academic-deai。
```

也可以下载上方压缩包，解压后把整个 `academic-deai` 文件夹放进 `~/.codex/skills/`。如果设置了 `CODEX_HOME`，使用该目录下的 `skills/`。确认文件层级为 `skills/academic-deai/SKILL.md`。重启 Codex 后在新对话中调用。

## 使用

### 直接改一段

```text
$academic-deai 去掉下面这段的 AI 腔和防御性写作。保留数据、引文和适用条件，只给我改好的正文。

[粘贴原文]
```

### 按自己的批注改全文

```text
$academic-deai 以修订稿为底稿，学习我在样稿里的删改习惯，样稿保持原样。逐条处理批注并检查全文同类问题。精简图表标题，把结果和有依据的机理解释写到对应正文。文末另列需要我核实的地方。
```

### 修改英文结果段

```text
$academic-deai Edit the Results section in English. Keep the comparison groups, units, uncertainty and exceptions. Use the figure references next to the observations they support. Return only the revised prose.
```

## 可直接复制的精简指令

> 按作者原意修改下面的学术文字。保留已经准确自然的句子，删去空泛评价、重复总结和预先替自己辩解的话。把必要限制写进它所约束的结论。结果段选出能改变判断的数据，写清比较对象、条件、差异和例外。有对照证据再解释原因，证据不足就写观察。图题简短，分列子图，分析放在相应正文。保留数值、单位、公式、引文和推断强度。不要补造数据、机理或文献。直接给出改稿。

本项目聚焦写作质量。它不判断文本来源，不承诺 AI 检测分数，也不替代作者对数据、引文及披露要求的核查。
