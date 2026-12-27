<!-- ZURAFFA-LAUNCH-PROMO (valid until Dec 1, 2026) -->
## 🦒 [Zuraffa Browser](https://zuraffa.com) — now live

<div align="center">
  <a href="https://zuraffa.com"><img src="https://zuraffa.com/img/zuraffa-browser-home.jpg" alt="Zuraffa Browser — 10 Browsers. One window." width="800"></a>
</div>

**[Zuraffa Browser](https://zuraffa.com)** — the multi-tasking browser for AI agents & humans — is live on the [Mac App Store](https://apps.apple.com/app/id6811352058).

🎁 **Launch offer: 6 months free with code `ZURAFFA`** — no credit card, no subscription, no payment. Redeem in-app until **Dec 1, 2026**.

---

# speckit-extensions

A monorepo of [Spec Kit](https://github.com/github/spec-kit) extensions. Each
extension is published as its own versioned GitHub release so it can be
installed independently through the Spec Kit extension catalog format.

## Layout

Each extension lives in its own top-level directory named after its `id`:

```
speckit-extensions/
├── gh-triage/              # extension id: gh-triage
│   ├── extension.yml
│   ├── README.md
│   ├── CHANGELOG.md
│   ├── config-template.yml
│   ├── commands/
│   └── scripts/bash/
├── gym/                    # extension id: gym
│   ├── extension.yml
│   ├── README.md
│   ├── CHANGELOG.md
│   ├── config-template.yml
│   ├── commands/
│   └── scripts/
├── tdd/                    # extension id: tdd (vendored locally from d0whc3r/spec-kit-tdd)
│   ├── extension.yml
│   ├── README.md
│   ├── CHANGELOG.md
│   ├── commands/
│   └── templates/
├── chore/                  # extension id: chore (maintenance chores; paired with gh-triage)
│   ├── extension.yml
│   ├── README.md
│   ├── CHANGELOG.md
│   ├── config-template.yml
│   └── commands/
├── catalog.json            # this repo's own extension catalog
├── LICENSE
└── .github/workflows/release.yml
```

## Extensions

| Extension | Purpose | Docs |
| --- | --- | --- |
| [`gh-triage`](./gh-triage) | Batch-fetch open GitHub issues, classify as bug/feature/chore, label each, and route it to the right workflow | [README](./gh-triage/README.md) |
| [`gym`](./gym) | Forge operators through warmup reps and graded exercises, then open a gate only on a full pass | [README](./gym/README.md) |
| [`tdd`](./tdd) | Drive spec-kit implementation test-first: a language-agnostic red-green-refactor loop with a per-feature test list, recorded evidence, and mutation-checked test strength | [README](./tdd/README.md) |
| [`chore`](./chore) | Scope, track, and implement maintenance chores (non-feature, non-bug work) — constitution-aware, routed by `gh-triage` | [README](./chore/README.md) |
| [`workaround`](./workaround) | Rigidly track misfire workarounds in `.workarounds/<slug>/workaround.md` and revert them with proper TDD-backed implementations | [README](./workaround/README.md) |

## Install an extension

**From this catalog** — register `catalog.json` as a custom catalog source in
your project's `.specify/bundle-catalogs.yml`:

```yaml
schema_version: "1.0"
catalogs:
  - id: arrrrny-extensions
    url: https://raw.githubusercontent.com/arrrrny/speckit-extensions/main/catalog.json
    priority: 20
    install_policy: install-allowed
```

Then install by id:

```bash
specify extension install gh-triage
```

**From a checked-out copy (dev)** — useful while developing:

```bash
specify extension add --dev gh-triage
```

The `bug` and `chore` extensions must also be installed for `gh-triage` to work
(`gh-triage` requires `speckit.bug.*` and `speckit.chore.*`).

## Publishing a release

Each extension is released independently. Push a tag of the form
`<extension>-v<version>` (e.g. `gh-triage-v1.0.0`); the `release.yml` workflow
builds `<extension>.zip` (containing the extension folder) and attaches it to a
GitHub release. Point the extension's `download_url` in `catalog.json` at:

```
https://github.com/arrrrny/speckit-extensions/releases/download/<extension>-v<version>/<extension>.zip
```

## Adding a new extension

1. Create a new top-level directory named after the extension `id`.
2. Add `extension.yml`, `README.md`, `CHANGELOG.md`, and the command/script
   files (see `gh-triage/` for a complete example).
3. Add a corresponding entry to `catalog.json`.
4. Tag `<id>-v<version>` to publish.

## License

MIT — see [LICENSE](./LICENSE).
