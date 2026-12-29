# AFAC —《杀戮尖塔 2》通用人物模组 AI 测试与自优化框架架构规范

> **作者**：[Cloudawolf](https://github.com/Cloudawolf)
> **开源协议**：GPL-3.0 License（仅约束框架代码；角色配置模板 `character_profile.json` 与导出统计报告不受 GPL 传染约束）
> **文档状态**：v1.0（设计评审稿 — 确认后再启动编码）
> **目标游戏**：*Slay the Spire 2*（Godot 4.5+ / C# .NET 9.0 原生模组加载架构，核心命名空间 `MegaCrit.Sts2.Core`）
> **工作区**：`d:\work\project\tryslaymod\AFAC`

---

## 1. 项目定位与核心设计原则

### 1.1 目标定位
- **首要目标（一期核心）**：为《杀戮尖塔 2》人物模组作者提供一套**通用、免配置外部环境、可自我优化**的自动化爬塔测试工具。支持指定人物模组、指定进阶难度（Ascension）、固定种子批次与强制注入测试卡/遗物，完成数据收集、单卡/单遗物平衡性统计以及策略权重持续迭代。
- **二期目标（一期仅预留接口）**：在多人联机模式下作为可控、具备角色适配能力的 AI 队友。

### 1.2 四大核心设计原则
1. **纯 C# 零外部运行时依赖**
   全流程（状态采集、混合决策、权重训练、报告生成、离线队列同步）均基于 .NET 9.0 / C# 实现。玩家与模组作者订阅即用，**无需安装 Python、PyTorch 或本地 CUDA 环境**；服务端/GitHub Actions 仅靠纯 CPU 即可秒级完成批量统计聚合与权重迭代。
2. **通用基底 + 角色增量适配（类 LoRA 架构）**
   不依赖强绑定原版词表的黑盒神经网络权重，也不依赖高成本、低吞吐的在线大模型 API。采用**“可读先验模板 + 轻量可训练增量权重”**双层结构：人类与外部 AI 均能直接阅读和编辑角色配置，程序则在实战中安全地微调增量参数并保留历史快照。
3. **兼容性、防卡死与异常隔离优先**
   通过 `MegaCrit.Sts2.Core`（`CharacterModel`、`CardModel`、`RelicModel`、`PowerModel`、`PotionModel`、`CombatState`）统一抽象常规机制；针对第三方自定义资源/特殊 UI 提供**只读探针绑定 + 截断降级 + 三级 Watchdog + 崩溃现场转储与自动续跑**机制，确保陌生模组不会导致批量测试中断。
4. **数据防污染与受控实验隔离**
   所有统计与权重桶严格以 `(ModId, ModVersion, CardPoolHash, StS2Version, Ascension)` 为联合主键隔离。**开启固定种子或强制注入测试卡/遗物的受控实验局绝不混入自然抓牌的常规统计大盘**，私有开发测试区与社区公开数据池通过 Token 彻底分流。

---

## 2. 整体系统架构与模块划分

### 2.1 总体架构图

```mermaid
flowchart TD
    subgraph Game["Slay the Spire 2 (Godot 4.5 / .NET 9.0)"]
        Core["MegaCrit.Sts2.Core (Character/Card/Relic/Power/CombatState)"]
        UI["Game UI / Custom Mod Popups"]
    end

    subgraph Client["AFAC Mod (Pure C# .NET 9.0)"]
        Driver["Afac.Driver (游戏驱动层)"]
        Brain["Afac.Brain (混合决策核心层)"]
        Optimizer["Afac.Optimizer (自迭代优化层)"]
        ConfigUI["Afac.ConfigUI (角色配置页与 AI 建档)"]
        Analytics["Afac.Analytics (统计与报告引擎)"]
        Sync["Afac.Sync (离线队列与同步客户端)"]
    end

    subgraph Backend["集中同步后端 (二选一 / 统一协议)"]
        PC["模式 1: 本机 Afac.SyncServer + Cloudflare Tunnel"]
        GH["模式 2: Cloudflare Worker + GitHub 仓库 + Actions"]
    end

    subgraph ExternalAI["外部 AI / 模组作者工作流"]
        Author["模组作者 / 外部 Coding AI"]
    end

    Core --> Driver
    UI --> Driver
    Driver -->|"CompactCombatState / LegalActions"| Brain
    Brain -->|"SelectedAction"| Driver
    Driver -->|"TelemetryEvents / CrashDump"| Analytics
    Driver -->|"EpisodeSummary"| Optimizer

    ConfigUI -->|"导入/导出 character_profile.json"| Brain
    ConfigUI -->|"export_bundle (Metadata + Schema + Prompt)"| Author
    Author -->|"初始 profile.json"| ConfigUI

    Optimizer -->|"更新 adapter_weights (保留快照)"| Brain
    Analytics -->|"CSV / JSON / report.html / balance_digest"| Author
    Analytics -->|"脱敏 RunBatch JSON"| Sync

    Sync <-->|"HTTPS REST + Store-and-Forward"| PC
    Sync <-->|"HTTPS REST + ETag 缓存"| GH
    PC -->|"本地 SQLite + CLI 聚合训练"| Sync
    GH -->|"Actions 跑 afac-cli 聚合并发布 Releases/Pages"| Sync
```

### 2.2 六大核心模块职责

| 模块 | 核心子组件 | 主要职责 |
| :--- | :--- | :--- |
| **`Afac.Driver`** | `StateExtractor`、`ActionAdapter`、`WatchdogAndRecovery`、`SpeedAndAutomationController`、`ExperimentController` | 读取原版与第三方 Mod 状态并转为轻量快照；统一执行游戏动作；控制动画加速/跳帧与自动续跑；执行固定种子与强制卡/遗物注入；提供三级防卡死与异常隔离转储。 |
| **`Afac.Brain`** | `BaseEvaluator`、`CharacterProfileStore`、`CombatBeamSearch`、`MacroDecisionScorer`、`PolicyModeController` | 加载通用基底权重与当前角色的类 LoRA 模板；战斗内执行局部束搜索（Beam Search），遇未知效果截断降级并动态重规划；战斗外执行特征打分；按运行模式切换探索/利用策略。 |
| **`Afac.Optimizer`** | `LocalIncrementalUpdater`、`BatchAggregatorAndTrainer` | 本地端在每局/每批次后执行 Empirical Bayes 单卡权重增量更新与轻量 CEM/SPSA 评估权重微调；CLI 端执行多源数据的集中聚合、版本 Warm Start 继承与漂移裁剪。 |
| **`Afac.ConfigUI`** | `CharacterConfigPanel`、`MetadataExporter`、`ProfileValidator` | 为每个已安装人物模组提供独立配置页；一键打包角色元数据、JSON Schema 与 AI 建档提示词；对导入配置做 ID 存在性校验、自定义探针实时试读与数值边界保护。 |
| **`Afac.Analytics`** | `TelemetryRecorder`、`MetricsAggregator`、`ReportExporter` | 采集逐回合/逐战/整局遥测事件；计算宏观及单卡/单遗物平衡性指标；驱动游戏内看板并导出 CSV、JSON、单文件可视化 HTML 与面向 AI 的 `balance_digest`。 |
| **`Afac.Sync`** | `SyncClient`、`OfflineQueueStore`、`ProtocolModels`（另附服务端 `Afac.SyncServer` 与 CLI `afac-cli`） | 客户端内置本地 `Store-and-Forward` 离线持久化队列与指数退避重试；统一对接本机接收端或 Cloudflare Worker + GitHub 零服务器后端；支持 `ETag` 增量拉取最新模板权重包。 |

### 2.3 推荐仓库目录结构

```text
AFAC/
├── docs/
│   ├── ARCHITECTURE.md                  # 本架构与接口规范文档
│   └── character_profile.schema.json    # 随构建分发的标准 JSON Schema
├── src/
│   ├── Afac.Core/                       # 公共 DTO、CompactCombatState、Profile 模型、协议契约
│   ├── Afac.Brain/                      # 基底评估器、Beam Search、Macro Scorer、探索策略
│   ├── Afac.Optimizer/                  # 增量更新器、CEM/SPSA 调优器、版本继承
│   ├── Afac.Analytics/                  # 遥测记录、指标聚合、CSV/HTML/BalanceDigest 导出
│   ├── Afac.Sync/                       # REST 同步客户端、Store-and-Forward 离线队列
│   ├── Afac.Mod/                        # STS2 原生模组入口 ([ModInitializer])、Driver、ConfigUI
│   ├── Afac.Cli/                        # 纯 C# 跨平台 CLI (afac-cli aggregate-and-train)
│   └── Afac.SyncServer/                 # 可选：本机轻量 ASP.NET Core Minimal API + SQLite 接收端
├── deploy/
│   ├── cloudflare-worker/               # 可选：模式 2 的极薄校验转发 Worker 脚本
│   └── github-workflows/                # 可选：自动聚合统计并发布 Releases/Pages 的 Workflow
├── tests/
│   ├── Afac.Brain.Tests/                # Beam Search、截断降级、评估函数单元测试
│   ├── Afac.Optimizer.Tests/            # 收缩更新、漂移裁剪、A/B 种子评估测试
│   └── Afac.Analytics.Tests/            # 卡手率、WinrateDelta、防污染过滤测试
└── mod_manifest.json                    # STS2 模组清单
```

---

## 3. 角色配置页、AI 辅助建档与“类 LoRA”模板 Schema 规范

### 3.1 每人物模组独立配置页面（`Afac.ConfigUI`）

游戏内为每个已发现的 `CharacterModel`（按 `ModId + CharacterId` 索引）提供独立的配置标签页，布局分为 6 个区块：

1. **基础信息与版本指纹**：显示 `ModId`、`CharacterId`、`ModVersion`、自动计算的 `CardPoolHash`（对排序后的卡池/遗物池 ID、费用、数值与描述哈希生成）、当前模板来源（`ai_generated` / `manual` / `auto_trained`）及迭代轮次 `iteration`。
2. **运行与实验控制**：选择执行驱动模式、策略模式、指定 `Ascension`、目标跑局数、导入固定种子列表（`seed_batch`）、配置强制测试卡/遗物（`forced_injections`）、开启/关闭向本地或集中端上报及工作区模式（`private` / `public`）。
3. **自定义状态绑定与探针试读器**：列表展示 `custom_state_bindings`，支持点击**“当前状态试读”**实时测试每个 `power_stack` / `pile_or_tag_count` / `reflection_member` 探针是否读取成功、当前值及裁剪区间，避免拼错属性名导致静默失效。
4. **先验策略编辑区（`priors`）**：可视化/JSON 双模式编辑流派原型（`archetypes`）、核心卡抓位/升级偏好、协同对、遗物/药水偏好与目标卡组厚度。
5. **权重快照与回滚区（`adapter_weights`）**：展示各轮迭代的胜率、平均层数与权重漂移幅度曲线；支持一键对比任意两版快照、回滚至历史版本或重置增量层（保留 `priors` 不动）。
6. **导入 / 导出与 AI 建档区**：
   - **一键导出 AI 建档包（`export_bundle/`）**
   - **导入初始或编辑后的 `character_profile.json`**（自动触发 `ProfileValidator` 校验）
   - **导出平衡性统计报告**（CSV / JSON / `report.html` / `balance_digest.md`）

### 3.2 三层分离的“类 LoRA”模板规范（`character_profile.json`）

为了同时满足**人类/AI 可读可编**与**程序安全持续自迭代**，模板采用严格分离的三层结构（**程序优化器永远只改写 `adapter_weights`，绝不篡改作者或 AI 编写的 `priors`**）：

- **元数据与绑定层**：`meta` + `custom_state_bindings` + `custom_effect_hints`
- **先验层（冻结或手动编辑）**：`priors`（流派、卡牌/遗物先验、协同关系、宏策略偏好）
- **增量适配层（程序可训练）**：`adapter_weights`（相对基底与先验的稀疏增量权重、`lora_scale` 缩放因子及历史快照列表）

#### 3.2.1 字段规范说明

| 顶层字段 | 关键子字段 | 类型与约束 | 说明 |
| :--- | :--- | :--- | :--- |
| `meta` | `schema_version` | `string` (SemVer) | 如 `"1.0.0"`，用于向后兼容校验 |
| `meta` | `mod_id` / `character_id` | `string` | 唯一标识角色模组与角色 |
| `meta` | `mod_version` / `card_pool_hash` | `string` | 版本与卡池结构 SHA-256 前 16 位 |
| `meta` | `parent_profile_version` | `string?` | 版本改动时指向旧版，实现 Warm Start 权重继承 |
| `meta` | `origin` | `enum` | `"ai_generated"` / `"manual"` / `"auto_trained"` / `"hybrid"` |
| `meta` | `iteration` | `int >= 0` | 自动迭代次数 |
| `custom_state_bindings[]` | `id`, `display_name` | `string` | 绑定变量唯一键与显示名 |
| `custom_state_bindings[]` | `source_type` | `enum` | `"power_stack"` / `"pile_or_tag_count"` / `"reflection_member"` |
| `custom_state_bindings[]` | `locator` | `string` | Power ID、标签表达式，或受白名单限制的只读反射路径 |
| `custom_state_bindings[]` | `min_value` / `max_value` / `default_value` | `double` | 数值 `clamp` 边界与读取失败时的安全默认值 |
| `custom_state_bindings[]` | `value_per_unit` | `double` | 每单位资源折算到状态价值函数的初始基础分 |
| `custom_state_bindings[]` | `thresholds[]` | `object[]` | 质变阈值数组：`{ "at": 3, "bonus": 8.0, "mode": "gte" }` |
| `custom_state_bindings[]` | `track_in_beam_search` | `bool` | 是否纳入轻量战斗摘要参与 Beam Search 推演 |
| `custom_effect_hints` | `<card_id>` | `object` | `{ "state_deltas": {...}, "energy_gain": 0, "opaque_truncate": false }` |
| `priors` | `archetypes[]` | `object[]` | 流派名、核心卡 ID、联动卡 ID、最低成型张数、目标组件权重 |
| `priors` | `card_priors` | `map<string, object>` | `base_pick`, `upgrade_priority`, `phase_bias` (Act 1/2/3), `play_order_tag` (`opener`/`finisher`/`scaling`/`defense`/`cycle`), `synergies` |
| `priors` | `relic_priors` / `potion_priors` | `map<string, double>` | 基础抓取/留存偏好分 |
| `priors` | `macro_preferences` | `object` | 目标卡组厚度区间、路线节点偏好（精英/问号/商店/火堆）、低血量求稳阈值 |
| `adapter_weights` | `lora_scale` | `double` (`[0.0, 2.0]`) | 增量层全局缩放系数 $\alpha$（默认 `1.0`，调为 `0` 可退回纯先验基线） |
| `adapter_weights` | `max_abs_delta` | `double` | 单项权重最大漂移上界 $\Delta_{\max}$，防止过拟合炸权重 |
| `adapter_weights` | `eval_delta` | `map<string, double>` | 相对通用基底的 HP/格挡/伤害/过牌/费用及各自定义资源权重增量 |
| `adapter_weights` | `card_pick_delta` | `map<string, double[3]>` | 按 Act 1 / Act 2 / Act 3 分段的抓位增量分 |
| `adapter_weights` | `card_play_delta` | `map<string, double>` | 单卡在战斗内作为截断节点或打分项的期望增量分 |
| `adapter_weights` | `synergy_delta` | `map<string, double>` | 稀疏卡对协同增量，键格式 `"CARD_A::CARD_B"`（字典序归一化） |
| `adapter_weights` | `history_snapshots[]` | `object[]` | 保留最近若干次迭代的指标摘要与权重差异指针，支持一键回滚 |

#### 反射探针安全边界与结构化报错诊断（`reflection_member`）

为兼顾第三方模组特殊资源的兼容性、运行安全性与排错体验，`reflection_member` 探针遵循以下三项机制与报错规范：

1. **只读字段 / 无参属性（安全边界）**：仅允许读取当前 `Player`、`Creature`、该角色 `PowerModel` / `CharacterModel` 对象树下的**只读字段与无参属性**，严格禁止调用带参或可能改变游戏状态的方法、索引器、静态写字段及越界命名空间（防止角色配置误改状态或导入恶意配置）。
2. **类型缓存（编译委托缓存）**：首次按路径解析后编译并缓存强类型读取委托（getter），后续每帧/每回合状态读取均为纳秒级，避免高频反射拖垮帧率或极速挂机吞吐。
3. **失败 3 次自动熔断（故障隔离）**：若某个探针连续失败 3 次（如 Mod 更新后字段改名、路径拼写错误或第三方属性抛异常），**仅熔断停用这一个故障探针**并回退到 `default_value`（支持在配置页试读器手动重置恢复），绝不影响其他正常探针或中断整批爬塔测试。
4. **结构化报错类型与诊断输出（`ProbeErrorCode`）**：所有报错（含熔断前每次失败）均保留完整上下文，同步输出到**游戏内角色配置页红字诊断面板、本地日志及导出报告的 `probe_diagnostics` 字段**：

| 错误类型枚举（`ProbeErrorCode`） | 触发原因 | 附加诊断信息 |
| :--- | :--- | :--- |
| `PathSyntaxError` | 路径格式非法（空串、连续点号、含非法字符） | 原始 `locator` 与非法位置索引 |
| `MemberNotFound` | 目标对象上不存在指定字段或属性 | 自动列出目标类型上最相近的公开字段/属性候选名，辅助快速纠错 |
| `BlockedBySecurityWhitelist` | 命中只读安全拦截（如尝试调用方法、索引器或越界命名空间） | 被拦截的具体路径段与拦截规则说明 |
| `NullReferenceInChain` | 路径中间段对象为 `null`（如战外某战斗组件尚未初始化） | 为空的中间段名称及当前场景状态 |
| `TypeConversionFailed` | 返回值无法安全转换为 `double` 数值 | 实际运行时类型名与值摘要 |
| `TargetInvocationException` | 第三方 Mod 的属性 getter 自身内部抛出异常 | 原始 C# 异常类型名、消息与简短堆栈 |
| `CircuitBreakerOpen` | 同一探针已连续失败 3 次并触发自动熔断 | 累计失败次数与最近一次原始 `ProbeErrorCode` |

#### 3.2.2 完整示范实例（`character_profile.json`）

```json
{
  "meta": {
    "schema_version": "1.0.0",
    "mod_id": "example.chrono_weaver",
    "character_id": "CHRONO_WEAVER",
    "mod_version": "0.3.2",
    "card_pool_hash": "a94f3c81d20b7e15",
    "parent_profile_version": "0.3.1",
    "origin": "ai_generated",
    "iteration": 4,
    "updated_at_utc": "2026-12-29T10:30:00Z"
  },
  "custom_state_bindings": [
    {
      "id": "temporal_charge",
      "display_name": "时痕充能",
      "source_type": "power_stack",
      "locator": "CHRONO_TEMPORAL_CHARGE_POWER",
      "min_value": 0.0,
      "max_value": 12.0,
      "default_value": 0.0,
      "value_per_unit": 2.4,
      "thresholds": [
        { "at": 3.0, "bonus": 6.0, "mode": "gte" },
        { "at": 6.0, "bonus": 14.0, "mode": "gte" }
      ],
      "track_in_beam_search": true
    },
    {
      "id": "echo_pile_size",
      "display_name": "回响槽位计数",
      "source_type": "reflection_member",
      "locator": "Player.CustomState.EchoSlots.Count",
      "min_value": 0.0,
      "max_value": 5.0,
      "default_value": 0.0,
      "value_per_unit": 3.0,
      "thresholds": [],
      "track_in_beam_search": false
    }
  ],
  "custom_effect_hints": {
    "CHRONO_TICK": {
      "state_deltas": { "temporal_charge": 1.0 },
      "energy_gain": 0,
      "opaque_truncate": false
    },
    "CHRONO_SHATTER_TIMELINE": {
      "state_deltas": { "temporal_charge": -3.0 },
      "energy_gain": 1,
      "opaque_truncate": false
    },
    "CHRONO_PARADOX_GAMBLE": {
      "state_deltas": {},
      "energy_gain": 0,
      "opaque_truncate": true
    }
  },
  "priors": {
    "archetypes": [
      {
        "id": "charge_burst",
        "display_name": "充能爆发",
        "core_cards": ["CHRONO_SHATTER_TIMELINE", "CHRONO_OVERCLOCK"],
        "enabler_cards": ["CHRONO_TICK", "CHRONO_PENDULUM"],
        "min_core_count": 1,
        "affinity_bonus": 1.2
      }
    ],
    "card_priors": {
      "CHRONO_TICK": {
        "base_pick": 0.65,
        "upgrade_priority": 0.8,
        "phase_bias": [0.3, 0.0, -0.2],
        "play_order_tag": "opener",
        "synergies": { "CHRONO_SHATTER_TIMELINE": 0.9 }
      },
      "CHRONO_SHATTER_TIMELINE": {
        "base_pick": 0.95,
        "upgrade_priority": 1.0,
        "phase_bias": [0.1, 0.3, 0.4],
        "play_order_tag": "finisher",
        "synergies": { "CHRONO_TICK": 0.9 }
      },
      "CHRONO_PARADOX_GAMBLE": {
        "base_pick": 0.15,
        "upgrade_priority": 0.2,
        "phase_bias": [-0.3, 0.0, 0.2],
        "play_order_tag": "cycle",
        "synergies": {}
      }
    },
    "relic_priors": {
      "CHRONO_STOPWATCH": 1.2,
      "CHRONO_BROKEN_GEAR": 0.4
    },
    "potion_priors": {
      "CHRONO_TIME_FLASK": 0.8
    },
    "macro_preferences": {
      "target_deck_min": 18,
      "target_deck_max": 28,
      "oversize_penalty_per_card": 0.08,
      "low_hp_ratio_threshold": 0.42,
      "route_weights": {
        "elite": 0.9,
        "shop": 0.5,
        "event": 0.4,
        "rest": 0.6,
        "monster": 0.3
      }
    }
  },
  "adapter_weights": {
    "lora_scale": 1.0,
    "max_abs_delta": 2.5,
    "eval_delta": {
      "hp_loss_penalty": 0.35,
      "block_value": 0.15,
      "damage_value": 0.2,
      "draw_value": 0.4,
      "energy_left_penalty": 0.1,
      "custom.temporal_charge": 0.65
    },
    "card_pick_delta": {
      "CHRONO_TICK": [0.22, 0.08, -0.14],
      "CHRONO_SHATTER_TIMELINE": [0.1, 0.38, 0.51],
      "CHRONO_PARADOX_GAMBLE": [-0.45, -0.2, -0.12]
    },
    "card_play_delta": {
      "CHRONO_PARADOX_GAMBLE": 1.85
    },
    "synergy_delta": {
      "CHRONO_SHATTER_TIMELINE::CHRONO_TICK": 0.34
    },
    "history_snapshots": [
      {
        "iteration": 3,
        "sample_runs": 120,
        "ascension": 10,
        "win_rate": 0.44,
        "avg_floor": 38.2,
        "snapshot_file": "snapshots/iter_003.json"
      }
    ]
  }
}
```

#### 3.2.3 精简 JSON Schema 核心约束（`character_profile.schema.json`）

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "AFAC Character Profile (LoRA-style Template)",
  "type": "object",
  "required": ["meta", "custom_state_bindings", "custom_effect_hints", "priors", "adapter_weights"],
  "properties": {
    "meta": {
      "type": "object",
      "required": ["schema_version", "mod_id", "character_id", "mod_version", "card_pool_hash", "origin", "iteration"],
      "properties": {
        "schema_version": { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },
        "mod_id": { "type": "string", "minLength": 1 },
        "character_id": { "type": "string", "minLength": 1 },
        "origin": { "enum": ["ai_generated", "manual", "auto_trained", "hybrid"] },
        "iteration": { "type": "integer", "minimum": 0 }
      }
    },
    "custom_state_bindings": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "source_type", "locator", "min_value", "max_value", "default_value", "value_per_unit", "track_in_beam_search"],
        "properties": {
          "source_type": { "enum": ["power_stack", "pile_or_tag_count", "reflection_member"] },
          "thresholds": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["at", "bonus", "mode"],
              "properties": {
                "mode": { "enum": ["gte", "eq", "lte"] }
              }
            }
          }
        }
      }
    },
    "custom_effect_hints": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "properties": {
          "state_deltas": { "type": "object", "additionalProperties": { "type": "number" } },
          "energy_gain": { "type": "number" },
          "opaque_truncate": { "type": "boolean" }
        }
      }
    },
    "priors": {
      "type": "object",
      "required": ["archetypes", "card_priors", "relic_priors", "potion_priors", "macro_preferences"]
    },
    "adapter_weights": {
      "type": "object",
      "required": ["lora_scale", "max_abs_delta", "eval_delta", "card_pick_delta", "card_play_delta", "synergy_delta", "history_snapshots"],
      "properties": {
        "lora_scale": { "type": "number", "minimum": 0.0, "maximum": 2.0 },
        "max_abs_delta": { "type": "number", "minimum": 0.1, "maximum": 10.0 }
      }
    }
  }
}
```

### 3.3 AI 辅助建档标准化工作流

1. **一键导出建档包**：作者在角色配置页点击“导出 AI 建档包”，`MetadataExporter` 自动生成目录 `export_bundle/<character_id>_<version>/`：
   - `character_dump.json`：自动反射抓取该角色全部基础属性、初始牌组/遗物、全部卡牌（ID、费用、类型、稀有度、升级前后数值、本地化文本、关键字标签）、全部遗物、专属药水、专属 `PowerModel` 列表与可读公共字段提示。
   - `character_profile.schema.json`：最新版严格校验规范。
   - `ai_prompt_template.md`：预置好角色任务说明、输出要求与禁止编造 ID 约束的提示词模板。
2. **外部 AI 生成初版配置**：作者将该目录交给任意 Coding AI（Claude / Codex / Gemini 等）生成初始 `character_profile.json`（此时 `origin` 设为 `"ai_generated"`，`adapter_weights` 保持零初始化或微弱先验）。
3. **导入校验（`ProfileValidator`）**：
   - Schema 格式与必填字段校验；
   - **ID 存在性检查**：核对每条卡牌、遗物、Power ID 是否真实存在于当前已加载角色池中（未知 ID 仅标黄警告并忽略，不崩溃）；
   - **探针实时试读校验**：验证 `reflection_member` 白名单合规性并做一次试读；
   - **数值边界裁剪**：自动夹紧超范围的 `lora_scale` 与权重极值。
4. **投入实战自迭代**：校验通过即可直接开启探索/评估批次，程序在 `adapter_weights` 上持续更新。

---

## 4. 混合决策引擎与自我更迭优化算法

### 4.1 轻量战斗状态摘要（`CompactCombatState`）

为了避免克隆完整 Godot 场景树或破坏第三方 Mod 的私有引用状态，Beam Search 仅在纯 C# 扁平结构体上推演：

- **玩家摘要**：`Hp`、`MaxHp`、`Block`、`Energy`、`DrawPileCount`、`DiscardPileCount`、`ExhaustPileCount`、核心通用 Buff 数组（力量/敏捷/易伤/虚弱/脆弱/人工制品等）、`CustomVars[]`（按 `custom_state_bindings` 索引映射的 `float` 定长数组）。
- **手牌摘要**：`CompactCard[]`（`CardId`、`Cost`、`Type`、`BaseDamage`、`Hits`、`BaseBlock`、`DrawAmount`、`ApplyVulnerable`、`ApplyWeak`、`IsRetain`、`IsExhaust`、`IsOpaque`、`TargetMode`、`HintIndex`）。
- **敌人摘要**：`CompactEnemy[]`（`EnemyId`、`Hp`、`MaxHp`、`Block`、`IntentDamagePerHit`、`IntentHits`、`IntentIsAttack`、通用 Buff 数组）。
- **预留多人字段**：`Allies[]`（`AllySummary`：当前一期默认为空数组 `[]`）、`MultiplayerContext`（默认 `null`）。

### 4.2 双层状态价值函数

任一战斗局面摘要 $s$ 的综合评分由**通用基底评估器**与**角色增量适配器**线性叠加而成：

$$V(s) = V_{\text{base}}(s; w_0) + \alpha \cdot \Delta V_{\text{lora}}(s; \Delta w_{\text{char}})$$

其中 $\alpha$ 为 `adapter_weights.lora_scale`。基底项与增量项均覆盖以下维度：

$$V(s) = -P_{\text{hp}}(\text{incoming}) + R_{\text{lethal}}(s) + R_{\text{damage}}(s) + R_{\text{scaling}}(s) + R_{\text{custom}}(s) + R_{\text{util}}(s)$$

各项具体表达式如下（所有系数均为 $w_{0,k} + \alpha \cdot \Delta w_{\text{char},k}$）：

1. **承伤非线性惩罚**（血量越低，每掉 1 血惩罚越重）：
   设预计本回合净掉血 $L = \sum_{e \in \text{alive}} \max(0, \text{IntentDmg}(e) - \text{RemainingBlock})$，当前血量比例 $r = \frac{\text{Hp}}{\text{MaxHp}}$，则：
   $$P_{\text{hp}}(L) = \begin{cases} +\infty\ (\text{极值 } -10^5), & L \ge \text{Hp} \\ w_{\text{hp}} \cdot L \cdot \left(1 + \lambda \cdot (1 - r)^2\right), & L < \text{Hp} \end{cases}$$
2. **斩杀与消除威胁收益**：
   每击杀一名敌人获得固定奖励 $w_{\text{kill}} + w_{\text{mitigate}} \cdot \text{PreventedIntentDmg}(e)$；若全部敌人存活数为 0（本回合结束战斗），直接附加高额胜利常数并扣除实际战损。
3. **敌方有效血量削减与易伤/虚弱收益**：
   $$R_{\text{damage}}(s) = w_{\text{dmg}} \cdot \text{TotalHpRemoved} + w_{\text{vuln}} \cdot \text{WeightedVuln} + w_{\text{weak}} \cdot \text{WeightedWeak}$$
4. **长期 Scaling 与通用能力收益**：
   力量、敏捷、每回合额外抽牌/能量、护甲留存等按预期剩余回合数 $T_{\text{est}}$ 折现（敌人总血量低时自动缩小 $T_{\text{est}}$，防止残局瞎叠 Buff 不斩杀）。
5. **自定义资源价值（来自 `custom_state_bindings`）**：
   $$R_{\text{custom}}(s) = \sum_{j} \left[ (v_j + \alpha \cdot \Delta w_{\text{custom},j}) \cdot x_j + \sum_{t \in \text{thresholds}_j} \mathbf{1}_{\text{cond}(x_j, t)} \cdot t.\text{bonus} \right]$$
6. **手牌与资源利用率**：
   $$R_{\text{util}}(s) = w_{\text{draw}} \cdot \text{ExpectedDraw} - w_{\text{wasteE}} \cdot \text{UnspentEnergy} - w_{\text{dead}} \cdot \text{NonRetainLeftoverCards}$$

### 4.3 战斗内局部束搜索（`CombatBeamSearch`）

- **核心参数**（均可在配置页调节）：束宽 $K = 8$，最大深度 $D = 8$ 步，单次规划时间预算 $T_{\text{budget}} = 15\text{ ms}$。
- **状态转移与优雅降级规则**：
  - **可推演卡牌**（常规攻击/格挡/上 Buff/加能量，或 `custom_effect_hints` 中已声明 `state_deltas` 且 `opaque_truncate = false` 的角色卡）：在 `CompactCombatState` 上直接应用数值变化并继续向下展开。
  - **不透明截断卡牌**（随机抽牌/发现/衍生多选/未声明效果的第三方黑盒卡）：不尝试猜测随机结果，直接将其标记为**截断节点**，结算已知费用并叠加跨局学习的单卡期望增量分 $\hat{Q}_{\text{opaque}}(c) = q_0(c) + \alpha \cdot \Delta w_{\text{play}}(c)$，终止该分支后续展开。
- **动态重规划（Re-plan）**：每次仅执行最优路径的**第一步动作**；每当游戏返回真实新状态（尤其打出抽牌/黑盒卡/触发遗物后），立即清空旧束并基于最新真实状态重新规划。
- **目标选择剪枝**：单体攻击对所有存活敌人分别展开；相同意图与等效防御的同质小怪可合并代表节点以控制分支因子。
- **药水使用规则**：默认保留药水，仅当预测净掉血触发高危阈值或使用药水能达成关键斩杀/省下大幅战损时纳入候选动作。

### 4.4 战斗外宏决策打分（`MacroDecisionScorer`）

非战斗场景不模拟战斗，直接采用特征打分 + 跨局修正，覆盖选牌、选遗物、升级、商店、路线与事件：

#### 选牌打分公式
在 Act $a \in \{1, 2, 3\}$ 面对候选卡 $c$ 与当前卡组 $\mathcal{D}$ 时：

$$S_{\text{pick}}(c \mid \mathcal{D}, a) = b_{\text{prior}}(c, a) + \alpha \cdot \Delta w_{\text{pick}}[c][a] + \sum_{g \in \text{archetypes}} \text{Affinity}(c, g, \mathcal{D}) + \sum_{d \in \mathcal{D}} \left(s_{\text{prior}}(c, d) + \alpha \cdot \Delta w_{\text{syn}}(c, d)\right) - P_{\text{size}}(|\mathcal{D}|) + \epsilon_{\text{exp}}(c)$$

其中：
- $P_{\text{size}}(|\mathcal{D}|) = \max(0, |\mathcal{D}| - \text{target\_deck\_max}) \cdot \text{oversize\_penalty}$；
- **跳过（Skip）基准分**：若所有候选卡得分均低于跳过阈值 $\tau_{\text{skip}}$，AI 自动选择跳过卡牌奖励；
- **探索项 $\epsilon_{\text{exp}}(c)$**：仅在`探索采样模式`下激活，采用 UCB 形式：
  $$\epsilon_{\text{exp}}(c) = \kappa \cdot \sqrt{\frac{\ln(N_{\text{total}} + 1)}{n_c + 1}}$$
  强制冷门牌与未充分采样卡牌获得测试机会，避免 AI 过早收敛。

#### 其他宏决策规则
- **选遗物 / 选药水**：基础先验分 + 历史 `WinrateDelta` 增量 + 当前构筑关键词契合度。
- **火堆选择**：当血量比例低于 `low_hp_ratio_threshold`（考虑下一战风险）选择休息，否则对可升级牌按 `upgrade_priority + delta` 排序升级；若无高价值升级且支持其他模组火堆按钮则纳入候选比较。
- **路线规划**：基于 `route_weights`、当前血量风险（低血避精英、高血找精英）、金币充裕度（够删牌/买遗物时提高商店权重）做浅层 DP 回溯规划整层最优路径。
- **商店决策**：优先评估删牌收益（基础打击/防御与诅咒高优先级），其次按 `性价比 = (CardOrRelicScore - SkipThreshold) / GoldCost` 贪心购买。
- **未知事件**：优先选择已知安全收益选项；对未知第三方 Mod 事件按文本数字关键词（血量/金币/诅咒/遗物风险估算）+ 历史选项统计平均收益兜底。

### 4.5 跨局自我更迭优化算法（纯 C#、低样本高效）

针对模组作者通常只有几十至几百局样本的场景，禁用高方差纯策略梯度，采用以下**双重低样本稳定更新器**：

#### 1. 单卡抓位、打出与协同增量更新（Empirical Bayes 收缩估计）
对于每张牌在分段 $a$ 的历史自然局样本，计算相对大盘基准胜率 $\bar{p}$ 与相对平均推进层数：

$$\hat{\delta}_c = \frac{n_c}{n_c + m_0} \cdot \left[ \eta_w (\text{WinrateWith}_c - \bar{p}) + \eta_f \cdot \frac{\text{FloorWith}_c - \bar{f}}{50} - \eta_d \cdot \text{DeadHandRate}_c \right]$$

- $m_0$ 为先验平滑常数（默认 `20`），保证只有 2~3 局样本时不会被运气波动带偏。
- 增量更新与 L2 漂移裁剪：
  $$\Delta w_{\text{pick}}[c][a] \leftarrow \text{clip}\left((1 - \rho)\Delta w_{\text{pick}}[c][a] + \mu \cdot \hat{\delta}_c,\ -\Delta_{\max},\ +\Delta_{\max}\right)$$
- **黑盒卡打出价值 $\Delta w_{\text{play}}[c]$**：根据“打出该牌的回合 vs 未打出对比回合的期望血损改善差”做同样的收缩平滑更新。
- **版本改动 Warm Start**：当 `CardPoolHash` 发生变化但作者指定 `parent_profile_version` 时，自动继承未变卡牌权重（乘衰减系数 `0.7` 降低历史置信度），新增卡牌从 `priors` 零增量启动。

#### 2. 评估器与自定义资源权重更新（轻量 CEM / SPSA）
按批（如每 20~40 局）对 `eval_delta`（约 6~15 维低维连续向量）做轻量**交叉熵方法（CEM）**或**同步扰动随机逼近（SPSA）**微调：

- **综合适应度函数**：
  $$F(\theta) = \omega_1 \cdot \text{WinRate}(\theta) + \omega_2 \cdot \frac{\text{AvgFloor}(\theta)}{F_{\max}} - \omega_3 \cdot \frac{\text{AvgHpLossPerCombat}(\theta)}{\text{MaxHp}}$$
- 若配置了**固定种子批次（Seed Batch）**，优先采用配对种子差分评价 $F(\theta^+) - F(\theta^-)$，大幅消除发牌与随机事件噪声。
- 仅当新候选参数在验证批次下严格不劣于当前最优且不触发崩溃异常时才提交新快照，并记录到 `history_snapshots`。

---

## 5. 兼容性、操作抽象、防卡死看门狗与异常隔离

### 5.1 `IActionAdapter` 统一操作抽象

所有游戏操作通过强类型接口下发，屏蔽原版与第三方 Mod UI 节点差异：

```csharp
public enum AfacActionKind
{
    PlayCard,
    UsePotion,
    EndTurn,
    PickCardReward,
    SkipReward,
    TakeRelicOrGold,
    ChooseMapNode,
    SelectEventOption,
    ChooseRestSiteOption,
    ShopPurchase,
    ShopPurgeCard,
    ShopLeave,
    ResolveGenericChoice, // 通用多步选牌/衍生牌多选一/自定义弹窗
    DismissModal,
    AbortRun
}

