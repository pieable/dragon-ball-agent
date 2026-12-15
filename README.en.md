# Dragon Ball Agent

A shared source of working principles and skills for Codex and Antigravity, with native adapters and local private layers.

Both hosts support read-only previews. Only Codex rules and skills can be installed as explicit subsets. See [installation and migration](INSTALL.md) for adopting existing files and preserving local edits.

- [Chinese guide](README.md)
- [Build, preview and recovery](INSTALL.md)
- [Host capabilities](docs/HOST-CAPABILITIES.md)
- [Local materials and licensing](docs/SKILL-LAYERS.md)
- [Integration catalog](integrations/README.md)

The synchronizer performs three-way comparison, preserves local changes, backs up managed changes and supports explicit rollback. It does not copy credentials, private histories, unsupported assets or host-managed runtimes. Dependencies are reported explicitly rather than silently removed.

Original work is MIT-licensed; included third-party materials retain their own terms.
