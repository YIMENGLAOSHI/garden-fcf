# J5 可证伪声明格式（FCF）· 统一 schema · 千界花园（J 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-fcf/commits/main) · **千界花园 J5 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

把 G0 预注册、H9 登记、H10 验收、I1/I6 零模型统一为**一个机器可读声明格式**：主指标/零模型/阈值/停止条件/研究阶段/证据哈希/结论五态。H9 与 H10 直接消费。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利判定：不立 —— 数据格式/接口规范属智力规则；以公开标准形态最有价值

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 可证伪声明格式（FCF）· 统一 schema |
| 所属体系 | 千界花园 J5 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 45 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `examples/` `ledger/` `patents/` `schema/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `schema/` | 可证伪声明格式（FCF）v1 JSON Schema |
| `examples/` | 可校验的声明示例（G2-VO2 机制） |
| `tools/` | 零依赖 schema 校验器 |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# schema 校验（与 CI 一致）
python3 tools/validate.py schema/falsifiable-claim-v1.schema.json examples/g2-vo2-mechanism.json

# 语法自检
python3 -m compileall -q .
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-null-registry](https://github.com/YIMENGLAOSHI/garden-null-registry) | 登记格式消费方 |
| [garden-gatekeeper](https://github.com/YIMENGLAOSHI/garden-gatekeeper) | 验收格式消费方 |
| [garden-stage-gate](https://github.com/YIMENGLAOSHI/garden-stage-gate) | 预注册格式来源 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)

---

**跨线连接层**：[映射表](https://github.com/YIMENGLAOSHI/garden-crosswalk) · [领域模板](https://github.com/YIMENGLAOSHI/garden-templates) · [端到端演示](https://github.com/YIMENGLAOSHI/garden-demo) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)
