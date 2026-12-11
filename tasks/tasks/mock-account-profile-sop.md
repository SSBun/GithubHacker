# 创建跨网站虚构用户资料全局 SOP

| Field | Value |
| --- | --- |
| Status | Blocked (2026-12-10 14:52) |
| Kind | Task |

## Target

- [ ] T1: 用户级全局 SOP 提炼公开样本的昵称与账号名形式，覆盖国家池、拉丁字母昵称、跨网站虚构资料生成、异常处理与验收，并完成配置同步

## Scope

创建用户级跨网站 mock 资料 SOP；不注册账号、不写 Notion、不生成图片、不更改备份配置。

## Plan

1. 全局 SOP 已完成并通过结构与发现检查。
2. 恢复可用的备份工具与镜像配置后，重新 dry-run、backup、status，核对目标 SOP 已同步。
3. 同步成功后补齐结果、评估和最终验证。

## Decisions

用户已确认完整目标。昵称统一使用英文人名式化名，国家池保留十个选项。只生成虚构资料，不声明候选可用。

## Execution Log

### 001 — 文档交付与发现检查

已创建用户级 sops/mock-account-profile.md；涵盖命名样本、国家池、平台适配、去重、简介与头像说明、JSON 示例及验收条件。摘要脚本已发现该 SOP。Python 静态检查确认必需元数据、十项国家池、JSON、英文昵称和候选互异。未运行测试。

### 002 — 备份阻塞

restore-cli 不在 PATH。找到 restore 项目 package.json 声明的 dist/index.js 并直接调用。dry-run 与 backup 均返回 UNSUPPORTED_SOURCE_TYPE（csl-agent-kit:configuration）；status 返回 MIRROR_LAYOUT_MISMATCH。未修改配置或使用 --replace，未确认目标文件同步成功。

## Task Summary

**用户级 SOP**：[sops](/Users/caishilin/.csl-agent-kit/sops/) 新增跨网站虚构用户资料生成规则，统一昵称、账号名、国家池、平台检查及输出格式。

## Self Assessment

| Dimension | Grade | Basis and evidence | Limitations |
| --- | --- | --- | --- |
| Simplicity | S | 单一 SOP，无额外依赖和执行脚本 | 无已知实质冗余 |
| Stability | A | 结构、JSON、国家池及自动发现已检查；明确未知可用性 | 未在新会话实际执行生成，不能保证所有平台字段兼容 |
| Completeness | B | 本地文档已创建并通过检查 | 要求的备份同步失败，不能宣告整体完成 |

## Block

Reason: 备份工具拒绝 csl-agent-kit 配置源，镜像布局检查也失败；目标 SOP 尚未确认同步。

Unblock when: 提供兼容当前配置与镜像的 restore-cli 或经授权修复备份环境，且 dry-run、backup、status 成功并确认 mock-account-profile.md 无剩余差异。
