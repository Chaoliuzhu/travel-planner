---
name: travel-planner
description: |
  统一出行规划技能 v2.0 · 支持商旅/休闲/德胧三种模式自动切换。
  一站式 AI 出行规划 + HTML 精美报告 + 真实预订链接 + 多格式输出。
  集成 WebSearch + WebFetch（核心）+ 可选 12306/高德/小红书 MCP。
  内嵌完整 CSS 设计系统，确保报告风格统一。
  触发条件：
  (1) "出差"/"商旅"/"会议" → 商旅模式
  (2) "旅游"/"出去玩"/"度假"/"穷游"/"自由行" → 休闲模式
  (3) "德胧"/"开元"/"百达屋"/"曼居" → 德胧模式
  (4) "出行规划"/"行程安排"/"机票"/"酒店预订" → 自动识别模式
  (5) "trip plan"/"travel"/"itinerary" → 自动识别
license: MIT
version: 2.0.0
metadata:
  openclaw:
    requires:
      bins: []
    optionalEnv:
      - AMAP_WEB_KEY
      - AMAP_JSAPI_KEY
---

# 统一出行规划技能 (Travel Planner)

> **商旅 / 休闲 / 德胧三合一 · 一个 Skill 全覆盖**
> v2.0 · 2026-04-30 · MIT License

---

## 一、技能概述

本技能将「德胧商旅」「通用商旅」「休闲旅游」三种出行规划场景**统一为一个 Skill**，通过关键词自动检测切换模式，大幅降低 AI context 消耗（从 45KB×3 降至 25KB×1）。

**v2.0 核心升级**：
- 🔀 **三模式自动切换**：商旅 / 休闲 / 德胧，关键词触发
- 🎨 **内嵌 CSS 设计系统**：确保每次生成的 HTML 报告风格一致
- 🔧 **MCP 分级降级策略**：Tier1 始终可用，Tier2 可选增强
- 📄 **HTML 精美报告**：单文件、零依赖、响应式、所有链接真实可跳转
- 🏨 **全平台酒店比价**：携程 / 飞猪 / Booking / Agoda / 去哪儿
- 💰 **智能预算**：多档标准 + 自动计算
- 📝 **多格式输出**：HTML（默认）+ PDF（按需）+ 飞书云文档（有MCP时）

### 模式切换规则

检测到以下关键词自动切换：

| 模式 | 触发关键词 | 酒店推荐策略 | 特色功能 |
|------|-----------|-------------|---------|
| **商旅** | 出差、会议、商务、差旅、培训、考察 | 全平台比价，位置优先 | 会议锚点、差旅预算、报销辅助 |
| **休闲** | 旅游、度假、出去玩、穷游、自由行、拍照打卡 | 民宿优先 + 全平台比价 | 打卡路线优化、美食深度、拍照点推荐 |
| **德胧** | 德胧、开元、百达屋、曼居、名都、名庭 | **仅推荐德胧旗下**，百达屋APP首选 | 三级预订通道、时光值累积、会员权益 |

> 💡 如同时出现多个模式关键词，德胧模式优先级最高（因品牌词明确）。

### 各模式独有逻辑

**商旅模式独有**：
- 会议/活动时间作为行程锚点，不可变动
- 差旅预算标准（经济/舒适/商务）
- 住宿优先商务区位，距会议/展会≤3km
- 早上提前1小时到达，留弹性时间
- 企业协议价参考

**休闲模式独有**：
- 景点评分 + 打卡路线地理优化（就近原则）
- 拍照点推荐 + 最佳时间/角度
- 美食深度推荐（人均/招牌菜/必吃榜）
- 穷游/舒适/奢华三档预算
- 民宿优先（爱彼迎/途家）+ 酒店备选
- 天气穿搭建议 + 旅行清单

**德胧模式独有**：
- 酒店仅推荐德胧旗下品牌（开元名都/名庭/曼居/观堂/方外等）
- 三级预订通道：百达屋APP（首选）→ 万豪臻品之选（备选①）→ OTA（备选②）
- 百达屋会员权益说明（时光值累积、住十兑一）
- 品牌优先级：开元名都 > 开元名庭 > 曼居 > 其他
- 对话引导："百达屋APP预订享会员最优价"

---

## 二、数据采集工具链（分级降级策略）

### Tier 1 — 始终可用（核心工具）

