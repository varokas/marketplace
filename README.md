# marketplace

Reusable agent marketplace for Codex, Claude, and other agent runtimes.

This repository is intended to be the shared source of truth for marketplace entries, plugin metadata, and related agent-facing assets. The marketplace should stay portable across agent systems instead of depending on one vendor-specific runtime unless that dependency is explicitly isolated.

## Official Download

The official source is GitHub:

```bash
git clone https://github.com/varokas/marketplace.git
```

After cloning, add the marketplace to your agent tooling with the marketplace CLI:

```bash
marketplace add ./marketplace
```

## Local Development

When developing this marketplace locally, add the local checkout directly instead of pulling from GitHub:

```bash
marketplace add ../marketplace
```

Use this local workflow when testing changes before publishing them:

1. Clone or create the marketplace repository locally.
2. Make changes in the local `marketplace` checkout.
3. Register the local checkout with `marketplace add ../marketplace`.
4. Test the marketplace from the target agent runtime.
5. Commit and push changes to `https://github.com/varokas/marketplace` only after the local version works.

## Portability Goals

This marketplace should work across Codex, Claude, and future agent runtimes. Contributions should follow these rules:

- Keep shared marketplace metadata generic where possible.
- Put runtime-specific behavior behind clearly named files, folders, or adapters.
- Avoid assuming a single agent, model provider, shell, operating system, or editor.
- Prefer plain files and documented conventions over hidden runtime behavior.
- Document any runtime-specific requirement next to the feature that needs it.

## Repository Conventions

Recommended structure:

```text
.
├── README.md
├── AGENT.md
├── plugins/
├── scripts/
└── assets/
```

Not every directory is required immediately. Add directories when the marketplace needs them.

Marketplace-distributed skills should live inside plugins:

```text
plugins/
└── example-plugin/
    └── skills/
        └── example-skill/
            └── SKILL.md
```

## Publishing Changes

The GitHub repository is the canonical distribution point:

```bash
git clone https://github.com/varokas/marketplace.git
```

For development, always prefer the local registration command:

```bash
marketplace add ../marketplace
```

For users installing the published marketplace, use the cloned repository path:

```bash
marketplace add ./marketplace
```
