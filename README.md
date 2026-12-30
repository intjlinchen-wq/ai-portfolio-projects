# AI 应用作品集：双模型评测 × 岗位匹配智能体

两个面向「模型评测 / AI 评估 / 数据治理 / 智能体流程 / 知识库运营」实习的真实可复现项目。不是概念方案：评测报告基于 50 条真实模型回答；智能体基于 11 条有原始链接的岗位快照，在 Coze 上真实配置、测试并发布。

| 项目 | 核心产出 | 直接打开 |
| --- | --- | --- |
| 01 大模型输出评测 | 25道中文题 × 豆包/DeepSeek = 50条真实回答；四维量表；Excel工作簿、Markdown报告、Word/PDF、bad case清单、可复算脚本 | [评测项目说明](llm-evaluation/README.md) · [在线可读报告](llm-evaluation/REPORT.md) · [Excel工作簿](llm-evaluation/evaluation_results.xlsx) · [PDF](llm-evaluation/大模型输出评测报告.pdf) |
| 02 芜湖IT实习岗位匹配助手 | 真实岗位知识库、v3系统提示词、9轮多轮调试记录、Coze Agent Store已发布；诚实标注额度与保留问题 | [智能体项目说明](wuhu-job-assistant/README.md) · [在线体验](https://www.coze.com/store/agent/7724982706267029509?bot_id=true) · [提示词](wuhu-job-assistant/prompts/system_prompt.md) · [调试记录](wuhu-job-assistant/docs/调试记录.md) |

## 一眼看结果

### 项目一：两款产品的默认体验快照，不是模型总排名

![双模型评测结果总览](llm-evaluation/assets/score_overview.png)

- 评测日：2026-12-30（Asia/Shanghai）；豆包桌面端“快速”模式 vs DeepSeek 网页端默认对话；两者均带自动检索/默认工具，未手动切模型参数，页面不显示可写入报告的稳定版本号，所以只标识产品入口与日期。
- 量表：准确性、无幻觉、指令遵从、可读性，各0–2分，单条8分，单模型满分200分。四维等权相加，没有一票否决。
- **DeepSeek 199/200（均分7.96，24题满分）；豆包196/200（均分7.84，22题满分）**。本样本差3分，不是统计显著排名。
- **确认的编造式幻觉：0/50**。不是隐瞒问题，而是本题集事实项较常规、两个入口都有检索能力，形成高分天花板；如实报告0，不强行造bug。
- 共4条部分扣分回答：豆包R09复杂工程递推数值核验错误+公式转义异常（准确/可读各失1）；豆包R14把5个百分点说成5%；豆包I25未遵守“三行不换行”；DeepSeek F07对一个虚构公司的未知事实正确拒绝，但附带大量真实但无关公司/信用代码，旁支造成可读性失焦。它们都不是“编造式幻觉”。
- 复现资产：
  - [REPORT.md](llm-evaluation/REPORT.md)（GitHub直接渲染的完整文字报告）、[大模型输出评测报告.docx](llm-evaluation/大模型输出评测报告.docx)、[大模型输出评测报告.pdf](llm-evaluation/大模型输出评测报告.pdf)
  - [evaluation_results.xlsx](llm-evaluation/evaluation_results.xlsx)：说明、评分明细、统计看板（含原生图表）、BadCase清单、题目设计、评分标准
  - [raw/responses.jsonl](llm-evaluation/raw/responses.jsonl)、[raw/clipboard](llm-evaluation/raw/clipboard)、[scores.json](llm-evaluation/scores.json)、[prompts.json](llm-evaluation/prompts.json)
  - [tools/](llm-evaluation/tools/)：采集后重建/校验/统计/生成工作簿与报告；运行说明与局限见[项目README](llm-evaluation/README.md)。
- 必须如实说明的边界：两产品首轮F01曾只通过界面抽取而未复制原文，后来双方均重发原题并保存剪贴板纯文本，报告以重采文本计分；最终分数来自单人评分，无第二评分者或盲评，抽查公开资料核对事实。完整局限在报告第7节。

### 项目二：推荐宁缺毋滥，而不是每次凑满3个

**已发布公开链接：** <https://www.coze.com/store/agent/7724982706267029509?bot_id=true>

![Coze公开智能体页面](wuhu-job-assistant/assets/coze_public_page.png)

![Coze发布结果Success](wuhu-job-assistant/assets/coze_published.png)

- 真实公开岗位页面快照共 **11条**（J01–J11，含1条见习单列），原始URL、平台字段、正文摘要、资料冲突都进知识库；未披露薪资不估算。
- RAG排障不是停留在“提示词万能”：用小模型时反复出错；查看Coze Debug发现top_k10漏了J06且模型已有J11却误称硕士，于是**升GPT-4o、把提示词迭代到v3、把知识库重组为10个岗位段并增加J06字段派生检索别名**。
- 最终主回归真实回答：对于“计算机本科、2027届、每周5天、6个月、无项目经验、低门槛、期望4000”，**只推荐J07和J06，明确拒绝凑第三个**；不推荐J04（仅2026届）、J08（正文3年经验冲突）、J02/J03/J05（硕士）、J01（要求10个月）、J11（还缺特种作业证）、J10（见习不是实习）；薪资只引用J04明确的3000元且说明无法确认达到4000。完整原文与逐项评分见[最终回归](wuhu-job-assistant/tests/final_regression_T09.md)，9轮轨迹见[测试矩阵](wuhu-job-assistant/tests/test_matrix.md)。
- 未把保留项藏起来：最终模型仍对J09“页面标1个月低于用户6个月”做了偏保守处理；“适合无项目经验”措辞是编辑推断不是招聘方承诺；公开链接商店页面HTTP200且真实打开可见已发布，但作者账号免费积分在公开页冒烟时已提示日额度耗尽，**公开页匿名/自带积分的成功回复没有拿到证据**。本作品集只声称完成了真实配置、多轮Preview测试和真实发布，不声称生产就绪或无额度限制。

## 建议的简历写法（只写实际做的事）

**大模型输出评测项目（2026.12，独立完成）**

- 自建25道中文题（事实8/逻辑推理8/指令遵守9），对豆包桌面端与DeepSeek网页端各独立提问，保存50条原始回答及50份纯文本证据，建立可追溯评测语料。
- 设计准确性、无幻觉、指令遵从、可读性四维0–2分锚定标准，逐条给出评分依据与bad case；识别数值核验/单位错误/格式违规/旁支冗余4类问题，并用统计表、报告和Excel看板呈现。
- 如实报告样本高分天花板及0条编造式幻觉，不夸大模型差异；自动化重建与一致性校验保证原始证据可复算。

**芜湖IT实习岗位匹配智能体（2026.12，独立完成）**

- 从公开职位详情整理11条芜湖IT实习/意向岗位快照，结构化学历、专业、届别、证书、到岗时长、薪资和原始链接，标记硕士门槛、3年经验冲突、招聘人数口径冲突等，生成可检索知识库。
- 在Coze用知识库+RAG搭建岗位匹配智能体，设计硬门槛优先、宁缺毋滥、未披露不猜测的提示词；通过9轮真实对话定位薪资臆测、冲突岗误推、top_k漏召回等，升级模型并把知识分段重组至可覆盖全部岗位，最终主回归仅推荐真实符合岗位。
- 真实发布至Coze Agent Store并保留发布截图；如实记录公开演示的积分依赖与剩余局限。**未微调模型权重，未虚构运行成效。**

> 简历里不要写真实姓名、手机号、邮箱等不需要的信息；GitHub用户名主页已可见是另一回事。上面的日期和数字均可从仓库产物复核。

## 快速本地验收

```powershell
# 建议 Python 3.12+，依赖：Pillow、python-docx、openpyxl、XlsxWriter、reportlab（生成报告时）
cd ai-portfolio-projects/llm-evaluation
python tools/verify_artifact.py

# 智能体知识库生成（仅标准库）
cd ai-portfolio-projects/wuhu-job-assistant
python tools/build_kb.py
```

也可以直接看：

- 评测：[Markdown报告](llm-evaluation/REPORT.md) · [Excel](llm-evaluation/evaluation_results.xlsx) · [Word](llm-evaluation/大模型输出评测报告.docx) · [PDF](llm-evaluation/大模型输出评测报告.pdf)
- 智能体：[README含事实、配置、迭代与局限](wuhu-job-assistant/README.md) · [公开入口](https://www.coze.com/store/agent/7724982706267029509?bot_id=true) · [最终回归原文](wuhu-job-assistant/tests/final_regression_T09.md)

## 面试能讲清楚的边界

1. **不是同模型同参数对照实验**：评测是产品默认体验快照；两入口带有检索/思考默认行为，不能推断底层权重差异。
2. **不是微调或自训练**：本项目工作是评测设计、样本采集、量表/证据、坏例归因、知识库整理、提示词迭代、RAG配置与发布。
3. **0编造式幻觉≠所有回答正确**：本次仍有4条局部扣分；分数接近满分说明区分度有限，不宣称统计显著。
4. **不是实时招聘系统**：岗位为公开页面单日快照，可能变动；简历/技能建议是编辑整理，非招聘方承诺。
5. **不是生产级评测平台**：单人评分、单次采样，外部额度/可用性有影响；下一步才是用代码硬过滤、扩大样本、重复多样本/双评、匿名访问监控。
