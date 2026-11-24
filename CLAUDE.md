# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **AI Agent Testing Skills Collection** (测试技能集合) for iFlow CLI, containing **33+ specialized skills** that automate the software testing lifecycle—from requirements analysis to test execution.

**Key Documentation**: [AGENTS.md](AGENTS.md) contains complete skill descriptions, workflows, and usage examples.

## Skill Inventory (33 Skills)

| Skill | Purpose | Key Scripts/Resources |
|-------|---------|----------------------|
| `doc-requirements-extractor` | Extract requirements from Excel/PDF/PNG/Word/TXT | references/ |
| `dialog-requirements-refiner` | Conversational requirements, EPIC decomposition | references/ |
| `requirements-orchestrator` | Full requirements orchestration (Agent dispatch) | — |
| `testcase-planner` | Test planning (ITEM/POINT hierarchy) | parse_plan.py |
| `testcase-generator` | Generate test cases (Markdown/Excel/XMind) | validate.py, to_excel.py, testcase_to_xmind.py |
| `doc-based-testcase-generator` | Generate cases from PRD/interface docs | — |
| `test-effort-estimator` | Test effort estimation + Excel report | generate_excel.py |
| `webapp-testing` | Playwright-based web testing | with_server.py |
| `agent-browser` | Browser automation CLI | npx agent-browser |
| `lanhu-design` | Lanhu/Axure prototype analysis | MCP Server |
| `skill-creator` | Create and evaluate skills | run_eval.py, quick_validate.py |
| `darwin-skill` | Autonomous skill optimizer (hill-climbing + eval) | run_eval.py |
| `ui-ux-pro-max` | UI/UX design intelligence | 50+ styles, 161 palettes |
| `theme-factory` | Apply themes to slides/docs | 10 preset themes |
| `doc-coauthoring` | Documentation collaboration | — |
| `huashu-nuwa` | Distill thinking frameworks into Skills | examples/ |
| `prompt-engineer` | Prompt engineering and optimization | references/ |
| `xlsx` | Excel processing | recalc.py |
| `pdf` | PDF processing | pypdf, pdfplumber |
| `pptx` | PPT processing | thumbnail.py, markitdown |
| `github-discover` | GitHub search + daily trending repo → blog post generator | github_api.py, daily_discover.py |
| `zentao-bug-submitter` | 禅道 Bug 自动提交（REST API v1） | zentao_client.py |
| `browser-use` | CDP browser automation (crawl/test/screenshot/form) | browser-use CLI |
| `ai-agent-testing` | AI Agent behavior/planning/security boundary testing | prompts/ |
| `prompt-testing` | Prompt quality evaluation and boundary testing | prompts/ |
| `prompt-injection-testing` | Prompt injection attack detection | prompts/ |
| `performance-test-jmeter` | JMeter performance test plans and reports | performance-test-jmeter.md |
| `capacity-planning-analysis` | Capacity planning and bottleneck analysis | capacity-planning-analysis.md |
| `mobile-testing` | Mobile app functional and compatibility testing | mobile-testing.md |
| `security-testing` | Security scanning and penetration testing workflow | security-testing.md |
| `performance-test-k6` | k6 performance test plans and scripts | prompts/ |
| `dev-environment-setup` | Development environment configuration and installation | env_catalog.md |
| `environment-cleanup` | System environment organization and disk cleanup | report-template.html |
| `embedded-test-environment-setup` | Embedded test environment setup via multi-number SOP | environment_setup.md |

## Common Development Commands

### Python Environment

```bash
# Install dependencies
pip install pandas openpyxl python-docx playwright pypdf pdfplumber

# Install Playwright browsers
playwright install chromium

# Verify installation
python -c "import pandas, openpyxl, docx, playwright"
```

### Test Case Generation Workflow

```bash
# Validate test case format (single file)
python testcase-generator/scripts/validate.py --single "test-case/{ITEM}/{POINT}.md"

# Validate entire directory
python testcase-generator/scripts/validate.py "test-case/"

# Check for duplicates
python testcase-generator/scripts/validate.py "test-case/" --check-duplicates

# Export to Excel
python testcase-generator/scripts/to_excel.py "test-case/" -o "test-case/export.xlsx"

# Export to XMind
python testcase-generator/scripts/testcase_to_xmind.py "test-case/"
```

### Web Application Testing

```bash
# Run tests with server lifecycle management
python webapp-testing/scripts/with_server.py --server "npm run dev" --port 5173 -- python your_test.py

# Multiple servers (backend + frontend)
python webapp-testing/scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python your_test.py
```

### Browser Automation

