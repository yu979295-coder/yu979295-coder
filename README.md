<div align="center">

# 你好，我是 雨 👋

**全栈开发 · AI 应用方向** ｜ 从需求分析、架构设计到前后端开发与测试，独立完成

[![GitHub](https://img.shields.io/badge/GitHub-yu979295-coder-181717?style=flat-square&logo=github)](https://github.com/yu979295-coder)
![Projects](https://img.shields.io/badge/完整项目-2-0f766e?style=flat-square)

</div>

---

## 项目一览

| 项目 | 一句话介绍 | 技术栈 |
| --- | --- | --- |
| 🔮 **[观己 · 命理与 AI 陪伴](https://github.com/yu979295-coder/GuanJi)** | 八字排盘、合盘、AI 老师对话、命格报告、今日运势、心理测试的完整闭环 | Vue 3 · Spring Cloud Alibaba · MySQL · SSE |
| 🗺️ **[山河行笺 · AI 旅行规划助手](https://github.com/yu979295-coder/AI-Travel-Agent)** | 输入城市与住处，对话式生成并调整 1～30 天行程，支持天气驱动的动态重排 | Python · 原生 JavaScript · SQLite |

两个项目都是**本地可运行的完整演示**，不需要付费服务；按各自 README 的「快速启动」即可跑起来。

---

## 🔮 观己 · 命理与 AI 陪伴

> 把传统八字命理做成一个「能对话、有温度」的 AI 陪伴产品：排盘 → 解读 → 报告 → 日常陪伴。

<p align="center">
  <img src="assets/guanji-home.png" width="230" alt="观己 · 首页" />
  &nbsp;
  <img src="assets/guanji-chart.png" width="230" alt="观己 · 八字排盘" />
  &nbsp;
  <img src="assets/guanji-chat.png" width="230" alt="观己 · AI 老师解读命盘" />
</p>

**能做什么**

- **八字排盘 / 双人合盘**：四柱、十神、藏干、纳音、五行分布、大运，由开源历法库在本地计算
- **AI 对话（三位老师）**：小观（陪伴）、青岚先生（八字）、月见（关系与情绪）；SSE 真流式逐字输出，自动带入命盘上下文，不用重复报出生时间
- **免费报告**：个人命格天赋、双人关系合盘两套模板，异步生成 Markdown 报告
- **今日运势 / 原创心理测试**：按档案与日期确定性生成；2 套原创测试（性格底色 16 型、五行气质）
- **完整账号体系**：账号密码 / 邮箱验证码双模式登录、BCrypt 存储、连续失败锁定、改密后旧 token 立即失效、注销账号级联清理
- **隐私与合规**：首次云端 AI 生成前弹窗告知并可随时关闭；演示模式与真实模型自动回退

**技术栈**

`Vue 3` `Vite` `Pinia` `Vant 4` · `Spring Boot 3` `Spring Cloud Alibaba` `MyBatis-Plus` `MySQL 8` `Flyway` `JWT` `Caffeine` · 兼容 DeepSeek 等 OpenAI 协议模型，未配置 Key 时使用内置演示引擎

<p align="center">
  <a href="https://github.com/yu979295-coder/GuanJi"><b>查看源码与启动方式 →</b></a>
</p>

---

## 🗺️ 山河行笺 · AI 旅行规划助手

> 输入城市名、选好住处，从住处出发规划 1～30 天行程：景点、交通、住宿、预算、天气，生成一张随时可调整的路线表。

<p align="center">
  <img src="assets/travel-desktop.png" width="640" alt="山河行笺 · 目的地与出行设置" />
  <br/>
  <sub>目的地地图与出行设置（桌面端）</sub>
</p>
<p align="center">
  <img src="assets/travel-timeline.png" width="260" alt="山河行笺 · 行程时间线" />
  <br/>
  <sub>逐日行程时间线：景点顺序、车程、费用与返程</sub>
</p>

**能做什么**

- **一句话规划行程**：支持中文 / 拼音 / 英文城市名，查找实景照片、景点与住宿地标，长行程自动分散景点、留出自由活动日
- **对话式调整**：「预算调到 800 元，明天会下雨吗」「第三天想轻松一点，其他两天不要动」，多意图同时处理
- **天气驱动的重排**：查询逐小时预报，满足条件时自动把户外景点换成室内；也支持现场反馈「下午下雨了，帮我重排」
- **交通与预算**：步行 / 公交地铁 / 骑行 / 打车分段比较，全队人民币预算，去程与返程都计入
- **过程透明可带走**：每步执行记录与数据缺口可见，一键导出离线 HTML 卡片

**技术栈**

`Python 3.12` `原生 JavaScript` `SQLite` · 多步任务编排与执行记录 · 接入和风天气、高德、维基导游、OpenStreetMap 等数据源，未配置 Key 时可用内置城市数据体验

<p align="center">
  <a href="https://github.com/yu979295-coder/AI-Travel-Agent"><b>查看源码与启动方式 →</b></a>
</p>

---

<div align="center">

**觉得有意思的话，欢迎点个 Star ⭐**

</div>
