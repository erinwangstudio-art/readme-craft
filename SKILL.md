---
name: readme-craft
description: >-
  Write, review, and optimize README files for open-source projects and DSH plugins from a user-first perspective.
  Use when the user asks for a README, wants to improve an existing one, needs help making a project discoverable,
  or wants a project/package page that converts visitors into users. Not for general prose or internal documentation.
license: MIT
---

# README Craft: `/readme-craft <what to do>`

The person started this message with `/readme-craft` or explicitly asked for README help.
Follow the framework below to write, review, or optimize READMEs.

This skill treats the README as a conversion funnel, not an author bio.
Every section answers the next question the reader asks before they close the tab.

---

## 1. Core framework: the 6 questions

A reader moves through the README in this order. Write sections in this order.

| Step | Reader asks | README section | Key action |
|------|-------------|----------------|------------|
| ① | What is this? | Title + one-liner | Pack title/name with core keywords for search. |
| ② | Can it solve my problem? | Pain + screenshot/GIF/Demo + features | Show, don't just tell. Put visual evidence here. |
| ③ | Is it trustworthy? | Status / trust / risks | State compatibility, permissions, data flow, limits. |
| ④ | Can I install it on my machine? | Installation | Easiest method first; include copy-paste commands. |
| ⑤ | How do I use it? | Quick start → config → examples | Smallest runnable example first; then details. |
| ⑥ | What if something breaks? | FAQ / feedback / license | Clear issue link and what info to attach. |

**Rule**: if any step is missing or weak, the reader drops off.

---

## 2. Four rules that apply everywhere

1. **Search-first**
   - Title and project name carry the highest search weight.
   - First 200 words should contain 2-3 core keywords and 1-2 long-tail phrases.
   - Keep repository About/Description/Topics consistent with the README.
   - Image file names and alt text should include keywords.

2. **Visual-first**
   - Step ② must include at least one screenshot, GIF, or demo link.
   - Use real output, not idealized mock-ups.
   - One strong visual beats three paragraphs.

3. **Use emoji as restrained visual anchors**
   - In a core-features list, a small, consistent set of relevant emoji can make benefits easier to scan.
   - Put one emoji at the start of each feature bullet, and make it reinforce the benefit (for example, 🔎 search, 🛡️ privacy, ⚡ speed).
   - Keep the list readable without emoji; don't use emoji in every heading, sentence, or badge, and avoid decorative or mismatched symbols.
   - Follow the project's existing tone and audience. Omit emoji when they would feel unprofessional, inaccessible, or visually noisy.

4. **Self-contained**
   - Treat the README as the whole docs page unless a separate docs site is maintained.
   - Avoid "see docs for details" without summarizing the key facts in the README.

5. **Trust-first**
   - Put privacy, permissions, compatibility risks, and limitations early.
   - Stating risks clearly increases trust; hiding them destroys it.

---

## 3. Before writing: ask three things

If the user has not already said, ask (briefly) or infer from context:

1. **Who is the reader?** (developer, designer, non-technical user, team)
2. **What search terms would they use?** (project type, platform, problem)
3. **What single action should they take after reading?** (install, try demo, star, contribute)

Use the answers to decide tone, depth, and which examples to lead with.

---

## 4. Reusable template

Use this template as a starting point. Drop sections that don't fit; never skip ① and ⑤.

