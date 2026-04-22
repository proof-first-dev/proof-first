<p align="center">
  <h1 align="center">proof-first</h1>
  <p align="center">
    <strong>置信度门禁、证据分级、对抗验证 — AI 编程 Agent 的验证方法论</strong>
  </p>
  <p align="center">
    不要相信 AI 的输出。先证明它。
  </p>
  <p align="center">
    <a href="#快速开始">快速开始</a> •
    <a href="#问题">问题</a> •
    <a href="#核心-workflow">核心 Workflow</a> •
    <a href="#对比">对比</a> •
    <a href="README.md">English</a>
  </p>
</p>

---

## 问题

AI 编程助手最大的问题不是写不出代码，而是**自信地给你错误答案**。

表面问题（Karpathy 已指出）：默默做假设、过度工程化、顺手改无关代码。

**真正致命的问题**：

- 🔴 **自信的误诊** — "根因是 X"（其实不是）
- 🔴 **未验证的修复** — "修好了！"（编译通过了，bug 还在）
- 🔴 **隐形回归** — 修了 A，悄悄搞坏了 B、C、D
- 🔴 **假设洗白** — 把猜测包装成已确认的事实
- 🔴 **死循环修复** — 同一个错误思路反复尝试 5 次

这些问题不是"小心一点"就能解决的。需要**系统性的验证方法论**。

## 解决方案

**Proof-First Development** — 一套完整的 AI 编程验证体系。

不是教 AI 怎么写代码，而是教 AI **怎么验证自己的推理**。

### 🔒 置信度门禁

任何代码修改前，必须通过**三轮置信度检查**：

```
第1轮 — 正向论证：  什么证据支持这个结论？
第2轮 — 对抗质疑：  什么证据能推翻它？
第3轮 — 爆破半径：  还有什么可能被搞坏？
```

置信度 < 95% → **停下来问，而不是猜着改**。

### 📊 证据分级

每个断言都必须标注证据等级：

| 等级 | 含义 | 允许的操作 |
|------|------|-----------|
| 🟢 `已确认` | 代码/测试/运行时验证过 | 可以据此行动 |
| 🟡 `推断` | 逻辑推理，尚未验证 | 谨慎推进 |
| 🔴 `假设` | 未验证的猜测 | 必须先验证 |

### 🔄 修复重审协议

同一个修复失败两次后：

```
停止 → 丢弃当前假设 → 提出 2+ 个新假设
    → 对每个假设做对抗质疑 → 选证据最强的
```

## 快速开始

### 最小起步（推荐新用户）

只需 3 个文件，获得 80% 的价值：

```bash
cp workflows/confidence-gate.md   你的项目/
cp workflows/coding-baseline.md   你的项目/
cp workflows/fix-rethink.md       你的项目/
```

### Windsurf 用户

```bash
cp -r proof-first/workflows/ .windsurf/workflows/
```

### Cursor 用户

```bash
cp -r proof-first/adapters/cursor/.cursor/ .cursor/
```

### Claude Code 用户

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/user/proof-first/main/adapters/claude-code/CLAUDE.md
```

## 核心 Workflow

### 第1层 — 行为底线（始终生效）

| Workflow | 作用 |
|----------|------|
| [**coding-baseline**](workflows/coding-baseline.md) | 4 条不可违反的军规：先问再动手、最少代码、只改必须改的、先定义成功标准 |

### 第2层 — 验证引擎（核心差异化）

| Workflow | 作用 |
|----------|------|
| [**confidence-gate**](workflows/confidence-gate.md) | 三轮置信度检查，低于阈值禁止改代码 |
| [**deep-analysis**](workflows/deep-analysis.md) | 多假设根因分析 + 证据分级 |
| [**self-audit**](workflows/self-audit.md) | 输出前强制自我反驳 |
| [**fix-rethink**](workflows/fix-rethink.md) | 修2次不过，强制换角度 |

### 第3层 — 执行纪律

| Workflow | 作用 |
|----------|------|
| [**step-exec**](workflows/step-exec.md) | 一步一验，不叠加未验证的修改 |
| [**batch-exec**](workflows/batch-exec.md) | 批量任务逐项验证 + 全局回归检查 |
| [**final-review**](workflows/final-review.md) | 交付前多视角检查 |

### 第4层 — 知识与记忆

| Workflow | 作用 |
|----------|------|
| [**checkpoint**](workflows/checkpoint.md) | 跨会话保存/恢复工作状态 |
| [**learn-log**](workflows/learn-log.md) | 知识积累，同一个坑不踩两次 |
| [**retro**](workflows/retro.md) | 度量驱动的工程回顾 |

### 第5层 — 专项审计

| Workflow | 作用 |
|----------|------|
| [**architecture-guard**](workflows/architecture-guard.md) | 分层合规 + SOLID + 架构决策记录 |
| [**security-audit**](workflows/security-audit.md) | 密钥、网络、数据、权限安全检查 |
| [**feature-360**](workflows/feature-360.md) | 用户需求 × 代码逻辑 × 行业对比 |
| [**market-gap**](workflows/market-gap.md) | 竞品分析与差距识别 |
| [**report-audit**](workflows/report-audit.md) | 验证报告准确性 |

### 平台扩展

| 扩展 | 作用 |
|------|------|
| [**apple-platform**](platforms/apple/) | iOS/macOS 专项：Swift 规范、Keychain 审计、Widget 兼容性 |

## 对比

| 能力 | proof-first | Karpathy | ECC | agent-skills |
|------|:-----------:|:--------:|:---:|:------------:|
| 置信度门禁 | ✅ | ❌ | ❌ | ❌ |
| 证据分级 | ✅ | ❌ | ❌ | ❌ |
| 修复重审 | ✅ | ❌ | ❌ | ❌ |
| 多轮对抗验证 | ✅ | ❌ | ❌ | ❌ |
| 跨流程路由 | ✅ | ❌ | ❌ | ❌ |
| 跨会话记忆 | ✅ | ❌ | 部分 | ❌ |
| 升级规则 | ✅ | ❌ | ❌ | ❌ |

**一句话**：别人教 AI 怎么写代码。Proof-First 教 AI 怎么验证自己的推理。

## 设计哲学

> "AI 编程的问题不在于它不会写代码，而在于它不告诉你它什么时候不知道。"

三个核心信念：

1. **证据 > 叙述** — 再自信的解释，没有证据就不算数
2. **对抗 > 肯定** — 找到反对结论的理由，比找到支持的理由更有价值
3. **停下来问 > 猜着做** — 不确定的时候，停下来永远比猜着做好

## 贡献

欢迎参与！详见 [CONTRIBUTING.md](CONTRIBUTING.md)

特别欢迎：
- **平台扩展** — Android、React Native、Flutter、后端框架
- **工具适配** — 新 IDE/Agent 工具支持
- **真实案例** — 展示验证方法论的实际效果
- **翻译** — 帮助全球开发者使用

## 许可证

MIT
