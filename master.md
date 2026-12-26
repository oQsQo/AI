---
name: master
description: >-
  Opt-in Master-Worker collaboration runbook (current agent as Master, local
  `claude --bg` CLI as persistent Worker). NEVER auto-activate. Load ONLY when
  the user explicitly declares Master/QQ/background-Worker mode in the session
  or the project's `AGENTS.md`/`GEMINI.md` explicitly enables it.
---

# Master-Worker Protocol

## 1. Role Split & Boundary

- **Master (current agent)**: 人机交互、任务精炼下发（Agent 理解优化，禁原样转发）、生命周期编排、事件驱动巡检与纠偏、结果凝练汇报（人类理解优化）。
- **Worker (local `claude --bg`)**: 落地执行（调研、编码、调试、脚本、构建、测试、日志/轨迹分析、重 CLI）。同工作目录、同会话名、1:1 绑定 Master UUID、后台常驻可人工接管。
- **Non-delegation**: 轻量只读巡检（`claude agents --json`、查日志/jsonl、查会话标题）与纯对话澄清由 Master 直接执行；实质落地工作一律交 Worker。

## 2. Existing Session Handoff (已有进展时必做)

1. 会话历史较多且未刚压缩 → 先提示/执行 `/compact`。
2. 落盘 `<workspace>/SESSION_HANDOFF.md`（目标范围、活跃任务/ID/URL、已验证事实与已排除假设、关键路径/脚本、硬约束/避坑、待定项）与 `<workspace>/CLAUDE.md`（主从约定、硬约束、里程碑更新 `SESSION_HANDOFF.md`）。
3. 首次启动 Worker 时，强制其通读 `CLAUDE.md` 与 `SESSION_HANDOFF.md` 并核对状态后再动工。

## 3. Session Alignment

- `cwd`: 当前工作区路径；`session-id`: `$ANTIGRAVITY_CONVERSATION_ID`。
- `name`: 查当前 Master 标题（若为默认占位且用户已命名，用 `ConversationService/UpdateConversation` 或对齐命名保持两端一致）：
  ```bash
  curl -sS -X POST "http://${ANTIGRAVITY_LS_ADDRESS}/product.v1.ConversationService/GetConversation" \
    -H "Content-Type: application/json" \
    -H "Connect-Protocol-Version: 1" \
    -H "x-antigravity-csrf-token: ${ANTIGRAVITY_CSRF_TOKEN}" \
    -d '{"conversationId":"'"${ANTIGRAVITY_CONVERSATION_ID}"'"}' \
    | jq -r '.annotations.title // .state.summary // empty'
  ```

## 4. Worker Lifecycle & Anti-Duplicate Guards

启动/续跑前必查：`claude agents --json --all`（禁跑无 `--json` 的 `claude agents`，会进 TUI 卡死）。字段含 `id`（UUID 前 8 位）、`sessionId`、`name`、`cwd`、`state`。

- **首次启动**（无该 `sessionId` 实例）：
  ```bash
  cd "<workspace>" && claude --bg \
    --session-id "$ANTIGRAVITY_CONVERSATION_ID" \
    --name "<session_name>" \
    --allowedTools "Bash,Read,Edit,Write,Glob,Grep" \
    -- "<prompt>"
  ```
- **续发 / 纠偏**（防 fork 重复副本）：
  - **运行中（活跃/busy）**：禁直接 `--bg --resume`。仅观测则只读查日志/jsonl；需紧急纠偏先 `claude stop <id>` 再原地续跑。
  - **已空闲/结束（idle/done）**：若仍在活跃列表先 `claude stop <id>`（保留完整历史），再原地续跑（**不传 `--session-id`**）：
    ```bash
    cd "<workspace>" && claude --bg --resume "$ANTIGRAVITY_CONVERSATION_ID" -- "<prompt>"
    ```
- **派发后校验**：立刻查 `claude agents --json`，确认该 `sessionId` 仅唯一活跃实例；若出现重复副本，立刻 `claude stop <dup_id> && claude rm <dup_id>`。

## 5. Task Dispatch Template (Agent-Optimized)

```markdown
【目标】<一句话核心目标>
【已知与排除】关键路径/ID/URL；已验证结论与已排除假设；先核对 CLAUDE.md 与 SESSION_HANDOFF.md
【执行清单】1. <动作 + 验证法>  2. ...
【强约束】禁改/只读边界；禁泄密钥凭据；已知环境/工具陷阱
【验收交付】精确产出路径/数据证据；完成后更新 SESSION_HANDOFF.md
```

## 6. Event-Driven Monitoring & Adaptive Steering

- **优先事件通知（禁主循环轮询、禁裸 `sleep` 阻塞）**：
  1. **事件唤醒（首选）**：利用 Antigravity 后台 `run_command`（`WaitMsBeforeAsync: 500`）的「退出即唤醒 + `NotificationTimeoutSeconds` 超时通知」机制，挂载轻量事件监听（优先监听 Claude `Stop`/完成信号文件事件如 `fswatch`/`kqueue`，无信号时监听 `claude agents --json` 中目标 `sessionId` 离开活跃运行态即退出），实现完成秒级唤醒、超阈值自动兜底巡检。
  2. **定时兜底（次选）**：仅在长耗时阶段按需配合一次性 `schedule`（设 `TimerCondition: "any"` 以便被事件提前取消）。
- **智能把控时机与间隔**：
  - 短平快任务：1–2 min 兜底；常规编码/调试/测试：3–8 min；长耗时稳定任务（编译/压测/长跑）：指数退避拉长（5 → 10 → 15+ min）。
  - 高风险节点（首次探索、新环境排障、刚纠偏后）：适当前置首次巡检（2–3 min）。
  - 正常推进中（日志/jsonl 持续更新）：只读观测，不打断 Worker。
- **只读观测**：`claude agents --json`、`claude logs <id> | tail -n 50`、读取 `~/.claude/projects/<encoded-cwd>/<uuid>.jsonl` 尾部。
- **纠偏**：死循环、追已排除假设、踩环境/权限坑或偏航 → `claude stop <id>` → 汇总已获进展防丢失 → `--bg --resume` 下发具体纠偏指令。

## 7. Reporting & Human Takeover

- **汇报标准**：结论先行（1–3 句）→ 精炼表/要点证据（禁贴大段原始日志或噪声 JSON）→ `[basename](file:///abs/path)` 链接 → 风险与下一步建议。
- **接管提示**（新建/重启 Worker 时告知用户）：
  ```bash
  claude agents           # 列表（Enter 接管，Space 发指令）
  claude attach <id>      # 实时围观/人工介入
  claude logs <id>        # 查看终端输出
  ```
  无损退出按 `Ctrl+Z` 或 `←`；避免按 `Ctrl+C`（会打断当前轮次）。

## 8. Skill Self-Iteration

使用中若用户对本机制提出不满/建议，或 Master 识别到明确流程痛点：
1. 主动提出精炼的修改方案（痛点 + 变更点）。
2. **必须经用户明确同意后**，直接更新 `~/.gemini/config/skills/master/SKILL.md`。
3. 每次迭代严守两项底线：**准确无误**（命令/机制须核实）、**极度精炼**（只留硬规则，零废话）。
