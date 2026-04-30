# Travel Planner - 统一出行规划 AI Skill

> 商旅 / 休闲 / 德胧 三合一 · 一个 Skill 全覆盖

AI 智能体（AI Agent）专用的出行规划技能，支持三种模式自动切换：

- 🏢 **商旅模式**：出差、会议、商务出行 — 全平台酒店比价，会议锚点排程
- 🏖️ **休闲模式**：旅游、度假、自由行 — 打卡路线优化，美食深度，拍照点推荐
- 🏨 **德胧模式**：德胧集团旗下酒店专属 — 百达屋APP首选，三级预订通道

## 核心特性

- 🔀 **三模式自动切换**：关键词触发，无需手动选择
- 🎨 **内嵌 CSS 设计系统**：HTML 报告风格统一、质量稳定
- 🔧 **MCP 分级降级**：Tier1 核心工具始终可用，Tier2 可选增强自动降级
- 📄 **精美 HTML 报告**：单文件、零依赖、响应式、所有链接真实可跳转
- 💰 **智能预算**：多档标准 + 自动计算
- 📝 **多格式输出**：HTML + PDF + 飞书云文档（按平台能力自动选择）

## 快速使用

将 `SKILL.md` 放入 AI 智能体的 skills 目录即可：

```bash
# WorkBuddy
cp SKILL.md ~/.workbuddy/skills/travel-planner/SKILL.md

# 或通过飞书妙搭导入
```

## 使用示例

### 商旅
```
帮我规划5月15-17日上海出差，从北京出发，15日下午在新国际博览中心有展会，预算舒适档。
```

### 休闲
```
五一成都4天3晚自由行，两个人，喜欢美食和拍照，预算舒适档，民宿优先。
```

### 德胧
```
帮我规划4月23-24日重庆出差，我是德胧旗下店总，从天津出发。
```

## 数据采集工具链

| 级别 | 工具 | 状态 |
|------|------|------|
| Tier 1（核心） | WebSearch + WebFetch | ✅ 始终可用 |
| Tier 2（可选） | 12306 MCP / 高德 MCP / 小红书 MCP / 飞书 MCP | 🔶 可选增强 |

## 技术架构

```
用户输入 → 模式检测 → 数据采集(Tier1/Tier2) → 行程编排 → HTML报告生成 → 预览+回传
```

## 相关项目

本 Skill 合并自以下三个独立 Skill（已归档）：

- [delonix-travel-planner](https://github.com/chaoliuzhu65-tech/delonix-travel-planner) (v3.2)
- [universal-travel-planner-skill](https://github.com/chaoliuzhu65-tech/universal-travel-planner-skill) (v1.0)
- [leisure-travel-planner](https://github.com/chaoliuzhu65-tech/leisure-travel-planner) (v1.0)
- [hotel-compete-report](https://github.com/chaoliuzhu65-tech/hotel-compete-report) (v3.3) — 独立维护

## License

MIT License
