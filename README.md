# Paper Survey Harness

一个跑在 **Claude Code**（也兼容 Codex 等支持 `AGENTS.md`/skills 的 CLI agent）里的论文调研 harness，面向 **ML / 模型推理加速** 方向。

没有 MCP server、没有 Python 依赖、没有安装步骤——整个 harness 就是一组 markdown 约定（`CLAUDE.md` + 两个 skill + 模板）。在本目录启动 agent，它就能看到完整的调研流程，并按流程产出格式化报告。

## 快速开始

```bash
cd <本仓库>
claude        # 或其他支持 AGENTS.md 的 CLI agent
```

然后二选一：

```
/survey KV cache 压缩最新进展          # 广域调研：扫一个方向，产出领域综述
/deep-read arxiv-2309.06180           # 精读：1-5 篇论文逐篇读全文，产出对比分析
```

## 两种模式

| | `/survey`（quick） | `/deep-read`（deep） |
|---|---|---|
| 适用 | 想了解一个方向的全貌 | 已锁定少量论文，要方法细节 |
| 范围 | 30-80 篇候选，粗筛后留 10-30 篇 | 1-5 篇 |
| 阅读深度 | 只读标题 + 摘要 | 逐篇全文精读 |
| 产出 | 综述报告：分类法、对比表、趋势与 gap、精读推荐 | 单篇结构化笔记 + 横向对比报告 |
| 默认文献来源 | web + 本地库 | 仅本地库（不在库则询问是否联网下载） |

典型用法是两段式：先 `/survey` 摸清一个方向并拿到"建议精读"清单，再挑几篇 `/deep-read`。

### 文献来源

每次任务开始时 agent 会确认本次用什么来源，你也可以在指令里直接指定：

```
/survey speculative decoding 进展 --source local     # 只用本地库，不上网
/survey speculative decoding 进展 --source web       # 上网检索（arXiv / Semantic Scholar / WebSearch）
```

### 人工检查点

流程中有两个必停的检查点（粗筛后的候选清单确认、精读前的清单与侧重点确认）。agent 会说明检查内容、原因和通过标准，等你确认后才继续。赶时间可以加 `--auto` 跳过，跳过记录会写进产出文件：

```
/survey moe 推理优化 --auto
```

## 产出去哪了

```
surveys/YYYY-MM-DD-<slug>/    # 每次调研一个目录
├── scope.md                  # 调研问题、范围、来源
├── candidates.md             # 候选清单 + 检索日志 + 检查点记录
└── report.md                 # 最终报告 ← 主要看这个

papers/                       # 全局论文库（跨调研共享、只增不删）
├── INDEX.md                  # 论文索引（唯一事实来源）
├── pdf/                      # 粗筛通过的论文都会下载 PDF，为日后精读储备
└── notes/                    # 精读笔记（与 PDF 一一对应，deep 模式产出）
```

所有中间产物都落盘，所以调研可中断续跑、可追溯，论文库随每次调研持续积累——下次调研相邻方向时 agent 会先查本地库，避免重复劳动。报告里的论文一律用库 ID（如 `arxiv-2309.06180`）链接到库内文件。

## 目录里的其他东西

| 路径 | 作用 |
|---|---|
| `CLAUDE.md` | harness 核心：流程规范、论文命名/入库规则、领域先验、API 速查。**想定制行为改这里** |
| `AGENTS.md` | `CLAUDE.md` 的硬链接，供 Codex 等读取（`.agents/skills` 同理软链到 `.claude/skills`） |
| `.claude/skills/survey/` | quick 模式的详细流程指令 |
| `.claude/skills/deep-read/` | deep 模式的详细流程指令 |
| `templates/` | 笔记和两种报告的结构模板，产出格式由它们决定 |

## 定制

- **换研究方向**：改 `CLAUDE.md` 的"领域先验"节（arXiv 分类、重点 venue、滚雪球种子论文、报告必含分析维度）和"标签集"节即可，流程本身领域无关。
- **调报告结构**：改 `templates/` 下对应模板。
- **PDF 版本管理**：PDF 默认被 `.gitignore` 排除（体积考虑）；想把 PDF 一起进 git，删掉 `.gitignore` 中 `papers/pdf/*.pdf` 一行。

## 注意事项

- 检索依赖 arXiv API 与 Semantic Scholar API，均免费、无需鉴权；Semantic Scholar 有速率限制，agent 遇 429 会自动等待重试。
- `papers/INDEX.md` 只增不删；发现信息错误时修正对应行，不要删行。

## License

MIT