| 工具 | 用途 | 调用方式 |
|------|------|---------|
| **WebSearch** | 搜索班次/酒店/景点/天气/美食/航班 | 内置工具 |
| **WebFetch** | 抓取具体网页提取结构化数据 | 内置工具 |
| **AskUserQuestion** | 交互收集偏好和需求 | 内置工具 |
| **Write + preview_url** | 生成 HTML 报告并预览 | 内置工具 |
| **deliver_attachments** | 回传文件给用户 | 内置工具 |

### Tier 2 — 可选增强（有则用，无则降级）

| 工具 | 用途 | 降级方案 |
|------|------|---------|
| 12306 MCP | 实时火车票余票/车次/经停/换乘 | → WebSearch 查询班次 + WebFetch 抓取 12306 页面 |
| 高德 MCP | POI搜索/路径规划/天气/地理编码 | → WebSearch + 高德 REST API（如有Key） |
| 小红书 MCP | 打卡点/攻略/网红美食 | → WebSearch 搜索小红书内容 |
| 飞书 MCP | 生成飞书云文档（团队协作） | → 跳过，仅输出 HTML + 对话摘要 |

### 降级规则（必须遵守）

```
1. 如果 Tier 2 工具不可用 → 自动降级到 Tier 1 的 WebSearch + WebFetch
2. 不因 Tier 2 不可用而报错、降低服务质量、或告知用户"功能不可用"
3. 报告中标注数据来源（如"数据来源：携程搜索"、"数据来源：12306官网"）
4. 实时数据获取失败时 → 明确告知"请点击链接查看实时数据"，绝不编造
```

### 数据真实性红线

1. **酒店价格/评分/房态 → 必须实时查询**，严禁使用硬编码数据
2. **交通班次/票价 → 通过 Tier 1/Tier 2 工具实时获取**
3. **天气信息 → 通过 WebSearch 或高德 API 实时获取**
4. **景点门票/开放时间 → 通过 WebSearch 实时获取**
5. **如实时数据获取失败 → 明确告知用户，绝不编造"约¥xxx"**
6. **HTML 报告中的所有数据 → 必须标注数据来源**

---

## 三、HTML 报告设计系统（v2.0）

> **核心改进**：内嵌完整 CSS 设计系统，确保 LLM 每次生成的 HTML 报告风格一致、质量稳定。

### 3.1 CSS Variables（必须严格使用）

```css
:root {
  --primary: #667eea;
  --secondary: #764ba2;
  --accent: #f093fb;
  --success: #10b981;
  --warning: #f59e0b;
  --danger: #ef4444;
  --info: #3b82f6;
  --bg: #f8f9fa;
  --card: #ffffff;
  --text: #2d3436;
  --text-light: #636e72;
  --border: #e2e8f0;
  --shadow: 0 4px 24px rgba(0,0,0,0.08);
  --radius: 16px;
}
```

**德胧模式专用色系覆盖**（仅在德胧模式下使用）：
```css
:root {
  --primary: #1E3A8A;      /* 德胧品牌蓝 */
  --secondary: #1E40AF;
  --accent: #F59E0B;       /* 德胧品牌橙 */
}
```

### 3.2 必备组件（按顺序）

1. **Hero 区**：渐变背景 `linear-gradient(135deg, var(--primary), var(--secondary))`，白字，含目的地+日期+天数+主题标签

2. **概览卡片**：4格 Grid
   ```css
   .overview-grid {
     display: grid;
     grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
     gap: 12px;
   }
   ```

3. **每日时间线**：左侧竖线+圆点
   ```css
   .timeline { position: relative; padding-left: 28px; }
   .timeline::before {
     content: '';
     position: absolute;
     left: 8px;
     top: 0;
     bottom: 0;
     width: 2px;
     background: linear-gradient(to bottom, var(--primary), var(--secondary));
   }
   .tl-item { position: relative; margin-bottom: 20px; }
   .tl-item::before {
     content: '';
     position: absolute;
     left: -24px;
     top: 6px;
     width: 12px;
     height: 12px;
     border-radius: 50%;
     background: var(--primary);
     border: 2px solid white;
     box-shadow: 0 0 0 2px var(--primary);
   }
   ```

4. **酒店卡片**：深色渐变 Banner + 白色 Body + 预订按钮
   ```css
   .hotel-card {
     border-radius: var(--radius);
     overflow: hidden;
     box-shadow: var(--shadow);
   }
   .hotel-banner {
     background: linear-gradient(135deg, var(--primary), var(--secondary));
     padding: 16px 20px;
     color: white;
   }
   .hotel-body { padding: 16px 20px; background: var(--card); }
   .book-btn {
     display: inline-block;
     padding: 8px 16px;
     background: var(--primary);
     color: white;
     border-radius: 8px;
     text-decoration: none;
   }
   ```