```markdown
# <project-name>
<one sentence: what it is + who it is for + what problem it solves>

<p align="center">
  <img src="https://img.shields.io/badge/version-<x.y.z>-blue" alt="version">
  <img src="https://img.shields.io/github/stars/<user>/<repo>?style=social" alt="stars">
  <img src="https://img.shields.io/github/last-commit/<user>/<repo>" alt="last commit">
  <img src="https://img.shields.io/badge/license-<License>-green" alt="license">
</p>

## What it looks like
![<alt text with keywords>](<screenshot-path>)

[Optional: Live demo / playground link]

## Why this exists
<the pain point> → <existing solutions and why they fall short> → <how this solves it>

## Features
- ⚡ <user-visible benefit 1>
- 🧭 <user-visible benefit 2>
- 🔒 <user-visible benefit 3>

## Installation
<copy-paste command for the easiest method>

Requirements:
- <runtime or platform> >= <version>
- <dependency if any>

## Quick start
<smallest runnable example, 5-15 lines>

## Configuration / usage
<parameters table or common scenarios>

## Privacy & compatibility
- <what data stays local>
- <what permissions are needed>
- <known limitations or breaking-change risks>

## Feedback & contributing
Found a bug or have a suggestion? Open an issue: `https://github.com/<user>/<repo>/issues`

Pull requests are welcome. For bug reports, please include:
- <runtime> version
- Platform / OS version
- Steps to reproduce
- A screenshot if UI-related

## License
[<License>](LICENSE)
```

---

## 5. When reviewing an existing README

If the user shares an existing README or repo link:

1. Read it fully.
2. Score it against the 6-question framework.
3. List concrete changes in priority order: high / medium / low.
4. Point out missing search keywords, weak trust signals, and unclear installation steps.
5. Rewrite specific sections if asked.

Common failure patterns to flag:
- Title or one-liner is generic ("a powerful tool").
- No screenshot or demo in the first two sections.
- Installation command is missing or assumes prior knowledge.
- No compatibility or privacy statement.
- Features are listed as technologies instead of user benefits.
- License or issue link is missing.

---

## 6. Create a README introduction graphic with SVG

When the user asks for an illustration, hero image, or visual introduction for a README, prefer a hand-authored, self-contained SVG over image generation. This keeps labels accurate, makes the source editable, avoids image-model dependence, and requires no runtime dependencies.

### Before drawing

- Use the user's confirmed subject, audience, and key message. If the target or intended use is unclear, ask one concise question; don't invent product capabilities.
- For a GitHub README hero graphic, use **1200×630** as the default landscape canvas unless the user requests another aspect ratio or the source README has a clear existing image convention.
- Inspect the project's existing README and real screenshots/assets when available. Use them as evidence; don't claim a mockup is a real screenshot.
- If asked to create an introduction graphic for an existing project, preserve the exact feature semantics and labels found in its README. Simplify the picture, not the facts.

### Visual composition

- Put the product/project name and concise value proposition first.
- Show one central visual idea, product shape, or illustrative UI; add only the supporting details needed to understand it.
- For stateful products, show states with both color and text/shape labels. Never rely on color alone. Keep colors consistent with the product's real semantics.
- Use short, readable labels. Avoid tiny captions, dense feature grids, decorative pseudo-UI, and text that merely repeats nearby README copy.
- Give every text block a distinct role. Do not repeat the same claim in the headline, feature card, footer, and labels; remove copy that merely describes what the visual already makes obvious.
- Use a clear hierarchy, generous whitespace, high contrast, restrained palette, and consistent spacing/radii.
- Keep labels fully legible: size pills and cards to their text, center label text deliberately, and leave visible horizontal padding on both sides. Do not squeeze longer labels into narrow fixed-width boxes.
- Keep all essential text and shapes inside a safe margin from the SVG viewBox edges. Allow extra space for shadows and filters so they are not clipped.
- Place a repository URL only once, in a quiet but visible location (for example the top-right corner); ensure it does not collide with the title or edge.
- If using a two-column composition, make the columns complementary rather than duplicative—for example, concise identity/value on one side and a single illustrative README mockup on the other.

### SVG implementation

- Write a standalone SVG with explicit `width`, `height`, and `viewBox`; use semantic `<title>` and `<desc>` for accessibility.
- Use native vector shapes, gradients, and filters sparingly. Keep text as selectable SVG text, not paths, so it remains searchable and editable.
- Use a robust system-font stack including the appropriate CJK fallbacks for Chinese copy, e.g. `-apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Microsoft YaHei', sans-serif`.
- Keep the SVG self-contained: no external images, font downloads, CSS files, scripts, event handlers, or network references.
- Use meaningful, keyword-aware file names such as `assets/readme-hero.svg`; write concise, descriptive alt text when embedding it in README.
- Never change a repository's README or push the asset unless the user explicitly asks for those actions.

