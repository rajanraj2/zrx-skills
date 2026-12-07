# zrx-skills

Central snapshot repository for Rajan's global AI agent skills (`~/.agents/skills/` + tool-specific global skills), version/source tracking, and custom agent workflows.

> **Last Snapshot Sync:** `2026-12-07 12:25 IST` — **246 entries** under `skills/` (`244` from `~/.agents/skills/` incl. 1 symlink `computer-use -> orca-computer-use`, `1` from `~/.claude/skills/tldraw-offline`, and `1` repo starter `template`).

## Directory Structure

```text
zrx-skills/
├── skills/             # Full snapshot of global skill bundles + starter template
├── agents/             # Agent definitions and persona configurations
├── tools/              # Reusable CLI helpers and scripts
├── skill-lock.json     # Snapshot of ~/.agents/.skill-lock.json (upstream hashes & timestamps)
└── README.md           # Full inventory with dates, versions, sources & upstream GitHub repos
```

## Summary by Source

| Source / Upstream | Count | Real Source / Repository | Install / Update |
| --- | ---: | --- | --- |
| garrytan/gstack | 70 | [garrytan/gstack](https://github.com/garrytan/gstack) | `npx skills add garrytan/gstack -g` |
| backnotprop/pstack | 56 | [backnotprop/pstack](https://github.com/backnotprop/pstack) | `npx skills add backnotprop/pstack -g` |
| mattpocock/skills | 37 | [mattpocock/skills](https://github.com/mattpocock/skills) | `npx skills add mattpocock/skills -g` |
| cloudflare/skills | 22 | [cloudflare/skills](https://github.com/cloudflare/skills) | `npx skills add cloudflare/skills -g` |
| superset-sh/superset | 11 | [superset-sh/superset](https://github.com/superset-sh/superset) | Managed by Superset app |
| Egonex-AI/Understand-Anything | 9 | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | `npx skills add Egonex-AI/Understand-Anything -g` |
| higgsfield-ai/skills | 9 | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) | `npx skills add higgsfield-ai/skills -g` |
| t3dotgg/tstack | 9 | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) | `npx skills add t3dotgg/tstack -g` |
| claudekit (local) | 6 | claudekit (local) | Manual / local copy |
| Orca Desktop (app-managed) | 4 | Orca Desktop (app-managed) | Managed by Orca app |
| ui.chaicode.com | 2 | [ui.chaicode.com](https://ui.chaicode.com/.well-known/skills/chaiui/SKILL.md) | `npx skills add ui.chaicode.com -g` |
| archify.si | 1 | [archify.si](https://github.com/tt-a1i/archify) | `npx skills add archify.si -g` |
| bradautomates/claude-video | 1 | [bradautomates/claude-video](https://github.com/bradautomates/claude-video) | `npx skills add bradautomates/claude-video -g` |
| DietrichGebert/ponytail | 1 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `npx skills add DietrichGebert/ponytail -g` |
| Graphify-Labs/graphify | 1 | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | `npx skills add Graphify-Labs/graphify -g` |
| JuliusBrussee/caveman | 1 | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `npx skills add JuliusBrussee/caveman -g` |
| Leonxlnx/taste-skill | 1 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `npx skills add Leonxlnx/taste-skill -g` |
| tldraw/tldraw-offline | 1 | [tldraw/tldraw-offline](https://github.com/tldraw/tldraw-offline) | Managed by tldraw Desktop |
| tw93/Mole | 1 | [tw93/Mole](https://github.com/tw93/Mole) | `npx skills add tw93/Mole -g` |
| ui-ux-pro-max (local) | 1 | ui-ux-pro-max (local) | Manual / local copy |
| vercel-labs/skills | 1 | [vercel-labs/skills](https://github.com/vercel-labs/skills) | `npx skills add vercel-labs/skills -g` |
| zrx-skills (template) | 1 | zrx-skills (template) | Repo template |

## Complete Skill Inventory

Notes on columns:
- **Created / Added**: `installedAt` from `~/.agents/.skill-lock.json` (when earlier) or macOS filesystem creation date (`birthtime`).
- **Last Modified**: Latest of `updatedAt` from `.skill-lock.json` or the newest file `mtime` inside the local skill folder.
- **Version**: Explicit version from `VERSION` / `skill-release.json` / `package.json` / `plugin.json` / `SKILL.md` frontmatter when present; otherwise the short `skillFolderHash` (git tree SHA) or `sha256` digest from `.skill-lock.json`.
- **Real Source**: Upstream GitHub repository or URL recorded in `.skill-lock.json` or local skill metadata.

| # | Skill | Version | Created / Added | Last Modified | Source | Real Source (GitHub / Upstream) |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | [agents-sdk](./skills/agents-sdk/) | `c17a787` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/agents-sdk/SKILL.md`) |
| 2 | [alpha](./skills/alpha/) | gstack `1.98.0.0` | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`test/fixtures/context-bill/tree-a/alpha/SKILL.md`) |
| 3 | [archify](./skills/archify/) | 3.2.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`well-known`) | [tt-a1i/archify](https://github.com/tt-a1i/archify) (installed via `https://archify.si/.well-known/agent-skills/...`) |
| 4 | [architect](./skills/architect/) | `edc17d8` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/architect/SKILL.md`) |
| 5 | [arena](./skills/arena/) | `04b9375` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/arena/SKILL.md`) |
| 6 | [ask-matt](./skills/ask-matt/) | `d6a0d9b` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/ask-matt/SKILL.md`) |
| 7 | [automate-me](./skills/automate-me/) | `b846c9a` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/automate-me/SKILL.md`) |
| 8 | [autoplan](./skills/autoplan/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`autoplan/SKILL.md`) |
| 9 | [babysit-pr](./skills/babysit-pr/) | `7b4e3e4` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/babysit-pr/SKILL.md`) |
| 10 | [banner-design](./skills/banner-design/) | 1.0.0 | 2026-11-09 | 2026-11-09 | claudekit (local) | Author `claudekit` in `SKILL.md` (no upstream URL in local files) |
| 11 | [basin](./skills/basin/) | `b1c0c08` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/basin/SKILL.md`) |
| 12 | [benchmark](./skills/benchmark/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`benchmark/SKILL.md`) |
| 13 | [benchmark-checklist](./skills/benchmark-checklist/) | `7c40248` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/benchmark-checklist/SKILL.md`) |
| 14 | [benchmark-models](./skills/benchmark-models/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`benchmark-models/SKILL.md`) |
| 15 | [beta](./skills/beta/) | gstack `1.98.0.0` | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`test/fixtures/context-bill/tree-a/beta/SKILL.md`) |
| 16 | [blast-radius](./skills/blast-radius/) | `9437b18` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/blast-radius/SKILL.md`) |
| 17 | [brand](./skills/brand/) | 1.0.0 | 2026-11-09 | 2026-11-09 | claudekit (local) | Author `claudekit` in `SKILL.md` (no upstream URL in local files) |
| 18 | [bro](./skills/bro/) | `53c3b2c` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/bro/SKILL.md`) |
| 19 | [browse](./skills/browse/) | 2.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`browse/SKILL.md`) |
| 20 | [canary](./skills/canary/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`canary/SKILL.md`) |
| 21 | [captain](./skills/captain/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`captain/SKILL.md`) |
| 22 | [careful](./skills/careful/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`careful/SKILL.md`) |
| 23 | [caveman](./skills/caveman/) | `b314dd9` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) (`skills/caveman/SKILL.md`) |
| 24 | [cf-cli](./skills/cf-cli/) | `8fc5481` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cf-cli/SKILL.md`) |
| 25 | [chaiui](./skills/chaiui/) | `8d150c6` (sha256) | 2026-10-11 | 2026-10-11 | `skills` CLI (`well-known`) | [ui.chaicode.com](https://ui.chaicode.com/.well-known/skills/chaiui/SKILL.md) |
| 26 | [chaiui-review](./skills/chaiui-review/) | `e9ccb5a` (sha256) | 2026-10-11 | 2026-10-11 | `skills` CLI (`well-known`) | [ui.chaicode.com](https://ui.chaicode.com/.well-known/skills/chaiui-review/SKILL.md) |
| 27 | [chief-of-staff](./skills/chief-of-staff/) | `58e0a41` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/chief-of-staff/SKILL.md`) |
| 28 | [claude-handoff](./skills/claude-handoff/) | `57d198a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/claude-handoff/SKILL.md`) |
| 29 | [cloudflare](./skills/cloudflare/) | `600913a` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare/SKILL.md`) |
| 30 | [cloudflare-app-bootstrap](./skills/cloudflare-app-bootstrap/) | `d4aa8e9` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare-app-bootstrap/SKILL.md`) |
| 31 | [cloudflare-email-service](./skills/cloudflare-email-service/) | `1ac66e9` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare-email-service/SKILL.md`) |
| 32 | [cloudflare-one](./skills/cloudflare-one/) | `55ec81e` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare-one/SKILL.md`) |
| 33 | [cloudflare-one-migrations](./skills/cloudflare-one-migrations/) | `c273db6` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare-one-migrations/SKILL.md`) |
| 34 | [code-review](./skills/code-review/) | `a8ef561` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/code-review/SKILL.md`) |
| 35 | [codebase-design](./skills/codebase-design/) | `4cbe1c1` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/codebase-design/SKILL.md`) |
| 36 | [codex](./skills/codex/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`codex/SKILL.md`) |
| 37 | [computer-use](./skills/computer-use/) | symlink -> `orca-computer-use` | 2026-11-14 | 2026-11-14 | orca-app | Orca Desktop bundled skill (no upstream URL in local files) (symlink to `orca-computer-use`) |
| 38 | [context-restore](./skills/context-restore/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`context-restore/SKILL.md`) |
| 39 | [context-save](./skills/context-save/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`context-save/SKILL.md`) |
| 40 | [correct](./skills/correct/) | `5ebee6f` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/correct/SKILL.md`) |
| 41 | [council](./skills/council/) | `797e365` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/council/SKILL.md`) |
| 42 | [create-formal-verification-skill](./skills/create-formal-verification-skill/) | `d0dde8b` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/create-formal-verification-skill/SKILL.md`) |
| 43 | [create-verification-skill](./skills/create-verification-skill/) | `97a20d3` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/create-verification-skill/SKILL.md`) |
| 44 | [cso](./skills/cso/) | 3.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`cso/SKILL.md`) |
| 45 | [design](./skills/design/) | 2.1.0 | 2026-11-09 | 2026-11-09 | claudekit (local) | Author `claudekit` in `SKILL.md` (no upstream URL in local files) |
| 46 | [design-consultation](./skills/design-consultation/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-consultation/SKILL.md`) |
| 47 | [design-html](./skills/design-html/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-html/SKILL.md`) |
| 48 | [design-motion](./skills/design-motion/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-motion/SKILL.md`) |
| 49 | [design-review](./skills/design-review/) | 2.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-review/SKILL.md`) |
| 50 | [design-shotgun](./skills/design-shotgun/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-shotgun/SKILL.md`) |
| 51 | [design-system](./skills/design-system/) | 1.0.0 | 2026-11-09 | 2026-11-09 | claudekit (local) | Author `claudekit` in `SKILL.md` (no upstream URL in local files) |
| 52 | [design-taste-frontend](./skills/design-taste-frontend/) | `90f92ba` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (`skills/taste-skill/SKILL.md`) |
| 53 | [deslop-shared-libs](./skills/deslop-shared-libs/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`deslop-shared-libs/SKILL.md`) |
| 54 | [devex-review](./skills/devex-review/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`devex-review/SKILL.md`) |
| 55 | [diagnosing-bugs](./skills/diagnosing-bugs/) | `5fdd6cc` (tree sha) | 2026-10-06 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/diagnosing-bugs/SKILL.md`) |
| 56 | [diagram](./skills/diagram/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`diagram/SKILL.md`) |
| 57 | [document-generate](./skills/document-generate/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`document-generate/SKILL.md`) |
| 58 | [document-release](./skills/document-release/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`document-release/SKILL.md`) |
| 59 | [domain-modeling](./skills/domain-modeling/) | `ea30ee4` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/domain-modeling/SKILL.md`) |
| 60 | [durable-objects](./skills/durable-objects/) | `d6a4d7c` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/durable-objects/SKILL.md`) |
| 61 | [eval-plan](./skills/eval-plan/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`eval-plan/SKILL.md`) |
| 62 | [figure-it-out](./skills/figure-it-out/) | `7ba3256` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/figure-it-out/SKILL.md`) |
| 63 | [file-pr](./skills/file-pr/) | `04b5dff` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/file-pr/SKILL.md`) |
| 64 | [find-skills](./skills/find-skills/) | `76a98a2` (tree sha) | 2026-10-11 | 2026-11-17 | `skills` CLI (`github`) | [vercel-labs/skills](https://github.com/vercel-labs/skills) (`skills/find-skills/SKILL.md`) |
| 65 | [frameworks-on-cloudflare](./skills/frameworks-on-cloudflare/) | `1da6d86` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/frameworks-on-cloudflare/SKILL.md`) |
| 66 | [freeze](./skills/freeze/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`freeze/SKILL.md`) |
| 67 | [full-send](./skills/full-send/) | `de21961` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/full-send/SKILL.md`) |
| 68 | [full-stop](./skills/full-stop/) | `16f14db` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/full-stop/SKILL.md`) |
| 69 | [gateway-workers](./skills/gateway-workers/) | `6681de8` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/gateway-workers/SKILL.md`) |
| 70 | [git-guardrails-claude-code](./skills/git-guardrails-claude-code/) | `ceed97a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/misc/git-guardrails-claude-code/SKILL.md`) |
| 71 | [graphify](./skills/graphify/) | `d201950` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) (`graphify/SKILL.md`) |
| 72 | [grill-me](./skills/grill-me/) | `3df14e2` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/grill-me/SKILL.md`) |
| 73 | [grill-with-docs](./skills/grill-with-docs/) | `eedaf25` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/grill-with-docs/SKILL.md`) |
| 74 | [grilling](./skills/grilling/) | `f551b6e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/grilling/SKILL.md`) |
| 75 | [gstack](./skills/gstack/) | 1.98.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`SKILL.md`) |
| 76 | [gstack-openclaw-ceo-review](./skills/gstack-openclaw-ceo-review/) | gstack `1.98.0.0` | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`openclaw/skills/gstack-openclaw-ceo-review/SKILL.md`) |
| 77 | [gstack-openclaw-office-hours](./skills/gstack-openclaw-office-hours/) | gstack `1.98.0.0` | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`openclaw/skills/gstack-openclaw-office-hours/SKILL.md`) |
| 78 | [gstack-openclaw-retro](./skills/gstack-openclaw-retro/) | gstack `1.98.0.0` | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`openclaw/skills/gstack-openclaw-retro/SKILL.md`) |
| 79 | [gstack-plan](./skills/gstack-plan/) | gstack `1.98.0.0` | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`qm/sandbox/skills/gstack-plan/SKILL.md`) |
| 80 | [gstack-review](./skills/gstack-review/) | gstack `1.98.0.0` | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`qm/sandbox/skills/gstack-review/SKILL.md`) |
| 81 | [gstack-upgrade](./skills/gstack-upgrade/) | 1.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`gstack-upgrade/SKILL.md`) |
| 82 | [guard](./skills/guard/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`guard/SKILL.md`) |
| 83 | [hackernews-frontpage](./skills/hackernews-frontpage/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`browser-skills/hackernews-frontpage/SKILL.md`) |
| 84 | [handoff](./skills/handoff/) | `ce24892` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/handoff/SKILL.md`) |
| 85 | [health](./skills/health/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`health/SKILL.md`) |
| 86 | [higgsfield-brandkit](./skills/higgsfield-brandkit/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-brandkit/SKILL.md`) |
| 87 | [higgsfield-faceless-video](./skills/higgsfield-faceless-video/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-faceless-video/SKILL.md`) |
| 88 | [higgsfield-generate](./skills/higgsfield-generate/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-generate/SKILL.md`) |
| 89 | [higgsfield-marketplace-cards](./skills/higgsfield-marketplace-cards/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-marketplace-cards/SKILL.md`) |
| 90 | [higgsfield-product-photoshoot](./skills/higgsfield-product-photoshoot/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-product-photoshoot/SKILL.md`) |
| 91 | [higgsfield-soul-id](./skills/higgsfield-soul-id/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-soul-id/SKILL.md`) |
| 92 | [higgsfield-video-explainer](./skills/higgsfield-video-explainer/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-video-explainer/SKILL.md`) |
| 93 | [higgsfield-websites](./skills/higgsfield-websites/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-websites/SKILL.md`) |
| 94 | [higgsfield-youtube-thumbnail](./skills/higgsfield-youtube-thumbnail/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-youtube-thumbnail/SKILL.md`) |
| 95 | [how](./skills/how/) | `30710d3` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/how/SKILL.md`) |
| 96 | [implement](./skills/implement/) | `4804b46` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/implement/SKILL.md`) |
| 97 | [implement-spec](./skills/implement-spec/) | `407c196` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/implement-spec/SKILL.md`) |
| 98 | [improve-codebase-architecture](./skills/improve-codebase-architecture/) | `587147d` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/improve-codebase-architecture/SKILL.md`) |
| 99 | [in-your-own-words](./skills/in-your-own-words/) | `e5ff930` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/in-your-own-words/SKILL.md`) |
| 100 | [interrogate](./skills/interrogate/) | `69b78f6` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/interrogate/SKILL.md`) |
| 101 | [ios-clean](./skills/ios-clean/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-clean/SKILL.md`) |
| 102 | [ios-design-review](./skills/ios-design-review/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-design-review/SKILL.md`) |
| 103 | [ios-fix](./skills/ios-fix/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-fix/SKILL.md`) |
| 104 | [ios-qa](./skills/ios-qa/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-qa/SKILL.md`) |
| 105 | [ios-sync](./skills/ios-sync/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-sync/SKILL.md`) |
| 106 | [k2](./skills/k2/) | `acfdec4` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/k2/SKILL.md`) |
| 107 | [ketchup](./skills/ketchup/) | `a9107df` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/ketchup/SKILL.md`) |
| 108 | [ketchup-video](./skills/ketchup-video/) | `88d708f` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/ketchup-video/SKILL.md`) |
| 109 | [land-and-deploy](./skills/land-and-deploy/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`land-and-deploy/SKILL.md`) |
| 110 | [landing-report](./skills/landing-report/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`landing-report/SKILL.md`) |
| 111 | [learn](./skills/learn/) | 1.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`learn/SKILL.md`) |
| 112 | [leaving-pr-comments](./skills/leaving-pr-comments/) | `3905d75` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/leaving-pr-comments/SKILL.md`) |
| 113 | [loop-me](./skills/loop-me/) | `a0dfdc3` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/loop-me/SKILL.md`) |
| 114 | [maintain-formal-verification-skill](./skills/maintain-formal-verification-skill/) | `0b843c9` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/maintain-formal-verification-skill/SKILL.md`) |
| 115 | [maintain-verification-skill](./skills/maintain-verification-skill/) | `35325a9` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/maintain-verification-skill/SKILL.md`) |
| 116 | [make-bot-ui](./skills/make-bot-ui/) | `1645159` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/make-bot-ui/SKILL.md`) |
| 117 | [make-pdf](./skills/make-pdf/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`make-pdf/SKILL.md`) |
| 118 | [migrate-to-shoehorn](./skills/migrate-to-shoehorn/) | `0aea91a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/misc/migrate-to-shoehorn/SKILL.md`) |
| 119 | [modernize](./skills/modernize/) | `149f54a` (tree sha) | 2026-11-09 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/modernize/SKILL.md`) |
| 120 | [mole](./skills/mole/) | `1d5af4e` (tree sha) | 2026-11-22 | 2026-11-22 | `skills` CLI (`github`) | [tw93/Mole](https://github.com/tw93/Mole) (`skills/mole/SKILL.md`) |
| 121 | [nextjs-on-cloudflare](./skills/nextjs-on-cloudflare/) | `0b86949` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/nextjs-on-cloudflare/SKILL.md`) |
| 122 | [no-comments](./skills/no-comments/) | `1e03669` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/no-comments/SKILL.md`) |
| 123 | [office-hours](./skills/office-hours/) | 2.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`office-hours/SKILL.md`) |
| 124 | [open-gstack-browser](./skills/open-gstack-browser/) | 0.2.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`open-gstack-browser/SKILL.md`) |
| 125 | [orca-cli](./skills/orca-cli/) | — | 2026-11-29 | 2026-11-29 | orca-app | Orca Desktop bundled skill (no upstream URL in local files) |
| 126 | [orca-computer-use](./skills/orca-computer-use/) | — | 2026-11-29 | 2026-11-29 | orca-app | Orca Desktop bundled skill (no upstream URL in local files) |
| 127 | [orchestration](./skills/orchestration/) | — | 2026-11-29 | 2026-11-29 | orca-app | Orca Desktop bundled skill (no upstream URL in local files) |
| 128 | [pair-agent](./skills/pair-agent/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`pair-agent/SKILL.md`) |
| 129 | [plan-ceo-review](./skills/plan-ceo-review/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-ceo-review/SKILL.md`) |
| 130 | [plan-design-review](./skills/plan-design-review/) | 2.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-design-review/SKILL.md`) |
| 131 | [plan-devex-review](./skills/plan-devex-review/) | 2.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-devex-review/SKILL.md`) |
| 132 | [plan-eng-review](./skills/plan-eng-review/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-eng-review/SKILL.md`) |
| 133 | [plan-tune](./skills/plan-tune/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-tune/SKILL.md`) |
| 134 | [ponytail](./skills/ponytail/) | `e8d3fa7` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (`skills/ponytail/SKILL.md`) |
| 135 | [poteto-help](./skills/poteto-help/) | `112c8f8` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/poteto-help/SKILL.md`) |
| 136 | [poteto-mode](./skills/poteto-mode/) | `da8b3b6` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/poteto-mode/SKILL.md`) |
| 137 | [pr](./skills/pr/) | `00b896d` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/pr/SKILL.md`) |
| 138 | [principle-attack-the-premise](./skills/principle-attack-the-premise/) | `0b0de55` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-attack-the-premise/SKILL.md`) |
| 139 | [principle-boundary-discipline](./skills/principle-boundary-discipline/) | `743b098` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-boundary-discipline/SKILL.md`) |
| 140 | [principle-build-the-lever](./skills/principle-build-the-lever/) | `dd1ee18` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-build-the-lever/SKILL.md`) |
| 141 | [principle-encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/) | `1e42cd4` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-encode-lessons-in-structure/SKILL.md`) |
| 142 | [principle-exhaust-the-design-space](./skills/principle-exhaust-the-design-space/) | `3d93455` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-exhaust-the-design-space/SKILL.md`) |
| 143 | [principle-experience-first](./skills/principle-experience-first/) | `2dbcf0d` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-experience-first/SKILL.md`) |
| 144 | [principle-explain-the-number](./skills/principle-explain-the-number/) | `2f46816` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-explain-the-number/SKILL.md`) |
| 145 | [principle-fix-root-causes](./skills/principle-fix-root-causes/) | `f1075ee` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-fix-root-causes/SKILL.md`) |
| 146 | [principle-foundational-thinking](./skills/principle-foundational-thinking/) | `5880f65` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-foundational-thinking/SKILL.md`) |
| 147 | [principle-guard-the-context-window](./skills/principle-guard-the-context-window/) | `bf09c18` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-guard-the-context-window/SKILL.md`) |
| 148 | [principle-laziness-protocol](./skills/principle-laziness-protocol/) | `cb8aa81` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-laziness-protocol/SKILL.md`) |
| 149 | [principle-make-operations-idempotent](./skills/principle-make-operations-idempotent/) | `5111ac1` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-make-operations-idempotent/SKILL.md`) |
| 150 | [principle-migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/) | `cf45195` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md`) |
| 151 | [principle-minimize-reader-load](./skills/principle-minimize-reader-load/) | `f64929f` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-minimize-reader-load/SKILL.md`) |
| 152 | [principle-model-the-domain](./skills/principle-model-the-domain/) | `6ea2f64` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-model-the-domain/SKILL.md`) |
| 153 | [principle-never-block-on-the-human](./skills/principle-never-block-on-the-human/) | `d257804` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-never-block-on-the-human/SKILL.md`) |
| 154 | [principle-outcome-oriented-execution](./skills/principle-outcome-oriented-execution/) | `8d87411` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-outcome-oriented-execution/SKILL.md`) |
| 155 | [principle-prove-it-works](./skills/principle-prove-it-works/) | `41e2142` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-prove-it-works/SKILL.md`) |
| 156 | [principle-redesign-from-first-principles](./skills/principle-redesign-from-first-principles/) | `2082207` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-redesign-from-first-principles/SKILL.md`) |
| 157 | [principle-separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/) | `89505c3` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-separate-before-serializing-shared-state/SKILL.md`) |
| 158 | [principle-sequence-verifiable-units](./skills/principle-sequence-verifiable-units/) | `c1b345d` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-sequence-verifiable-units/SKILL.md`) |
| 159 | [principle-subtract-before-you-add](./skills/principle-subtract-before-you-add/) | `760f5b1` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-subtract-before-you-add/SKILL.md`) |
| 160 | [principle-test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/) | `7fa3d5d` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-test-behavior-not-implementation/SKILL.md`) |
| 161 | [principle-type-system-discipline](./skills/principle-type-system-discipline/) | `32850aa` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-type-system-discipline/SKILL.md`) |
| 162 | [prototype](./skills/prototype/) | `e41d92e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/prototype/SKILL.md`) |
| 163 | [qa](./skills/qa/) | 2.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`qa/SKILL.md`) |
| 164 | [qa-only](./skills/qa-only/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`qa-only/SKILL.md`) |
| 165 | [recall](./skills/recall/) | `20f183e` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/recall/SKILL.md`) |
| 166 | [reflect](./skills/reflect/) | `849de06` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/reflect/SKILL.md`) |
| 167 | [research](./skills/research/) | `2f8f36a` (tree sha) | 2026-11-09 | 2026-11-12 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/research/SKILL.md`) |
| 168 | [retro](./skills/retro/) | 2.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`retro/SKILL.md`) |
| 169 | [review](./skills/review/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`review/SKILL.md`) |
| 170 | [runaway-stopper](./skills/runaway-stopper/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`runaway-stopper/SKILL.md`) |
| 171 | [sandbox-migrate-to-next](./skills/sandbox-migrate-to-next/) | `8e7817b` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/sandbox-migrate-to-next/SKILL.md`) |
| 172 | [sandbox-next](./skills/sandbox-next/) | `9ec0d4a` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/sandbox-next/SKILL.md`) |
| 173 | [sandbox-stable](./skills/sandbox-stable/) | `e29af78` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/sandbox-stable/SKILL.md`) |
| 174 | [scaffold-exercises](./skills/scaffold-exercises/) | `44a0ee3` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/misc/scaffold-exercises/SKILL.md`) |
| 175 | [scrape](./skills/scrape/) | 2.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`scrape/SKILL.md`) |
| 176 | [setup-browser-cookies](./skills/setup-browser-cookies/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`setup-browser-cookies/SKILL.md`) |
| 177 | [setup-deploy](./skills/setup-deploy/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`setup-deploy/SKILL.md`) |
| 178 | [setup-gbrain](./skills/setup-gbrain/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`setup-gbrain/SKILL.md`) |
| 179 | [setup-matt-pocock-skills](./skills/setup-matt-pocock-skills/) | `b644b68` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/setup-matt-pocock-skills/SKILL.md`) |
| 180 | [setup-pre-commit](./skills/setup-pre-commit/) | `5b63f9f` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/misc/setup-pre-commit/SKILL.md`) |
| 181 | [setup-pstack](./skills/setup-pstack/) | `aa94de5` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/setup-pstack/SKILL.md`) |
| 182 | [setup-ts-deep-modules](./skills/setup-ts-deep-modules/) | `b32508a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/setup-ts-deep-modules/SKILL.md`) |
| 183 | [sharpen](./skills/sharpen/) | `726fcb2` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/sharpen/SKILL.md`) |
| 184 | [ship](./skills/ship/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ship/SKILL.md`) |
| 185 | [show-me-your-work](./skills/show-me-your-work/) | `638a510` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/show-me-your-work/SKILL.md`) |
| 186 | [skillify](./skills/skillify/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`skillify/SKILL.md`) |
| 187 | [slides](./skills/slides/) | 1.0.0 | 2026-11-09 | 2026-11-09 | claudekit (local) | Author `claudekit` in `SKILL.md` (no upstream URL in local files) |
| 188 | [sol-loop](./skills/sol-loop/) | `9d2b1c1` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/sol-loop/SKILL.md`) |
| 189 | [spec](./skills/spec/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`spec/SKILL.md`) |
| 190 | [statechart](./skills/statechart/) | `b637379` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/statechart/SKILL.md`) |
| 191 | [superset-10x](./skills/superset-10x/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 192 | [superset-automate](./skills/superset-automate/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 193 | [superset-browser](./skills/superset-browser/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 194 | [superset-computer](./skills/superset-computer/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 195 | [superset-contribute](./skills/superset-contribute/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 196 | [superset-doctor](./skills/superset-doctor/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 197 | [superset-feedback](./skills/superset-feedback/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 198 | [superset-orchestrate](./skills/superset-orchestrate/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 199 | [superset-page](./skills/superset-page/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 200 | [superset-setup](./skills/superset-setup/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 201 | [superset-standup](./skills/superset-standup/) | 0.3.0 (superset) | 2026-09-06 | 2026-09-06 | superset-app | [superset-sh/superset](https://github.com/superset-sh/superset) (`~/.claude/skills/superset`) |
| 202 | [swarm](./skills/swarm/) | `f5148d8` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/swarm/SKILL.md`) |
| 203 | [sync-gbrain](./skills/sync-gbrain/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`sync-gbrain/SKILL.md`) |
| 204 | [takeover](./skills/takeover/) | `54cfa8d` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/takeover/SKILL.md`) |
| 205 | [tdd](./skills/tdd/) | `667dbdd` (tree sha) | 2026-10-25 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/tdd/SKILL.md`) |
| 206 | [teach](./skills/teach/) | `3fd617b` (tree sha) | 2026-10-25 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/teach/SKILL.md`) |
| 207 | [technical-writing](./skills/technical-writing/) | `f35560f` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/technical-writing/SKILL.md`) |
| 208 | [template](./skills/template/) | 1.0.0 | 2026-10-25 | 2026-10-25 | repo-template | Local starter template (`skills/template/`) |
| 209 | [test-audit](./skills/test-audit/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`test-audit/SKILL.md`) |
| 210 | [tldraw-offline](./skills/tldraw-offline/) | — | 2026-09-07 | 2026-09-07 | tldraw-desktop | [tldraw/tldraw-offline](https://github.com/tldraw/tldraw-offline) (`installed-by:tldraw-desktop-agent-skills`) |
| 211 | [to-questionnaire](./skills/to-questionnaire/) | `46dfbee` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/to-questionnaire/SKILL.md`) |
| 212 | [to-spec](./skills/to-spec/) | `136b965` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/to-spec/SKILL.md`) |
| 213 | [to-tickets](./skills/to-tickets/) | `2dee20a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/to-tickets/SKILL.md`) |
| 214 | [triage](./skills/triage/) | `4cb951d` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/triage/SKILL.md`) |
| 215 | [turnstile-spin](./skills/turnstile-spin/) | `9f55650` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/turnstile-spin/SKILL.md`) |
| 216 | [typescript-best-practices](./skills/typescript-best-practices/) | `1ccca3c` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/typescript-best-practices/SKILL.md`) |
| 217 | [ubicloud](./skills/ubicloud/) | 1.0.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ubicloud/SKILL.md`) |
| 218 | [ui-styling](./skills/ui-styling/) | 1.0.0 | 2026-11-09 | 2026-11-09 | claudekit (local) | Author `claudekit` in `SKILL.md` (no upstream URL in local files) |
| 219 | [ui-ux-pro-max](./skills/ui-ux-pro-max/) | — | 2026-11-09 | 2026-11-09 | local / manual | No upstream repo URL in local files |
| 220 | [understand](./skills/understand/) | `e6ed082` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand/SKILL.md`) |
| 221 | [understand-chat](./skills/understand-chat/) | `bae3c46` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-chat/SKILL.md`) |
| 222 | [understand-dashboard](./skills/understand-dashboard/) | `821cae0` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-dashboard/SKILL.md`) |
| 223 | [understand-diff](./skills/understand-diff/) | `61b9529` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-diff/SKILL.md`) |
| 224 | [understand-domain](./skills/understand-domain/) | `c3dd3ff` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-domain/SKILL.md`) |
| 225 | [understand-explain](./skills/understand-explain/) | `39341fa` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-explain/SKILL.md`) |
| 226 | [understand-figma](./skills/understand-figma/) | `72ae2d6` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-figma/SKILL.md`) |
| 227 | [understand-knowledge](./skills/understand-knowledge/) | `1b837bd` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-knowledge/SKILL.md`) |
| 228 | [understand-onboard](./skills/understand-onboard/) | `fc03d9e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-onboard/SKILL.md`) |
| 229 | [unfreeze](./skills/unfreeze/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`unfreeze/SKILL.md`) |
| 230 | [unslop](./skills/unslop/) | `4e572dd` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/unslop/SKILL.md`) |
| 231 | [verify](./skills/verify/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`verify/SKILL.md`) |
| 232 | [wait-what](./skills/wait-what/) | `c8b050e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/wait-what/SKILL.md`) |
| 233 | [watch](./skills/watch/) | 0.3.2 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [bradautomates/claude-video](https://github.com/bradautomates/claude-video) (`skills/watch/SKILL.md`) |
| 234 | [wayfinder](./skills/wayfinder/) | `25da74e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/wayfinder/SKILL.md`) |
| 235 | [web-perf](./skills/web-perf/) | `f50f5e7` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/web-perf/SKILL.md`) |
| 236 | [why](./skills/why/) | `01f035d` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/why/SKILL.md`) |
| 237 | [wizard](./skills/wizard/) | `e396d3b` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/wizard/SKILL.md`) |
| 238 | [workers-best-practices](./skills/workers-best-practices/) | `82b367b` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/workers-best-practices/SKILL.md`) |
| 239 | [workers-development](./skills/workers-development/) | `67f8d95` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/workers-development/SKILL.md`) |
| 240 | [workers-profiling](./skills/workers-profiling/) | `346f960` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/workers-profiling/SKILL.md`) |
| 241 | [wrangler](./skills/wrangler/) | `a008bb5` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/wrangler/SKILL.md`) |
| 242 | [write-skill](./skills/write-skill/) | 0.1.0 (gstack `1.98.0.0`) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`write-skill/SKILL.md`) |
| 243 | [writing-beats](./skills/writing-beats/) | `3a28fb0` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/writing-beats/SKILL.md`) |
| 244 | [writing-for-agents](./skills/writing-for-agents/) | `ad29258` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/writing-for-agents/SKILL.md`) |
| 245 | [writing-fragments](./skills/writing-fragments/) | `98e500e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/writing-fragments/SKILL.md`) |
| 246 | [writing-shape](./skills/writing-shape/) | `ac92229` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/writing-shape/SKILL.md`) |

## Adding or Updating Skills

1. Install or update upstream skills globally via `npx skills add <owner/repo> -g` or `npx skills update -g`.
2. Re-sync `~/.agents/skills/` and `~/.agents/.skill-lock.json` into this repository and regenerate the inventory table in `README.md`.
3. For custom skills, create `skills/<skill-name>/SKILL.md` starting from [`skills/template/SKILL.md`](./skills/template/SKILL.md).
