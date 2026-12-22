<div align="center">
  <a href="https://www.xiaozhihe.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xiaozhihe-geo/.github/main/assets/xiaozhihe-logo-reverse.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/xiaozhihe-geo/.github/main/assets/xiaozhihe-logo.svg" />
      <img alt="小纸鹤 GEO" src="https://raw.githubusercontent.com/xiaozhihe-geo/.github/main/assets/xiaozhihe-logo.svg" height="44" />
    </picture>
  </a>

  <h3>小纸鹤 GEO · 一站式 GEO 工具平台</h3>

  <p>
    <a href="https://www.xiaozhihe.com/">官方网站</a> ·
    <a href="https://www.xiaozhihe.com/product">产品介绍</a> ·
    <a href="https://www.xiaozhihe.com/demo/overview">免注册示例品牌</a> ·
    <a href="https://www.xiaozhihe.com/signup">免费试测</a> ·
    <a href="https://www.xiaozhihe.com/learn">GEO 学习中心</a> ·
    <a href="https://github.com/xiaozhihe-geo/xiaozhihe-cli">CLI 与 Agent Skill</a>
  </p>
</div>

---

**小纸鹤 GEO** 是面向 GEO 服务商与品牌方的一站式 **GEO（Generative Engine Optimization，生成式引擎优化）** 工具平台，从意图挖掘、品牌监测、问题诊断，到信源与内容优化、效果报告，串联完整工作流程，让 GEO 工作更简单。

> **XiaoZhiHe GEO** is an all-in-one Generative Engine Optimization (GEO) SaaS platform for agencies and brand teams in China. It tracks brand visibility across mainstream Chinese AI platforms (**Doubao, DeepSeek, Qwen, and Yuanbao**), provides transparent metrics and attribution diagnostics, and offers an official CLI (`xzh`) and Agent Skill for secure AI-agent workflows.

## 公开仓库

