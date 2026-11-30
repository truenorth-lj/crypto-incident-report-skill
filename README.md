# Crypto Incident Report

English · [繁體中文](README.zh-TW.md)

Turn transaction records, screenshots, and platform tickets into a **one-page police briefing and evidence appendix** in English or Traditional Chinese. The skill covers wallet theft, exchange account compromise, and crypto scams. It includes verified reporting routes and contacts for issuers such as Tether, Circle, Paxos, and Ripple.

Use your jurisdiction’s official reporting route promptly and preserve the records you already have. Some authorities accept reports online or by phone. [Reporting routes by jurisdiction](skills/taiwan-crypto-incident-report/references/reporting-jurisdictions.md)

## Install

Use with Codex, Claude Code, OpenClaw, or another Agent Skills host. The skill uses Markdown reference files and needs no runtime dependencies. Public blockchain lookups are optional.

```sh
npx skills add truenorth-lj/taiwan-crypto-incident-report-skill --skill taiwan-crypto-incident-report

# OpenClaw / ClawHub
clawhub install taiwan-crypto-incident-report
```

[skills.sh](https://skills.sh/truenorth-lj/taiwan-crypto-incident-report-skill/taiwan-crypto-incident-report) · [ClawHub](https://clawhub.ai/truenorth-lj/skills/taiwan-crypto-incident-report)

For manual installation, copy `skills/taiwan-crypto-incident-report/` to your project’s `.agents/skills/` (Codex), `.claude/skills/` (Claude Code), or `skills/` (OpenClaw workspace).

## Use

> My wallet appears to have been drained. I’m in Singapore and have a transaction ID, a wallet notification and a screenshot. Draft a police briefing and evidence appendix in English, mark missing fields, and use only the files I provided.

Start with discovery time, the wallet or platform name, and a transaction ID, support ticket, or screenshot. Keep seed phrases, private keys, verification codes and government ID numbers private. Submit reports and supporting evidence through the official channels.

- [English report template](skills/taiwan-crypto-incident-report/references/report-template-en.md) · [Traditional Chinese template](skills/taiwan-crypto-incident-report/references/report-template.md)
- [Reporting routes by jurisdiction](skills/taiwan-crypto-incident-report/references/reporting-jurisdictions.md)
- [USDT, USDC, and other stablecoin issuer and law-enforcement contacts](skills/taiwan-crypto-incident-report/references/stablecoin-contacts.md)
- [Fictional case materials](examples/fictional-case-input.md) · [Sample report in Traditional Chinese](examples/fictional-case-report.md)

Inspired by Ming-En Hsu’s account for Blocktrend of assisting a Fluidkey victim with a police report, and the Agent Skill suggestion in the discussion that followed. [Original account](https://substack.com/profile/917722-8a31660e6069/note/c-397250830)

[MIT-0](LICENSE)
