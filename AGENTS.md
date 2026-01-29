# Medical AI Agents Research - Agent Guide

This guide helps AI agents work effectively in this medical AI agents research repository.

## Project Overview

This is a research and documentation project focused on analyzing domestic and international medical AI agents. The project studies technical architectures, application scenarios, and competitive advantages of various medical AI platforms.

**Important**: This is primarily a research/documentation project with minimal code. Most work involves creating, organizing, and improving markdown documentation.

## Project Structure

```
medical-agent-research/
├── docs/
│   ├── domestic/              # Chinese medical AI agents research
│   ├── international/         # International medical AI agents research
│   ├── analysis/              # Comparative analysis and reports (planned)
│   └── gemini_deep_research/  # Deep research reports (auto-generated content)
├── scripts/
│   ├── scrapers/             # Data collection scripts (empty - planned)
│   └── utils/                # Utility functions (empty - planned)
├── data/                     # Raw research data (empty - planned)
├── requirements.txt          # Python dependencies
└── README.md                 # Project overview
```

## Documentation Organization

### Individual Agent Research Notes

When creating or updating individual agent research notes in `docs/domestic/` or `docs/international/`, follow this **standardized structure**:

```markdown
# 调研笔记：[Agent/Company Name]

## 1. 核心产品/平台
- **产品名称**: [Product Name]
- **定位**: [Positioning statement]

## 2. 核心技术
- **大模型**: [Base model used]
- **关键技术**: [Key technologies, separated by commas]

## 3. 主要临床场景
- **场景1**: [Description]
- **场景2**: [Description]

## 4. 核心优势 (USPs)
- **优势1**: [Description]
- **优势2**: [Description]

## 5. 合规与安全
- **合规性**: [Compliance status]
- **数据隐私**: [Privacy measures]
```

**Key conventions**:
- Use Chinese for agent research notes (primary language)
- Section numbering with ## 1., ## 2., etc.
- Bullet points for lists
- Bold key terms with **Markdown**
- Keep descriptions concise and factual

### Research Plans

Research plans in `docs/domestic/research_plan_domestic.md` and `docs/international/research_plan_international.md` use this structure:

1. **调研背景** (Research Background)
2. **核心调研对象** (Core Research Objects) - use tables
3. **调研维度** (Research Dimensions) - numbered lists
4. **阶段安排** (Phase Planning) - with specific timelines
5. **预期产出** (Expected Deliverables)

**Key conventions**:
- Use tables for listing research objects with columns: 厂商, 核心产品/方案, 调研重点
- Number phases chronologically
- Include specific deliverable locations (e.g., 存放于 `docs/domestic/`)

## Language and Style

### Primary Language
- **Documentation**: Chinese (Simplified) is the primary language
- Some technical terms and product names remain in English
- English used for international research notes (optional, but currently also in Chinese)

