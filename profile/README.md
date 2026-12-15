<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Nodrail/nodrail/main/docs/media/nodrail-dark.svg">
  <img src="https://raw.githubusercontent.com/Nodrail/nodrail/main/docs/media/nodrail.svg" alt="Nodrail" width="202">
</picture>

## See what happens between a request and a passing test

How much time went into the first attempt? Did a retry fix the problem? Did an independent check pass?

[Nodrail](https://github.com/Nodrail/nodrail) records agent workflows and exports traces, logs and metrics over OpenTelemetry. Define the stages and evidence you care about in `nodrail.yaml`. Use the same recipe on a laptop, a VM or a container and keep the data in your own backend.

**[Try the offline demo](https://nodrail.com/docs/)** · [Download a build](https://github.com/Nodrail/nodrail/releases) · [Read the agent guide](https://nodrail.com/docs/agents/)

[![Synthetic trace showing a failed check, a retry and a passing review](https://raw.githubusercontent.com/Nodrail/nodrail/main/docs/media/workflow.png)](https://nodrail.com/)

| Start with | What you can see |
| --- | --- |
| [Claude Code or Codex hooks](https://nodrail.com/docs/hosts/) | Which sessions, tools and delegated attempts the host reported |
| [Python](https://nodrail.com/docs/python/) | How long functions and subprocesses took |
| [Scripts and dispatchers](https://nodrail.com/docs/dispatchers/) | What was dispatched, retried or resumed |
| [Stages and receipts](https://nodrail.com/docs/stages/) | How a reported outcome compares with separate evidence |

[Contribute](https://github.com/Nodrail/nodrail/blob/main/CONTRIBUTING.md) · [Report a security issue privately](https://github.com/Nodrail/nodrail/security/advisories/new) · [Apache 2.0](https://github.com/Nodrail/nodrail/blob/main/LICENSE)

Looking for the previous workspace and policy tools? See [nodrail-legacy](https://github.com/Nodrail/nodrail-legacy).
