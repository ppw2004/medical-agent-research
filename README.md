# 医疗智能体调研项目 (Medical Agent Research)

本项目旨在调研国内外优秀的医疗智能体（Medical AI Agents），分析其技术架构、应用场景及优劣势。

## 项目结构

- `docs/`: 调研文档存放目录
  - `domestic/`: 国内医疗智能体调研（如：百度灵医、丁香园等）
  - `international/`: 国外医疗智能体调研（如：Google Med-PaLM, Hippocratic AI等）
  - `analysis/`: 对比分析与综合报告
- `scripts/`: 辅助脚本
  - `scrapers/`: 数据抓取/信息收集脚本
  - `utils/`: 工具函数
- `data/`: 存放调研过程中收集到的原始数据
- `requirements.txt`: Python 依赖项

## 调研重点
1. **技术架构**: 基础模型（LLM）、RAG（检索增强生成）、多智能体协同、长文本处理能力等。
2. **知识覆盖**: 临床指南、病历处理、医学考试、医患问答等。
3. **合规与安全**: 幻觉控制、数据隐私、医疗合规性。
4. **交互体验**: 多轮对话能力、多模态支持。

## 待调研对象清单 (示例)
- [ ] Google Med-Gemini / Med-PaLM
- [ ] Microsoft/OpenAI Medical Solutions
- [ ] Hippocratic AI
- [ ] 百度灵医大模型
- [ ] 智谱 AI 医疗相关应用
- [ ] 左手医生
