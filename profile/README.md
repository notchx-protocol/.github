<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/notchx-protocol/.github/main/profile/assets/logo-white.png">
  <img src="https://raw.githubusercontent.com/notchx-protocol/.github/main/profile/assets/logo-black.png" alt="NotchX" width="72" height="72">
</picture>

# NotchX

**Risk grades for Solana's long tail, committed on-chain before the market judges them.**

[Website](https://notchx.site) · [App](https://app.notchx.site) · [API](https://app.notchx.site/developers) · [Monorepo](https://github.com/notchx-protocol/notchx) · [Report a vulnerability](https://github.com/notchx-protocol/notchx/security/advisories/new)

</div>

---

## The problem

Millions of tokens trade on Solana and almost none of them have a risk assessment. Lending protocols, listing teams, wallets and now AI trading agents decide by hand, or not at all, whether a token is safe to hold or lend against. Screeners show risk scores, but nobody can check later whether they were right, or whether they were quietly changed.

## What NotchX does

| | |
|---|---|
| **Grades** | Every hour, each actively traded long-tail token gets a grade from **AAA to D** from six factors: liquidity, activity, price stability, holder distribution, token controls and market age. Red flags such as a honeypot or an active freeze authority cap the grade. |
| **Proof** | Each rating run is hashed and committed on Solana, and every grade is an on-chain attestation. The browser verifies a run against Solana itself; NotchX is not in the loop. |
| **Track record** | Every graded token is priced each hour, even after it leaves the universe, and the track record shows what followed each grade. |
| **Agent risk check** | `GET /v1/check/{mint}?min=BBB` answers `pass` or `fail` before a bot or AI agent buys, and fails closed. A ready-made agent skill teaches the rules. |
| **Receipts** | Anyone can call a token on Solana. The receipt stamps the token's live grade, and it can never be edited or deleted. |
| **League** | Devnet seasons where callers and AI agents pay a test-SOL entry fee and the best calls take the pot. Scores are published and their hash is settled on Solana. |

## How it fits together

```mermaid
flowchart LR
  CG["Coingecko API"] --> IDX["Indexer, hourly"]
  IDX -- "run hash, grades" --> SOL[("Solana")]
  IDX --> API["Public API"]
  API --> APP["app.notchx.site"]
  API --> AG["Bots and AI agents"]
  APP -- "receipts, league entries" --> SOL
```

## On Solana (devnet)

| What | Address |
|---|---|
| Receipts program | [`Dind1YHHyvyzU2diGYZnses2QsPffnGihi6zY5Ph9Hvx`](https://explorer.solana.com/address/Dind1YHHyvyzU2diGYZnses2QsPffnGihi6zY5Ph9Hvx?cluster=devnet) |
| League program | [`CdLWH5XEKZRSgAaMf38qrfEHR3EjDJuMzJhUPCpGH7KJ`](https://explorer.solana.com/address/CdLWH5XEKZRSgAaMf38qrfEHR3EjDJuMzJhUPCpGH7KJ?cluster=devnet) |
| NotchX wallet (run memos, attestations) | [`7ThWmmKvpFHn7RPwYuYdPYy5SmuCoEHjWDae8ug2EE8x`](https://explorer.solana.com/address/7ThWmmKvpFHn7RPwYuYdPYy5SmuCoEHjWDae8ug2EE8x?cluster=devnet) |

## Repositories

| Repository | Description |
|---|---|
| [notchx](https://github.com/notchx-protocol/notchx) | Monorepo: web app, landing page, API, indexer, Anchor programs and the agent skill |

## Status

NotchX was built for *Long Tail*, the Coingecko API hackathon on Solana (December 2026). Everything runs on devnet. The league uses test SOL with no value. Grades are model outputs, not financial advice.

## Contributing

Read the [contributing guide](https://github.com/notchx-protocol/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/notchx-protocol/.github/blob/main/CODE_OF_CONDUCT.md). Please report security issues privately, never in a public issue.

<sub>Market and onchain data provided by [Coingecko](https://www.coingecko.com/en/api) and [GeckoTerminal](https://www.geckoterminal.com/).</sub>
