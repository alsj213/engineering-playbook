# Engineering Playbook

Cross-project engineering notes, reusable setup guides, and scripts — the
kind of hard-won knowledge that belongs next to your work, not buried inside
one project's repo.

## Contents

### Publishing & CI

| Guide | What it covers |
| :-- | :-- |
| [npm OIDC setup](docs/npm-oidc-setup.md) | Automated npm publishing via GitHub Actions Trusted Publishing (OIDC): workflow shape, `npm trust` CLI, npm>=11.15 requirement, and the six failure modes that all surface as bare `E404`/`ENEEDAUTH` |

### Scripts

| Script | What it does |
| :-- | :-- |
| [setup-npm-oidc.sh](scripts/setup-npm-oidc.sh) | One command: upgrade npm, generate the release workflow, configure the npm trust relationship for any package in the current directory |

## Contributing

Found a sharp edge worth remembering? Add a guide or script. Keep each entry
self-contained: a problem, a working recipe, and the failure modes.

## License

MIT
