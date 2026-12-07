# zrx-skills

Central snapshot repository for Rajan's global AI agent skills (`~/.agents/skills/` + tool-specific global skills), version/source tracking, and custom agent workflows.

> **Last Snapshot Sync:** `2026-12-07 14:59 IST` — **358 entries** under `skills/`.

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
| coreyhaines31/marketingskills | 51 | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | `npx skills add coreyhaines31/marketingskills -g` |
| mattpocock/skills | 37 | [mattpocock/skills](https://github.com/mattpocock/skills) | `npx skills add mattpocock/skills -g` |
| AgriciDaniel/claude-seo | 29 | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | `npx skills add AgriciDaniel/claude-seo -g` |
| cloudflare/skills | 22 | [cloudflare/skills](https://github.com/cloudflare/skills) | `npx skills add cloudflare/skills -g` |
| local / manual | 21 | local / manual | Manual / local copy |
| samuelgursky/davinci-resolve-mcp | 13 | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) | `npx skills add samuelgursky/davinci-resolve-mcp -g` |
| Egonex-AI/Understand-Anything | 9 | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | `npx skills add Egonex-AI/Understand-Anything -g` |
| higgsfield-ai/skills | 9 | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) | `npx skills add higgsfield-ai/skills -g` |
| t3dotgg/tstack | 9 | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) | `npx skills add t3dotgg/tstack -g` |
| remotion-dev/skills | 8 | [remotion-dev/skills](https://github.com/remotion-dev/skills) | `npx skills add remotion-dev/skills -g` |
| Remocn/remocn | 5 | [Remocn/remocn](https://github.com/Remocn/remocn) | `npx skills add Remocn/remocn -g` |
| upstash/context7 | 3 | [upstash/context7](https://github.com/upstash/context7) | `npx skills add upstash/context7 -g` |
| ui.chaicode.com | 2 | [ui.chaicode.com](https://ui.chaicode.com/.well-known/skills/chaiui-review/SKILL.md) | `npx skills add ui.chaicode.com -g` |
| archify.si | 1 | [archify.si](https://archify.si/.well-known/agent-skills/archify.54ba0383833e094f3262e543ffb4e3b8426b611e5c0db024a5662b4cd5320577.zip) | `npx skills add archify.si -g` |
| bradautomates/claude-video | 1 | [bradautomates/claude-video](https://github.com/bradautomates/claude-video) | `npx skills add bradautomates/claude-video -g` |
| DietrichGebert/ponytail | 1 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | `npx skills add DietrichGebert/ponytail -g` |
| Graphify-Labs/graphify | 1 | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | `npx skills add Graphify-Labs/graphify -g` |
| JuliusBrussee/caveman | 1 | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | `npx skills add JuliusBrussee/caveman -g` |
| Leonxlnx/taste-skill | 1 | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | `npx skills add Leonxlnx/taste-skill -g` |
| multica-ai/andrej-karpathy-skills | 1 | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | `npx skills add multica-ai/andrej-karpathy-skills -g` |
| Orca Desktop (app-managed) | 1 | Orca Desktop (app-managed) | Managed by Orca app |
| pbakaus/impeccable | 1 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | `npx skills add pbakaus/impeccable -g` |
| tldraw/tldraw-offline | 1 | [tldraw/tldraw-offline](https://github.com/tldraw/tldraw-offline) | Managed by tldraw Desktop |
| tw93/Mole | 1 | [tw93/Mole](https://github.com/tw93/Mole) | `npx skills add tw93/Mole -g` |
| vercel-labs/skills | 1 | [vercel-labs/skills](https://github.com/vercel-labs/skills) | `npx skills add vercel-labs/skills -g` |
| yamadashy/repomix | 1 | [yamadashy/repomix](https://github.com/yamadashy/repomix) | `npx skills add yamadashy/repomix -g` |
| zrx-skills (template) | 1 | zrx-skills (template) | Repo template |

## Complete Skill Inventory

| # | Skill | Version | Created / Added | Last Modified | Source | Real Source (GitHub / Upstream) |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | [ab-testing](./skills/ab-testing/) | 2.0.7 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/ab-testing/SKILL.md`) |
| 2 | [ad-creative](./skills/ad-creative/) | 2.13.5 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/ad-creative/SKILL.md`) |
| 3 | [add](./skills/add/) | `b793b78` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [Remocn/remocn](https://github.com/Remocn/remocn) (`plugins/remocn/skills/add/SKILL.md`) |
| 4 | [ads](./skills/ads/) | 2.8.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/ads/SKILL.md`) |
| 5 | [agents-sdk](./skills/agents-sdk/) | `c17a787` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/agents-sdk/SKILL.md`) |
| 6 | [ai-seo](./skills/ai-seo/) | 2.13.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/ai-seo/SKILL.md`) |
| 7 | [alpha](./skills/alpha/) | `6cf102e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`test/fixtures/context-bill/tree-a/alpha/SKILL.md`) |
| 8 | [analytics](./skills/analytics/) | 2.3.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/analytics/SKILL.md`) |
| 9 | [archify](./skills/archify/) | 3.2.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`well-known`) | [archify.si](https://archify.si/.well-known/agent-skills/archify.54ba0383833e094f3262e543ffb4e3b8426b611e5c0db024a5662b4cd5320577.zip) (``) |
| 10 | [architect](./skills/architect/) | `edc17d8` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/architect/SKILL.md`) |
| 11 | [arena](./skills/arena/) | `04b9375` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/arena/SKILL.md`) |
| 12 | [ask-matt](./skills/ask-matt/) | `d6a0d9b` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/ask-matt/SKILL.md`) |
| 13 | [aso](./skills/aso/) | 2.1.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/aso/SKILL.md`) |
| 14 | [attribution](./skills/attribution/) | 1.2.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/attribution/SKILL.md`) |
| 15 | [automate-me](./skills/automate-me/) | `b846c9a` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/automate-me/SKILL.md`) |
| 16 | [autoplan](./skills/autoplan/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`autoplan/SKILL.md`) |
| 17 | [babysit-pr](./skills/babysit-pr/) | `7b4e3e4` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/babysit-pr/SKILL.md`) |
| 18 | [banner-design](./skills/banner-design/) | 1.0.0 | 2026-11-09 | 2026-11-09 | local / manual | No upstream repo URL in local files |
| 19 | [basin](./skills/basin/) | `b1c0c08` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/basin/SKILL.md`) |
| 20 | [benchmark](./skills/benchmark/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`benchmark/SKILL.md`) |
| 21 | [benchmark-checklist](./skills/benchmark-checklist/) | `7c40248` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/benchmark-checklist/SKILL.md`) |
| 22 | [benchmark-models](./skills/benchmark-models/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`benchmark-models/SKILL.md`) |
| 23 | [beta](./skills/beta/) | `52f25f3` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`test/fixtures/context-bill/tree-a/beta/SKILL.md`) |
| 24 | [blast-radius](./skills/blast-radius/) | `9437b18` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/blast-radius/SKILL.md`) |
| 25 | [brand](./skills/brand/) | 1.0.0 | 2026-11-09 | 2026-11-09 | local / manual | No upstream repo URL in local files |
| 26 | [bro](./skills/bro/) | `53c3b2c` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/bro/SKILL.md`) |
| 27 | [browse](./skills/browse/) | 2.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`browse/SKILL.md`) |
| 28 | [canary](./skills/canary/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`canary/SKILL.md`) |
| 29 | [captain](./skills/captain/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`captain/SKILL.md`) |
| 30 | [careful](./skills/careful/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`careful/SKILL.md`) |
| 31 | [caveman](./skills/caveman/) | `b314dd9` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) (`skills/caveman/SKILL.md`) |
| 32 | [cf-cli](./skills/cf-cli/) | `8fc5481` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cf-cli/SKILL.md`) |
| 33 | [chaiui](./skills/chaiui/) | `8d150c6` (sha256) | 2026-10-11 | 2026-10-11 | `skills` CLI (`well-known`) | [ui.chaicode.com](https://ui.chaicode.com/.well-known/skills/chaiui/SKILL.md) (``) |
| 34 | [chaiui-review](./skills/chaiui-review/) | `e9ccb5a` (sha256) | 2026-10-11 | 2026-10-11 | `skills` CLI (`well-known`) | [ui.chaicode.com](https://ui.chaicode.com/.well-known/skills/chaiui-review/SKILL.md) (``) |
| 35 | [changelog](./skills/changelog/) | `544ef98` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [Remocn/remocn](https://github.com/Remocn/remocn) (`plugins/remocn/skills/changelog/SKILL.md`) |
| 36 | [chief-of-staff](./skills/chief-of-staff/) | `58e0a41` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/chief-of-staff/SKILL.md`) |
| 37 | [churn-prevention](./skills/churn-prevention/) | 2.0.7 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/churn-prevention/SKILL.md`) |
| 38 | [claude-handoff](./skills/claude-handoff/) | `57d198a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/claude-handoff/SKILL.md`) |
| 39 | [cloudflare](./skills/cloudflare/) | `600913a` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare/SKILL.md`) |
| 40 | [cloudflare-app-bootstrap](./skills/cloudflare-app-bootstrap/) | `d4aa8e9` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare-app-bootstrap/SKILL.md`) |
| 41 | [cloudflare-email-service](./skills/cloudflare-email-service/) | `1ac66e9` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare-email-service/SKILL.md`) |
| 42 | [cloudflare-one](./skills/cloudflare-one/) | `55ec81e` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare-one/SKILL.md`) |
| 43 | [cloudflare-one-migrations](./skills/cloudflare-one-migrations/) | `c273db6` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/cloudflare-one-migrations/SKILL.md`) |
| 44 | [co-marketing](./skills/co-marketing/) | 2.0.7 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/co-marketing/SKILL.md`) |
| 45 | [code-review](./skills/code-review/) | `a8ef561` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/code-review/SKILL.md`) |
| 46 | [codebase-design](./skills/codebase-design/) | `4cbe1c1` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/codebase-design/SKILL.md`) |
| 47 | [codex](./skills/codex/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`codex/SKILL.md`) |
| 48 | [cold-email](./skills/cold-email/) | 2.2.8 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/cold-email/SKILL.md`) |
| 49 | [community-marketing](./skills/community-marketing/) | 2.0.5 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/community-marketing/SKILL.md`) |
| 50 | [competitor-profiling](./skills/competitor-profiling/) | 2.1.9 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/competitor-profiling/SKILL.md`) |
| 51 | [competitors](./skills/competitors/) | 2.3.3 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/competitors/SKILL.md`) |
| 52 | [computer-use](./skills/computer-use/) | symlink -> `orca-computer-use` | 2026-11-14 | 2026-11-29 | orca-app | Orca Desktop bundled skill (symlink to `orca-computer-use`) |
| 53 | [content-strategy](./skills/content-strategy/) | 2.1.8 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/content-strategy/SKILL.md`) |
| 54 | [context-restore](./skills/context-restore/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`context-restore/SKILL.md`) |
| 55 | [context-save](./skills/context-save/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`context-save/SKILL.md`) |
| 56 | [context7-cli](./skills/context7-cli/) | `daa594b` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [upstash/context7](https://github.com/upstash/context7) (`skills/context7-cli/SKILL.md`) |
| 57 | [context7-mcp](./skills/context7-mcp/) | `8ee3d99` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [upstash/context7](https://github.com/upstash/context7) (`skills/context7-mcp/SKILL.md`) |
| 58 | [conversion-tracking](./skills/conversion-tracking/) | 1.0.6 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/conversion-tracking/SKILL.md`) |
| 59 | [copy-editing](./skills/copy-editing/) | 2.2.4 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/copy-editing/SKILL.md`) |
| 60 | [copywriting](./skills/copywriting/) | 2.3.6 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/copywriting/SKILL.md`) |
| 61 | [correct](./skills/correct/) | `5ebee6f` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/correct/SKILL.md`) |
| 62 | [council](./skills/council/) | `797e365` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/council/SKILL.md`) |
| 63 | [create-formal-verification-skill](./skills/create-formal-verification-skill/) | `d0dde8b` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/create-formal-verification-skill/SKILL.md`) |
| 64 | [create-verification-skill](./skills/create-verification-skill/) | `97a20d3` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/create-verification-skill/SKILL.md`) |
| 65 | [cro](./skills/cro/) | 2.0.6 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/cro/SKILL.md`) |
| 66 | [cso](./skills/cso/) | 3.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`cso/SKILL.md`) |
| 67 | [customer-research](./skills/customer-research/) | 2.0.9 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/customer-research/SKILL.md`) |
| 68 | [design](./skills/design/) | 2.1.0 | 2026-11-09 | 2026-11-09 | local / manual | No upstream repo URL in local files |
| 69 | [design-consultation](./skills/design-consultation/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-consultation/SKILL.md`) |
| 70 | [design-html](./skills/design-html/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-html/SKILL.md`) |
| 71 | [design-motion](./skills/design-motion/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-motion/SKILL.md`) |
| 72 | [design-review](./skills/design-review/) | 2.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-review/SKILL.md`) |
| 73 | [design-shotgun](./skills/design-shotgun/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`design-shotgun/SKILL.md`) |
| 74 | [design-system](./skills/design-system/) | 1.0.0 | 2026-11-09 | 2026-11-09 | local / manual | No upstream repo URL in local files |
| 75 | [design-taste-frontend](./skills/design-taste-frontend/) | `90f92ba` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (`skills/taste-skill/SKILL.md`) |
| 76 | [deslop-shared-libs](./skills/deslop-shared-libs/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`deslop-shared-libs/SKILL.md`) |
| 77 | [devex-review](./skills/devex-review/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`devex-review/SKILL.md`) |
| 78 | [diagnosing-bugs](./skills/diagnosing-bugs/) | `5fdd6cc` (tree sha) | 2026-10-06 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/diagnosing-bugs/SKILL.md`) |
| 79 | [diagram](./skills/diagram/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`diagram/SKILL.md`) |
| 80 | [directory-submissions](./skills/directory-submissions/) | 2.2.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/directory-submissions/SKILL.md`) |
| 81 | [document-generate](./skills/document-generate/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`document-generate/SKILL.md`) |
| 82 | [document-release](./skills/document-release/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`document-release/SKILL.md`) |
| 83 | [domain-modeling](./skills/domain-modeling/) | `ea30ee4` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/domain-modeling/SKILL.md`) |
| 84 | [durable-objects](./skills/durable-objects/) | `d6a4d7c` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/durable-objects/SKILL.md`) |
| 85 | [emails](./skills/emails/) | 2.2.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/emails/SKILL.md`) |
| 86 | [eval-plan](./skills/eval-plan/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`eval-plan/SKILL.md`) |
| 87 | [events](./skills/events/) | 1.0.4 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/events/SKILL.md`) |
| 88 | [figure-it-out](./skills/figure-it-out/) | `7ba3256` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/figure-it-out/SKILL.md`) |
| 89 | [file-pr](./skills/file-pr/) | `04b5dff` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/file-pr/SKILL.md`) |
| 90 | [find-docs](./skills/find-docs/) | `146b79f` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [upstash/context7](https://github.com/upstash/context7) (`skills/find-docs/SKILL.md`) |
| 91 | [find-skills](./skills/find-skills/) | `76a98a2` (tree sha) | 2026-10-11 | 2026-11-17 | `skills` CLI (`github`) | [vercel-labs/skills](https://github.com/vercel-labs/skills) (`skills/find-skills/SKILL.md`) |
| 92 | [frameworks-on-cloudflare](./skills/frameworks-on-cloudflare/) | `1da6d86` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/frameworks-on-cloudflare/SKILL.md`) |
| 93 | [free-tools](./skills/free-tools/) | 2.0.6 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/free-tools/SKILL.md`) |
| 94 | [freeze](./skills/freeze/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`freeze/SKILL.md`) |
| 95 | [full-send](./skills/full-send/) | `de21961` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/full-send/SKILL.md`) |
| 96 | [full-stop](./skills/full-stop/) | `16f14db` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/full-stop/SKILL.md`) |
| 97 | [gateway-workers](./skills/gateway-workers/) | `6681de8` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/gateway-workers/SKILL.md`) |
| 98 | [git-guardrails-claude-code](./skills/git-guardrails-claude-code/) | `ceed97a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/misc/git-guardrails-claude-code/SKILL.md`) |
| 99 | [graphify](./skills/graphify/) | `d201950` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) (`graphify/SKILL.md`) |
| 100 | [grill-me](./skills/grill-me/) | `3df14e2` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/grill-me/SKILL.md`) |
| 101 | [grill-with-docs](./skills/grill-with-docs/) | `eedaf25` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/grill-with-docs/SKILL.md`) |
| 102 | [grilling](./skills/grilling/) | `f551b6e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/grilling/SKILL.md`) |
| 103 | [gstack](./skills/gstack/) | 1.98.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`SKILL.md`) |
| 104 | [gstack-openclaw-ceo-review](./skills/gstack-openclaw-ceo-review/) | `b1cb290` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`openclaw/skills/gstack-openclaw-ceo-review/SKILL.md`) |
| 105 | [gstack-openclaw-office-hours](./skills/gstack-openclaw-office-hours/) | `5a0655d` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`openclaw/skills/gstack-openclaw-office-hours/SKILL.md`) |
| 106 | [gstack-openclaw-retro](./skills/gstack-openclaw-retro/) | `7acfc23` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`openclaw/skills/gstack-openclaw-retro/SKILL.md`) |
| 107 | [gstack-plan](./skills/gstack-plan/) | `a261a0e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`qm/sandbox/skills/gstack-plan/SKILL.md`) |
| 108 | [gstack-review](./skills/gstack-review/) | `869a4eb` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`qm/sandbox/skills/gstack-review/SKILL.md`) |
| 109 | [gstack-upgrade](./skills/gstack-upgrade/) | 1.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`gstack-upgrade/SKILL.md`) |
| 110 | [guard](./skills/guard/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`guard/SKILL.md`) |
| 111 | [hackernews-frontpage](./skills/hackernews-frontpage/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`browser-skills/hackernews-frontpage/SKILL.md`) |
| 112 | [handoff](./skills/handoff/) | `ce24892` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/handoff/SKILL.md`) |
| 113 | [health](./skills/health/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`health/SKILL.md`) |
| 114 | [higgsfield-brandkit](./skills/higgsfield-brandkit/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-brandkit/SKILL.md`) |
| 115 | [higgsfield-faceless-video](./skills/higgsfield-faceless-video/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-faceless-video/SKILL.md`) |
| 116 | [higgsfield-generate](./skills/higgsfield-generate/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-generate/SKILL.md`) |
| 117 | [higgsfield-marketplace-cards](./skills/higgsfield-marketplace-cards/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-marketplace-cards/SKILL.md`) |
| 118 | [higgsfield-product-photoshoot](./skills/higgsfield-product-photoshoot/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-product-photoshoot/SKILL.md`) |
| 119 | [higgsfield-soul-id](./skills/higgsfield-soul-id/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-soul-id/SKILL.md`) |
| 120 | [higgsfield-video-explainer](./skills/higgsfield-video-explainer/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-video-explainer/SKILL.md`) |
| 121 | [higgsfield-websites](./skills/higgsfield-websites/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-websites/SKILL.md`) |
| 122 | [higgsfield-youtube-thumbnail](./skills/higgsfield-youtube-thumbnail/) | 0.14.0 | 2026-11-12 | 2026-11-12 | `skills` CLI (`github`) | [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) (`higgsfield-youtube-thumbnail/SKILL.md`) |
| 123 | [house-style](./skills/house-style/) | `a35c5ef` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/house-style/SKILL.md`) |
| 124 | [how](./skills/how/) | `30710d3` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/how/SKILL.md`) |
| 125 | [image](./skills/image/) | 2.0.8 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/image/SKILL.md`) |
| 126 | [impeccable](./skills/impeccable/) | 4.13.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (`.agents/skills/impeccable/SKILL.md`) |
| 127 | [implement](./skills/implement/) | `4804b46` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/implement/SKILL.md`) |
| 128 | [implement-spec](./skills/implement-spec/) | `407c196` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/implement-spec/SKILL.md`) |
| 129 | [improve-codebase-architecture](./skills/improve-codebase-architecture/) | `587147d` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/improve-codebase-architecture/SKILL.md`) |
| 130 | [in-your-own-words](./skills/in-your-own-words/) | `e5ff930` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/in-your-own-words/SKILL.md`) |
| 131 | [influencer-marketing](./skills/influencer-marketing/) | 1.4.4 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/influencer-marketing/SKILL.md`) |
| 132 | [interrogate](./skills/interrogate/) | `69b78f6` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/interrogate/SKILL.md`) |
| 133 | [ios-clean](./skills/ios-clean/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-clean/SKILL.md`) |
| 134 | [ios-design-review](./skills/ios-design-review/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-design-review/SKILL.md`) |
| 135 | [ios-fix](./skills/ios-fix/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-fix/SKILL.md`) |
| 136 | [ios-qa](./skills/ios-qa/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-qa/SKILL.md`) |
| 137 | [ios-sync](./skills/ios-sync/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ios-sync/SKILL.md`) |
| 138 | [k2](./skills/k2/) | `acfdec4` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/k2/SKILL.md`) |
| 139 | [karpathy-guidelines](./skills/karpathy-guidelines/) | `e119339` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (`skills/karpathy-guidelines/SKILL.md`) |
| 140 | [ketchup](./skills/ketchup/) | `a9107df` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/ketchup/SKILL.md`) |
| 141 | [ketchup-video](./skills/ketchup-video/) | `88d708f` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/ketchup-video/SKILL.md`) |
| 142 | [land-and-deploy](./skills/land-and-deploy/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`land-and-deploy/SKILL.md`) |
| 143 | [landing-report](./skills/landing-report/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`landing-report/SKILL.md`) |
| 144 | [launch](./skills/launch/) | 2.3.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/launch/SKILL.md`) |
| 145 | [lead-magnets](./skills/lead-magnets/) | 2.1.5 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/lead-magnets/SKILL.md`) |
| 146 | [learn](./skills/learn/) | 1.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`learn/SKILL.md`) |
| 147 | [leaving-pr-comments](./skills/leaving-pr-comments/) | `3905d75` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/leaving-pr-comments/SKILL.md`) |
| 148 | [link-building](./skills/link-building/) | 1.1.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/link-building/SKILL.md`) |
| 149 | [loop-me](./skills/loop-me/) | `a0dfdc3` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/loop-me/SKILL.md`) |
| 150 | [maintain-formal-verification-skill](./skills/maintain-formal-verification-skill/) | `0b843c9` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/maintain-formal-verification-skill/SKILL.md`) |
| 151 | [maintain-verification-skill](./skills/maintain-verification-skill/) | `35325a9` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/maintain-verification-skill/SKILL.md`) |
| 152 | [make-bot-ui](./skills/make-bot-ui/) | `1645159` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/make-bot-ui/SKILL.md`) |
| 153 | [make-pdf](./skills/make-pdf/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`make-pdf/SKILL.md`) |
| 154 | [marketing-council](./skills/marketing-council/) | 1.0.3 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/marketing-council/SKILL.md`) |
| 155 | [marketing-ideas](./skills/marketing-ideas/) | 2.0.5 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/marketing-ideas/SKILL.md`) |
| 156 | [marketing-loops](./skills/marketing-loops/) | 1.9.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/marketing-loops/SKILL.md`) |
| 157 | [marketing-plan](./skills/marketing-plan/) | 1.2.6 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/marketing-plan/SKILL.md`) |
| 158 | [marketing-psychology](./skills/marketing-psychology/) | 2.0.3 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/marketing-psychology/SKILL.md`) |
| 159 | [migrate-to-shoehorn](./skills/migrate-to-shoehorn/) | `0aea91a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/misc/migrate-to-shoehorn/SKILL.md`) |
| 160 | [modernize](./skills/modernize/) | `149f54a` (tree sha) | 2026-11-09 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/modernize/SKILL.md`) |
| 161 | [mole](./skills/mole/) | `1d5af4e` (tree sha) | 2026-11-22 | 2026-11-22 | `skills` CLI (`github`) | [tw93/Mole](https://github.com/tw93/Mole) (`skills/mole/SKILL.md`) |
| 162 | [nextjs-on-cloudflare](./skills/nextjs-on-cloudflare/) | `0b86949` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/nextjs-on-cloudflare/SKILL.md`) |
| 163 | [no-comments](./skills/no-comments/) | `1e03669` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/no-comments/SKILL.md`) |
| 164 | [offers](./skills/offers/) | 1.0.6 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/offers/SKILL.md`) |
| 165 | [office-hours](./skills/office-hours/) | 2.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`office-hours/SKILL.md`) |
| 166 | [onboarding](./skills/onboarding/) | 2.0.6 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/onboarding/SKILL.md`) |
| 167 | [open-gstack-browser](./skills/open-gstack-browser/) | 0.2.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`open-gstack-browser/SKILL.md`) |
| 168 | [orca-cli](./skills/orca-cli/) | — | 2026-11-29 | 2026-11-29 | local / manual | No upstream repo URL in local files |
| 169 | [orca-computer-use](./skills/orca-computer-use/) | — | 2026-11-29 | 2026-11-29 | local / manual | No upstream repo URL in local files |
| 170 | [orchestration](./skills/orchestration/) | — | 2026-11-29 | 2026-11-29 | local / manual | No upstream repo URL in local files |
| 171 | [pair-agent](./skills/pair-agent/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`pair-agent/SKILL.md`) |
| 172 | [paywalls](./skills/paywalls/) | 2.1.5 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/paywalls/SKILL.md`) |
| 173 | [plan-ceo-review](./skills/plan-ceo-review/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-ceo-review/SKILL.md`) |
| 174 | [plan-design-review](./skills/plan-design-review/) | 2.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-design-review/SKILL.md`) |
| 175 | [plan-devex-review](./skills/plan-devex-review/) | 2.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-devex-review/SKILL.md`) |
| 176 | [plan-eng-review](./skills/plan-eng-review/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-eng-review/SKILL.md`) |
| 177 | [plan-tune](./skills/plan-tune/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`plan-tune/SKILL.md`) |
| 178 | [ponytail](./skills/ponytail/) | `e8d3fa7` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (`skills/ponytail/SKILL.md`) |
| 179 | [popups](./skills/popups/) | 2.0.4 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/popups/SKILL.md`) |
| 180 | [poteto-help](./skills/poteto-help/) | `112c8f8` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/poteto-help/SKILL.md`) |
| 181 | [poteto-mode](./skills/poteto-mode/) | `da8b3b6` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/poteto-mode/SKILL.md`) |
| 182 | [pr](./skills/pr/) | `00b896d` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/pr/SKILL.md`) |
| 183 | [pricing](./skills/pricing/) | 2.1.8 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/pricing/SKILL.md`) |
| 184 | [principle-attack-the-premise](./skills/principle-attack-the-premise/) | `0b0de55` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-attack-the-premise/SKILL.md`) |
| 185 | [principle-boundary-discipline](./skills/principle-boundary-discipline/) | `743b098` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-boundary-discipline/SKILL.md`) |
| 186 | [principle-build-the-lever](./skills/principle-build-the-lever/) | `dd1ee18` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-build-the-lever/SKILL.md`) |
| 187 | [principle-encode-lessons-in-structure](./skills/principle-encode-lessons-in-structure/) | `1e42cd4` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-encode-lessons-in-structure/SKILL.md`) |
| 188 | [principle-exhaust-the-design-space](./skills/principle-exhaust-the-design-space/) | `3d93455` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-exhaust-the-design-space/SKILL.md`) |
| 189 | [principle-experience-first](./skills/principle-experience-first/) | `2dbcf0d` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-experience-first/SKILL.md`) |
| 190 | [principle-explain-the-number](./skills/principle-explain-the-number/) | `2f46816` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-explain-the-number/SKILL.md`) |
| 191 | [principle-fix-root-causes](./skills/principle-fix-root-causes/) | `f1075ee` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-fix-root-causes/SKILL.md`) |
| 192 | [principle-foundational-thinking](./skills/principle-foundational-thinking/) | `5880f65` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-foundational-thinking/SKILL.md`) |
| 193 | [principle-guard-the-context-window](./skills/principle-guard-the-context-window/) | `bf09c18` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-guard-the-context-window/SKILL.md`) |
| 194 | [principle-laziness-protocol](./skills/principle-laziness-protocol/) | `cb8aa81` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-laziness-protocol/SKILL.md`) |
| 195 | [principle-make-operations-idempotent](./skills/principle-make-operations-idempotent/) | `5111ac1` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-make-operations-idempotent/SKILL.md`) |
| 196 | [principle-migrate-callers-then-delete-legacy-apis](./skills/principle-migrate-callers-then-delete-legacy-apis/) | `cf45195` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md`) |
| 197 | [principle-minimize-reader-load](./skills/principle-minimize-reader-load/) | `f64929f` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-minimize-reader-load/SKILL.md`) |
| 198 | [principle-model-the-domain](./skills/principle-model-the-domain/) | `6ea2f64` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-model-the-domain/SKILL.md`) |
| 199 | [principle-never-block-on-the-human](./skills/principle-never-block-on-the-human/) | `d257804` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-never-block-on-the-human/SKILL.md`) |
| 200 | [principle-outcome-oriented-execution](./skills/principle-outcome-oriented-execution/) | `8d87411` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-outcome-oriented-execution/SKILL.md`) |
| 201 | [principle-prove-it-works](./skills/principle-prove-it-works/) | `41e2142` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-prove-it-works/SKILL.md`) |
| 202 | [principle-redesign-from-first-principles](./skills/principle-redesign-from-first-principles/) | `2082207` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-redesign-from-first-principles/SKILL.md`) |
| 203 | [principle-separate-before-serializing-shared-state](./skills/principle-separate-before-serializing-shared-state/) | `89505c3` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-separate-before-serializing-shared-state/SKILL.md`) |
| 204 | [principle-sequence-verifiable-units](./skills/principle-sequence-verifiable-units/) | `c1b345d` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-sequence-verifiable-units/SKILL.md`) |
| 205 | [principle-subtract-before-you-add](./skills/principle-subtract-before-you-add/) | `760f5b1` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-subtract-before-you-add/SKILL.md`) |
| 206 | [principle-test-behavior-not-implementation](./skills/principle-test-behavior-not-implementation/) | `7fa3d5d` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-test-behavior-not-implementation/SKILL.md`) |
| 207 | [principle-type-system-discipline](./skills/principle-type-system-discipline/) | `32850aa` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/principle-type-system-discipline/SKILL.md`) |
| 208 | [product-marketing](./skills/product-marketing/) | 2.2.3 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/product-marketing/SKILL.md`) |
| 209 | [programmatic-seo](./skills/programmatic-seo/) | 2.1.3 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/programmatic-seo/SKILL.md`) |
| 210 | [prospecting](./skills/prospecting/) | 1.8.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/prospecting/SKILL.md`) |
| 211 | [prototype](./skills/prototype/) | `e41d92e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/prototype/SKILL.md`) |
| 212 | [public-relations](./skills/public-relations/) | 1.3.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/public-relations/SKILL.md`) |
| 213 | [qa](./skills/qa/) | 2.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`qa/SKILL.md`) |
| 214 | [qa-only](./skills/qa-only/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`qa-only/SKILL.md`) |
| 215 | [recall](./skills/recall/) | `20f183e` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/recall/SKILL.md`) |
| 216 | [referrals](./skills/referrals/) | 2.2.7 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/referrals/SKILL.md`) |
| 217 | [reflect](./skills/reflect/) | `849de06` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/reflect/SKILL.md`) |
| 218 | [remocn](./skills/remocn/) | `3201504` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [Remocn/remocn](https://github.com/Remocn/remocn) (`plugins/remocn/skills/remocn/SKILL.md`) |
| 219 | [remotion-best-practices](./skills/remotion-best-practices/) | 4.0.548 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [remotion-dev/skills](https://github.com/remotion-dev/skills) (`skills/remotion-best-practices/SKILL.md`) |
| 220 | [remotion-captions](./skills/remotion-captions/) | 4.0.548 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [remotion-dev/skills](https://github.com/remotion-dev/skills) (`skills/remotion-captions/SKILL.md`) |
| 221 | [remotion-create](./skills/remotion-create/) | 4.0.548 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [remotion-dev/skills](https://github.com/remotion-dev/skills) (`skills/remotion-create/SKILL.md`) |
| 222 | [remotion-docs](./skills/remotion-docs/) | 4.0.548 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [remotion-dev/skills](https://github.com/remotion-dev/skills) (`skills/remotion-docs/SKILL.md`) |
| 223 | [remotion-elements](./skills/remotion-elements/) | 4.0.548 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [remotion-dev/skills](https://github.com/remotion-dev/skills) (`skills/remotion-elements/SKILL.md`) |
| 224 | [remotion-license](./skills/remotion-license/) | 4.0.548 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [remotion-dev/skills](https://github.com/remotion-dev/skills) (`skills/remotion-license/SKILL.md`) |
| 225 | [remotion-markup](./skills/remotion-markup/) | 4.0.548 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [remotion-dev/skills](https://github.com/remotion-dev/skills) (`skills/remotion-markup/SKILL.md`) |
| 226 | [remotion-saas](./skills/remotion-saas/) | 4.0.548 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [remotion-dev/skills](https://github.com/remotion-dev/skills) (`skills/remotion-saas/SKILL.md`) |
| 227 | [repomix-explorer](./skills/repomix-explorer/) | `b00026a` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [yamadashy/repomix](https://github.com/yamadashy/repomix) (`skills/repomix-explorer/SKILL.md`) |
| 228 | [research](./skills/research/) | `2f8f36a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/research/SKILL.md`) |
| 229 | [resolve-audio](./skills/resolve-audio/) | `440c10d` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-audio/SKILL.md`) |
| 230 | [resolve-color](./skills/resolve-color/) | `1dbba3c` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-color/SKILL.md`) |
| 231 | [resolve-conform](./skills/resolve-conform/) | `851bd26` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-conform/SKILL.md`) |
| 232 | [resolve-delivery](./skills/resolve-delivery/) | `c1fee40` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-delivery/SKILL.md`) |
| 233 | [resolve-edit](./skills/resolve-edit/) | `40ee6ff` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-edit/SKILL.md`) |
| 234 | [resolve-fusion](./skills/resolve-fusion/) | `b5d9b58` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-fusion/SKILL.md`) |
| 235 | [resolve-mcp](./skills/resolve-mcp/) | `99a47ed` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-mcp/SKILL.md`) |
| 236 | [resolve-media-analysis](./skills/resolve-media-analysis/) | `d97f508` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-media-analysis/SKILL.md`) |
| 237 | [resolve-media-pool](./skills/resolve-media-pool/) | `848ca5e` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-media-pool/SKILL.md`) |
| 238 | [resolve-rough-cut](./skills/resolve-rough-cut/) | `69e354c` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-rough-cut/SKILL.md`) |
| 239 | [resolve-session](./skills/resolve-session/) | `0b45e26` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-session/SKILL.md`) |
| 240 | [resolve-tighten-recording](./skills/resolve-tighten-recording/) | `274f593` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) (`.agents/skills/resolve-tighten-recording/SKILL.md`) |
| 241 | [retro](./skills/retro/) | 2.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`retro/SKILL.md`) |
| 242 | [reverse-engineer-marketing](./skills/reverse-engineer-marketing/) | 1.2.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/reverse-engineer-marketing/SKILL.md`) |
| 243 | [review](./skills/review/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`review/SKILL.md`) |
| 244 | [revops](./skills/revops/) | 2.2.6 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/revops/SKILL.md`) |
| 245 | [runaway-stopper](./skills/runaway-stopper/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`runaway-stopper/SKILL.md`) |
| 246 | [sales-enablement](./skills/sales-enablement/) | 2.4.4 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/sales-enablement/SKILL.md`) |
| 247 | [sandbox-migrate-to-next](./skills/sandbox-migrate-to-next/) | `8e7817b` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/sandbox-migrate-to-next/SKILL.md`) |
| 248 | [sandbox-next](./skills/sandbox-next/) | `9ec0d4a` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/sandbox-next/SKILL.md`) |
| 249 | [sandbox-stable](./skills/sandbox-stable/) | `e29af78` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/sandbox-stable/SKILL.md`) |
| 250 | [scaffold-exercises](./skills/scaffold-exercises/) | `44a0ee3` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/misc/scaffold-exercises/SKILL.md`) |
| 251 | [schema](./skills/schema/) | 2.0.5 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/schema/SKILL.md`) |
| 252 | [scrape](./skills/scrape/) | 2.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`scrape/SKILL.md`) |
| 253 | [seo](./skills/seo/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo/SKILL.md`) |
| 254 | [seo-agentic](./skills/seo-agentic/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-agentic/SKILL.md`) |
| 255 | [seo-audit](./skills/seo-audit/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-audit/SKILL.md`) |
| 256 | [seo-backlinks](./skills/seo-backlinks/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-backlinks/SKILL.md`) |
| 257 | [seo-bing](./skills/seo-bing/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-bing/SKILL.md`) |
| 258 | [seo-cluster](./skills/seo-cluster/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-cluster/SKILL.md`) |
| 259 | [seo-competitor-pages](./skills/seo-competitor-pages/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-competitor-pages/SKILL.md`) |
| 260 | [seo-content](./skills/seo-content/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-content/SKILL.md`) |
| 261 | [seo-content-brief](./skills/seo-content-brief/) | 1.0.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-content-brief/SKILL.md`) |
| 262 | [seo-dataforseo](./skills/seo-dataforseo/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-dataforseo/SKILL.md`) |
| 263 | [seo-drift](./skills/seo-drift/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-drift/SKILL.md`) |
| 264 | [seo-ecommerce](./skills/seo-ecommerce/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-ecommerce/SKILL.md`) |
| 265 | [seo-flow](./skills/seo-flow/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-flow/SKILL.md`) |
| 266 | [seo-geo](./skills/seo-geo/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-geo/SKILL.md`) |
| 267 | [seo-google](./skills/seo-google/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-google/SKILL.md`) |
| 268 | [seo-hreflang](./skills/seo-hreflang/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-hreflang/SKILL.md`) |
| 269 | [seo-image-gen](./skills/seo-image-gen/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-image-gen/SKILL.md`) |
| 270 | [seo-images](./skills/seo-images/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-images/SKILL.md`) |
| 271 | [seo-local](./skills/seo-local/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-local/SKILL.md`) |
| 272 | [seo-maps](./skills/seo-maps/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-maps/SKILL.md`) |
| 273 | [seo-page](./skills/seo-page/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-page/SKILL.md`) |
| 274 | [seo-plan](./skills/seo-plan/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-plan/SKILL.md`) |
| 275 | [seo-posthog](./skills/seo-posthog/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-posthog/SKILL.md`) |
| 276 | [seo-programmatic](./skills/seo-programmatic/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-programmatic/SKILL.md`) |
| 277 | [seo-schema](./skills/seo-schema/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-schema/SKILL.md`) |
| 278 | [seo-shopify](./skills/seo-shopify/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-shopify/SKILL.md`) |
| 279 | [seo-sitemap](./skills/seo-sitemap/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-sitemap/SKILL.md`) |
| 280 | [seo-sxo](./skills/seo-sxo/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-sxo/SKILL.md`) |
| 281 | [seo-technical](./skills/seo-technical/) | 2.7.1 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) (`skills/seo-technical/SKILL.md`) |
| 282 | [setup](./skills/setup/) | `8803577` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [Remocn/remocn](https://github.com/Remocn/remocn) (`plugins/remocn/skills/setup/SKILL.md`) |
| 283 | [setup-browser-cookies](./skills/setup-browser-cookies/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`setup-browser-cookies/SKILL.md`) |
| 284 | [setup-deploy](./skills/setup-deploy/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`setup-deploy/SKILL.md`) |
| 285 | [setup-gbrain](./skills/setup-gbrain/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`setup-gbrain/SKILL.md`) |
| 286 | [setup-matt-pocock-skills](./skills/setup-matt-pocock-skills/) | `b644b68` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/setup-matt-pocock-skills/SKILL.md`) |
| 287 | [setup-pre-commit](./skills/setup-pre-commit/) | `5b63f9f` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/misc/setup-pre-commit/SKILL.md`) |
| 288 | [setup-pstack](./skills/setup-pstack/) | `aa94de5` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/setup-pstack/SKILL.md`) |
| 289 | [setup-ts-deep-modules](./skills/setup-ts-deep-modules/) | `b32508a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/setup-ts-deep-modules/SKILL.md`) |
| 290 | [sharpen](./skills/sharpen/) | `726fcb2` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/sharpen/SKILL.md`) |
| 291 | [ship](./skills/ship/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ship/SKILL.md`) |
| 292 | [show-me-your-work](./skills/show-me-your-work/) | `638a510` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/show-me-your-work/SKILL.md`) |
| 293 | [signup](./skills/signup/) | 2.0.3 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/signup/SKILL.md`) |
| 294 | [site-architecture](./skills/site-architecture/) | 2.1.3 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/site-architecture/SKILL.md`) |
| 295 | [skillify](./skills/skillify/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`skillify/SKILL.md`) |
| 296 | [slides](./skills/slides/) | 1.0.0 | 2026-11-09 | 2026-11-09 | local / manual | No upstream repo URL in local files |
| 297 | [sms](./skills/sms/) | 1.1.4 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/sms/SKILL.md`) |
| 298 | [social](./skills/social/) | 2.7.0 | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`skills/social/SKILL.md`) |
| 299 | [sol-loop](./skills/sol-loop/) | `9d2b1c1` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/sol-loop/SKILL.md`) |
| 300 | [spec](./skills/spec/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`spec/SKILL.md`) |
| 301 | [statechart](./skills/statechart/) | `b637379` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/statechart/SKILL.md`) |
| 302 | [superset-10x](./skills/superset-10x/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 303 | [superset-automate](./skills/superset-automate/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 304 | [superset-browser](./skills/superset-browser/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 305 | [superset-computer](./skills/superset-computer/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 306 | [superset-contribute](./skills/superset-contribute/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 307 | [superset-doctor](./skills/superset-doctor/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 308 | [superset-feedback](./skills/superset-feedback/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 309 | [superset-orchestrate](./skills/superset-orchestrate/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 310 | [superset-page](./skills/superset-page/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 311 | [superset-setup](./skills/superset-setup/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 312 | [superset-standup](./skills/superset-standup/) | — | 2026-09-06 | 2026-09-06 | local / manual | No upstream repo URL in local files |
| 313 | [swarm](./skills/swarm/) | `f5148d8` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/swarm/SKILL.md`) |
| 314 | [sync-gbrain](./skills/sync-gbrain/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`sync-gbrain/SKILL.md`) |
| 315 | [takeover](./skills/takeover/) | `54cfa8d` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (`skills/takeover/SKILL.md`) |
| 316 | [tdd](./skills/tdd/) | `667dbdd` (tree sha) | 2026-10-25 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/tdd/SKILL.md`) |
| 317 | [teach](./skills/teach/) | `3fd617b` (tree sha) | 2026-10-25 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/teach/SKILL.md`) |
| 318 | [technical-writing](./skills/technical-writing/) | `f35560f` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/technical-writing/SKILL.md`) |
| 319 | [template](./skills/template/) | 1.0.0 | 2026-10-25 | 2026-10-25 | repo-template | Local starter template (`skills/template/`) |
| 320 | [test-audit](./skills/test-audit/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`test-audit/SKILL.md`) |
| 321 | [tldraw-offline](./skills/tldraw-offline/) | — | 2026-09-07 | 2026-09-07 | tldraw-desktop | [tldraw/tldraw-offline](https://github.com/tldraw/tldraw-offline) (`installed-by:tldraw-desktop-agent-skills`) |
| 322 | [to-questionnaire](./skills/to-questionnaire/) | `46dfbee` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/to-questionnaire/SKILL.md`) |
| 323 | [to-spec](./skills/to-spec/) | `136b965` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/to-spec/SKILL.md`) |
| 324 | [to-tickets](./skills/to-tickets/) | `2dee20a` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/to-tickets/SKILL.md`) |
| 325 | [triage](./skills/triage/) | `4cb951d` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/triage/SKILL.md`) |
| 326 | [turnstile-spin](./skills/turnstile-spin/) | `9f55650` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/turnstile-spin/SKILL.md`) |
| 327 | [typescript-best-practices](./skills/typescript-best-practices/) | `1ccca3c` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/typescript-best-practices/SKILL.md`) |
| 328 | [ubicloud](./skills/ubicloud/) | 1.0.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`ubicloud/SKILL.md`) |
| 329 | [ui-styling](./skills/ui-styling/) | 1.0.0 | 2026-11-09 | 2026-11-09 | local / manual | No upstream repo URL in local files |
| 330 | [ui-ux-pro-max](./skills/ui-ux-pro-max/) | — | 2026-11-09 | 2026-11-09 | local / manual | No upstream repo URL in local files |
| 331 | [understand](./skills/understand/) | `e6ed082` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand/SKILL.md`) |
| 332 | [understand-chat](./skills/understand-chat/) | `bae3c46` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-chat/SKILL.md`) |
| 333 | [understand-dashboard](./skills/understand-dashboard/) | `821cae0` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-dashboard/SKILL.md`) |
| 334 | [understand-diff](./skills/understand-diff/) | `61b9529` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-diff/SKILL.md`) |
| 335 | [understand-domain](./skills/understand-domain/) | `c3dd3ff` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-domain/SKILL.md`) |
| 336 | [understand-explain](./skills/understand-explain/) | `39341fa` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-explain/SKILL.md`) |
| 337 | [understand-figma](./skills/understand-figma/) | `72ae2d6` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-figma/SKILL.md`) |
| 338 | [understand-knowledge](./skills/understand-knowledge/) | `1b837bd` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-knowledge/SKILL.md`) |
| 339 | [understand-onboard](./skills/understand-onboard/) | `fc03d9e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) (`understand-anything-plugin/skills/understand-onboard/SKILL.md`) |
| 340 | [unfreeze](./skills/unfreeze/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`unfreeze/SKILL.md`) |
| 341 | [unslop](./skills/unslop/) | `4e572dd` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/unslop/SKILL.md`) |
| 342 | [verify](./skills/verify/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`verify/SKILL.md`) |
| 343 | [video](./skills/video/) | `f5889dd` (tree sha) | 2026-12-07 | 2026-12-07 | `skills` CLI (`github`) | [Remocn/remocn](https://github.com/Remocn/remocn) (`plugins/remocn/skills/video/SKILL.md`) |
| 344 | [wait-what](./skills/wait-what/) | `c8b050e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/wait-what/SKILL.md`) |
| 345 | [watch](./skills/watch/) | 0.3.2 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [bradautomates/claude-video](https://github.com/bradautomates/claude-video) (`skills/watch/SKILL.md`) |
| 346 | [wayfinder](./skills/wayfinder/) | `25da74e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/wayfinder/SKILL.md`) |
| 347 | [web-perf](./skills/web-perf/) | `f50f5e7` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/web-perf/SKILL.md`) |
| 348 | [why](./skills/why/) | `01f035d` (tree sha) | 2026-10-25 | 2026-10-25 | `skills` CLI (`github`) | [backnotprop/pstack](https://github.com/backnotprop/pstack) (`skills/why/SKILL.md`) |
| 349 | [wizard](./skills/wizard/) | `e396d3b` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/engineering/wizard/SKILL.md`) |
| 350 | [workers-best-practices](./skills/workers-best-practices/) | `82b367b` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/workers-best-practices/SKILL.md`) |
| 351 | [workers-development](./skills/workers-development/) | `67f8d95` (tree sha) | 2026-11-15 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/workers-development/SKILL.md`) |
| 352 | [workers-profiling](./skills/workers-profiling/) | `346f960` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/workers-profiling/SKILL.md`) |
| 353 | [wrangler](./skills/wrangler/) | `a008bb5` (tree sha) | 2026-10-11 | 2026-11-15 | `skills` CLI (`github`) | [cloudflare/skills](https://github.com/cloudflare/skills) (`skills/wrangler/SKILL.md`) |
| 354 | [write-skill](./skills/write-skill/) | 0.1.0 | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [garrytan/gstack](https://github.com/garrytan/gstack) (`write-skill/SKILL.md`) |
| 355 | [writing-beats](./skills/writing-beats/) | `3a28fb0` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/writing-beats/SKILL.md`) |
| 356 | [writing-for-agents](./skills/writing-for-agents/) | `ad29258` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/productivity/writing-for-agents/SKILL.md`) |
| 357 | [writing-fragments](./skills/writing-fragments/) | `98e500e` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/writing-fragments/SKILL.md`) |
| 358 | [writing-shape](./skills/writing-shape/) | `ac92229` (tree sha) | 2026-11-09 | 2026-11-09 | `skills` CLI (`github`) | [mattpocock/skills](https://github.com/mattpocock/skills) (`skills/in-progress/writing-shape/SKILL.md`) |

## Adding or Updating Skills

1. Install or update upstream skills globally via `npx skills add <owner/repo> -g -a '*' -y` or `npx skills update -g`.
2. Re-sync `~/.agents/skills/` and `~/.agents/.skill-lock.json` into this repository and regenerate the inventory table in `README.md`.
3. For custom skills, create `skills/<skill-name>/SKILL.md` starting from [`skills/template/SKILL.md`](./skills/template/SKILL.md).
