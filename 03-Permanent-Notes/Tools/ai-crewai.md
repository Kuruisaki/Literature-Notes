---
type: permanent
subtype: tool
source: web
status: 🟢成熟
created: "2026-12-07"
tags: [CrewAI, agent, workflow, Python]
domain: [人工智能, 软件工程]
related-concepts: ["[[ai-agent_vs_script|Agent 执行与脚本自动化]]"]
---

# CrewAI 如何组织智能体协作

CrewAI 是一个开源 Python 框架。它用 **Crew** 把角色、工具和任务组织成一个能交付结果的团队，用 **Flow** 把团队接入应用流程。以撰写技术博客为例，研究员和作者在 Crew 内分工。若还要根据引用检查结果决定交稿或退回补证，就可以把这条规则写进 Flow。[官方项目说明](https://pypi.org/project/crewai/) · [Flows](https://docs.crewai.com/v1.15.50/en/concepts/flows)

## 一个 Crew 怎样完成一篇文章

菜鸟教程用“Python 数据清洗”演示两项任务。研究员先整理缺失值、重复记录等问题及处理方法，作者再根据研究报告写入门文章。沿着一次执行看，几个核心对象各有明确作用。[菜鸟教程原例](https://www.runoob.com/ai-agent/crewai-agent.html)

| 对象 | 在例子中负责什么 |
| --- | --- |
| Agent（智能体） | 研究员和作者可以使用同一个语言模型。两者用 `role`、`goal`、`backstory` 说明职责、目标和背景，各自能调用的外部能力由工具配置决定。 |
| Task（任务） | 研究任务交付报告，写作任务交付文章。`description` 描述要做的事，`expected_output` 描述交付物。直接定义任务时应提供这两个字段。 |
| Process（执行方式） | 例子采用 `Process.sequential`。团队按任务列表先研究、后写作；写作任务用 `context=[research_task]` 明确选取研究报告作为上下文。 |
| Crew（团队） | 汇集成员、任务及执行方式。调用 `crew.kickoff()` 后，返回的 `CrewOutput` 既有最终文本，也保留各任务的输出。 |

下面是任务交接的 Python 片段。假定已创建研究员 `researcher`、作者 `writer` 并配置可用模型，`material` 是调用方准备好的资料文本。这个改写直接提供研究材料，便于看清信息从哪里进入团队。

```python
from crewai import Crew, Process, Task

research_task = Task(
    agent=researcher,
    description="阅读给定资料，提取每种数据质量问题及其处理依据。资料：{material}",
    expected_output="一份清单，每项包含问题、处理办法及对应的资料原句。",
)
write_task = Task(
    agent=writer,
    description="根据研究清单写一篇入门文章，为每种处理办法说明适用条件。",
    expected_output="一篇按数据质量问题分节的 Markdown 文章。",
    context=[research_task],
)
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task],
    process=Process.sequential,
)
result = crew.kickoff(inputs={"material": material})
```

这次执行留下两个可检查的结果。若文章把“删除重复行”写成了普遍规则，可以先看 `result.tasks_output[0].raw` 中的研究清单，再看 `result.raw` 中的文章，判断适用条件是在哪一步丢失的。即使两个角色都关闭 `allow_delegation`，上述交接也能成立。该开关控制智能体能否在执行时把工作委托给其他成员，任务上下文则由 `context` 指定。[Agents](https://docs.crewai.com/v1.15.50/en/concepts/agents) · [Tasks](https://docs.crewai.com/v1.15.50/en/concepts/tasks) · [Crews](https://docs.crewai.com/v1.15.50/en/concepts/crews)

## 何时使用层级协作，何时引入 Flow

| 工作中的决定 | 对应机制 | 博客例子 |
| --- | --- | --- |
| 谁先做、谁接手，设计时已经清楚 | `Process.sequential` 按列表推进，可显式指定上游任务输出 | 研究员先交报告，作者随后成稿 |
| 需要在运行时决定由谁补充材料、谁复核 | `Process.hierarchical` 由管理者分派并审核工作，需要配置 `manager_llm` 或 `manager_agent` | 管理者读到资料缺口后，把补证工作交给合适的成员 |
| 下一步取决于可写成代码的条件 | Flow 用 `@start()` 标记入口，`@listen(...)` 响应上一步完成，`@router(...)` 根据结果选择分支 | 用 Python 检查引用编号是否存在于来源清单，把缺失项存入 `self.state`，有缺项时走补证分支 |

选型时可以先问“谁有依据做这个决定”。固定的检查规则可直接写进 Python。需要阅读材料、权衡其相关性的部分可以交给 Agent。让 Flow 的一个步骤调用 Crew，就能保留明确的交稿条件，同时让团队自行完成资料整理。[Processes](https://docs.crewai.com/v1.15.50/en/concepts/processes) · [Flows](https://docs.crewai.com/v1.15.50/en/concepts/flows)

## 阅读教程时值得核对的细节

- **框架依赖。** 菜鸟教程把 CrewAI 描述为基于 LangChain 构建。CrewAI 项目方将核心框架列为独立实现；复用教程中的集成代码时，按所选模型和工具核对额外依赖。[项目方在 PyPI 的说明](https://pypi.org/project/crewai/)
- **异步执行。** 官方 `Process` 枚举列出 `sequential` 和 `hierarchical`。需要让相互独立的任务异步执行时，可在 Task 上设置 `async_execution=True`；依赖多项结果的汇总任务应通过 `context` 指明上游。[Process 源码](https://raw.githubusercontent.com/crewAIInc/crewAI/main/lib/crewai/src/crewai/process.py) · [Tasks](https://docs.crewai.com/v1.15.50/en/concepts/tasks)
- **“研究员”能获取哪些资料。** 教程的第一个 Python 示例给研究员设置了检索目标，但代码里没有为它配置搜索工具。若文章要引用最新资料，应提供可追溯的输入，或接入检索工具并保留出处。`expected_output` 能说明要给出引用；若还要自动检查引用编号，可以用函数型 `guardrail` 核验。编号检查通过之后，结论是否得到原文支持仍需逐项核读。[Agents](https://docs.crewai.com/v1.15.50/en/concepts/agents) · [Task Guardrails](https://docs.crewai.com/v1.15.50/en/concepts/tasks#task-guardrails)
- **项目目录随版本变化。** 教程展示的 `agents.yaml`、`tasks.yaml` 和 `crew.py` 属于经典项目结构。在官方 v1.15.50 文档中，`crewai create crew <name>` 默认生成 `crew.jsonc` 和独立的 Agent 配置，添加 `--classic` 可生成教程所示结构。[Crews](https://docs.crewai.com/v1.15.50/en/concepts/crews)

## 知识关联与资料范围

[[ai-agent_vs_script|Agent 执行与脚本自动化]]讨论工程流程中哪些判断交给模型、哪些步骤交给脚本。CrewAI 提供了一个具体例子：研究员可以解释资料，Flow 中的 Python 函数可以逐项核对引用编号，两者的结果都能保留下来供复查。

本文以菜鸟教程《CrewAI 制作智能体》为案例，接口说明按上引 CrewAI v1.15.50 官方文档核对，并查阅项目方发布说明及 `Process` 源码。核查日期为 2026-12-07。代码片段用于解释任务交接，未调用模型实测。
