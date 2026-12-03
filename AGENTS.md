# AGENTS.md

> [!IMPORTANT]
> To create, change or fix a rock, use the **`rockcrafter`** skill. When the
> rock needs a chisel slice that does not exist yet, use **`chisel-slicer`**.
> Both come from [canonical/mason](https://github.com/canonical/mason), pinned
> in `skills-lock.json`. If `.agents/skills/` is missing or empty, install them
> first:
>
> ```bash
> npx skills install -y
> ```

## What this repo is

A single [rock](https://ubuntu.com/containers/rockcraft/docs) built and
published by [canonical/rocks-actions](https://github.com/canonical/rocks-actions).
Read the [template wiki](https://github.com/canonical/rocks-template/wiki) for
the layout, `.github/ci.yaml`, the pipeline, testing and publishing.

## Rules

- One rock version per branch, named `<version>-<ubuntu release>` (e.g.
  `8.3-24.04`); `main` tracks the newest Ubuntu release. `rockcraft.yaml` and
  its tests always sit at the repository root.
- Keep `.github/workflows/` as they are, except the branch list in `rock.yml`
  when creating a version branch.
- Do not edit `skills-lock.json`. To change the mason version, when asked:

  ```bash
  npx skills add https://github.com/canonical/mason/tree/<tag> \
    --skill rockcrafter --skill chisel-slicer --agent universal --copy -y
  ```

- Never write secrets or credentials; reference them as `secrets.<NAME>`.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/).
