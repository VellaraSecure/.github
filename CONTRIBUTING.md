# Contributing to VELLARA

Thank you for your interest. VELLARA is a security product: every change is reviewed, and some
rules are never relaxed.

## Before you start

- **Security issues:** follow the [security policy](SECURITY.md). Never open a public issue.
- **Larger changes:** open an issue first to agree on the approach.
- **Sources of truth:** the V6.0 technical specification prevails. Decisions taken where it is
  silent are recorded in [`docs/DECISIONS.md`](https://github.com/VellaraSecure/vellara/blob/main/docs/DECISIONS.md) (French).

## Repositories

The project repositories below require access. If a link returns a 404, check the signed-in
account and your repository permissions. The [organisation profile](profile/README.md)
and community guidelines are public.

| Repository | Content |
|---|---|
| [vellara](https://github.com/VellaraSecure/vellara) | Specifications, decisions, progress; pins the five code repositories as submodules |
| [vellara-contracts](https://github.com/VellaraSecure/vellara-contracts) | Foundry, Solidity 0.8.28, Safe v1.5.0 |
| [vellara-backend](https://github.com/VellaraSecure/vellara-backend) | Rust API: Axum, SQLx, PostgreSQL, Alloy |
| [vellara-web](https://github.com/VellaraSecure/vellara-web) | Next.js back office and client space, Rust/WebAssembly library |
| [vellara-mobile](https://github.com/VellaraSecure/vellara-mobile) | Flutter app for Android and iOS with a Rust core |
| [vellara-tests](https://github.com/VellaraSecure/vellara-tests) | Anvil demo, Sepolia system test, Playwright tests |
| [vellara-docs](https://github.com/VellaraSecure/vellara-docs) | English documentation site (VitePress) |

Commit a code change in its own repository. The main repository then records the new submodule
pointer in a separate pull request.

## Branches

- `main` holds released code. It only receives merges from `release/*` or `hotfix/*`.
- `develop` is the integration branch. It receives `--no-ff` merges from `feature/*`, `fix/*`
  and `chore/*`.
- One branch covers one step or one fix. Target `develop` when the repository has that branch.
  For the standalone documentation site and this community repository, target `main` through a pull request.

## Commits

Write commit messages in English:

```
<type>(<scope>): <short description>
```

Types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `perf`, `ci`.
Scopes: `contracts`, `backend`, `bo`, `frontend`, `mobile`, `demo`, `ci`, `docs`.

## Pull requests

- Explain what changes, why, and how you tested it.
- Add tests for every change of behaviour, and update the documentation.
- For changes to `vellara-docs`, run `npm ci` and `npm run build` from its root. Check the
  affected navigation links and page anchors in the built preview. For a README change,
  try the commands from the documented working directory.
- Run the checks of the repository before pushing. Its README lists them, for example
  `forge test` and `slither . --fail-high` for the contracts, `cargo fmt --check`,
  `cargo clippy` and `cargo test` for the API, `npm test` for the web apps, `flutter test` and
  `cargo test` for the mobile app.
- CI must pass, and a code owner must approve.

## Invariants

A pull request that breaks one of these rules is not merged:

- The onboarding order is `addOwnerWithThreshold(proxy)`, `enableModule(module)`,
  `setModuleGuard(guard)`, then `setGuard(guard)`.
- The safety-net module is the only exemption from the Guard, freeze included: unfreeze,
  recovery and exit never depend on an ordinary Safe transaction.
- VELLARA can never cancel a unilateral exit. Only `CANCEL_EXIT`, signed by the post-quantum
  guardians, can.
- Signed digests stay bound to their context (freeze epoch, owner set, exit nonce), so that stale
  signatures cannot be replayed.
- Deployments stay on test networks until a separate launch decision.

## Never commit

Secrets, private keys, mnemonics, `.env` files (only `.env.example`), keystores,
`key.properties` and LMS state files.

## License

Unless you state otherwise, contributions are licensed under the
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), as set out in its section 5.
