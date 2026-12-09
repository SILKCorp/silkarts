# CLAUDE.md — silkarts

_Last verified: 2026-12-06._

silkarts is the website repo for silkarts.org: a static HTML/CSS/image site with no build step. Product: the SILKCorp website. Unit: reserve (Commander cmd-reserve).

## Branches (read this first)

- `main`: README and LICENSE only. No site, no CI, nothing deploys from it.
- `gh-pages`: the live site (18 HTML pages at the root, `assets/`, `CNAME` = silkarts.org). GitHub Pages serves it. Its `.gitlab-ci.yml` runs `scripts/check-new-missing-refs.sh` on MRs and on pushes, checking only new local refs.
- `demo`: the same site for internal preview. It deploys to GitLab Pages through an include of `FocusApiary/ci-templates` `pipelines/static-site.yml` and names `WorldEnterpriseGroup/silkarts` as its GitHub mirror.
- `gh-pages` and `demo` each carry a CLAUDE.md synced from the org `.github` repo. Do not merge that file with this one, and do not hand-edit it on those branches.

## Build, test, run, ship

- No build step. Edit the HTML and CSS directly and preview with any static file server at the branch root.
- Test: `bash scripts/check-new-missing-refs.sh <base-sha>` on a gh-pages checkout. The same check runs as `check:local-refs` on MRs.
- Ship: open the MR against the branch you are changing (`gh-pages` for the public site). Merging to `gh-pages` publishes to silkarts.org. Keep `demo` and `gh-pages` in step by hand; they diverge.

## Traps

- `main` looks empty. Look at the branch you mean before you change anything.
- The ref check covers only refs an MR adds. Existing broken links pass.
- `.claude/skills/comfyui/` (on gh-pages and demo) is a local image-generation helper, not site content.

## Decisions

No ADRs in this repo.

## Pointers

Fleet standards: `~/.claude/CLAUDE.md`. Ownership statement: `hypervoid/hyperharness` `src/hyperharness/prompts/ownership.md`. Do not copy either here.

No secrets, client material or employer detail belongs in this repo; name secrets only.
