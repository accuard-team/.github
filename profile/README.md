# Accuard

**A firewall between AI agents and their wallets, built for Robinhood Chain.**

AI agents now hold wallets and trade on their own. They also read text written by strangers:
replies, token metadata, READMEs, tool output. One instruction hidden in that text, in Morse
code, Base64 or invisible Unicode, can be enough to drain the wallet.

Accuard checks every transaction before the agent's key signs it:

- **Where did this address come from?** Recipients and amounts are traced back to their source.
  Anything that arrived in untrusted text needs a human.
- **What will this transaction really do?** It runs first on a private fork of the chain, and
  the result is compared with what the agent said it was doing.
- **What is hidden in what the agent read?** Text is decoded before it is scanned, and the
  scanner can only make the firewall stricter, never looser.

The answer is always one of three: **allow**, **ask the owner**, or **block**, with the reasons
in plain words.

## Status

Early development. The policy engine, provenance tracking, transaction simulation and the
injection scanner are built and tested. Not yet ready to protect real funds.

## Security

Found a vulnerability in anything Accuard publishes? Please report it privately. See our
[security policy](https://github.com/accuard-team/.github/blob/main/SECURITY.md).
