# 创建 SSBun Mail 邮箱操作全局 SOP

| Field | Value |
| --- | --- |
| Status | Completed (2026-12-10 16:23) |
| Kind | Task |

## Target
- [x] T1: 全局 SOP 记录已验证的 SSBun Mail 新增邮箱操作、命名与重复检查、成功证据和异常处理，并检查配置同步

## Scope

创建用户级 SOP；不新建邮箱、不注册其他网站、不修改权限或备份配置。同步要求为尝试并准确报告状态，用户已确认。

## Plan

1. 根据已观察的创建流程编写 SOP。
2. 检查元数据、引用、完成清单和全局发现。
3. 尝试备份并报告实际状态，完成交付。

## Decisions

用户确认完整目标。使用 ego-browser，明确新增邮箱不等于独立登录用户或收信验证。备份故障不通过改配置或 --replace 绕过。

## Execution Log

### 001 — 创建与验证

已创建用户级 ssbun-mail-create-mailbox.md。内容来自本会话实际页面和成功观察，包括加号定位、前缀输入、域名核对、单次提交及完整邮箱进入列表的证据。静态检查通过必需 frontmatter、两个相对引用、领域完成清单；摘要脚本唯一发现该 SOP。本次未创建邮箱，未运行测试。

### 002 — 同步尝试

restore-cli 不在 PATH，使用已知 restore 项目声明的 dist/index.js。dry-run 和 backup 返回 UNSUPPORTED_SOURCE_TYPE（csl-agent-kit:configuration），status 返回 MIRROR_LAYOUT_MISMATCH。未更改配置，未确认此 SOP 同步。交付保留该限制，不声称备份成功。

## Task Summary

**用户级 SOP**：[sops](/Users/caishilin/.csl-agent-kit/sops/) 新增 SSBun Mail 邮箱创建流程、命名和重复检查、操作节奏、成功证据、异常及交付规则。

## Self Assessment

| Dimension | Grade | Basis and evidence | Limitations |
| --- | --- | --- | --- |
| Simplicity | S | 单份文档复用已有浏览器和交互规范，无新工具或自动化脚本 | 无已知实质冗余 |
| Stability | A | 与本会话成功创建记录逐步比较，说明选择器只是线索和未知结果不可重试；引用与发现已检查 | 未来页面可能变化，要求重新观察，未再次创建邮箱验证 |
| Completeness | A | 已覆盖确认目标；文档和发现检查通过，备份三个步骤已尝试并记录失败 | 备份环境故障使文件尚未确认同步，用户已确认允许准确报告尝试结果 |

## Result

- T1: 已创建全局 SOP，记录已观察的创建流程、命名查重、成功证据与异常；元数据、相对引用及唯一发现检查通过，备份已尝试但因源类型和镜像布局故障未同步。
- Review gate: Skipped — See Review Assessment for the recorded exemption
## Review Assessment

- Schema: task-review-assessment/v1
- Level: R1
- State: Current
- Reason: 仅整理已验证的流程为可逆用户文档，不执行创建、权限变更或修改运行代码。
- Snapshot: sha256:5b2832367cec70be3616ad78822ffd20f14e40e7d6a80577177ce4d8e6e6382b
- Evidence: 静态检查通过，摘要脚本唯一发现；备份 dry-run、backup、status 已记录失败，未宣称同步。
- Result clarity: 用户已确认邮箱创建 SOP 的完整目标和边界。
- Bounded impact: 仅新增用户级领域流程，复用既有浏览器规范，无运行时变更。
- Low risk: 文档可逆；不扩展权限，要求授权范围与未知结果停止，未实际新增邮箱。
- Sufficient verification: 逐步对比本会话成功记录，检查元数据、有效相对引用和全局发现。
- Task fingerprint: 2ed9ae3d18945b1634c701d7c03269c00e56065028a8ec399d4dd78c829c26fb

## Verification

- Passed: 最终文件 SHA256 与记录一致；无后续编辑；备份失败已披露，未运行测试。
