# Security policy

VELLARA protects Safe treasuries. We treat every vulnerability report as a priority.

## Project status

- **Testnet only.** The contracts are deployed on Sepolia and Anvil and hold no real funds.
  `Deploy.s.sol` refuses any other network, and the API refuses to start in production until a
  hardware security module (HSM) is integrated.
- **Not audited yet.** The external audit of the contracts is planned before any pilot.
  The [internal engineering review](https://github.com/VellaraSecure/vellara/blob/main/docs/AUDIT-LOT3.md)
  is available in French to collaborators with repository access.
- **Supported version:** the `main` branch of each repository.

## Report a vulnerability

Do not open a public issue, discussion or pull request.

If the affected repository offers **Security** › **Report a vulnerability**, use that private form.
If the form is unavailable, contact a maintainer directly through an established private channel.
Ask for a confidential reporting route before sharing technical details. This public profile
does not accept vulnerability reports through issues or pull requests.

In your private report, include the component and commit, expected and observed behaviour,
impact, and a minimal reproduction using synthetic data on a system you control.
Remove secrets, private keys, session tokens, pairing files and customer data.

We will:

1. acknowledge your report within 3 business days;
2. send a first assessment within 10 business days;
3. agree a disclosure date with you, 90 days after the report by default;
4. credit you in the advisory, unless you prefer to stay anonymous.

## Scope

| Component | Repository |
|---|---|
| `VellaraGuard`, `VellaraSafetyNetModule`, `VellaraPQSignerProxy`, `LMSVerifier` and their libraries | [vellara-contracts](https://github.com/VellaraSecure/vellara-contracts) |
| API: authentication, policy engine, co-signing, mobile confirmation, journal, webhooks | [vellara-backend](https://github.com/VellaraSecure/vellara-backend) |
| Back office, client space and their WebAssembly library | [vellara-web](https://github.com/VellaraSecure/vellara-web) |
| Mobile app: verification, simulation, device key, confirmation, reproducible builds | [vellara-mobile](https://github.com/VellaraSecure/vellara-mobile) |

We are most interested in:

- a transaction that bypasses the Transaction Guard or the Module Guard;
- a way for VELLARA, a minority of guardians or the owners alone to move funds, cancel a
  unilateral exit or change the guardian set;
- a signed digest replayed across freeze epochs, owner sets or exit nonces;
- reuse of a one-time LMS signing state;
- a co-signature issued without the confirmations required by the policy;
- a forged or replayed phone confirmation.

Out of scope:

- vulnerabilities in Safe, OpenZeppelin or other dependencies: report them to their maintainers;
- limitations already documented, such as the trust placed in the RPC node chosen for
  verification;
- volumetric denial of service, spam, social engineering and physical attacks;
- findings that require access to someone else's data or services.

## Safe harbor

We will not take legal action against research carried out in good faith and in line with this
policy: test only on local chains or on deployments you control, do not access data that is not
yours, and do not disrupt shared services.

There is no bug bounty programme yet.
