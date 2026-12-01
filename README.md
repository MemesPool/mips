<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MemesPool/brand/main/logo/lockup.svg">
    <img src="https://raw.githubusercontent.com/MemesPool/brand/main/logo/lockup-ink.svg" alt="Memes Pool" width="320">
  </picture>
</p>

<h3 align="center">Memes Pool Improvement Proposals</h3>

<p align="center">Public design proposals for Memes Pool. Every change to the rules is proposed, argued and recorded here.</p>

<p align="center">
  <a href="LICENSE"><img alt="License: CC0 1.0" src="https://img.shields.io/badge/license-CC0%201.0-e2705a"></a>
  <a href="https://github.com/MemesPool/mips/actions/workflows/lint.yml"><img alt="CI" src="https://github.com/MemesPool/mips/actions/workflows/lint.yml/badge.svg"></a>
  <a href="https://elysium.kinetiq.xyz"><img alt="Chain: Elysium 99901" src="https://img.shields.io/badge/chain-Elysium%2099901-e2705a"></a>
</p>

<p align="center">
  <a href="https://memespool.xyz">Website</a> ·
  <a href="https://memespool.xyz/docs">Docs</a> ·
  <a href="https://x.com/memespoolHQ">X</a> ·
  <a href="https://github.com/MemesPool">GitHub</a>
</p>

---

Design proposals for Memes Pool, the way to open a trading-fee pool for a graduated launchpad meme token on Elysium, with a fee from 0.3% to 3% and a pair of HYPE, KNTQ or MONTRA.

> **STATUS: the contracts are deployed and unaudited.** A Draft MIP is a proposal, not a decision. The [protocol spec](https://github.com/MemesPool/protocol-spec) describes the current design. MIPs are how changes to it are proposed, argued and recorded. A Final MIP can record a rule that is already deployed.

## What a MIP is

A MIP, short for Memes Pool Improvement Proposal, is a short design document that describes one change, explains why, and records the objections. It is modelled on Ethereum Improvement Proposals and Bitcoin Improvement Proposals. Anyone can write one. The full rules are in [MIP-1](mips/mip-0001.md).

## Numbering

Editors assign MIP numbers when a pull request is merged as Draft. Until then, use a placeholder such as `mip-9999.md`. A number is never reused, even if the MIP is withdrawn. The file name is the number padded to four digits, so MIP-7 lives in `mips/mip-0007.md`.

## Front matter

Every MIP starts with this front matter. `scripts/check-frontmatter.sh` enforces it.

| Field | Required | Value |
| --- | --- | --- |
| `mip` | Yes | The MIP number. Must match the file name, so `mip: 2` lives in `mips/mip-0002.md`. |
| `title` | Yes | A short plain title. |
| `author` | Yes | Who wrote it. |
| `status` | Yes | One of the statuses below. |
| `category` | Yes | One of the categories below. |
| `created` | Yes | Date in `YYYY-MM-DD` format. |
| `requires` | No | Comma separated MIP numbers this one depends on, for example `1, 2`. Each must exist. |

## Status lifecycle

| Status | Meaning |
| --- | --- |
| Idea | Discussed informally in an issue. |
| Draft | A pull request is open and the author is working on the text. |
| Review | The author asks for wider review. |
| Last Call | A final review window of at least fourteen days. |
| Final | Accepted. Only corrections and clarifications from here. |
| Withdrawn | The author has withdrawn the proposal. |
| Stagnant | No activity for six months. Can be revived. |

## Categories

| Category | Scope |
| --- | --- |
| Core | The hook, the verifier, pool rules, eligibility, admin powers, contract behaviour |
| Economics | Fees, pair assets and any sharing of fees |
| Interface | APIs, SDKs, frontend behaviour and integration standards |
| Meta | The MIP process itself |
| Informational | Background and guidelines with no required adoption |

## Index

| MIP | Title | Category | Status |
| --- | --- | --- | --- |
| [1](mips/mip-0001.md) | MIP Purpose and Process | Meta | Final |
| [2](mips/mip-0002.md) | Fee tier grid in 0.1% steps | Economics | Final |
| [3](mips/mip-0003.md) | Pair asset set of HYPE, KNTQ and MONTRA | Economics | Final |
| [4](mips/mip-0004.md) | Optional protocol fee switch | Economics | Draft |

MIP-2 and MIP-3 document behaviour that is deployed. MIP-4 is a discussion Draft with no commitment to build anything.

## Where to discuss

Float an idea in an idea issue first. Once a pull request exists, keep the discussion in that pull request so the history stays in one place. Security problems go through [SECURITY.md](SECURITY.md), never a public thread.

## Checks

Run all five before opening a pull request. CI runs the same scripts.

| Script | What it checks |
| --- | --- |
| `scripts/check-frontmatter.sh` | Required fields, allowed values, number matches file name |
| `scripts/check-sections.sh` | Required sections are present and in order |
| `scripts/check-index.sh` | The index above lists every MIP once, matching its front matter |
| `scripts/check-links.sh` | Relative links resolve |
| `scripts/check-dashes.sh` | No em dashes in Markdown, YAML or shell files |

## How to submit

1. Open an issue with the "MIP idea" template and discuss the idea in public.
2. Copy [mip-template.md](mip-template.md) and fill it in. Keep to plain language and mark undecided points as "to be specified".
3. Run the five checks above.
4. Open a pull request with one MIP. An editor assigns the number.
5. Respond to feedback in the open. The MIP moves through Review and Last Call to Final.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the style guide.

## Related repositories

- [protocol-spec](https://github.com/MemesPool/protocol-spec): the written design of Memes Pool.
- [contracts](https://github.com/MemesPool/contracts): the Solidity source, docs and tests.
- [sdk](https://github.com/MemesPool/sdk): the TypeScript library.
- [brand](https://github.com/MemesPool/brand): logo, colors and type.

## Security

Security reports go through [SECURITY.md](SECURITY.md). Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

## Links

- Website: https://memespool.xyz
- Docs: https://memespool.xyz/docs
- X: https://x.com/memespoolHQ
- GitHub: https://github.com/MemesPool

## License

Proposal text is released under [CC0 1.0](LICENSE). The Memes Pool name and logo are covered separately in the [brand kit](https://github.com/MemesPool/brand).
