# management-paper · 管理学论文写作与修改
一篇好的论文，应该结构合理、逻辑清晰、内容充实、格式规范、文笔流畅，本skill基于一位资深管理学教授的论文指导讲课录音，整理而成，能够从上面几个维度进行全面的指导和修改建议。

本skill已用研究生论文写成的小论文进行测试验证，能够提出具体深入的建设性修改建议，大大提高论文水平，被教授本人大力认可👍

如果这个 Skill 对你有帮助，欢迎点个 Star⭐

## 安装
手动安装
```
1. [点击下载 Skill 压缩包](https://github.com/HeJian358/management-paper-skill/archive/refs/heads/main.zip)，或点击本页面右上方的 **Code → Download ZIP**。
2. 解压后，将包含 `SKILL.md` 和 `references` 的文件夹重命名为 `management-paper`。
3. 将文件夹放入所使用的 Agent 的 Skills 目录。
```
或 在终端输入以下命令
```
npx skills add HeJian358/management-paper-skill --skill management-paper --global
```
或 把下面的话直接发送给Agent
```
请从 https://github.com/HeJian358/management-paper-skill
安装 management-paper，供当前用户在所有项目中使用。
保留 SKILL.md 和完整的 references 目录。
安装后检查能否调用。若已安装同名版本，请先告诉我，不要覆盖。
```

## 四种用法

提供论文（修改/诊断/审稿/写作）或提供写论文需要的材料（写作），输入 `/management-paper` +想要的用法 就可以了。

| 输入 | 用途 |
| --- | --- |
| `/management-paper 诊断` | 发现论文问题，说明怎么改。 |
| `/management-paper 修改` | 直接改稿，简要说明重要改动。 |
| `/management-paper 写作` | 根据已有研究材料起草论文或指定章节。 |
| `/management-paper 审稿` | 模拟期刊审稿，评价研究贡献和证据，给出处理建议。 |

如果只想改一部分，补上范围即可，比如 `/management-paper 修改引言`。

如果 Agent 支持自动调用 Skill，也可以直接说“帮我审稿”。不支持斜杠命令时，也可以说“用 management-paper 审稿”。

## 关于论文结构

文献综述一定要单独成节吗？如果引言已经交代了前人做过什么、还有什么问题值得研究，再写一节可能只会重复。反过来，即使单列了一节文献综述，读者也可能依然看不出本文为什么值得做。

这个skill更关心一篇论文完成了哪些必要的论证。至于分几节、写几段、用什么句式，作者可以有很大的自由。

## 使用前请留意

改稿后，尤其要核对 AI 新增的事实、引文和方法细节,小心ai的幻觉。
遇到“图表缺失”的提示，也请先确认 Agent 能否读取文档中的内嵌图表。

欢迎在 Issues 里分享误判或漏判的例子。请先隐去个人信息，避免公开未发表的稿件。
