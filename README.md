# jlpt-n3-learn-skill

日语 N5-N3 语法学习工作流：Gemini Notebook 讲课复习，WorkBuddy 闭卷测，错题进 Anki。

注意：

- **本技能只涉及语法教学，不涉及 N3 阅读和听力**
- 1-42 的笔记来自新标日上下册
- 43–64 的笔记为新标日上下册到 N3 的补充（AI 生成：Deepseek-v4.1-flash）

## 学：Gemini Notebook

添加两个来源：

- [gemini-notebook-skill/learn/SKILL.md](gemini-notebook-skill/learn/SKILL.md)
- 一篇笔记，比如 [OriginNote/22.授受表达.md](OriginNote/22.授受表达.md)

开始学习：

```
使用SKILL.md技能，教会我22
```

讲一条，练一轮，批完停。

想巩固就说「再来一轮」，准备好了就说「进入下一条」。

| ![g1](image/g1.png) | ![g2](image/g2.png) | ![g3](image/g3.png) |
|---|---|---|
| 测试页面 | 教学页面 | Anki导出 |

## 测：WorkBuddy

把 [jlpt-quiz-coach](workbuddy-skill/jlpt-quiz-coach/) 整个目录放进 `~/.workbuddy/skills/`，打开包含 `OriginNote/` 的工作区。

```
/jlpt-quiz-coach 用43出题
/jlpt-quiz-coach 用22-30出题
/jlpt-quiz-coach 用8考量词读音
```

中译日默认一轮共 6 题。点名考读音时默认 10–12 题，写假名。题量可以指定。

答题卡不显示考点、提示或答案。交卷后逐题批改并标出笔记出处。「再来一轮」沿用笔记范围。

长答卷可能分段发送。页面提示已复制时，把答卷粘贴回当前对话发送。

| ![w1](image/w1.png) | ![w2](image/w2.png) | ![w3](image/w3.png) |
|---|---|---|
| 出题页面 | 交卷页面 | 批改页面 |

## 复习：Gemini Notebook

添加来源：

- [gemini-notebook-skill/review/SKILL.md](gemini-notebook-skill/review/SKILL.md)
- 一些笔记，比如编号 [22](OriginNote/22.授受表达.md) 到 [29](OriginNote/29.条件与限定表达.md) 的八篇

```
使用SKILL.md技能，复习22-29
```

默认随机抽 6 道中译日，每题句末只给一个日语语法提示。只写译文就可以。

语法注意点写了就批改，留空不扣分，批改时会一起回顾。