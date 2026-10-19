# skillbox

My Claude Code skills. This repo *is* `~/.claude/skills/`, so there is no copy step
and the two can never drift.

## New machine

```bash
git clone https://github.com/Mifaki/skillbox.git ~/.claude/skills
```

Restart Claude Code and the skills are live.

## Sync

```bash
.bin/sync                  # commit local changes, pull, push
.bin/sync "added foo"      # with your own commit message
.bin/sync --status         # show pending changes, change nothing
```

## What's here

| Source | Skills |
|---|---|
| Mine | `understand` |
| [cursor/plugins · pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) | `blast-radius`, `how`, `why`, `teach`, `unslop`, `typescript-best-practices`, `principle-fix-root-causes`, `principle-prove-it-works`, `principle-laziness-protocol`, `principle-type-system-discipline`, `principle-boundary-discipline` |
| [mattpocock/skills](https://github.com/mattpocock/skills) | `diagnosing-bugs`, `grill-with-docs`, `grilling`, `domain-modeling`, `wizard` |
| [Cloudflare](https://github.com/cloudflare/agents) | `cloudflare`, `agents-sdk`, `durable-objects`, `sandbox-sdk`, `wrangler`, `workers-best-practices`, `cloudflare-email-service`, `web-perf` |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill/tree/main/skills) | `brandkit`, `brutalist-skill`, `gpt-tasteskill`, `image-to-code-skill`, `imagegen-frontend-mobile`, `imagegen-frontend-web`, `minimalist-skill`, `redesign-skill`, `soft-skill`, `stitch-skill`, `taste-skill-v1`, `taste-skill-v2-experimental`, `taste-skill` |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | `apple-design` |

Skills whose frontmatter carries `disable-model-invocation: true` run only when
invoked by name (`/teach`, `/grill-with-docs`); the rest can fire on their own.