public interface IActionAdapter
{
    IReadOnlyList<LegalAction> EnumerateLegalActions(GameSceneSnapshot snapshot);
    Task<ActionResult> ExecuteAsync(LegalAction action, CancellationToken ct);
}
```

对于**多步选牌、衍生牌多选一、指定手牌/弃牌堆目标或第三方自定义弹窗**，采用两层处理策略：

1. **第一层（原版及遵循原版基类的 Mod — 强类型标准适配器，精准自动选且不报错）**：针对《杀戮尖塔 2》原版内置的全部多步交互界面（手牌弃牌/消耗/升级/放回牌堆顶、抽牌堆/弃牌堆/消耗堆检索、衍生牌/发现多选一、Boss 遗物/普通奖励、商店删牌、火堆升级），直接读取游戏底层选择控制器的**合法候选列表、最少/最多可选张数（`min/max`）与选择语义**（如 `Discard`、`Exhaust`、`Upgrade`、`AddToHand`、`ReturnToDrawPile`、`Purge`）：
   - 负面/移出语义（`Discard`、`Exhaust`、`Purge`）：按当前价值函数**升序**优先选最低分牌（诅咒/状态牌/过时基础牌）；
   - 正面/获取/强化语义（`Upgrade`、`AddToHand`、`Discovery`、`Retrieve`）：按当前价值函数**降序**优先选最高分牌；
   - 提交前严格校验候选合法性与数量上下限约束，通过原版原生接口提交，**稳定自动选、不会越界或空选报错**。
2. **第二层（非标准第三方自绘弹窗 — 通用控件兜底）**：仅当遇到极少数完全不继承原版选牌控制器的第三方自定义 Godot 弹窗时，才降级启动 UI 树通用扫描器，抓取可见、可交互且未被禁用的按钮或卡牌控件构造 `ResolveGenericChoice` 合法列表（优先选非“取消/放弃”的确认或卡牌项），同时记录未识别界面类名与节点路径到 `CompatibilityWarning`，供作者排查或后续补充专项适配。

### 5.2 三级防卡死看门狗（Watchdog）

| 级别 | 触发阈值 | 自动处置动作 | 遥测记录 |
| :--- | :--- | :--- | :--- |
| **L1：单步无响应** | 动作下发后 `3s` 状态摘要无变化 | 重新拉取最新状态，若仍非法/卡住则顺延尝试 Beam Search 或 Scorer 的次优合法动作 | `watchdog_l1_retry` |
| **L2：连续失败或未知弹窗阻塞** | 连续 3 次 L1 失败，或未知弹窗停留超过 `10s` | 触发兜底策略：自动点击可合法交互的跳过/继续/第一项按钮，脱离卡死状态 | `watchdog_l2_fallback` + 写入 `CompatibilityWarning` |
| **L3：死循环或彻底卡死** | 单场战斗超过 `60` 回合，或整局 `25s` 无楼层/状态推进 | 保存完整 `CrashDump`（含状态现场），强制调用 `AbortRun` 结束本局并自动开启下一局 | `watchdog_l3_abort`（计入卡死率，不计入正常战败） |

> 所有超时阈值按动画速度倍率动态适配：在`观赏调试模式`下自动放宽阈值避免误判慢速动画。

### 5.3 异常隔离与崩溃压测机制

在关键驱动入口与 Harmony/原生 Hook 外层包裹统一的异常隔离屏障：
1. 捕获未处理异常后立即冻结当前上下文，写入 `crashes/<hash>_<timestamp>.json`（`CrashDump`），包含：
   - `Seed`、`Ascension`、`Floor`、`Act`、`CharacterId`、`ModVersion`；
   - 最近 `10` 步已执行动作序列（用于精确复现）；
   - 当前手牌、遗物、Power 列表、敌方列表与自定义探针值；
   - 异常类型、完整堆栈、当时启用的全部 Mod 清单与版本。
2. 对异常堆栈做归一化 SHA-256 指纹去重：同类崩溃累计 `occurrence_count` 并保留首例与末例完整现场，避免日志爆炸。
3. 清理残留协程与战斗锁定标记，安全返回主菜单并**自动续跑批次中的剩余局数**——既不中断挂机任务，又顺带帮作者压测出偶发崩溃点。

---

## 6. 运行模式、实验控制与统计报告规范

### 6.1 运行模式正交矩阵

执行驱动维度与策略行为维度完全解耦，作者可按测试需求自由组合：

| 执行驱动 \ 策略行为 | 探索采样模式 (`exploration`) | 强度评估模式 (`exploitation`) | 定向实验模式 (`controlled`) |
| :--- | :--- | :--- | :--- |
| **观赏调试模式 (`visual_debug`)** | 肉眼观察 AI 尝试冷门新卡 | 正常/倍速观看最优出牌连招 | 单种子慢速复现指定测试卡或崩溃 |
| **客户端极速无动画 (`fast_client`)** | 主力推荐：全卡池高兼容性快速覆盖 | 主力推荐：测角色指定难度真实胜率 | 主力推荐：固定种子批次数值 A/B 对比 |
| **无头并发模式 (`headless_future`)** | 预留扩展（仅限不耦合 UI 的 Mod） | 预留扩展（大规模回归） | 预留扩展（大规模种子压测） |

### 6.2 实验控制配置（`ExperimentSpec`）

```json
{
  "experiment_id": "exp_chrono_v032_tick_buff",
  "character_id": "CHRONO_WEAVER",
  "driver_mode": "fast_client",
  "policy_mode": "controlled",
  "ascension": 10,
  "run_count": 50,
  "seed_batch": ["SEED001", "SEED002", "SEED003"],
  "forced_injections": [
    { "kind": "card", "id": "CHRONO_TICK", "upgraded": false, "timing": "starting_deck" },
    { "kind": "relic", "id": "CHRONO_STOPWATCH", "timing": "starting_relic" },
    { "kind": "card", "id": "CHRONO_SHATTER_TIMELINE", "upgraded": false, "timing": "first_reward_guaranteed" }
  ],
  "experiment_tag": "buff_tick_charge_plus1",
  "report_upload": {
    "enabled": true,
    "workspace_mode": "private"
  }
}
```

- **强制注入时机（`timing`）**：支持 `starting_deck`（开局加入牌组）、`starting_relic`（开局赋予遗物）、`first_reward_guaranteed`（首战奖励必出）、`at_floor`（指定 `floor` 注入）。
- **防污染标记**：只要 `seed_batch` 非空或 `forced_injections` 非空，该批次所有对局自动打标 `run_type = "controlled_experiment"`，**严格与自然抓牌对局（`run_type = "natural"`）分开统计与上报**。

### 6.3 统计指标精确定义表

| 类别 | 指标名 | 精确计算定义与过滤口径 |
| :--- | :--- | :--- |
| **宏观指标** | `WinRate` | 正常通关局数 / 有效完赛局数（排除 `watchdog_l3_abort` 与崩溃局） |
| **宏观指标** | `AvgFloor` | 所有有效完赛局抵达楼层的算数平均值 |
| **宏观指标** | `DeathDistribution` | 按 `(Act, RoomType, EncounterId/BossId)` 分组的死亡占比 |
| **宏观指标** | `AvgHpLossPerCombat` | 全部普通/精英/Boss 战各自战后净掉血均值（按战型分列） |
| **宏观指标** | `AvgTurnsPerCombat` | 全部完成战斗的平均回合数 |
| **宏观指标** | `CrashRate` / `WatchdogRate` | 崩溃中止局数与触发 L2/L3 的局数占总发起局数比例 |
| **单卡指标** | `PickRate` | 卡牌 $c$ 被选择次数 / 在自然奖励界面出现总次数（仅限 `natural` 局） |
| **单卡指标** | `WinrateWith` / `WinrateWithout` | 结束时或死亡时牌组持有（或曾获取）$c$ 的胜率 vs 未持有的胜率 |
| **单卡指标** | `WinrateDelta` | `WinrateWith - WinrateWithout`（附带样本数与 Wilson 95% 置信区间） |
| **单卡指标** | `FloorDelta` | 持有 $c$ 的平均抵达层数 − 未持有的平均抵达层数 |
| **单卡指标** | `PlayRate` | 抽入手牌后在当回合被实际打出的次数 / 抽入手牌总次数 |
| **单卡指标** | `DeadHandRate` | 回合结束仍滞留手牌次数 / 抽入手牌总次数（**明确排除自带 `Retain`/保留属性、以及因敌人致死已结束战斗的情况**） |
| **单卡指标** | `UpgradeRate` / `UpgradePriorityRank` | 获得升级选项机会时被 AI 选中的比率，以及在全卡池的升级优先级排名 |
| **单卡指标** | `WeightTrajectory` | 各轮 `iteration` 下 `card_pick_delta[c]`（Act 1/2/3）与 `card_play_delta[c]` 的变化序列 |
| **单遗物指标** | `AcquireRate` / `WinrateDelta` / `FloorDelta` | 自然获取比例，以及持有 vs 未持有的胜率差与层数差 |

### 6.4 多格式报告导出规范

1. **游戏内看板**：按角色、版本指纹、Ascension、`natural / controlled` 筛选查看总览与单卡表格，支持排序（如按 `WinrateDelta` 升/降序、按 `DeadHandRate` 降序）。
2. **结构化表格**：
   - `metrics_runs.csv`：逐局明细（种子、模式、结果、层数、死因、崩溃/卡死标记、卡组列表、遗物列表）。
   - `metrics_cards.csv`：逐卡聚合指标表（含样本量、置信区间、Act 分段权重增量）。
3. **完整数据与可视化报告**：
   - `report_full.json`：完整聚合快照，支持加载两个版本报告做 A/B 对比。
   - `report.html`：**自包含单文件 HTML（零外网 CDN 依赖，双击即开）**，内置：
     - 卡牌平衡四象限散点图（横轴 `PickRate`、纵轴 `WinrateDelta`，一眼定位“无脑超模 / 冷门陷阱 / 虚高陷阱 / 隐藏强卡”）；
     - 关键卡牌 `WeightTrajectory` 迭代变化折线图；
     - Act / 精英 / Boss 死亡分布柱状图；
     - vA vs vB 数值改动对比差异视图。
4. **面向外部 AI 的精简复盘包（`balance_digest.md` & `balance_digest.json`）**：
   自动筛选并浓缩：过强异常卡（高 `PickRate` + 显著正 `WinrateDelta`）、过弱/被 AI 弃用卡（低 `PickRate` + 连续负权重漂移）、高卡手率问题卡、高频暴毙敌人节点与去重崩溃堆栈摘要。作者可直接复制喂给 AI 产出数值调整建议，再通过固定种子批次复测验证。

---

## 7. 集中数据收集与同步协议（已选定模式 2：GitHub 开源零服务器）

### 7.1 选型结论与安全红线

> **已确认选型**：本项目正式采用 **模式 2（Cloudflare Worker + GitHub 开源仓库 `AFAC` + GitHub Actions）** 作为集中数据收集与模板分发后端。模式 1（本机 `Afac.SyncServer` + `cloudflared`）仅保留为可选的本地调试/离线内网备选，二者共用同一套 REST API 协议。
> **安全红线**：**绝不能将 GitHub Personal Access Token（PAT）或任何仓库写权限密钥打包进客户端模组 `.dll` 或配置文件中**（反编译即可被恶意刷库或篡改仓库）。

为此，客户端 `Afac.Sync` 只面向**同一套 REST HTTPS 接口协议**开发，并内置 **`Store-and-Forward` 本地离线持久化队列**（上报失败或断网时落盘到 `sync_queue/`，按指数退避自动重传）。默认接入模式 2，亦可按需在配置中切换服务器地址：

```mermaid
flowchart LR
    C["AFAC 客户端 (Store-and-Forward 离线队列)"]
    subgraph Mode1["模式 1: 传到你的电脑 (Home Server)"]
        T1["Cloudflare Tunnel (cloudflared)"]
        S1["Afac.SyncServer (Minimal API + SQLite)"]
        CLI1["afac-cli aggregate-and-train"]
        T1 --> S1 --> CLI1
    end
    subgraph Mode2["模式 2: 传到 GitHub (零服务器 24h 在线)"]
        W2["Cloudflare Worker (Token 仅存环境变量 / 校验限流)"]
        GH["GitHub 仓库 (数据分支 / repository_dispatch)"]
        ACT["GitHub Actions (纯 CPU 跑 afac-cli)"]
        REL["GitHub Releases / Pages (模板 CDN + 静态看板)"]
        W2 --> GH --> ACT --> REL
    end
    C -->|"方案 A: 开发期/小圈子内测"| T1
    C -->|"方案 B: 社区公开收集"| W2
