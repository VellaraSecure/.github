# VELLARA | Transaction controls for Safe treasuries

VELLARA helps teams check what their [Safe](https://safe.global) is about to execute.
It combines a co-signer, rules enforced by the Safe and a recovery process controlled by the team.

> **Test networks only.** VELLARA has not completed an independent security audit.
> Do not use it to protect real funds.

## What happens to a payment?

Imagine a treasury with a daily limit of 1,000 test tokens. It has already spent 900.
A routine payment of 150 would take it to 1,050. Here is how the checks work
when no exception has been scheduled.

| Stage | What the team sees |
|---|---|
| Review | Signers check the recipient and amount. A paired phone can independently decode and simulate the request. |
| Co-signing | The policy service declines the over-limit payment. Whether this prevents execution depends on the Safe signature threshold. |
| Execution | The on-chain Guard checks the configured limit again. A transaction that breaks the rule reverts even if it has enough signatures. |

The Safe holds the funds. Teams choose the owners, approval requirements, tracked assets and limits.
The API policy and the on-chain rules have different scopes.

## What if something goes wrong?

- **Suspected key compromise.** A designated sentinel or a quorum of guardians can freeze the vault immediately.
- **Recovery.** Guardians use hash-based LMS signatures to schedule a change of owners. The recovery delay is seven days.
- **Leaving VELLARA.** Client signers can schedule an exit without VELLARA's approval. After the configured delay of at least seven days, anyone can execute it. A guardian quorum can cancel a pending exit by starting recovery.

## Project status

The team tests Safe v1.5.0 integrations on local Anvil chains and Ethereum Sepolia.
The web applications, mobile verifier and test infrastructure are under development.
The implementation repositories are private.

[Security policy](https://github.com/VellaraSecure/.github/blob/main/SECURITY.md) · [Contributing](https://github.com/VellaraSecure/.github/blob/main/CONTRIBUTING.md)
