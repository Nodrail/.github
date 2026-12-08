# Nodrail: the open control plane for AI coding agents

Declare how your AI coding agents work as objects in files you commit (`nodrail.yaml` and the resource and rule files it imports): agents, teams, skills, connections, the data they record (your own shapes, receipts, evidence), keys, checks, rules, gates, budgets and the jobs that start them. The `nodrail` CLI shows the plan and applies it to Claude Code, Codex and Copilot (preview); the hook it installs enforces it on every tool call and records every run. No daemon runs on your machine. Run the server yourself or use Nodrail Cloud.

| If you want to…                                   | Start here                                                                                      |
| ------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Understand the model                              | [How Nodrail works](https://github.com/Nodrail/nodrail/blob/main/packages/cli/docs/concepts.md) |
| See every object you can declare, with examples   | [Objects reference](https://github.com/Nodrail/nodrail/tree/main/packages/cli/docs/objects)     |
| Set up a project on Claude Code, Codex or Copilot | [Get started](https://nodrail.com/docs/get-started)                                             |
| Start agents on GitHub events or a schedule       | [Jobs](https://github.com/Nodrail/nodrail/blob/main/packages/cli/docs/jobs.md)                  |
| Run the server yourself                           | [Self-hosting](https://nodrail.com/docs/self-hosting)                                           |
| Connect Claude Code or Codex to a workspace       | [Agent plugins](https://github.com/Nodrail/agent-plugins)                                       |

Everything is open source under Apache-2.0 in [Nodrail/nodrail](https://github.com/Nodrail/nodrail): the CLI, the engine, the hook and the server. [Nodrail Cloud](https://nodrail.com/pricing) runs that server for you. See each repository's `SECURITY.md` for private vulnerability reporting.
