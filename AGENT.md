# Agent Instructions

This repository is the `marketplace` marketplace. It must remain portable across Codex, Claude, and other agent runtimes.

## Primary Rule

Always design changes so the marketplace can be reused by Codex, Claude, and future agents. Do not make Codex-only, Claude-only, or vendor-specific assumptions part of the shared marketplace contract unless there is no practical alternative.

## Development Workflow

For local development, register the local checkout exactly this way:

```bash
marketplace add ../marketplace
```

Use the local checkout while developing instead of pulling from GitHub. The official upstream repository is:

```text
https://github.com/varokas/marketplace
```

The official download command is:

```bash
git clone https://github.com/varokas/marketplace.git
```

## Portability Requirements

When editing this repository:

- Keep shared files runtime-neutral.
- Prefer generic names, metadata, and descriptions that make sense outside one agent product.
- Isolate runtime-specific behavior in clearly named paths or files.
- Put marketplace-distributed skills under `plugins/<plugin-name>/skills/`.
- Document every runtime-specific assumption.
- Avoid depending on Codex-only or Claude-only environment variables in shared code.
- Avoid hard-coding absolute local paths.
- Avoid requiring GitHub at runtime when a local marketplace path is available.
- Prefer simple file formats that other agents can parse.

## Compatibility Mindset

Treat Codex and Claude as first-class consumers, but do not stop there. The marketplace should be understandable and usable by additional agent systems with minimal adaptation.

When adding a feature, ask:

- Does this work from a local checkout?
- Does this require a specific agent runtime?
- Can another agent understand the files without hidden context?
- Is any vendor-specific behavior isolated and documented?

## Documentation Expectations

Update `README.md` whenever setup, installation, local development, or publishing behavior changes.

If a change introduces runtime-specific behavior, document:

- Which runtime needs it.
- Why the generic path is not enough.
- How another runtime should ignore or adapt it.

## Implementation Guidance

Keep changes small and explicit. Prefer adding portable conventions before adding runtime-specific integrations. If a runtime-specific integration is necessary, make the shared contract clear first, then add the integration as an adapter.
