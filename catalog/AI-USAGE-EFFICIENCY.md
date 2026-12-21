# AI usage efficiency

[Collection directory](COLLECTIONS.md) · [Machine-readable register](index/collections/ai-usage-efficiency.json) · [Master Knowledge Library](../library/README.md)

Reviewed December 21, 2026. Fourteen pinned GitHub repositories for reducing unnecessary AI context, monitoring allowances and routing between separately authorized providers. No upstream code was installed or executed; reported savings are upstream claims, not tested consumer subscription savings. None of these entries establishes an increase in official quota.

Source availability is recorded by the acquisition provenance ledger at `extracted/AI-USAGE-EFFICIENCY.PROVENANCE.tsv` when it exists. Eleven entries have a reviewed redistribution path and are queued for exact-tree acquisition; three lacking a repository-wide license remain external references only. Until the ledger confirms a snapshot, retrieve the pinned upstream README instead. Preserve mixed-license restrictions and notices. Historical library edition counts and generated views remain unchanged pending compiler refresh.

| ID | Repository (pinned revision) | Capability | Rights / planned scope |
|---|---|---|---|
| EFF-001 | [RTK](https://github.com/rtk-ai/rtk/tree/a73d9bb7546d175c1fcf2cf3bc9a0dd3e1bd6caa) | Compresses CLI command output for coding agents. | Apache-2.0; engine and proxy BUSL-1.1 (redistribution permitted; commercial/hosted use restrictions); snapshot candidate |
| EFF-002 | [Context Mode](https://github.com/mksglu/context-mode/tree/00be36c43239f0ff5a0ca7bfa3e65d1909093f04) | Keeps large tool outputs out of agent context using local sandbox/index/search. | ELv2; bundled fonts OFL-1.1; retain notices; hosted-service and license-key restrictions; snapshot candidate |
| EFF-003 | [Headroom](https://github.com/headroomlabs-ai/headroom/tree/33b1fbfd908631b030f1267ac5aa5b04977f6bd5) | Compresses tool output, logs, files, retrieval chunks before inference. | Apache-2.0; nested commitlint MIT; snapshot candidate |
| EFF-004 | [Caveman](https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97) | Concise-response skill and coding-agent output compression tooling. | Apache-2.0, MIT and Go BSD notices; snapshot candidate |
| EFF-005 | [Claude Context Optimizer](https://github.com/egorfedorov/claude-context-optimizer/tree/921e431b79aa2fcf95081dcfddec519679cffff6) | Tracks context usage; offers fresh-start, document digest, task state and cheaper subagent patterns. | MIT; snapshot candidate |
| EFF-006 | [9Router](https://github.com/decolua/9router/tree/44e0aa4ffabc1ea8665b12a5de2a5bfb127a9cfd) | Multi-provider routing with fallback and compression. | MIT; snapshot candidate |
| EFF-007 | [GPT4Free](https://github.com/xtekky/gpt4free/tree/23fc2ab28b6d78ae97e1a77b78524171118ba9e0) | Collection of unofficial model-provider integrations. | GPL-3.0; bundled third-party notices retained; snapshot candidate |
| EFF-008 | [Alloy'd](https://github.com/SeanL128/alloyd/tree/2800c11829bd85e92b96f5a18f94d0fdc2089d3e) | Balances coding work across one's own Claude and ChatGPT subscriptions. | MIT; snapshot candidate |
| EFF-009 | [ASU Unlimited Tokens](https://github.com/Rich627/asu-unlimited-tokens/tree/a212a5d69361db2f03490304048e05a5740eec0f) | Moves a coding request to a separate ASU CreateAI project when the original provider reports quota exhaustion. | MIT; snapshot candidate |
| EFF-010 | [Context Compressor](https://github.com/MENT0Z/context-compressor/tree/2d0394415766cba03cec34c89caecdd83230a245) | Extracts long web conversations and uses Gemini API to produce structured summaries. | No repository-wide license found; external reference only; reference only |
| EFF-011 | [Context Coach](https://github.com/AndrewSWinston/context-coach/tree/7362166b3a7a1547d457ef747512142aba128f81) | Estimates context size and helps summarize or restart long conversations. | No repository-wide license found; external reference only; reference only |
| EFF-012 | [Context Sync](https://github.com/Vineetpandey0/Context-Sync/tree/66a548840c1e11f4080e0f059783728173494998) | Exports and transfers conversation context between supported AI websites. | MIT; snapshot candidate |
| EFF-013 | [TokenYou](https://github.com/diegoparras/tokenyou/tree/605d74a35c4cf328843304e2348fa34bdcfd531b) | Shows estimated or provider-reported usage meters and reset countdowns across platforms. | MIT; snapshot candidate |
| EFF-014 | [ChatGPT Token Counter](https://github.com/Pushpak1203/ChatGPT-Token_Counter/tree/7a396c3b35264f4cf91788451897bc698842f178) | Browser extension/userscript estimating context tokens, cache and rolling limits. | No repository-wide license found; external reference only; reference only |

## Practical discovery routes

- **Coding-agent token economy:** EFF-001–005 — study output compression, selective retrieval, concise responses and context handoffs; compare solved-task quality and actual metered use on the same work before relying on any projected savings.
- **Authorized routing:** EFF-006, EFF-008, EFF-009 — distinguish separate credentials/quotas from extra official capacity. EFF-007 is an unofficial-provider research reference; inspect security, model provenance and terms before considering use.
- **Ordinary browser chat:** EFF-010–014 — context summarization, transfer, and usage estimates. Review page access, data handling and API costs first; extension support varies by device and browser.
- **Adjacent resources:** the [agent-engineering collection](AGENT-ENGINEERING.md) includes model gateways and harnesses; start there when studying orchestration rather than provider-specific quota workarounds.

Read the register for exact source paths and limitations. Every record is untested and unapproved. Never install or execute third-party code just because it is in the library. Never share session cookies, account tokens, private prompts or personal data with a third-party service without explicit authorization and security review.
