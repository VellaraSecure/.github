# VELLARA

**A non-custodial security layer for [Safe](https://safe.global) treasuries.**
VELLARA stops a blind signature from draining a vault, lets it be frozen in an emergency, and
prepares the recovery of control against post-quantum attacks — without ever holding the funds.

---

### The problem

The largest recent losses of multisig treasuries did not come from a broken key, but from
**legitimate owners signing a transaction they could not really see** (compromised interface,
disguised `delegatecall`, unlimited `approve`). A multisig counts signatures; it does not check what
they authorise.

### How VELLARA protects a Safe

| Barrier | Role |
|---|---|
| **Policy co-signing** | VELLARA becomes an owner of the Safe and only co-signs transactions that match the client's policy (allowed contracts and functions, recipients, 24-hour caps). |
| **On-chain Guard** | Even with every signature, the Safe refuses `delegatecall`, unlisted calls, unauthorised `approve` and cap overruns. |
| **Post-quantum safety net** | Guardians signing with **LMS** (hash-based, quantum-resistant signatures) can freeze the vault and, after a 7-day delay, replace compromised keys. |

**The client always stays in control**: they can leave VELLARA on their own through a **unilateral
exit**, scheduled with a 7-day delay, that VELLARA cannot block. Only a guardian quorum can cancel
it, and only to trigger a recovery when the client keys have been stolen.

### Principles

- **Non-custodial**: VELLARA holds no client funds or keys; everything goes through the client's Safe.
- **Two independent barriers**: an off-chain policy engine *and* an on-chain Guard.
- **Nothing irreversible happens silently**: every freeze, recovery or exit is public, timestamped and time-locked.
- **Context-bound signatures**: a stale approval can never be replayed.

### Project status

- **Phase 1 — testnet**: contracts (Safe v1.5.0, Solidity), policy and co-signing API, back office,
  client space, unit, fuzz, invariant, end-to-end and system tests on **Ethereum Sepolia**.
- **Phase 2 — upcoming**: out-of-band confirmation mobile app, multi-HSM cluster, ML-DSA signatures,
  audit, then mainnet.

> ⚠️ Unaudited code, **deployed on test networks only**. Do not use with real funds.

### Stack

Solidity 0.8.28 · Foundry · Safe v1.5.0 · LMS (RFC 8554) · NestJS · PostgreSQL · Next.js · viem · SIWE · Playwright

---

<sub>Code repositories are private during development.</sub>