### Markdown Formatting
- Use Level 1 headers (#) for document titles
- Use Level 2 headers (##) for major sections
- Use Level 3 headers (###) for subsections
- Use tables for comparison data
- Use numbered lists for sequential items
- Use bullet points for non-sequential lists

## Dependencies

When adding Python scripts, install dependencies from `requirements.txt`:

```bash
pip install -r requirements.txt
```

Current dependencies:
- `requests` - HTTP requests for web scraping
- `beautifulsoup4` - HTML parsing
- `pandas` - Data manipulation and analysis
- `openai` - OpenAI API integration
- `python-dotenv` - Environment variable management
- `markdown` - Markdown processing

## Key Directories and Their Purpose

### `docs/domestic/`
- **Purpose**: Research notes for Chinese medical AI platforms
- **Examples**: 腾讯健康, 阿里通义, 华为云, 科大讯飞, 百度灵医
- **Naming**: Use pinyin or English names, e.g., `alibaba_tongyi.md`, `tencent_health.md`

### `docs/international/`
- **Purpose**: Research notes for international medical AI platforms
- **Examples**: Google Health, Microsoft/Nuance, Hippocratic AI, Abridge, Aidoc/Viz.ai, Corti
- **Naming**: Use English company/product names, e.g., `google_health.md`, `hippocratic_ai.md`

### `docs/analysis/`
- **Purpose**: Comparative analysis, synthesized reports, and cross-platform studies
- **Status**: Currently empty - planned for future work

### `docs/gemini_deep_research/`
- **Purpose**: Auto-generated deep research reports (likely from external AI tools)
- **Content**: Comprehensive industry analysis reports
- **Naming**: Chinese titles, e.g., `国内医疗智能体调研报告.md`, `国外医疗智能体调研报告.md`
- **Note**: These are external artifacts, not manually authored

### `scripts/scrapers/`
- **Purpose**: Data collection and web scraping scripts
- **Status**: Currently empty - planned for data collection phase
- **When to add**: When implementing automated data collection

### `scripts/utils/`
- **Purpose**: Shared utility functions for scripts
- **Status**: Currently empty - planned for future scripts
- **Examples**: Data cleaning functions, API wrappers, file I/O helpers

### `data/`
- **Purpose**: Raw data collected during research
- **Status**: Empty (excluded from git via .gitignore)
- **Note**: Add `data/.gitkeep` to preserve directory structure

## Research Content Standards

### What to Include in Agent Research

Each agent research note should cover:

1. **Core Products/Platforms**: What does the company offer? What's their market positioning?
2. **Core Technologies**: What models, frameworks, or key technologies do they use?
3. **Clinical Scenarios**: Where is it applied in healthcare? Pre-diagnosis, post-care, etc.
4. **Core Advantages (USPs)**: What makes this solution unique? Hardware integration, regulatory advantages, etc.
5. **Compliance & Safety**: Regulatory status, data privacy measures, safety controls

### Factual Accuracy

- Only include information from reliable sources (official documentation, press releases, published research)
- Avoid speculation or assumptions
- Cite sources when possible in comments or separate sections
- Keep descriptions objective and neutral

## File Naming Conventions

### Markdown Files
- Chinese platforms: Use pinyin or English transliteration, e.g., `baidu_lingyi.md`, `huawei_cloud.md`
- International platforms: Use English names, e.g., `google_health.md`, `microsoft_nuance.md`
- Research plans: Use descriptive English or Chinese names, e.g., `research_plan_domestic.md`
- Use lowercase letters with underscores instead of spaces
- Use `.md` extension for all markdown files

## Common Tasks

### Adding New Agent Research

1. Navigate to appropriate directory (`docs/domestic/` or `docs/international/`)
2. Create new markdown file following naming convention
3. Use the standardized 5-section template
4. Populate with factual information from reliable sources
5. Keep descriptions concise but comprehensive

### Updating Existing Research

1. Read the existing file to understand current content
2. Maintain the existing structure and formatting
3. Add new information in relevant sections
4. Ensure dates and status information are current
5. If adding significantly new sections, consider reorganizing for clarity

### Creating Comparative Analysis

1. Review all agent research notes in the target domain
2. Identify key comparison dimensions (technology, compliance, market, etc.)
3. Create tables or structured comparisons in `docs/analysis/`
4. Highlight unique strengths and weaknesses
5. Provide synthesized insights, not just raw data

## Important Gotchas

### Data Directory Excluded
The `data/` directory is excluded from git via `.gitignore`. If you need to track example data files, add them with a different name or create a separate `data/examples/` directory that's not ignored.

### No Test Framework
This project currently has no test framework. When adding Python scripts:
- Consider adding simple validation scripts
- Document expected behavior in comments or docstrings
- Test scripts manually before committing

### Mixed Language Content
While Chinese is primary, some content (especially research plans and deep reports) may mix Chinese and English. Maintain consistency within each document type.

### Auto-Generated Content
Files in `docs/gemini_deep_research/` are auto-generated external artifacts. Be cautious about editing them manually; consider creating separate summary documents instead.

## When This Project Will Have More Code

The project structure suggests future development:
- **Phase 3 (February 2026)**: Script development for data collection and analysis
- At that point, Python scripts will be added to `scripts/scrapers/` and `scripts/utils/`
- Consider adding:
  - Unit tests for scraping functions
  - Data validation scripts
  - Automated report generation tools

For now, focus on documentation quality and completeness.

## Git Workflow

This project uses standard git workflow:
- `main` branch: Primary development
- Commit messages: Clear descriptions in Chinese or English
- Recent work: Research documentation additions and organization

View recent history:
```bash
git log --oneline -10
```

## Summary

This is a **research-focused documentation project**, not a traditional software application. Key principles:

1. **Structure matters more than code**: Follow standardized templates for research notes
2. **Factual accuracy is paramount**: Only document verified information
3. **Bilingual approach**: Chinese primary, English for technical terms/international content
4. **Comparative thinking**: Always consider how agents compare across different dimensions
5. **Scalability**: Documentation structure supports future automated analysis

When in doubt, maintain consistency with existing files in the same directory and document type.
