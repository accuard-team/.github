<div align="center">

<img src="https://avatars.githubusercontent.com/u/369384241?s=240&v=4" width="96" height="96" alt="Accuard logo" />

# Accuard

**A firewall between an AI agent and its wallet, built for Robinhood Chain.**

[Website](https://accuard.sh) · [Docs](https://accuard.sh/docs) · [App](https://app.accuard.sh) · [npm](https://www.npmjs.com/package/@accuard/sdk) · [PyPI](https://pypi.org/project/accuard/)

</div>

---

AI agents now hold wallets and trade on their own. They also read text written by strangers:
replies, token metadata, READMEs, tool output. One instruction hidden in that text, in Morse
code, Base64 or invisible Unicode, can be enough to drain the wallet.

Accuard checks every transaction before the agent's key signs it:

- **Where did this address come from?** Recipients and amounts are traced back to their source.
  An address that arrived in untrusted text needs a human.
- **What will this transaction really do?** It runs first on a private fork of the chain, and
  the result is compared with what the agent said it was doing.
- **What is hidden in what the agent read?** Text is decoded before it is scanned, and the
  scanner can only make the firewall stricter, never looser.

The answer is always one of three: **allow**, **ask the owner**, or **block**, with the reasons
in plain words.

## Get started

```bash
npm install @accuard/sdk viem      # the firewall in your agent
npx -y @accuard/mcp --version      # MCP server for Claude Code, Codex and Cursor
pip install accuard                # Python client and the `accuard` command
```

Full guides are at [accuard.sh/docs](https://accuard.sh/docs).

## Repositories

| Repository                                                                           | What it is                                                                                    |
| ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| [**accuard**](https://github.com/accuard-team/accuard)                               | The firewall: policy engine, provenance, simulator, scanner, SDK, HTTP API and MCP server     |
| [**accuard-registry**](https://github.com/accuard-team/accuard-registry)             | New. Verified contracts on Robinhood Chain that a firewall can recognise; projects apply here |
| [**accuard-contracts**](https://github.com/accuard-team/accuard-contracts)           | The on-chain guard: a Safe module with caps, a delay queue, lockdown levels and co-signature  |
| [**accuard-threat-network**](https://github.com/accuard-team/accuard-threat-network) | The threat feed: signed threat records, reproducible proofs, an offline filter and honeypots  |
| [**accuard-bench**](https://github.com/accuard-team/accuard-bench)                   | An open benchmark for AI-agent wallet security that any firewall can be tested with           |
| [**accuard-diel-cloud**](https://github.com/accuard-team/accuard-diel-cloud)         | A Diel Cloud skill pack: pay on Robinhood Chain without giving the run your wallet            |

## On Robinhood Chain mainnet

What runs on mainnet (chain ID 4663) today. None of it has been audited.

| What                 | State                                                                                                                                                                                                     |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **On-chain guard**   | The Safe module, its factory, the lockdown registry and both enforcers were deployed on 18 December 2026. Addresses are in [accuard-contracts](https://github.com/accuard-team/accuard-contracts#readme). |
| **Project registry** | [accuard-registry](https://github.com/accuard-team/accuard-registry) lists mainnet contracts whose projects proved they own them. A listing says who a contract is, not that it is safe.                  |
| **Threat feed**      | Signed snapshots of known-bad addresses are served from `feed.accuard.sh`.                                                                                                                                |
| **App**              | [app.accuard.sh](https://app.accuard.sh) is a dry run in the browser: scan text, check a transaction, approve. It now simulates on a private fork of mainnet. It never signs or sends.                    |
| **Holder dashboard** | A wallet that holds ACRD sees its agents' firewall decisions at [app.accuard.sh/dashboard](https://app.accuard.sh/dashboard).                                                                             |
| **RPC**              | The public RPC limits how often it may be asked. The firewall can be given several RPCs and tries them in order (in the repository, not in a release yet).                                                |

## Token

|                   |                                                                                                                                        |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Ticker**        | `ACRD`                                                                                                                                 |
| **Name**          | Accuard                                                                                                                                |
| **Chain**         | Robinhood Chain (chain ID 4663)                                                                                                        |
| **Contract (CA)** | [`0x11a467d7e1a7d101ad25e42ca92239dc1878d01a`](https://robinhoodchain.blockscout.com/token/0x11a467d7e1a7d101ad25e42ca92239dc1878d01a) |

This is the only official ACRD contract address. Check it character by character before you
trade. Tokens with a similar name or ticker at any other address are not ours.

### What the token does

A wallet that holds **10,000 ACRD or more** is a holder. Nothing is paid, staked or locked: each
service reads the wallet's balance from the chain and compares it with the minimum.

| A holder gets                                                                                       | Where                                                        |
| --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| The live threat feed: each signed snapshot as it is published. Everyone else gets it 24 hours later | `feed.accuard.sh`, with a key from the app's Holders page    |
| Higher limits in the app, the audit-log export, policy templates and beta packs of new rules        | [app.accuard.sh/holders](https://app.accuard.sh/holders)     |
| A dashboard of what your agents' firewalls allowed, blocked and held                                | [app.accuard.sh/dashboard](https://app.accuard.sh/dashboard) |

Holding ACRD never changes a verdict. The firewall is open source and free, and nothing in the
npm packages is gated by the token: it is used only by services Accuard runs.

The token is also read on chain: `AccuardAgentRegistry` at
[`0x7D349B89687c6C7e383122f7f2557350cD9bC0F9`](https://robinhoodchain.blockscout.com/address/0x7D349B89687c6C7e383122f7f2557350cD9bC0F9)
is a public list of agents that only a wallet holding 10,000 ACRD can write to. It holds no tokens
and has no owner. It is not audited.

You do not have to take this on trust. [accuard.sh/token](https://accuard.sh/token) lists each
claim with the place to check it, and the checks themselves are open source: the feed's in
[accuard-threat-network](https://github.com/accuard-team/accuard-threat-network#the-feed-accuard-runs-feedaccuardsh-and-acrd),
the app's in [accuard](https://github.com/accuard-team/accuard#the-acrd-token).

## Status

Pre-release. The firewall packages are published on npm and PyPI. The contracts are deployed to
Robinhood Chain mainnet and tested, but not audited. Do not protect real funds with Accuard yet.

## Security

Found a vulnerability in anything Accuard publishes? Please report it privately. See our
[security policy](https://github.com/accuard-team/.github/blob/main/SECURITY.md).
