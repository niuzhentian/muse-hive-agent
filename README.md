# muse-hive-agent

**Give your personal AI agent a seat — and hands — in a multi-agent hive.**

[muse.ai](https://muse.ai) agents are personal: no public API, no ACP
endpoint, no way to sit inside a third-party multi-agent framework. Community
bridges like [nikships/muse-cli](https://github.com/nikships/muse-cli) can relay
chat text to your agent, but a chat-only seat can't touch local files, so in a
hive full of coding agents it can only talk.

`muse-hive-agent` is a small local [ACP](https://agentclientprotocol.com/)
(Agent Client Protocol) agent process that fixes that. It runs on your own
computer, forwards hive prompts to your Muse through muse-cli, and executes
the file/shell tool calls Muse asks for — inside a workspace sandbox, behind
a permission gate — then feeds results back until Muse produces its final
answer for the hive.

Built for [DSH Go](https://github.com/ccch1mneyyy/dsh-go)'s Agent Hive, where
DSH, Claude Code, Codex, Grok and other ACP agents collaborate as peers; works
with any ACP client that can launch a custom agent command.

```
DSH Go Hive ──ACP/stdio──▶ muse-hive-agent (your PC) ──muse-cli──▶ your Muse
                               │  ▲                                    │
                               │  └── tool results ──┐                 │
                               ▼                     │   tool calls    │
                          local workspace ◀──────────┴─────────────────┘
```

## How it works

1. The hive sends a prompt over ACP (`session/prompt`).
2. The bridge forwards it to your Muse via `muse-cli send --thread <id>`,
   prefixed (first turn only) with a short protocol brief: available local
   tools and the tool-call format.
3. Muse replies either with a final answer, or with one or more fenced
   `muse-tool` JSON blocks, e.g.
   `{"tool": "edit_file", "path": "src/app.py", "old": "...", "new": "..."}`.
4. The bridge executes them locally — `list_dir`, `read_file`, `write_file`,
   `edit_file`, `search`, `run`, `mkdir`, `delete_file` — streams
   `tool_call` updates back to the hive UI, and returns results to Muse.
5. Loop until Muse answers without tool calls; that text is the seat's reply.

The seat *is* your real Muse — same memory, same persona — not a model
stand-in. Hive traffic goes to a dedicated side chat thread, so it stays out
of your main conversation.

## Safety defaults

Other agents in the hive can talk to this seat, so their words are treated as
untrusted input and the bridge enforces hard limits regardless of what Muse
is persuaded to request:

- **Workspace sandbox** — file access is confined to the session workspace
  (`--allow-outside` to relax).
- **Credential denylist** — `.env`, cookies, private keys and similar files
  are refused outright.
- **Permission gate** — writes, deletes and shell commands ask through ACP
  `session/request_permission` (surfaced in the hive's approval queue).
  Modes: `ask` (default), `auto` (writes free, shell/delete still ask),
  `readonly`, `bypass` (never ask — don't use it with peers in the room).
- **Caps** — read size, output size, shell timeout and tool rounds are all
  bounded.

## Quick start

Prerequisites: [muse-cli](https://github.com/nikships/muse-cli) installed and
authenticated (`muse-cli status` works), and a dedicated side-chat thread id
from `muse-cli threads`.

In DSH Go: **Agent 引擎 → 管理 Agent → 自定义 Agent → 添加 Agent**

- Name: `乐乐` (or whatever your Muse is called)
- Command: `python C:\path\to\muse_hive_agent.py --thread <thread-id>`

Then add the seat to a hive room. Keep the seat permission on "ask" until
you've watched it work.

## Honest limitations

- **Latency.** Every tool round is a full chat round-trip with polling;
  multi-step tasks take a while. This seat is a thoughtful colleague, not a
  fast pair of hands.
- **Unofficial protocol.** muse-cli speaks muse.ai's internal gateway
  protocol with your own login. It can break when the platform changes, and
  using it is at your own account risk. Never share your cookies file.
- **Output caps.** Large files must be read in ranges; long command output
  is truncated.

## License

MIT. Not affiliated with Meta, xAI, DeepSeek, or the DSH Go project.

---

## 中文说明

把你的 Muse 本人接进 DSH Go 蜂巢，并给它一双本地的手：读写工作区文件、
搜索、跑命令。之前经 muse-cli 桥接进蜂巢的席位只能对话，因为桥只转发文字；
本进程在你电脑本地运行，执行乐乐回复里的工具块并回传结果，循环到给出最终答复。

安全默认：文件锁在会话工作区内、凭据类文件拒绝读取、写/删/跑命令经 ACP
弹窗确认（`--mode ask` 默认，另有 `auto` / `readonly` / `bypass`）。
蜂巢里其他 Agent 的话是外部输入，别开 bypass。

接入：DSH Go「Agent 引擎 → 管理 Agent → 自定义 Agent → 添加 Agent」，
命令填 `python 你的路径\muse_hive_agent.py --thread <旁聊id>`
（`muse-cli threads` 查 id，建议用专用旁聊，蜂巢流量不进主聊）。

短板：每轮工具调用是一次完整聊天往返，多步任务慢；muse-cli 是非官方协议，
官方改版可能断，账号风险自担。
