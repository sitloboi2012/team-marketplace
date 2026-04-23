# Vendored skills

Three skills inside `plugins/team-core/skills/` are copied from [anthropics/skills](https://github.com/anthropics/skills) and redistributed under Apache License 2.0. Their original `LICENSE.txt` files are preserved in each skill directory.

| Skill | Upstream path | License |
| --- | --- | --- |
| `internal-comms` | [`skills/internal-comms`](https://github.com/anthropics/skills/tree/main/skills/internal-comms) | Apache 2.0 |
| `mcp-builder` | [`skills/mcp-builder`](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) | Apache 2.0 |
| `skill-creator` | [`skills/skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | Apache 2.0 |

**Vendored from upstream commit:** `b9e19e6f44773509fbdd7001d77ff41a49a486c1` (April 2026)

## Why these three (and not the other five you asked about)

You asked about eight skills total. Five of them (`docx`, `pdf`, `pptx`, `xlsx`, `doc-coauthoring`) can't be redistributed through our marketplace:

- **`docx`, `pdf`, `pptx`, `xlsx`** ship with a proprietary Anthropic license that explicitly forbids "retain copies outside the Services" and "distribute, sublicense, or transfer these materials to any third party." Vendoring them into our private marketplace and installing to teammates would violate those terms.
- **`doc-coauthoring`** has no `LICENSE.txt` file in its directory and the repo has no top-level `LICENSE`. Redistribution rights are unclear, so we treat it as non-redistributable.

**Good news: Anthropic ships all five through their own plugin marketplace**, so your teammates can still get them — just through the licensed channel. See the install step in `README.md` ("Also install Anthropic's skills marketplace").

## Syncing upstream changes

To refresh the three vendored skills to a newer upstream commit:

```bash
TMP=$(mktemp -d)
git clone --depth 1 https://github.com/anthropics/skills.git "$TMP"
for s in internal-comms mcp-builder skill-creator; do
  rm -rf "plugins/team-core/skills/$s"
  cp -r "$TMP/skills/$s" "plugins/team-core/skills/$s"
done
cd "$TMP" && git rev-parse HEAD    # update VENDORED-SKILLS.md with this SHA
```

Then bump `plugins/team-core/.claude-plugin/plugin.json` version (minor or patch depending on the change) and commit.