| 仓库 | 定位 | 适用人群 |
|---|---|---|
| [`xiaozhihe-geo/xiaozhihe-cli`](https://github.com/xiaozhihe-geo/xiaozhihe-cli) | 官方命令行工具（`xzh`）使用文档、标准 Agent Skill（`skills/xiaozhihe-cli/`）、脱敏命令契约、OAuth 2.1 安全说明与协同示例 | 外部 AI Agent、开发者、品牌与服务商运营团队 |

也可在 [Gitee 只读镜像](https://gitee.com/xiaozhihe-geo/xiaozhihe-cli) 查阅文档与技能包。安装和升级请使用[官网安装说明](https://www.xiaozhihe.com/cli/install.md)。

## 产品工作流：五个核心环节

小纸鹤 GEO 以**中立第三方工具**立场提供监测、诊断与内容协同能力——**只提供工具，不直接为品牌提供 GEO 代运营服务**。监测覆盖 **豆包、DeepSeek、千问、元宝** 四家 AI 平台电脑网页版，回答原文与引用链接逐条留存、可核对。

| 环节 | 解决什么问题 |
|---|---|
| **1. 意图挖掘** | 围绕品牌与品类建立可确认的问题集，贴近真实用户在 AI 问答中的提问场景 |
| **2. 品牌监测** | 持续追踪品牌在豆包、DeepSeek、千问、元宝网页版回答中的提及、推荐与信源引用表现 |
| **3. 问题诊断** | 从官网可读性、AI 搜索检索与 AI 回答事实三个维度定位可见率偏低或表述偏差的原因 |
| **4. 信源与内容优化** | 管理品牌知识库、AI 写作指南与我方信源，支持对话审稿、三档写作口径、按平台发布预检与外部 AI Agent 协同 |
| **5. 效果报告** | 按统一口径汇总趋势、竞品对照与原话依据，支持生成可核对的效果报告 |

## 六项公开指标速览

各项指标独立展示，不合成单一综合得分。完整分子分母定义、基线比较规则与可复测说明请查阅官网 **[GEO 监测指标与口径](https://www.xiaozhihe.com/methodology)**。

| 档位 | 指标名称 | 关注重点 |
|---|---|---|
| **P0 核心指标** | 品类可见率 | 品牌在同类问题 AI 回答中的可见表现（展开为前三率、首推率与竞品对照） |
| **P1 辅助指标** | 我方信源引用率、信源平台分布、情感中正率 | 衡量品牌信源被 AI 引用的比例、主要引用来源平台以及 AI 评价倾向护栏 |
| **P2 进阶指标** | 事实覆盖率、事实正确率 | 结合已确认的品牌事实，核查 AI 回答是否准确、完整地传递关键信息 |

## 连接外部 AI Agent

通过 [`xiaozhihe-cli`](https://github.com/xiaozhihe-geo/xiaozhihe-cli)，外部 AI Agent 可以读取品牌规范、核对知识库稿件、查看监测与诊断结果，也可以预检文章或准备视频发布清单。视频原片由本人在浏览器选择，最后由本人在各站发表。

涉及会员 Token 的任务先预估费用，再由本人确认。试点账号可通过当前 Agent 分步处理部分监测、诊断和优化任务。具体范围与费用见 [Agent 接入指南](https://github.com/xiaozhihe-geo/xiaozhihe-cli/blob/main/docs/agent-integration.md)。

- 采用 **OAuth 2.1（PKCE S256）** 本机浏览器授权，权限实时继承当前账号角色与品牌范围，随时可在控制台一键撤销设备。
- 安装脚本与预编译二进制包统一由官网 [`https://www.xiaozhihe.com/cli/install.md`](https://www.xiaozhihe.com/cli/install.md) 提供并做 SHA-256 校验。

## 官方公开入口

| 入口 | 地址 | 说明 |
|---|---|---|
| 官方网站 | [`https://www.xiaozhihe.com/`](https://www.xiaozhihe.com/) | 产品总览与入口 |
| 产品介绍 | [`https://www.xiaozhihe.com/product`](https://www.xiaozhihe.com/product) | 五步工作流、产品视频与核心界面介绍 |
| 免注册示例品牌 | [`https://www.xiaozhihe.com/demo/overview`](https://www.xiaozhihe.com/demo/overview) | 无需登录，直接浏览完整控制台交互演示 |
| 免费试测 | [`https://www.xiaozhihe.com/signup`](https://www.xiaozhihe.com/signup) | 注册账号，体验面向四家 AI 平台的免费试测 |
| 套餐与价格 | [`https://www.xiaozhihe.com/pricing`](https://www.xiaozhihe.com/pricing) | 按月与按年订阅方案，现行套餐与价格以官网为准 |
| 指标口径 | [`https://www.xiaozhihe.com/methodology`](https://www.xiaozhihe.com/methodology) | 六项监测指标公开定义与适用边界 |
| GEO 学习中心 | [`https://www.xiaozhihe.com/learn`](https://www.xiaozhihe.com/learn) | 8 节 GEO 系统概念课与 [8 节产品使用教程](https://www.xiaozhihe.com/learn/guide) |
| 常见问题 | [`https://www.xiaozhihe.com/faq`](https://www.xiaozhihe.com/faq) | 定位、采样边界、订阅、权限与合规说明 |
| 命令行手册 | [`https://www.xiaozhihe.com/cli/docs`](https://www.xiaozhihe.com/cli/docs) | 官网在线版 `xzh` 命令速查 |

## 运营主体与开放边界

- **对外运营工作室**：杭州凌野工作室（法定公示信息见官网 [营业执照信息](https://www.xiaozhihe.com/license)、[用户协议](https://www.xiaozhihe.com/terms) 与 [隐私政策](https://www.xiaozhihe.com/privacy)）。
- **官方联系邮箱**：`hello@xiaozhihe.com`
- **开放范围说明**：本 GitHub 组织用于发布小纸鹤 GEO 的官方公开文档、CLI 接入规范、标准 Agent Skill 与脱敏示例；SaaS 平台核心代码、采集插件及预编译客户端以闭源形式由官网提供服务。
