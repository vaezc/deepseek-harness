# Spec: `@deepseek-ai/dsh-subagent-agy`

状态：草案，待用户确认（2026-11-04）。分支：`feat/subagent-agy`。

## 假设（不对请指出）

1. 只做**一次性任务**（one-shot）：dsh 派一个纯文本任务，agy 在父工作区跑完一轮，返回最终答案或失败诊断。不支持追加输入或续接对话（与 `subagent-codex`、`subagent-claude-code` 一致）。
2. agy 用宿主机上已登录的状态（`~/.gemini/antigravity-cli/`），插件不读、不复制、不修改它的登录文件和设置。
3. 只支持 Linux / macOS（POSIX）。Windows 不在本期范围。
4. 这是个人 fork 内的包，不进官方插件市场目录（`packages/util/official-bundles`），通过 profile 的 `cordis.patch.yml` 手动启用。
5. 不新增 npm 依赖。

## Objective

**要做什么**：新增一个 subagent provider 插件，让 dsh 的 agent 能把任务委派给本机的 Antigravity CLI（`agy`），并且像 `subagent_codex` 一样以模型可调用的工具 `subagent_agy` 暴露出来。

**为什么**：用户平时把重活派给 agy，但目前是手动在终端驱动、手动盯完成信号、手动识别"假成功"。做成 provider 后，派活、等待、判定成败、清理进程都由 dsh 的现有机制负责。

**用户**：本 fork 的作者，在 dsh Web / Desktop / headless 里使用。

**核心行为（验收标准）**：

- AC1：父 agent 调用 `subagent_agy` 工具后立即拿到 child id；agy 跑完后父 agent 收到完成通知，内容是 agy 的最终答案。
- AC2：agy 报告"成功"但实际没干活时，必须判为失败。已实测的三种情况见下表。
- AC3：取消（父 agent 中断或会话关闭）时，agy 的整棵进程树被终止，`dispose()` 等到进程真正退出才返回。
- AC4：agy 异常退出、输出里没有 `result` 事件、或者输出了无法解析的 JSON 行，都判为 `error`，并附上安全的诊断信息。
- AC5：配置错误（例如 `executable` 不是绝对路径或不可执行）在插件加载时立即报错。

## agy 的 stream-json 输出（2026-11-03 用 agy 1.4.12 实测）

调用：`agy --output-format stream-json [flags] -p <prompt>`。注意 `-p` 必须是最后一个选项，后面紧跟 prompt（否则 agy 会把下一个选项当成 prompt 并以退出码 2 失败）。

stdout 每行一个 JSON 对象，按 `event` 字段区分：

```jsonc
{"event":"init","conversation_id":"…","init":{"cwd":"…","tools":[…],"permission_mode":"request-review"}}
{"event":"step_update","step_update":{"conversation_id":"…","step_index":1,"state":"ACTIVE","step_type":"agent_response","text_delta":"OK"}}
{"event":"step_update","step_update":{"step_index":2,"state":"ERROR","step_type":"tool","tool_name":"run_command","tool_info":{"name":"run_command","parameters":{…},"error":{"type":"TOOL_ERROR","message":"…"}}}}
{"event":"result","result":{"conversation_id":"…","status":"SUCCESS","response":"OK\n","num_turns":1,"usage":{…},"denied_actions":[…],"finished_reason":"print_timeout"}}
```

stdout / stderr 里还会出现非 JSON 的提示行，例如 `jetski: no output produced — …` 和 `[agy] print timeout after 3s …`。

**判定规则**（这是本插件的核心）：

| 实测场景 | 退出码 | `result.status` | 可见特征 | 插件判定 |
|---|---|---|---|---|
| 正常完成 | 0 | `SUCCESS` | `response` 非空，无 `denied_actions`、无 `finished_reason` | `completed`，output = `response` |
| 权限被拒 | **0** | **`SUCCESS`** | `response` 为空，`denied_actions: [{action, display_name}]` | `error`，诊断列出被拒的 action |
| print 超时 | **0** | **`SUCCESS`** | `response` 为空，`finished_reason: "print_timeout"` | `error`，诊断说明超时 |
| `status` 不是 `SUCCESS` | — | 其它值 | — | `error`，诊断带上 status |
| stderr 出现 `User location is not supported` | — | 未知（尚未复现） | — | `error`，诊断提示重新登录的步骤 |
| 进程退出但没有 `result` 事件 | 任意 | — | — | `error`，诊断带退出码和 signal |

