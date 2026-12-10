# AGENTS.md

> [!IMPORTANT]
> Use the **`rockcrafter`** skill from [canonical/mason](https://github.com/canonical/mason)
> to create, change or fix the rock. If you don't have it, install the latest
> mason release of `rockcrafter` and `chisel-slicer` into this project (never
> globally), with your skill installer or:
>
> ```bash
> tag=$(git ls-remote --tags --refs --sort=-v:refname \
>   https://github.com/canonical/mason 'v*' | head -1 | sed 's#.*/##')
> mkdir -p .agents/skills
> curl -fsSL "https://codeload.github.com/canonical/mason/tar.gz/refs/tags/$tag" \
>   | tar -xz -C .agents/skills --strip-components=2 \
>     "mason-${tag#v}/skills/rockcrafter" "mason-${tag#v}/skills/chisel-slicer"
> ```
>
> If you can't load it in this session, read its `SKILL.md` and follow it.

## What this repo is

A single [rock](https://ubuntu.com/containers/rockcraft/docs), built and
published by [canonical/rocks-actions](https://github.com/canonical/rocks-actions).
See the [template wiki](https://github.com/canonical/rocks-template/wiki) for
everything else.

## Rules

- Create the rock in the directory `.github/ci.yaml` lists under `images`.
- Don't change `.github/workflows/`.
- Never write secrets; reference them as `secrets.<NAME>`.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/)
  and end with an `Assisted-by: <agent name>` trailer.
