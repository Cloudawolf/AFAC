# AFAC

面向《杀戮尖塔 2》（*Slay the Spire 2*）人物模组作者的**通用自动化测试、平衡性统计与类 LoRA 策略自优化框架**。

> **作者**：[Cloudawolf](https://github.com/Cloudawolf)
> **开源协议**：[MPL-2.0 License](./LICENSE)（Mozilla Public License 2.0）
> **当前状态**：架构规范设计完成（待确认后进入 Phase 1 编码）

## 核心特性（规划）

- **纯 C#（.NET 9.0）零外部依赖**：无需 Python、PyTorch 或 CUDA，订阅即用，GitHub Actions 纯 CPU 即可完成聚合统计与权重迭代。
- **类 LoRA 双层角色模板（`character_profile.json`）**：
  - `priors` 先验层人类与外部 AI 可直接阅读编辑（支持一键导出 `export_bundle` 辅助 AI 生成初版配置）；
  - `adapter_weights` 增量层由程序在实战中自动微调，支持快照对比与一键回滚。
- **混合决策引擎**：战斗内轻量 `CombatBeamSearch`（未知黑盒效果自动截断降级并动态重规划）+ 战斗外 `MacroDecisionScorer`（含探索 UCB 项）。
- **兼容性与容错**：
  - 原版及遵循原版基类的多步选牌/发现/检索界面使用强类型标准适配器自动选择；
  - 第三方自定义资源支持 `power_stack`、`pile_or_tag_count` 与受安全白名单保护的 `reflection_member`（编译委托缓存、连续失败 3 次自动熔断、7 种 `ProbeErrorCode` 诊断输出）；
  - 三级防卡死 Watchdog + 崩溃现场 `CrashDump` 指纹去重与自动续跑。
- **受控实验与多格式统计报告**：支持指定难度（Ascension）、固定种子批次、强制注入测试卡/遗物（与自然局严格隔离）；导出游戏内看板、CSV、JSON、单文件可视化 `report.html` 与 `balance_digest`。
- **零服务器集中同步（模式 2）**：基于 **Cloudflare Worker 校验网关 + GitHub 仓库 + GitHub Actions** 实现 24/7 安全上报、纯 CPU 聚合训练与 Releases/Pages 分发（客户端内置 `Store-and-Forward` 离线队列，**不在客户端嵌入任何 GitHub Token**）。
- **预留多人 AI 队友接口**：一期专注于单人测试与统计，架构层已预留 `IDriver / IBrain` 解耦与 `Allies` / `player_slot` 字段。

## 文档

- [系统架构与接口规范文档 (`docs/ARCHITECTURE.md`)](./docs/ARCHITECTURE.md)

## 路线图

- **Phase 1**：本地单机 MVP（`.NET 9.0` 模组骨架、驱动层、基础混合决策、Watchdog、角色配置页与 `export_bundle`）
- **Phase 2**：自优化闭环与报告引擎（探针试读器、Empirical Bayes + CEM/SPSA、受控实验、可视化报告与 `balance_digest`）
- **Phase 3**：集中同步（Cloudflare Worker 网关 + GitHub Actions 自动聚合与发布 Workflows / Pages）
- **Phase 4**：进阶扩展（无头并发压测、多人联机 AI 队友）

## License

本项目基于 [Mozilla Public License 2.0 (MPL-2.0)](./LICENSE) 开源，Copyright (c) 2026 Cloudawolf。

> **说明**：MPL-2.0 为文件级弱传染协议——对 AFAC 原有源码文件的修改需继续以 MPL-2.0 开源回馈；第三方人物模组引用 AFAC 接口进行适配、新增独立扩展文件，以及作者创建或导出的 `character_profile.json` 配置模板与各类统计报告（`CSV` / `JSON` / `report.html` / `balance_digest`）均不受传染约束。