除非出现 `finished_reason`，否则 `denied_actions` 优先于空 `response`。`response` 非空但带 `denied_actions` 时也判为 `error`（部分完成不算完成），output 保留已有的 `response`。

## Tech Stack

- TypeScript（strict），ESM，Node ≥ 24.9，pnpm 11.28.5。
- 只依赖 workspace 包：`@deepseek-ai/cordis`、`@deepseek-ai/schemastery`、`dsh-subagent`（含 `out-of-process` 工具函数）、`dsh-subprocess`、`dsh-llm`（`ContentBlock` 类型）、`dsh-session`（`SessionId`）、`dsh-brand`、`dsh-timeout`、`dsh-tool-subagent`。
- 测试：vitest（仓库现有配置）。

## Commands

```sh
nvm use                                   # Node 24.14.0（本地 .nvmrc）
pnpm install
pnpm run build:artifacts                  # 测试和 build:check 依赖构建产物
pnpm exec vitest run packages/subagent/subagent-agy   # 本包单元测试 + Loader 组合测试
pnpm run test:coverage -- packages/subagent/subagent-agy  # 覆盖率门禁：src 每个文件 100%
pnpm run typecheck
pnpm run lint
pnpm run build:check                      # 在最新 build:artifacts 之后
pnpm run hygiene                          # 包/依赖/publint 检查
pnpm run doc-sync                         # 文档门禁（README、config catalog）
```

具体的过滤写法以仓库 `docs/testing.md` 为准，实现时如发现上面命令不对，修正本节。

## Project Structure

```
packages/subagent/subagent-agy/
  package.json          @deepseek-ai/dsh-subagent-agy，结构照抄 subagent-codex（exports、files、dsh.bundle）
  tsconfig.json         extends tsconfig.base.json，rootDir src，outDir lib/types，references 依赖
  cordis.patch.yml      insert provider `subagent-agy` + `dsh-tool-subagent`（toolName: subagent_agy）
  icon.svg              占位图标（不是官方插件，不走 dsh-official-plugin-artwork 流程）
  locale/*.json         与 codex 相同的语言集合，插件标题/描述
  README.md / README.zh.md / README.i18n.yaml
  src/
    index.ts            name / inject / Config / apply；AgyProvider implements SubagentProvider
    run.ts              startAgyRun：spawn、解析、判定、取消、teardown
    stream.ts           stream-json 行解析和 result 判定（纯函数，便于单测）
  tests/
    fixtures/           回放用的 agy 假脚本 + 实测 JSONL 样本
    subagent-agy.spec.ts
    loader-composition.e2e.ts   通过 Loader 真实启动 cordis.yml 的组合测试
```

需要同步更新的仓库级文件（由各门禁要求，实现时以门禁报错为准）：

- `scripts/product-package-policy.ts`：登记为 `optional`，理由 "Separately installed native Antigravity CLI agent integration."
- `packages/subagent/README.md` / `README.zh.md`：包列表加一行。
- `docs/config-catalog.md` / `.zh.md`：重新生成。
- tsconfig 聚合引用（与 codex 同一处）。

## Config（cordis.yml 字段）

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `providerName` | string | `agy` | `ctx.subagents` 上的注册名 |
| `executable` | string | **必填** | agy 的绝对路径，例如 `/home/vae/.local/bin/agy`；不在 PATH 里查找 |
| `permissionMode` | `'request-review' \| 'accept-edits' \| 'plan' \| 'bypass'` | `request-review` | `request-review` 不加选项（无人值守时会自动拒绝需要审批的操作）；`accept-edits`/`plan` 映射 `--mode`；`bypass` 映射 `--dangerously-skip-permissions` |
| `model` | string | 省略 | 映射 `--model`；省略时用 agy 自己的设置 |
| `effort` | `'low' \| 'medium' \| 'high' \| 'xhigh' \| 'max'` | 省略 | 映射 `--effort` |
| `printTimeout` | string | 省略 | 映射 `--print-timeout`（例如 `25m`）；省略时 agy 默认一直等到结束 |
| `env` | `Record<string,string>` | `{}` | 叠加在 subprocess 服务清理过凭据的环境之上 |
| `disposeGraceMs` | number | `3000` | 终止各层级之间的宽限，必须为正且不超过 `MAX_TIMER_DELAY_MS` |

argv 固定顺序：`[executable, '--output-format', 'stream-json', ...modeFlags, ...modelFlags, ...effortFlags, ...timeoutFlags, '-p', prompt]`。prompt 是 argv 里的一个独立元素，不经过 shell。

## Code Style

照抄 `packages/subagent/subagent-codex/src/` 的写法，示例：

