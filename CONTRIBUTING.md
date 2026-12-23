# Contributing

Follow the Nuxt Layers development protocol, the architecture document hierarchy and the applicable accepted decisions and standards, identified in [RESOURCES.md](RESOURCES.md). Retrieve the current accepted architecture revision before work.

The owning repository's public contract and approved conceptual design establish its scope. Apply the governing acceptance gates, protected-branch pull request process and owner-authorised verification and release requirements. Do not claim acceptance from incomplete evidence. AI contributions follow the same requirements as human contributions; tests and builds are executed by CI or the owner under the governing protocol.

Report security issues privately through the applicable repository security reporting process. Never commit secrets or private data.

## Repository-specific requirements

This layer holds the membership graph that every access decision reads, so changes are reviewed with security first. Read [AGENTS.md](AGENTS.md) and [docs/threat-model.md](docs/threat-model.md) before changing server code. Report vulnerabilities as [SECURITY.md](SECURITY.md) describes.

- Fork and branch from `master`. Make a focused change with tests. A change to a state or governance rule needs a negative test showing what it must still refuse.
- A maintainer approves CI for first-time contributors. Every pull request needs a code owner's review and a green `quality` check.
- Commits to `master` must be signed. Sign yours with SSH or GPG, or a maintainer will squash-merge so that GitHub signs the merge commit.
- Add a dependency only when necessary and say why. It must be maintained, MIT-compatible and free of install scripts. Commit `pnpm-lock.yaml`.