```bash
agent-browser open https://example.com
agent-browser snapshot -i
agent-browser click @e1
agent-browser fill @e2 "text"
```

### Skill Evaluation (skill-creator)

```bash
# Run evaluation
python skill-creator/scripts/run_eval.py

# Aggregate benchmark results
python -m skill-creator.scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>

# Generate eval viewer report
python skill-creator/eval-viewer/generate_review.py <workspace>/iteration-N --skill-name "my-skill"

# Package skill
python -m skill-creator.scripts.package_skill <path/to/skill-folder>
```

### Excel Processing

```bash
python xlsx/scripts/recalc.py file.xlsx
```

### PPT Processing

```bash
python -m markitdown presentation.pptx
python pptx/scripts/thumbnail.py presentation.pptx
```

## Project Structure

```
qa-skills/
├── agent-browser/              # 浏览器自动化 (npx agent-browser)
├── requirements-orchestrator/       # 需求分析全流程编排
├── doc-based-testcase-generator/  # 文档驱动用例生成
├── doc-coauthoring/            # 文档协作
├── huashu-nuwa/                # 女娲造人：人物思维蒸馏
├── lanhu-design/               # 蓝湖设计稿分析 (MCP Server)
├── pdf/                        # PDF 处理
├── pptx/                       # PPT 处理
├── prompt-engineer/            # Prompt 工程
├── skill-creator/              # 技能创建与评估
├── darwin-skill/               # Skill 自动优化与评分
├── test-effort-estimator/      # 测试工作量评估
├── testcase-generator/         # 测试用例生成
├── testcase-planner/           # 测试规划
├── theme-factory/              # 主题工厂
├── ui-ux-pro-max/             # UI/UX 设计智能
├── webapp-testing/             # Web应用测试 (Playwright)
├── xlsx/                       # Excel 处理
├── github-discover/            # GitHub 搜索 + 每日热榜文章生成
├── browser-use/                # CDP 浏览器自动化（爬取/截图/表单交互/测试）
├── ai-agent-testing/           # AI Agent 行为/规划/安全边界测试
├── prompt-testing/             # Prompt 质量评估与边界测试
├── prompt-injection-testing/   # Prompt 注入攻击检测与安全测试
├── performance-test-jmeter/    # JMeter 性能测试方案与报告
├── capacity-planning-analysis/ # 容量规划与瓶颈分析
├── mobile-testing/             # 移动端功能与兼容性测试
├── security-testing/           # 安全扫描与渗透测试流程
├── performance-test-k6/        # k6 性能测试方案与脚本
├── dev-environment-setup/      # 开发环境配置与安装
├── environment-cleanup/        # 系统环境整理与磁盘清理
├── embedded-test-environment-setup/ # 嵌入式测试环境搭建（多编号 SOP）
├── zentao-bug-submitter/       # 禅道 Bug 自动提交（REST API v1）
├── AGENTS.md                   # Agent 指南
├── CLAUDE.md                   # Claude Code 指南
├── .agents/                    # 从外部仓库安装的技能（zentao-cli、zentao-tour、release）
└── .claude/                    # claude-cli 安装的插件技能
```

### Skill Organization

Each skill follows a consistent structure:

```
skill-name/
├── SKILL.md              # Required: Skill definition with YAML frontmatter
├── references/           # Optional: Documentation loaded on demand
├── scripts/              # Optional: Executable Python scripts
├── templates/            # Optional: Template files
├── assets/               # Optional: Resources (icons, fonts)
├── examples/             # Optional: Example code
└── LICENSE.txt          # Optional: License file
```

**SKILL.md Frontmatter**:
```yaml
---
name: skill-name
description: When to trigger and what it does
allowed-tools: Read, Write, Bash  # Optional
---
```

### Three-Level Loading System

Skills use progressive disclosure to manage context:

1. **Metadata** (name + description) - Always in context (~100 words)
2. **SKILL.md body** - Loaded when skill triggers (<500 lines ideal)
3. **Bundled resources** - Loaded as needed (references/, scripts/)

### Key Skills and Their Roles