```

### 7.2 双后端模式对比

| 维度 | 模式 1：传到你的电脑（`Afac.SyncServer` + `cloudflared`） | 模式 2：传到 GitHub（Cloudflare Worker + GitHub Actions） |
| :--- | :--- | :--- |
| **硬件/费用** | 使用本机 + 免费 Cloudflare Tunnel（\$0） | Cloudflare Workers 免费额度 + GitHub Actions 免费额度（\$0） |
| **在线率** | 取决于本机开机时间（关机期间客户端自动本地排队，开机补传） | **24/7 全天候在线**，全球玩家随时上报与拉取 |
| **隐私控制** | 数据直落本机 SQLite，完全不出私域 | 公开仓可透明展示统计；私有项目数据可写入私有仓 |
| **配置复杂度** | 极低：双击运行单文件 `Afac.SyncServer` + 一条 `cloudflared` 命令 | 中等：部署 1 个轻量 Worker 脚本并配置仓库 Secret |
| **数据获取方式** | 直接打开本机目录/本地看板 | 本机随时 `git pull` 或打开自动构建的 GitHub Pages |
| **适用阶段** | 个人测试、邀请制内测群、未公开角色调试 | 创意工坊正式发布、社区众筹跑数收集 |

### 7.3 统一 REST API 协议规范

所有客户端请求均带通用请求头：
- `X-Afac-Client-Version: 1.0.0`
- `X-Afac-Client-Id: <anonymous-install-uuid>`（随机生成匿名 ID，不收集任何个人身份信息）
- `X-Afac-Project-Token: <token>`（仅 `workspace_mode = "private"` 时必填）

#### 1. 批量上报对局遥测：`POST /v1/runs/batch`

**Request Body：**
```json
{
  "schema_version": "1.0.0",
  "workspace_mode": "public",
  "mod_id": "example.chrono_weaver",
  "character_id": "CHRONO_WEAVER",
  "mod_version": "0.3.2",
  "card_pool_hash": "a94f3c81d20b7e15",
  "sts2_version": "0.115.0",
  "ascension": 10,
  "run_type": "natural",
  "experiment_tag": null,
  "env_fingerprint": {
    "enabled_mods": [
      { "id": "BaseLib", "version": "2.1.0" },
      { "id": "example.chrono_weaver", "version": "0.3.2" }
    ],
    "console_cheats_used": false,
    "policy_mode": "exploitation",
    "profile_iteration": 4
  },
  "runs": [
    {
      "run_uid": "f81d4fae-7dec-11d0-a765-00a0c91e6bf6",
      "seed": "ABC123XYZ",
      "outcome": "win",
      "floor_reached": 50,
      "death_context": null,
      "watchdog_l2_count": 0,
      "watchdog_l3_aborted": false,
      "avg_hp_loss_normal": 4.2,
      "avg_hp_loss_elite": 16.5,
      "avg_hp_loss_boss": 28.0,
      "avg_turns_per_combat": 4.1,
      "deck_card_ids": ["CHRONO_TICK", "CHRONO_SHATTER_TIMELINE"],
      "relic_ids": ["CHRONO_STOPWATCH"],
      "card_stats": [
        {
          "card_id": "CHRONO_TICK",
          "offered": 3,
          "picked": 2,
          "drawn": 18,
          "played": 15,
          "dead_hand_non_retain": 1,
          "upgrade_offered": 2,
          "upgrade_chosen": 1
        }
      ],
      "crash_fingerprints": []
    }
  ]
}
```

**Response：**
- `202 Accepted`：`{ "accepted": 1, "rejected": 0, "rejected_reasons": [] }`
- `400 Bad Request`：Schema 校验失败
- `401 Unauthorized`：私有工作区 `X-Afac-Project-Token` 无效
- `409 Conflict`：重复 `run_uid`（服务端幂等忽略，客户端视为已送达并出队）
- `429 Too Many Requests`：触发限流（附 `Retry-After` 秒数，客户端按退避排队）

#### 2. 拉取最新类 LoRA 模板权重包：`GET /v1/profiles/{modId}/{characterId}/latest`
- 查询参数：`?hash={cardPoolHash}&ascension={n}&workspace={public|private}`
- 支持请求头 `If-None-Match: "<etag>"`
- 响应：
  - `200 OK`：返回完整 `character_profile.json` + `ETag` 响应头
  - `304 Not Modified`：本地已是最新权重，零流量消耗
  - `404 Not Found`：尚无该版本公开权重包（客户端继续使用本地模板）

#### 3. 获取聚合统计摘要：`GET /v1/reports/{modId}/{characterId}/summary`
- 查询参数：`?hash={cardPoolHash}&ascension={n}&run_type={natural|controlled_experiment}`
- 响应：`200 OK`，返回压缩版指标摘要 JSON（供游戏内看板快速对照社区基准）。

#### 4. 分页与限流约定
- 单次 `POST /v1/runs/batch` 最多 `50` 局，请求体上限 `512 KB`；
- 匿名客户端默认每分钟最多上报 `6` 次批量请求、每小时上限 `500` 局；
- 列表查询类接口统一支持 `limit`（默认 `50`，最大 `200`）与 `cursor` 游标分页。

### 7.4 数据防污染与反作弊校验清单

1. **版本指纹分桶**：按 `(mod_id, character_id, mod_version, card_pool_hash, sts2_version, ascension)` 严格分桶；不同卡池哈希绝对不混算 `PickRate` / `WinrateDelta`。
2. **实验数据隔离**：`run_type == "controlled_experiment"` 自动写入独立实验表，不参与自然统计大盘和默认公开权重训练。
3. **私有/公开工作区隔离**：作者本地开发包使用 `workspace_mode = "private"` + `project_token` 独立隔离，内测数据不污染社区公开池。
4. **环境纯净度过滤**：
   - `console_cheats_used == true` 的对局自动丢弃或仅存审计日志；
   - 服务端维护外挂/全局数值破坏 Mod 黑名单，若 `enabled_mods` 命中黑名单则拒收进入公开池；
   - 支持作者标记“兼容白名单 Mod”（如纯 UI/显示增强 Mod），不影响入池。
5. **异常值截断与幂等**：服务端校验 `floor_reached`、`offered >= picked`、`drawn >= played + dead_hand` 等数学不变量，违背者直接拒收；基于 `run_uid` 幂等去重防止重传双算。

---

## 8. 二期多人模式 AI 队友预留设计

一期**不实现任何多人联机 AI 逻辑**，仅在架构与数据契约中预留以下三个零成本解耦口子，避免二期推倒重来：

1. **`IDriver` 与 `IBrain` 边界彻底分离**：决策引擎不直接引用单人场景单例或全局玩家对象，所有输入仅来自 `GameSceneSnapshot` 与 `CompactCombatState`，输出仅为 `LegalAction`。二期只需新增多人驱动适配器即可复用全部角色模板与 Beam Search 逻辑。
2. **状态结构预留队友字段**：`CompactCombatState` 预置 `Allies: AllySummary[]`（一期恒为空）和 `MultiplayerContext?`（回合同步、队友意图/格挡共享提示，一期恒为 `null`）。
3. **遥测与日志预留席位字段**：每条局数据与动作日志预留 `player_slot: int`（一期恒为 `0`），未来多人战报可直接按席位拆分分析。

---

## 9. 分阶段实施路线图（Roadmap）

| 阶段 | 核心交付目标 | 验收标准 |
| :--- | :--- | :--- |
| **Phase 1：本地单机 MVP** | 搭建 `.NET 9.0` STS2 模组骨架；实现 `Afac.Core`、`StateExtractor`、`ActionAdapter`、基础 `CombatBeamSearch` + `MacroDecisionScorer`、角色配置页基础版、三级 Watchdog 与崩溃转储、`fast_client` 跳动画自动连跑。 | 能加载原版及至少 1 个第三方人物模组，连续自动跑完 20 局不卡死、不崩溃中断；支持导出 `export_bundle` 与导入校验 `character_profile.json`。 |
| **Phase 2：自优化闭环与报告引擎** | 完成 `custom_state_bindings` 全量探针与试读器；实现 `LocalIncrementalUpdater`（Empirical Bayes + CEM/SPSA）与快照回滚；实现 `ExperimentSpec`（固定种子 + 强制注入测试卡/遗物）；输出 CSV、JSON、单文件可视化 `report.html` 与 `balance_digest`。 | 能在探索/评估/定向实验三种模式下完成 100 局跑测；明确输出全部单卡指标及权重变化轨迹；固定种子 A/B 对比可复现。 |
| **Phase 3：集中同步（模式 2 主线）** | 实现 `Afac.Sync` 离线队列客户端与 `afac-cli aggregate-and-train`；优先交付已选定的**模式 2（Cloudflare Worker 校验网关 + GitHub 开源仓库 `AFAC` + GitHub Actions 自动聚合统计并发布 Releases / Pages）**；可选保留模式 1（本机 `Afac.SyncServer`）兼容脚本供离线内网调试。 | 断网时队列不丢局、恢复后幂等补传；私有/公开工作区与实验标签正确隔离；GitHub Actions 能纯 CPU 完成聚合训练并发布静态看板；客户端可经 `ETag` 自动拉取迭代后模板。 |
| **Phase 4：进阶扩展（可选）** | 探索低 UI 耦合模组的无头并发（`headless_future`）以进一步提升吞吐量；基于预留解耦口子接入多人联机 AI 队友。 | 高并发跑局吞吐显著提升；多人模式可挂载指定角色模板协同出牌。 |