5. **预算表格**：`.budget-table`，最后一行 `.total` 加粗高亮
   ```css
   .budget-table { width: 100%; border-collapse: collapse; }
   .budget-table th { background: var(--primary); color: white; padding: 10px; }
   .budget-table td { padding: 10px; border-bottom: 1px solid var(--border); }
   .budget-table .total { font-weight: bold; background: #f0f4ff; }
   ```

6. **贴士卡片**：2×2 Grid
   ```css
   .tip-grid {
     display: grid;
     grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
     gap: 12px;
   }
   .tip-card { padding: 16px; background: var(--card); border-radius: var(--radius); box-shadow: var(--shadow); }
   ```

7. **行李清单**：复选框列表
   ```css
   .checklist { list-style: none; padding: 0; }
   .checklist li { padding: 6px 0; }
   .checklist li::before { content: "☐ "; }
   ```

### 3.3 技术约束（必须遵守）

- **单文件 HTML**：所有 CSS 内联在 `<style>` 标签中
- **零外部依赖**：无 CDN、无 JS 框架、无外部字体、无外部图标库
- **图标用 Emoji**：✈️ 🏨 🍜 📸 🌤️ 🧳 等
- **响应式设计**：`@media (max-width: 500px)` 适配手机
- **所有外部链接**：`target="_blank"` 新窗口打开
- **字体栈**：`-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`
- **最大宽度**：`.container { max-width: 800px; margin: 0 auto; padding: 20px; }`
- **卡片圆角**：统一 `16px`，阴影 `0 4px 24px rgba(0,0,0,0.08)`