| Skill | Purpose | Key Scripts |
|-------|---------|------------|
| `testcase-generator` | Generate structured test cases from test points | `validate.py`, `to_excel.py`, `testcase_to_xmind.py` |
| `testcase-planner` | Create test plans (ITEM → POINT hierarchy) | `parse_plan.py` |
| `doc-requirements-extractor` | Extract requirements from Excel/PDF/PNG/Word | — |
| `requirements-orchestrator` | Orchestrate full requirements analysis workflow | — |
| `agent-browser` | Browser automation via CLI | Uses `npx agent-browser` |
| `webapp-testing` | Playwright-based web app testing | `with_server.py` |
| `skill-creator` | Create and evaluate new skills | `run_eval.py`, `aggregate_benchmark.py` |
| `test-effort-estimator` | Estimate testing effort | `generate_excel.py` |
| `lanhu-design` | Analyze Lanhu/Axure prototypes | Uses lanhu MCP Server |
| `ui-ux-pro-max` | UI/UX design intelligence | 50+ styles, 161 palettes |
| `theme-factory` | Theme application for slides/docs | 10 preset themes |
| `doc-coauthoring` | Documentation collaboration | — |
| `huashu-nuwa` | Distill thinking frameworks | examples/ |
| `prompt-engineer` | Prompt optimization | references/ |
| `xlsx` | Excel operations | recalc.py |
| `pdf` | PDF operations | pypdf |
| `pptx` | PPT operations | thumbnail.py |

### Test Case Format (Text Protocol v0.2)

Test cases follow a strict Markdown format:

```markdown
## [P0] Test case title
[Test type] Function
[Precondition] User logged in
[Steps] 1. Open page. 2. Click button.
[Expected] 1. Show success message.
```

**Priority**: P0 (core positive), P1 (basic positive), P2 (core exception), P3 (boundary/low frequency)

**Test Types (12 enum values)**: 功能, 兼容性, 易用性, 性能, 稳定性, 安全性, 可靠性, 效果（AI类）, 效果（硬件器件类）, 可维护性, 可移植性, 埋点

### Complete Testing Workflow

```
1. Requirements → 2. Test Planning → 3. Test Case Gen → 4. Execution → 5. Reporting

doc-requirements-extractor/      testcase-planner/      testcase-generator/     webapp-testing/
requirements-orchestrator/                              scripts/validate.py
                                                   scripts/to_excel.py
                                                   scripts/testcase_to_xmind.py
```

### Complete Skill Categories

**Testing Skills (Core)**:
- doc-requirements-extractor, dialog-requirements-refiner, requirements-orchestrator
- testcase-planner, testcase-generator, doc-based-testcase-generator
- test-effort-estimator, webapp-testing

**Browser & Automation**:
- agent-browser (npx agent-browser)
- browser-use (CDP automation)

**Design & Documentation**:
- lanhu-design, ui-ux-pro-max, theme-factory
- doc-coauthoring, prompt-engineer

**Quality Assurance Extensions**:
- ai-agent-testing, prompt-testing, prompt-injection-testing
- performance-test-jmeter, performance-test-k6
- capacity-planning-analysis, mobile-testing, security-testing
- zentao-bug-submitter, github-discover
- embedded-test-environment-setup, environment-cleanup, dev-environment-setup

**Skill Engineering**:
- skill-creator, darwin-skill

**File Processing**:
- xlsx, pdf, pptx

**Advanced / Distillation**:
- huashu-nuwa (人物思维蒸馏)

## Working with Scripts

**Important**: Scripts in `scripts/` directories are designed to be used as black-box utilities. Always run with `--help` first rather than reading the source:

```bash
python <skill>/scripts/<script>.py --help
```

This keeps the context window clean—these scripts handle complex workflows reliably without needing to be understood in detail.

## Dependencies

- **Python**: 3.10+
- **Core Libraries**: pandas (Excel), openpyxl (Excel I/O), python-docx (Word), playwright (browser automation), pypdf (PDF), pdfplumber (PDF tables)
- **Browser**: Chromium (via Playwright)
- **CLI Tools**: agent-browser (Node.js)

## Environment Variables

### agent-browser
- `AGENT_BROWSER_ENCRYPTION_KEY` - Encryption key for auth vault
- `AGENT_BROWSER_HEADED` - Enable visual browser mode
- `AGENT_BROWSER_DEFAULT_TIMEOUT` - Default timeout

### lanhu-design (Lanhu MCP Server)
- `LANHU_COOKIE` - Blue Lake platform authentication (configured in `.claude/settings.json`)

### github-discover
- `GITHUB_TOKEN` - GitHub API token (optional, rate limit 5000/hr)

### zentao-bug-submitter
- `ZENTAO_URL`, `ZENTAO_ACCOUNT`, `ZENTAO_PASSWORD` / `ZENTAO_TOKEN`
- `ZENTAO_VERIFY_SSL` - Set to `0` for self-signed certs

### browser-use
- `BROWSER_USE_API_KEY` - Browser Use Cloud API key (remote browser)
- `BH_DOMAIN_SKILLS` - Enable domain-level skills (`1`)
- `BH_AGENT_WORKSPACE` - Custom workspace path
