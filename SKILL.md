---
name: ai-topic-cross-validation
description: "Cross-validate AI content topics between Douyin (Doubao data) and Twitter/X to find high-traffic, high-quality topics for Douyin AI bloggers. Use when selecting video topics, building content calendars, or generating Doubao prompts for AI self-media on Douyin."
type: workflow
lifecycle: active
---

# AI Topic Cross-Validation — Douyin × Twitter Methodology

Cross Doubao's Douyin traffic data with Twitter/X AI circle insights to select high-quality, traffic-friendly topics for Douyin AI content creators.

## When to Use

- User wants Douyin AI video topics that perform well on the platform
- Need to generate prompts for Doubao to extract recent high-engagement AI content
- Cross-analyzing platform data for content strategy
- Filtering topics to exclude AIGC video/comic tracks while keeping practical AI tools, agents, productivity, and coding-adjacent content

## Core Workflow

1. **Clarify positioning**
   - Confirm niche boundaries (e.g. high-quality AI blogger, exclude 漫剧/AIGC video/AI美女)
   - Note available tools and goals
   - **Do not** use production constraints (不出镜、克隆声音、录屏方式等) as filters that affect topic selection results

2. **Generate Doubao prompts**
   - Craft prompts for the user to send to Doubao
   - Target: high-interaction content appeared within the last 1 month
   - Cover: model/tool comparisons, practical tutorials, free/low-cost methods, Agent workflows, prompt methodologies
   - Explicitly exclude unwanted tracks (漫剧, AIGC做视频, AI美女, AI动画)
   - Request structured output: title, likes/comments, type, core content, why high engagement

3. **Collect Twitter/X data**
   - Search recent higher-exposure **tutorial-type** posts on AI (skills, workflows, tool usage, agent methods, free resources)
   - Prioritize posts with strong engagement that are practical and copyable

4. **Cross-analyze**
   - Identify overlapping patterns: 横评+明确结论, 手把手实操+可复制资源, 免费/成本算账, Agent从聊天到干活, 新工具窗口期
   - Map Twitter high-quality tutorial signals onto Douyin high-engagement formats
   - Keep topic selection independent of production style constraints

5. **Output prioritized topics**
   - Rank by traffic certainty × quality fit
   - Provide 3–6 concrete topic ideas with titles and why they fit
   - Production notes are optional and secondary; do not let them filter the topic list

## Doubao Prompt Templates

**Broad AI (exclude AIGC, last 1 month):**
```
请帮我整理最近1个月内抖音上关于AI工具、AI使用教程、AI对比的高互动内容，排除漫剧、AIGC做视频、AI美女、AI动画这些方向。

重点找：模型/工具横评选型、提效实操（文案/表格/文档）、免费低成本推荐、AI Agent实用玩法、新手入门教程。

按标题、赞/评、类型、核心内容、高互动原因整理，并总结受欢迎的选题套路和内容形式。
```

**AI Coding / Agent focused (last 1 month):**
```
请帮我整理最近1个月内抖音上关于「AI写代码 / AI编程工具 / AI Coding / Agent」相关的高互动内容，排除漫剧和AIGC方向。

重点：Codex、DeepSeek Harness、Gemini、Grok Build、Antigravity 相关教程与对比；横评选型；手把手实操；免费方案。

按标题、赞/评、类型、核心内容、高互动原因整理。
```

## High-Value Patterns (from prior cross)

| Pattern | Douyin Signal | Twitter Signal | Notes |
|---------|---------------|----------------|-------|
| 横评+明确结论 | 最高赞（20万+） | Model/tool comparisons | High traffic certainty |
| 免费Skills/仓库清单 | 收藏高 | High-bookmark repo lists | Strong quality signal from Twitter |
| Agent工作流实操 | 中高互动 | Agent loops, skills, autonomy | Practical tutorial value |
| 成本/免费额度 | 评论活跃 | Pricing & free tier tips | High comment engagement |
| 提示词方法论 | 收藏导向 | Prompt engineering updates | Method-level content |

## Output Format

Always deliver:
- 3–6 prioritized topic ideas
- One-sentence "why it fits" for each (based on cross data)
- Optional secondary production note only if requested
- Ready-to-use Doubao prompt if more data is needed

## Notes

- Twitter focus: higher-exposure tutorial-type posts
- Doubao focus: high-interaction content from the last 1 month, exclude AIGC/漫剧
- Do not let production constraints (face/voice style) influence topic ranking or selection
- After topic selection, full scripts and storyboards can be generated on request