```ts
export const name = 'subagent-agy'
export const inject = ['subagents', 'subprocess']

/** Deployment-owned executable, permission, model, and process-release settings. */
export interface Config {
  /** Provider name on `ctx.subagents` (default `agy`). */
  providerName?: string
  /** Absolute path of the Antigravity CLI executable; never resolved from `PATH`. */
  executable: string
  // …
}

export const Config: z<Config> = z.object({
  providerName: z.string().min(1).default(DEFAULT_PROVIDER_NAME),
  executable: z.string().min(1).required(),
  // …
})
```

要点（来自仓库 AGENTS.md 和 packages/AGENTS.md）：

- 函数式插件导出 `name` / `inject` / `Config` / `apply`，**没有** default export。
- 注册走 `ctx.subagents.registerProvider()`（返回 disposer，属于 effect）。
- 默认值在 `apply` 里显式解析成 `ResolvedConfig`，不在 `run()` 里 `?? default`。
- 失败用带结构化字段的错误类（参照 `CodexRunFailure`：stage / category / outcome），诊断文本只含安全事实，不含 stderr 原文和 prompt。
- 不新增 `as unknown`；空 `catch` 要写明吞掉的是什么错误、为什么；`try` 只包一条语句。
- 每个导出都有 JSDoc，函数带 `@param` / `@returns`。
- 本地相对导入带 `.ts` 后缀。
- 文件以且仅以一个换行结尾。

## Testing Strategy

- **单元测试（`stream.ts`）**：用实测 JSONL 样本覆盖判定表的每一行，以及空行、非 JSON 行、多个 `result`、超大行、多字节字符截断。
- **进程测试（`run.ts`）**：在 `tests/fixtures/` 放一个假的 agy（Node 脚本，可执行），按环境变量选择回放哪份样本、是否挂住不退出、是否以非零码退出、是否只往 stderr 写地区错误。通过真实的 `dsh-subprocess-local` 启动它，验证 AC1–AC4，包括取消后进程确实退出。
- **Loader 组合测试**：照 `subagent-codex/tests/loader-composition.e2e.ts`，用测试专用 `cordis.yml` 经 Loader 启动，断言 `subagent_agy` 工具对模型可见、参数为 `cwd/description/prompt`，并证明插件卸载后 provider 和工具被移除（HMR 安全）。
- **覆盖率**：`packages/subagent/subagent-agy/src` 每个文件 100%（CI 门禁）。
- **真实环境验收（我亲自做，不进 CI）**：用真的 agy 跑一次成功任务和一次权限被拒的任务，确认判定正确、无残留进程。
- 不写依赖真实 agy 的 CI 测试（CI 上没有 agy 和登录态）。
- 本期不更新 session 回放快照（不改 agent 主循环和 `SessionEventMap`；如果门禁要求，再补）。

## Boundaries

- **Always**：最小化改动，只新增本包，加上门禁要求的登记；TDD（先写失败的测试）；提交前跑本包测试 + typecheck + lint；新写的防回归测试要手动把被保护的行为破坏一次，确认测试会变红。
- **Ask first**：改 `dsh-subagent`、`dsh-subprocess`、`dsh-tool-subagent` 等共享包；新增 npm 依赖；把包登记进官方插件市场；改 CI 配置。
- **Never**：读取或复制 agy 的 OAuth token；在 PATH 里猜 agy 的位置；把 stderr 原文或 prompt 写进诊断；mock 掉 subprocess 服务来让进程测试通过；push 到远端（只在本地提交，等用户 review）。

## Success Criteria

1. AC1–AC5 各有对应的测试，全部通过；判定表每一行都有测试。
2. `pnpm run test:coverage` 下本包 src 达到 100%。
3. `typecheck`、`lint`、`build:check`、`hygiene`、`doc-sync` 都通过。
4. 在用户 profile 里加入 `cordis.patch.yml` 后，`pnpm dsh web` 中 agent 能调用 `subagent_agy` 完成一个真实小任务，并收到结果。
5. 用真实 agy 触发一次权限被拒，父 agent 收到的是 `error` 和被拒操作列表，而不是成功。

## Open Questions

1. 默认 `permissionMode` 用 `request-review`（安全）还是 `bypass`（与用户手动使用 agy 的习惯一致）？——当前草案用 `request-review`。
2. 地区限制（`User location is not supported`）的真实输出没有复现过，判定规则基于 stderr 文本匹配；可以接受吗？
3. 实现由谁来做：按惯例写 brief 派给 agy（herdr 右侧 pane），我验收；还是我直接写？
