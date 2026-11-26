# OpenPonk Releaser

Multi-repository release automation tool (`release_openponk.py`) for coordinating Git branching (`release_base`), baseline dependency version rewrites, and release tagging across the [OpenPonk](https://openponk.org) Pharo repositories.

## Requirements

- Python 3
- Git CLI with push access to the `OpenPonk` repositories cloned side-by-side in the workspace root

## Workflow Stages

```bash
# 1. Pull latest development branches across all repositories
python release_openponk.py --pull

# 2. Read-only pre-flight audit of cleanliness and planned baseline rewrites
python release_openponk.py --tag v5.x.0 --check

# 3. Execute local release (merge into release_base, rewrite baselines, commit, tag)
python release_openponk.py --tag v5.x.0 --local

# 4. Push release_base and version tags to origin
python release_openponk.py --tag v5.x.0 --push

# Rollback local merges and tags if needed
python release_openponk.py --tag v5.x.0 --reset
```

Run `python release_openponk.py --help` for all options.

## Documentation

For the full repository catalog and dependency order, see [`OpenPonk/.github`](https://github.com/OpenPonk/.github/blob/main/profile/README.md).
