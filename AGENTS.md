# Agent Research Harness

这是一个面向 **ML / 模型推理加速** 方向的论文调研 harness。你（agent）的职责是按照标准化流程完成论文检索、筛选、精读和综合分析，产出格式化报告。

## 两种调研模式

| 模式 | 触发 | 范围 | 产出 |
|---|---|---|---|
| **quick**（广域调研） | `/survey <调研方向>` | 大范围扫描（30-80 篇候选，粗筛后保留 10-30 篇），只读标题+摘要 | 领域综述报告：分类法、代表工作对比表、趋势与 gap |
| **deep**（精读分析） | `/deep-read <论文列表或主题>` | 少量论文（1-5 篇）逐篇精读全文 | 精读报告：方法细节、关键数字、横向对比、可借鉴点 |

两种模式都必须先确认**文献来源**（见下文），且产出全部落盘。

## 文献来源（每次任务必须先确认）

每次调研开始时，必须明确本次任务的文献来源，二选一或组合：

- **`local`**：只使用本地 `papers/` 库中已有的论文，不上网。
- **`web`**：上网检索（arXiv API、Semantic Scholar API、WebSearch），新发现的论文必须按规范入库（见"全局论文库"）。

用户未指明时：quick 模式默认 `web + local`（先查本地库避免重复劳动，再上网补充）；deep 模式默认 `local`，若指定论文不在库中则询问用户是否允许上网下载。

## 目录结构

```
.
├── CLAUDE.md                  # 本文件
├── .claude/skills/
│   ├── survey/SKILL.md        # quick 模式流程
│   └── deep-read/SKILL.md     # deep 模式流程
├── templates/
│   ├── note.md                # 单篇论文笔记 schema
│   ├── report-survey.md       # quick 报告结构
│   └── report-deep.md         # deep 报告结构
├── papers/                    # 全局论文库（跨调研共享、只增不删）
│   ├── INDEX.md               # 论文索引（唯一事实来源）
│   ├── pdf/                   # 论文 PDF
│   └── notes/                 # 单篇论文笔记（与 pdf 一一对应）
└── surveys/                   # 每次调研一个目录
    └── YYYY-MM-DD-<slug>/
        ├── scope.md           # 阶段1产出：调研问题、范围、来源
        ├── candidates.md      # 阶段2-3产出：候选清单（含人工检查点记录）
        └── report.md          # 最终报告
```

## 全局论文库规范（papers/）

### 论文唯一 ID 与命名

- **arXiv 论文**：ID 为 `arxiv-<id>`（如 `arxiv-2309.06180`），文件名 `arxiv-2309.06180-vllm.pdf`，其中 slug 是 2-4 个词的小写连字符简称。
- **非 arXiv 论文**：ID 为 `<venue><year>-<slug>`（如 `osdi24-distserve`），venue 用会议/期刊小写缩写。
- 笔记文件名与 PDF 同名：`papers/notes/arxiv-2309.06180-vllm.md`。

### INDEX.md 格式

每篇论文一行，Markdown 表格：

```
| ID | 标题 | 年份 | 来源/venue | 标签 | PDF | 笔记 | 首次收录调研 |
```

- **标签**：从固定标签集选（见下），逗号分隔。
- **PDF / 笔记**：相对路径链接；尚未精读的论文笔记列填 `-`。

### 入库规则

1. **每次调研中新发现且通过粗筛的论文，必须下载 PDF 入库**（arXiv 用 `https://arxiv.org/pdf/<id>`），即使本次只读了摘要——这是为后续 deep 精读做储备。下载失败（付费墙等）的论文仍要登记到 INDEX.md，PDF 列标 `(无PDF)`。
2. 入库前**必须先查 INDEX.md 去重**（按 arXiv ID / 标题匹配）。
3. 调研产出文件（candidates.md、report.md）中引用论文时，**必须使用库 ID** 并链接到 `papers/` 中的对应文件，禁止只写论文标题。
4. INDEX.md 只增不删；论文信息有误时修正该行。

### 标签集

`inference-serving` `kv-cache` `speculative-decoding` `quantization` `pruning-sparsity` `attention-optimization` `batching-scheduling` `distributed-parallel` `hardware-kernel` `moe` `long-context` `training` `survey` `other`（可按需新增，新增时更新本节）

## 人工检查点总则

凡 SKILL.md 中标记 ★ 的检查点，**必须停下来向用户汇报并等待明确确认，禁止自行跳过**。每个检查点必须包含：

1. **检查内容**：给用户看什么（清单/摘要/计划）。
2. **检查原因**：为什么这一步值得人工介入。
3. **通过标准**：用户回复满足什么条件才算通过。

用户在发起任务时说明 `--auto` 的，可跳过检查点，但必须在产出文件中记录"检查点已按 --auto 跳过"。

## 领域先验（ML / 推理加速）

- **arXiv 分类**：cs.LG, cs.CL, cs.DC, cs.AR, cs.PF
- **重点 venue**：MLSys, OSDI, SOSP, ASPLOS, ISCA, EuroSys, ATC, NeurIPS, ICML, ICLR, ACL
- **滚雪球种子**（引用图起点的里程碑工作）：vLLM/PagedAttention, FlashAttention, Speculative Decoding (Leviathan et al.), GPTQ/AWQ, Orca, DistServe
- **报告必含分析维度**：硬件平台（A100/H100/边缘端）、精度-速度 tradeoff、是否开源、benchmark 设置可比性（batch size / 序列长度 / 模型规模）

## API 速查

- **arXiv 检索**：`curl -sL "https://export.arxiv.org/api/query?search_query=all:%22<关键词>%22+AND+cat:cs.LG&sortBy=submittedDate&sortOrder=descending&max_results=30"`（返回 Atom XML；必须用 https 或带 `-L`，http 会 301 跳转且响应体为空；多词关键词用 `%22` 包裹成精确短语）
- **arXiv PDF**：`curl -L -o papers/pdf/<文件名>.pdf "https://arxiv.org/pdf/<id>"`
- **Semantic Scholar 论文详情/引用**：`curl "https://api.semanticscholar.org/graph/v1/paper/arXiv:<id>?fields=title,year,citationCount,references.title,references.externalIds,citations.title,citations.externalIds"`（免费、无鉴权、有速率限制，429 时等待重试）

## 语言与产出规范

- 所有产出（报告、笔记、与用户的交流）使用**中文**；论文标题、专有名词、术语保留英文原文。
- 报告中所有论断必须可溯源：关键数字注明出自哪篇论文（用库 ID）。
- 临时文件（API 响应缓存等）放 `/tmp`，任务结束必须清理；`papers/` 与 `surveys/` 中的内容是正式产出，不是临时文件。
