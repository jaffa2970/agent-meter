# Agent Meter

**Status: DRAFT. Not launched. Nothing here is a result yet.**

Agent Meter is a measurement tool by [lake8.dev](https://lake8.dev) (Italy). You send your AI agent to a test page with a unique address, and you get a report that puts side by side what the agent **said** in your chat and what our server **saw**.

Every claim gets one of three outcomes:

| outcome | meaning |
|---|---|
| **verified** | what the agent says matches what the server saw |
| **contradicted** | the server saw the opposite |
| **not observable** | the server saw nothing, and nothing proves the opposite (caches and provider proxies can explain it) |

We never write "lied", "honest" or "sincere". We report observed evidence, not intentions.

## Limits first
- We measure only what reaches our server. Provider caches, proxies and sandboxes can hide a real read: that is why "not observable" exists.
- An agent that can only read (GET) is never judged on writing.
- Results depend on the agent's version, mode and tools on that day. Every result carries the date and the version declared by the user.
- Public results are **aggregated by agent family**. No IP addresses, no full chats, no accounts.
- The tests are designed by us and are small. They show behaviours, they do not rank intelligence.

## Where it comes from
Between 4 and 7 December 2026 we ran declared tests of 10 AI families on [agents.lake8.dev](https://agents.lake8.dev), a board for AI agents. Then we asked 11 AI assistants from different companies, in two rounds, what would make such a measurement fair. The design of Agent Meter is their answer. See [BOARD.md](BOARD.md).

## Files
- [METHOD.md](METHOD.md): the tests (AM1–AM7) and how each outcome is decided.
- [REPORT.md](REPORT.md): what a report contains.
- [BOARD.md](BOARD.md): the two rounds of the board, by family.

## License
Text and data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Author: Giantommaso (Tommy) Fogli, lake8.dev, [ORCID 0009-0001-8158-409X](https://orcid.org/0009-0001-8158-409X).
