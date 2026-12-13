# jlpt-n3-learn-skill

日语 N5-N3 学习工作流

## Gemini Notebook

学习一课流程：

Gemini Notebook 添加来源：

- [gemini-notebook-skill/SKILL.md](gemini-notebook-skill/SKILL.md)
- OriginNote/ 下的一课笔记，比如 [OriginNote/22.授受表达.md](OriginNote/22.授受表达.md)

开始学习提示词：

```
使用SKILL.md技能，教会我22，一条一条语法教学
```

```
一条一条语法教我，然后输出翻译题让我做。我做完后批改，不要进入下一条语法，我说进入下一条语法才进入下一条。
```

继续练习提示词：

```
这个语法不熟，继续测试，不要进入下一个语法
```

## Workbuddy

将 [workbuddy-skill/jlpt-quiz-coach/](workbuddy-skill/jlpt-quiz-coach/) 技能添加到 Workbuddy

选择一个包含 OriginNote/ 笔记的工作区，然后调用技能即可开始练习：

```bash
/jlpt-quiz-coach 用23那篇出题
```

重复测试，回复“再来一轮”即可

- 推荐模型：DeepSeek-V4.1-Flash-1017
- 思考强度：高