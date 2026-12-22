# Fast：轻量快速通道

`sdlc-fast` 是面向常规中小型功能与可控多文件改动的轻量工作流（`workflow=fast`）。它将标准流程的两轮设计与施工合并为单一的 `001-变更记录.md`，**跳过两轮设计拆解与强制 Grill 追问**，同时**保留核心风险自检、文件改动留痕和内置验证证据**。验证通过后可直接 `sdlc-close`，也可按需进入可选的 `sdlc-test`。

## 前置路由与重型红线

满足以下任一重型红线时，**不得使用 `sdlc-fast`**，必须直接走重型 `standard`（严格模式）流程：

1. **库表变更**：新建/修改表结构、字段、索引、约束或数据迁移脚本；
2. **核心鉴权**：认证、授权/权限模型、加密、审计或核心安全防线变更；
3. **跨模块重构**：跨多个业务模块边界重构或核心架构改造；
4. **公共接口破坏性变更**：删除或修改对外接口、公共契约的字段、语义、路径等不兼容改动；新增接口、新增可选字段等兼容性扩展不算触及；
5. **核心账务/费率口径**：金额、费率、结算等核心计算规则变更；
6. **生产数据/不可逆操作**：生产数据写入、不可逆迁移等高风险事项。

未触及上述红线的常规多文件功能开发、逻辑增强、接口/页面联动微调等，可使用 `sdlc-fast`。单文件低风险修改和局部 Bug 默认推荐 Direct，但用户选择 `sdlc-fast` 时照常执行，不以改动太小为由拒绝。

## 执行流程

1. **前置核查与初始化**：
   - 确认任务目录 `docs/[任务目录]/`、系统名称、目标与边界；按仓库规范检索必要上下文与现有实现。
   - 运行 `init --phase fast --system [系统] --title [任务]`，初始化 `workflow=fast`、`phase=fast`、`review.required=false`。
2. **创建 `001-变更记录.md` 并完成核心风险自检**：
   - 使用 `assets/变更记录模板.md` 创建 `001-变更记录.md`；不创建 `001-设计文档.md` 或 `002-施工文档.md`。
   - 逐项核对“核心风险自检”表的六项红线并记录影响范围与回滚方式。六项必须全部保留；缺项或判定不是“未触及”时，状态脚本拒绝完成和关闭。
   - **红线拦截**：若自检任一项判定为“需升级”，立即停止实施并按下方“途中红线强制升级”处理。
3. **轻量方案与按需确认**：
   - 在 `001-变更记录.md` 中写清核心处理逻辑、入口与拟改动文件落点。
   - **不执行强制 Grill 追问**；仅当存在真实业务歧义、边界冲突或需用户拍板的选择时，记录 `open_items` 与轻量确认记录，并走 `update --open-items [N]` / `review --status in_progress → completed` 闭环后再继续。
4. **实施与留痕**：
   - 按约定文件边界实施改动；多步骤改动可使用 `task --id [任务] --status in_progress|completed --evidence [证据]` 同步任务进度（无需像 `standard/implement` 那样先过强制 Grill 或 `ready` 门禁）。
   - 同步更新 `001-变更记录.md` 的任务执行记录和文件改动清单；原始命令与工具输出记录到 `onlyAI/operations-log.md`。
   - AI 新增或维护的测试代码仍遵循项目约定放入 `ai_test/`。
5. **内置验证与完成**：
   - 执行与改动风险匹配的本地真实环境核验、单元测试、集成测试、静态检查或构建命令；将可读结果写入 `001-变更记录.md`，原始输出写入 `onlyAI/verification.md`。
   - 验证全部通过且未确认项为 `0` 后，将文档状态更新为“已完成”，依次运行：
     ```powershell
     python <state-script> update --task-dir docs/[任务目录] --state verified --document-state complete --open-items 0 --evidence "[实际验证命令与结果]" --note "Fast 内置验证通过"
     python <state-script> complete --task-dir docs/[任务目录] --note "完成 Fast 变更与验证"
     ```
   - `verified` 会绑定当前代码内容指纹（仅 Git 项目；提交或暂存不影响，`docs/` 流程文档不计入）。验证后又改了代码时，`complete` 和关闭会被拒绝，必须重新验证。
   - 完成后状态投影为 `fast / 已完成 / 80%`。