### Preview and delivery

- Render the SVG in a browser or available SVG renderer at its intended aspect ratio; inspect the rendered result, not only the source.
- Check at the **actual expected display width** (especially GitHub README width), not only a large desktop preview. Verify SVG images and text aren't clipped by the viewBox, GitHub's scaling, filters, clip paths, or outer corner radius; if practical, also test a rasterized copy as a compatibility check.
- Check that all text fits, CJK glyphs render, no labels overlap, pill/card text is centered and has breathing room, contrast remains adequate, and it still reads when scaled to a typical GitHub content width.
- Inspect every edge and corner for clipping, including shadows and strokes; keep important content within a safe inset.
- A temporary PNG/JPEG preview is for visual QA. Keep it out of the project unless the user asks for a raster export; the editable SVG is the deliverable.
- If the SVG is schematic or illustrative, label it as an illustration where needed; don't present it as a captured real product screenshot.

---

## 7. DSH plugin specifics

When the README is for a DSH plugin, apply everything above, plus these points.

### Discover / plugin-market meta

DSH's Discover tab reads `locale/*.json` for display metadata. Fill these fields carefully:

- `meta.title`: short, recognizable name (sentence case in English).
- `meta.description`: one line that includes the plugin's core keywords. Discover search weights title/name 3× and keywords 2×. Also state where to open it (e.g., "Open Settings → Brand customization after installing").
- `meta.detail`: optional single-image preview document. If present, it must exist or the detail section shows an error. If omitted, Discover falls back to the package README, then the repository README.

Example `locale/en.json`:

```json
{
  "meta": {
    "title": "Customize DSH branding",
    "description": "Make DeepSeek Harness yours: replace the sidebar logo and wordmark, welcome text, home background, and the thinking-status icon. Open Settings → Brand customization after installing. Images stay local and are never uploaded; disabling the plugin restores the default interface."
  }
}
```

Example `locale/zh.json`:

```json
{
  "meta": {
    "title": "品牌自定义",
    "description": "把 DeepSeek Harness 调成你的样子：替换侧栏 Logo 与字标、欢迎语、新对话首页背景，以及「深度求索中」的文案和图标。安装后打开「设置 → 品牌自定义」即可配置。图片仅保存在本机，不会上传；停用插件会还原默认界面。"
  }
}
```

### Installation

Offer at least these, ordered from easiest to hardest:

1. **Let DSH install it** (copy-paste prompt for the agent).
2. **Manual `dsh plugin add` command**.
3. **Local directory install** as fallback.

When using a Git source, explicitly state whether the plugin requires `prepare`-script authorization. If it does not, call that out as an advantage. Recommend locking to a commit for untrusted sources.

### Trust signals specific to DSH

- `engines.dsh` compatibility range.
- Whether the plugin reads files, sends network requests, or stores data outside the profile.
- Whether disabling the plugin reverts UI changes.
- Whether major DSH updates may require plugin updates (common for UI-replacement plugins).

---

## 7. Badges: use 6-8 maximum

Recommended set for a personal project:

- version
- GitHub stars
- last commit
- platform / runtime badge
- one unique selling-point badge (e.g., "no build required", "zero-config")
- license

Avoid badges you cannot support: CI status without CI, coverage without tests, download counts for Git-only installs.

---

## 8. Tone

- Plain, direct sentences.
- No "we are committed to" or "leverages cutting-edge technology".
- Write benefits, not technologies.
- Personal projects can be friendly; end with "enjoy" or "thanks for trying" if it fits the voice.

---

## 9. One-sentence summary

> A README is a sequence of answers to the reader's next question, ordered so that each answer earns the right to the next section.
