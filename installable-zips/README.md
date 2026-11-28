# Installable skill zips

Ready-to-upload zips of third-party skills. Each zip holds one folder with
`SKILL.md` at its root, plus the upstream LICENSE. These are copies built on
2026-11-28. The upstream repos (see [`external/README.md`](../external/README.md))
are the source of truth: rebuild the zips from upstream to get updates.

| Zip | Upstream | Commit | License | What it does |
|-----|----------|--------|---------|--------------|
| [`unslop.zip`](./unslop.zip) | [heydamir/unslop](https://github.com/heydamir/unslop) | `620163eedb` | CC-BY-4.0 (credit Damir Sokolovsky) | Makes vibe-coded apps look designed |
| [`logo-design.zip`](./logo-design.zip) | [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) | `e9eaddc078` | MIT | Logo ideas and a full brand kit |
| [`logo-design-lite.zip`](./logo-design-lite.zip) | [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) | `e9eaddc078` | MIT | Same skill, library trimmed to the 141 exemplary SVGs (179 files, 417 KB). Use this one on claude.ai if the full zip fails to upload |
| [`pixelfx.zip`](./pixelfx.zip) | [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | `5294518ce7` | MIT | 244 pixel art effects |

## Install

**Claude (web, desktop app):** Customize → Skills → "+" → "+ Create skill" →
"Upload a skill" → pick one zip. Repeat for each zip. Code execution must be
on: Settings → Capabilities → "Code execution and file creation" (or "Create
and edit files" in the newer layout). The folder name inside each zip matches
the skill `name`, as the upload requires.

**Claude Code:**

```bash
for z in unslop logo-design pixelfx; do unzip -o "$z.zip" -d ~/.claude/skills/; done
```

Restart Claude Code, then call a skill by name (`/unslop`) or describe the task.

## Notes

- `logo-design.zip` has 1,471 files (10.7 MB unpacked) and did not install
  through claude.ai upload. `logo-design-lite.zip` keeps the full
  `catalog.json` so library search still covers all 1,432 logos, but only the
  141 exemplary SVG files ship; see `assets/library/LITE-NOTE.md` inside it.

- `pixelfx.zip` contains only the skill instructions. On first use the skill
  runs `git clone https://github.com/patch-gg/pixelfx` to get the effect
  library, so it needs network access to github.com and Node 18+. ffmpeg is
  optional (GIF/MP4 previews).
- `logo-design` scripts render PNGs with `rsvg-convert`, Inkscape or a headless
  browser if one is installed; Python 3 is required.
- `unslop` keeps its CC BY 4.0 credit in `SKILL.md`; keep it in any copy.
