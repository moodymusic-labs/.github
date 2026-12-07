# Contributing to MOODY MUSIC (`moodymusic-labs`)

Thank you for helping improve the **MOODY MUSIC** developer ecosystem!

---

## Repository Distribution Model

Public child repositories under `moodymusic-labs`—including:

- [`Moody-SDK`](https://github.com/moodymusic-labs/Moody-SDK) (`@moodymusic/sdk`)
- [`MOODY-NODELINK`](https://github.com/moodymusic-labs/MOODY-NODELINK) (`@moodymusic/nodelink-source`)
- [`MOODY-LAVALINK-PLUGIN`](https://github.com/moodymusic-labs/MOODY-LAVALINK-PLUGIN) (`moody-lavalink-plugin`)

publish **Documentation and Versioned GitHub Releases** (`.tgz` archives and precompiled `.jar` artifacts) only. Core implementation sources are maintained privately and shipped through signed/tagged release artifacts.

---

## How You Can Contribute

We warmly welcome community contributions in the following areas:

1. **Documentation & Guides:** Clarifying `README.md` setup steps, configuration tables, troubleshooting notes, and migration guides.
2. **Integration Examples:** Self-contained usage snippets for Node.js, Discord voice bots, NodeLink, Lavalink v4, and Web Audio DSP presets.
3. **Bug Reports & Reproductions:** Detailed reports referencing the exact release tag (e.g., `v1.0.0`), runtime version, and minimal reproduction steps.
4. **Feature & DSP Enhancement Proposals:** Well-scoped requests describing your use case, expected API contract, and compatibility notes.

---

## Pull Request & Hygiene Requirements

Before opening a Pull Request or Issue, verify every item below:

1. **Secret-Free Diffs (Mandatory):**
   - Never commit or paste `mmd_live_*` or `mmd_test_*` API keys, OAuth client secrets, webhook secrets, bearer tokens, `.env` files, or private internal URLs.
   - Use clear placeholders such as `mmd_test_your_api_key_here` in all examples and logs.
2. **Scoped & Verified Documentation:**
   - Ensure code snippets and CLI commands match the latest published release tag in **Releases**.
   - Keep changes focused on documentation, examples, or community templates.
3. **Respectful Collaboration:**
   - All interactions are governed by our [Code of Conduct](https://github.com/moodymusic-labs/.github/blob/main/CODE_OF_CONDUCT.md).
4. **Security Issues:**
   - Never file security vulnerabilities as public issues or PRs; follow [SECURITY.md](https://github.com/moodymusic-labs/.github/blob/main/SECURITY.md).
