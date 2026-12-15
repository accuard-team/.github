# Security policy

Accuard is security software: a firewall that decides whether an AI agent's transaction may be
signed. A flaw in it can cost its users money, so we take every report seriously.

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for a security problem.**

Report it privately through GitHub:

1. Open the repository the problem is in.
2. Go to the **Security** tab and choose **Report a vulnerability**.

If that button is not shown (for example, the repository is private), report through this
repository instead: [accuard-team/.github → Report a vulnerability](https://github.com/accuard-team/.github/security/advisories/new).

Please include:

- what is affected (package, contract, version or commit),
- how to reproduce it: for a transaction bypass, the intent, the policy and the chain or fork
  block it was tested on,
- what an attacker gains, and any conditions it needs.

## What to expect

| Step                          | Target                                    |
| ----------------------------- | ----------------------------------------- |
| We confirm we received it     | within 3 working days                     |
| First assessment and severity | within 10 working days                    |
| Fix or mitigation             | depends on severity; we keep you updated  |
| Public advisory               | after a fix is available, credited to you |

We will not take legal action against research done in good faith under this policy.

## In scope

- Any way to get a transaction **allowed** that the owner's policy should have blocked or held
  for approval, including through encoded or hidden text, calldata tricks, simulation evasion,
  or race conditions on limits.
- Any way for an agent or untrusted input to **lower** a verdict, weaken a policy, or approve
  its own request.
- Tampering with the audit log that `verifyLog()` does not detect.
- Smart contracts published by Accuard, once they are released.
- Secrets or credentials accidentally exposed in our repositories.

## Out of scope

- The injection scanner missing a piece of text, **if the firewall still blocks or holds the
  transaction**. The scanner is designed as an extra layer that can only add suspicion. A miss
  that leads to an allowed malicious transaction is in scope.
- Findings that need a compromised owner device or owner keys.
- Denial of service by flooding a local, self-hosted instance.
- Third-party libraries, unless Accuard uses them in an unsafe way. Report those upstream.

## Rules for testing

- Test on Robinhood Chain **testnet** (chain ID 46630) or a local fork. Never against funds that
  are not yours.
- Do not access, change or delete other people's data.
- Give us reasonable time to fix the issue before you disclose it publicly.
