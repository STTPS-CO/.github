# STTPS

**We build the companies that raise the standard of everyday life.**

STTPS is a Sri Lankan group building and operating service businesses, with a focus on dependable customer experiences and practical technology.

## Our businesses

- [Team Sudda](https://teamsudda.lk) — home, office, and deep-cleaning services.
- [Tank Sudda](https://tanksudda.com) — water-tank and sump cleaning.
- [Polish Station](https://polishstation.lk) — automotive detailing.
- [STOPWASH](https://stopwash.lk) — vehicle-care services.

## About STTPS

We bring together service brands and the digital experiences that help customers discover and use them.

[Visit STTPS](https://sttps.co)
## Reusable workflows

Repositories in this organisation can call these shared CI workflows instead of keeping their own copy:

| Workflow | What it runs |
|---|---|
| [`node-ci.yml`](.github/workflows/node-ci.yml) | Detects pnpm, Yarn or npm, installs, then runs `lint`, `typecheck`, `test` and `build` if they exist |
| [`python-ci.yml`](.github/workflows/python-ci.yml) | Installs from `pyproject.toml` or `requirements.txt`, then runs Ruff and pytest |

```yaml
jobs:
  ci:
    uses: STTPS-CO/.github/.github/workflows/node-ci.yml@main
```