### 3.4 HTML 报告模板骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{出发地}→{目的地}{模式标签}规划 · {日期}</title>
  <style>
    /* === CSS Variables === */
    :root { /* 见 3.1 */ }
    /* === Reset === */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; background: var(--bg); color: var(--text); line-height: 1.6; }
    /* === Layout === */
    .container { max-width: 800px; margin: 0 auto; padding: 20px; }
    /* === Hero === */
    .hero { background: linear-gradient(135deg, var(--primary), var(--secondary)); color: white; padding: 40px 24px; border-radius: 0 0 24px 24px; text-align: center; margin-bottom: 24px; }
    .hero h1 { font-size: 28px; margin-bottom: 8px; }
    .hero .tags { margin-top: 12px; }
    .hero .tag { display: inline-block; background: rgba(255,255,255,0.2); padding: 4px 12px; border-radius: 20px; font-size: 13px; margin: 4px; }
    /* === Cards === */
    .card { background: var(--card); border-radius: var(--radius); box-shadow: var(--shadow); padding: 20px; margin-bottom: 20px; }
    .card h2 { font-size: 18px; margin-bottom: 12px; color: var(--primary); }
    /* === Components === */
    /* 见 3.2 中各组件的 CSS */
    /* === Responsive === */
    @media (max-width: 500px) {
      .hero h1 { font-size: 22px; }
      .overview-grid { grid-template-columns: repeat(2, 1fr); }
      .tip-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- 1. Hero区 -->
    <div class="hero">
      <h1>{出发地} → {目的地}</h1>
      <p>{日期} · {天数}天{晚数}晚 · {模式标签}</p>
      <div class="tags">{标签}</div>
    </div>

    <!-- 2. 概览卡片 Grid -->
    <div class="overview-grid">{概览}</div>

    <!-- 3. 交通方案对比 -->
    <div class="card"><h2>🚄 交通方案</h2>{交通}</div>

    <!-- 4. 酒店推荐 -->
    <div class="card"><h2>🏨 住宿推荐</h2>{酒店}</div>

    <!-- 5. 每日行程时间线 -->
    <div class="card"><h2>📅 行程安排</h2>{时间线}</div>

    <!-- 6. 预算明细 -->
    <div class="card"><h2>💰 预算明细</h2>{预算表}</div>

    <!-- 7. 目的地攻略 -->
    <div class="card"><h2>🗺️ 目的地攻略</h2>{天气/美食/景点}</div>

    <!-- 8. 贴士/清单 -->
    <div class="tip-grid">{贴士}</div>
    <div class="card"><h2>🧳 旅行清单</h2>{清单}</div>

    <!-- 9. 页脚 -->
    <p style="text-align:center; color:var(--text-light); font-size:12px; padding:20px 0;">
      AI 出行规划 · 数据来源标注于各模块 · 价格仅供参考请以实时查询为准
    </p>
  </div>
</body>
</html>
```

---

## 四、执行流程 (SOP)

### Phase 1: 需求理解 + 模式检测

**必须收集的信息**（缺少时用 AskUserQuestion 主动询问）：

| 参数 | 商旅模式 | 休闲模式 | 德胧模式 |
|------|---------|---------|---------|
| 出发城市 | ✅ | ✅ | ✅ |
| 目的城市 | ✅ | ✅ | ✅ |
| 日期范围 | ✅ | ✅ | ✅ |
| 人数 | ✅ | ✅ | ✅ |
| 出行目的 | 会议/活动/培训 | 休闲/度假/拍照 | 百达屋体验/差旅 |
| 预算范围 | 经济/舒适/商务 | 穷游/舒适/奢华 | 经济/舒适/商务 |
| 住宿偏好 | 商务区位 | 民宿优先 | 德胧旗下 |
| 兴趣偏好 | — | 美食/文化/自然/拍照/夜生活 | — |
| 百达屋等级 | — | — | 会员等级（可选） |

### Phase 2: 数据采集

**2.1 交通方案查询**
```
工具: Tier1 WebSearch + WebFetch; Tier2 12306 MCP（如有）

搜索模板:
  - "{出发城市}到{目的城市}高铁 班次时刻表 {月份}"
  - "{出发城市}到{目的城市}航班 机票价格 {月份}"
  - "{出发城市}到{目的城市}自驾 距离 时间 高速费"

对每个方案输出:
  - 班次/航班号 + 出发到达时间 + 时长
  - 价格 + 座位等级
  - 推荐指数（⭐⭐⭐⭐⭐）+ 优缺点
  - 预订链接（12306/携程/飞猪）
```

**2.2 酒店推荐查询**

*商旅/休闲模式 — 全平台比价*：
```
搜索策略:
  1. WebSearch → "{城市} {入住日期} 酒店推荐 价格"
  2. 构造携程搜索链接（含日期参数）
  3. 构造飞猪搜索链接
  4. 如需民宿 → 搜索爱彼迎/途家

输出: [{name, address, price_range, rating, platforms: {ctrip, fliggy, booking}, booking_links}]
```

*德胧模式 — 仅推荐德胧旗下*：
```
搜索策略:
  1. 查本地数据库 → 已知门店（仅静态信息：名称/品牌/地址/携程ID）
  2. WebSearch → "{城市} 开元名都/名庭/曼居 酒店 价格"
  3. 构造预订链接：百达屋APP（首选）> 万豪（备选①）> OTA（备选②）

品牌优先级: 开元名都 > 开元名庭 > 曼居 > 观堂 > 方外 > 芳草地 > 布鲁克林

输出: [{name, brand, address, price: "实时查询", price_source,
        booking: {primary: "百达屋APP", marriott_fallback, ctrip_fallback, fliggy_fallback}}]
```

**2.3 目的地信息**
```
工具: WebSearch + WebFetch; Tier2 高德MCP（如有）

商旅模式: 会议/活动地点坐标 + 周边餐饮 + 天气
休闲模式: 景点评分/门票/开放时间 + 美食推荐 + 拍照点 + 天气穿搭
德胧模式: 德胧酒店周边信息 + 天气

输出: {weather, tips, restaurants[], attractions[], photo_spots[]}
```

**2.4 预算计算**
```
商旅标准:
  | 项目      | 经济       | 舒适       | 商务       |
  | 机票(单程) | ¥400-800  | ¥800-1500 | ¥1500-3000 |
  | 高铁(二等) | ¥300-800  | ¥500-1200 | ¥800-2000  |
  | 住宿(/晚)  | ¥150-300  | ¥400-800  | ¥800-2000  |
  | 午餐       | ¥30-50    | ¥50-100   | ¥100-200   |
  | 晚餐       | ¥50-100   | ¥100-200  | ¥200-500   |
  | 市内交通   | ¥30-50/天 | ¥50-100/天| ¥100-200/天|

休闲标准:
  | 项目      | 穷游       | 舒适       | 奢华       |
  | 住宿(/晚)  | ¥100-200  | ¥300-600  | ¥800-2000  |
  | 餐饮(/天)  | ¥80-120   | ¥200-350  | ¥500+      |
  | 门票(/天)  | ¥0-100    | ¥100-300  | ¥300+      |
  | 交通(/天)  | ¥30-50    | ¥50-100   | ¥100-200   |

德胧住宿参考:
  曼居 ¥200-400 | 名庭 ¥400-700 | 名都 ¥800-1500

total = 交通 + 住宿×天数 + 餐饮×天数 + 市内交通 + 杂费
输出: {breakdown[], total_min, total_max}
```

### Phase 3: 行程编排

**商旅模式**：
1. 会议/活动时间不可变动 → 以此为锚点
2. 交通留弹性（提前1小时到达）
3. 住宿综合位置+价格+评分
4. 休闲时间自动填充

**休闲模式**：
1. 每天安排3-5个景点
2. 地理就近原则优化游览顺序
3. 午餐安排在景点附近
4. 晚餐推荐当地特色
5. 拍照点穿插在景点间
6. 留弹性时间（购物/休息/随性探索）

**德胧模式**：
1. 同商旅逻辑
2. 住宿**仅推荐德胧旗下**
3. 预订引导百达屋APP

### Phase 4: 报告生成

```
格式选择逻辑:
  1. 检测 feishu MCP → YES: 额外生成飞书云文档
  2. 检测 Write + preview_url → YES: 生成 HTML（默认）
  3. 用户要求 PDF → 生成 PDF
  4. 以上都没有 → 输出 Markdown 文本

报告结构（见 3.4 模板骨架）:
  1. Hero区 → 出行概述
  2. 概览卡片 → 4格Grid（交通/住宿/预算/天气）
  3. 交通方案对比表 → 推荐方案高亮
  4. 酒店推荐 → 商旅/休闲: 多平台比价; 德胧: 仅德胧+三级预订
  5. 行程时间线 → 每日安排
  6. 预算明细表 → 最后一行加粗总计
  7. 目的地攻略 → 天气/美食/景点/拍照点
  8. 贴士 + 清单

交付:
  - preview_url 在线预览
  - deliver_attachments 回传 HTML 文件
  - 对话摘要（关键信息提炼）
```

### Phase 5: 对话引导（确认预订）

```
商旅/休闲模式:
  AI: "以上是完整规划。推荐 {酒店A}（携程¥{price}），坐 {Gxxx} 高铁。
      请确认方案？（输入序号或自行调整）"
  用户确认后 → 提供多平台预订链接

德胧模式:
  AI: "推荐入住德胧旗下 {酒店名}（⭐首选）。
      🏨 首选推荐：[百达屋APP预订] → 会员最优价+时光值累积
      📋 备选渠道：[携程] [飞猪]（如需比价参考）"
```

---

## 五、酒店预订链接模板

### 5.1 全平台链接（商旅/休闲模式）

| 平台 | 链接格式 | 说明 |
|------|---------|------|
| 携程 | `https://hotels.ctrip.com/hotels/{id}.html?checkIn={YYYY-MM-DD}&checkOut={YYYY-MM-DD}` | 房源最全 |
| 飞猪 | `https://www.fliggy.com/hotel/?cityId={id}&checkIn={YYYY-MM-DD}&checkOut={YYYY-MM-DD}&keyword={name}` | 支付宝生态 |
| 去哪儿 | `https://hotel.qunar.com/city/{code}/dt-{id}/` | 比价 |
| Booking | `https://www.booking.com/hotel/{slug}.html?checkin={date}&checkout={date}` | 海外 |
| 12306 | `https://www.12306.cn/` | 火车票 |

### 5.2 德胧三级预订通道（德胧模式专用）

| 优先级 | 通道 | 链接 |
|--------|------|------|
| ⭐ **首选** | 百达屋APP/官网 | `https://www.betterwood.com/` |
| 备选① | 万豪旅享家 | `https://www.marriott.com.cn/hotels/{code}/rooms/` |
| 备选② | 携程/飞猪 | 同 5.1 格式 |

**万豪臻品之选已知酒店码**：
- 重庆开元名都臻品之选: `ckggb`
- 杭州博奥开元名都臻品之选: `hghbc`

**对话呈现规则**：
- 德胧酒店推荐区：只展示德胧旗下，标注"⭐ 首选推荐"
- 万豪/OTA统一归入"备选预订渠道"区块
- 始终优先引导百达屋APP预订

### 5.3 德胧酒店数据库（仅静态信息）

> ⚠️ 价格/评分/房态等动态数据不在此记录，必须实时查询。

| 城市 | 酒店 | 品牌 | 地址 | 携程ID(备选) | 万豪码(备选) |
|------|------|------|------|-------------|-------------|
| 重庆 | 重庆开元名都酒店 | 名都·臻品之选 | 渝中区民族路1号32F | 132558466 | ckggb |
| 重庆 | 重庆解放碑开元名庭 | 名庭 | 渝中区民族路1号 | 132460794 | — |
| 上海 | 上海虹桥国家会展中心开元名庭 | 名庭 | 闵行区北沈路158号 | 127797575 | — |
| 上海 | 上海开元名庭酒店（青浦） | 名庭 | 青浦区业锦路451弄1号 | 29401375 | — |
| 杭州 | 杭州开元名都大酒店 | 名都 | 萧山区市心中路818号 | — | — |
| 杭州 | 杭州浙旅开元名庭大酒店 | 名庭 | 上城区 | — | — |
| 杭州 | 开元曼居湘湖店 | 曼居 | 萧山区湘湖 | — | — |
| 天津 | 天津瑞湾开元名都酒店 | 名都 | 滨海新区 | — | — |

> 💡 新城市数据需 WebSearch 动态获取。搜索：`德胧 开元名都/名庭/曼居 {城市} 酒店`

---

## 六、可选 MCP 服务器配置

> 以下为 Tier 2 可选工具。不配置不影响核心功能，AI 会自动降级到 Tier 1。

### 6.1 12306 MCP

```json
{
  "mcpServers": {
    "12306-mcp": {
      "command": "npx",
      "args": ["-y", "12306-mcp"]
    }
  }
}
```

功能：余票查询、车次查询、经停站查询、换乘方案查询。

### 6.2 高德地图 MCP

```json
{
  "mcpServers": {
    "amap-mcp": {
      "type": "sse",
      "url": "https://mcp.amap.com/sse?key={AMAP_WEB_KEY}"
    }
  }
}
```

功能：路径规划、POI搜索、地理编码、天气查询、交通态势。

### 6.3 小红书 MCP

```bash
npx -y xhs-mcp  # MIT License
```

功能：打卡点/攻略/网红美食/旅游笔记。

### 6.4 环境变量（可选）

```bash
export AMAP_WEB_KEY=你的高德Web服务Key
export AMAP_JSAPI_KEY=你的高德JS API Key
```

---

## 七、跨平台兼容性

| AI 平台 | 飞书云文档 | HTML预览 | PDF | 降级方案 |
|---------|----------|---------|-----|---------|
| WorkBuddy + 飞书MCP | ✅ | ✅ | ✅ | 全格式 |
| WorkBuddy（无飞书MCP） | ❌ | ✅ | ✅ | HTML + PDF |
| ChatGPT / Claude.ai | ❌ | ❌ | ❌ | Markdown 文本 |
| Cursor / Windsurf | ❌ | ✅ | ✅ | HTML + PDF |
| Coze / Dify | ❌ | 🔶 视插件 | 🔶 视插件 | 视插件能力 |

---

## 八、使用示例

### 商旅模式示例
```
帮我规划5月15-17日上海出差，
从北京出发，15日下午在新国际博览中心有展会，
预算舒适档。
```
→ 自动进入商旅模式，全平台比价，会议锚点排程

### 休闲模式示例
```
五一成都4天3晚自由行，
两个人，喜欢美食和拍照，预算舒适档，
民宿优先，从北京出发。
```
→ 自动进入休闲模式，打卡路线优化，美食深度，拍照点推荐

### 德胧模式示例
```
帮我规划4月23-24日重庆出差，我是德胧旗下店总，
4月24日全天是电总回家日活动。
从天津出发。
```
→ 自动进入德胧模式，仅推荐德胧酒店，百达屋APP首选

---

## 九、开源协议

MIT License · 面向所有 AI 智能体用户免费使用。
可集成到任何 AI 助手平台，可通过飞书妙搭一键部署。

GitHub: `https://github.com/chaoliuzhu65-tech/travel-planner`

---

## 十、维护记录

| 日期 | 版本 | 更新内容 |
|------|------|---------|
| 2026-04-30 | v2.0 | **三合一大版本**：合并 delonix-travel-planner + universal-travel-planner + leisure-travel-planner，内嵌CSS设计系统，MCP分级降级策略，context消耗降低60%+ |
| 2026-04-09 | v3.2 | delonix-travel-planner: 德胧优先体系、三级预订通道、多格式报告 |
| 2026-04-09 | v1.0 | universal-travel-planner: 全平台比价、12306/高德集成 |
| 2026-04-09 | v1.0 | leisure-travel-planner: 景点推荐、打卡路线、美食深度 |