## 完成后返工

`fast` 完成后不能再登记任务。需要补改时运行 `rollback --phase fast --note "[原因]"` 重新打开：旧状态和证据归档到 `onlyAI/rollback-[revision].json`，任务恢复为 `planned`，修改后重新验证并 `complete`。从未进入 `sdlc-test` 的任务返工后仍可直接关闭。`close-request` 之后、`close-complete` 之前发现需要补改时也使用此命令。

## 途中红线强制升级（`escalate`）

实施或可选测试途中一旦发现任务实际上触及上述任一重型红线：

1. **立即停止编码**，在 `001-变更记录.md` 中将对应风险项标为“需升级”并记录已查证事实与影响面。
2. 向用户说明触及的红线、升级理由与建议目标阶段（通常衔接 `design-2`；若业务范围和边界也需要重新梳理则衔接 `design-1`），等待用户确认升级。
3. 用户确认后运行状态脚本：
   ```powershell
   python <state-script> escalate --task-dir docs/[任务目录] --target-phase design-2 --reason "[触发红线的具体原因]"
   ```
4. 脚本会自动将当前 `fast` 状态归档至 `onlyAI/escalate-[revision].json`，把 `workflow` 切换为 `standard`、打开强制评审门禁并清空下游旧验证证据；`001-变更记录.md` 保留在原目录供追溯。
5. 随后按 `references/design.md` 创建 `001-设计文档.md`（在文档中注明承接自 `001-变更记录.md` 的有效事实与已做探索），继续走完标准 `design-2 → implement → test → close`。

## 后续衔接：直接 Close / 可选 Test / 临时 Debug

- **直接 Close（默认推荐）**：`fast` 已通过内置验证并完成 `complete`（`phase_evidence` 非空）时，直接进入 `sdlc-close`。`close-request` 会校验 `001-变更记录.md` 无未解决项、风险自检齐全、任务全部完成且验证后代码未变化，随后直接就绪，**不触发未测试二次确认，也不伪造 `003-测试文档.md`**；`summary.md` 如实记录内置验证证据与未单独执行 `sdlc-test` 的事实。
- **可选 `sdlc-test`**：当改动影响面偏大或用户希望补做系统化回归验收时，在 `fast / 已完成` 后运行 `start --phase test`，按 `references/delivery.md` 维护 `003-测试文档.md`。一旦进入 `test`，必须达到 `passed` 或 `conditional + --risk-accepted` 才能关闭；若测试发现实现缺陷，运行 `rollback --phase fast --note "[原因]"` 回到 `fast` 修复并重新验证，再重跑 `test`。
- **临时 Debug**：排查复杂异常时可运行 `start --phase debug --debug-mode diagnose|fix` 临时插入 `Debug排查记录.md`，完成后返回原阶段继续验证，不能从临时 Debug 直接关闭。
- **与 Solo 的关系**：`sdlc-fast` 本身已是合并设计与实施的单阶段快速通道，无需再套用 `sdlc-solo`；`sdlc-solo` 仍仅用于 `standard` 工作流。

## 退出条件

- `001-变更记录.md` 的核心风险自检六项齐全且全部为“未触及”，文档状态为“已完成”，无未确认项、阻塞项或残留占位状态。
- 实际代码改动与文件改动清单一致；如使用了子任务，全部子任务已完成且附证据。
- 内置验证已实际执行并通过，机器状态已记录 `verified` 与非空 `phase_evidence`，且运行 `complete` 与 `validate` 通过。
