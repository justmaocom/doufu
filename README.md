<p align="center">
  <img src="./skills/doufu/assets/doufu-512.png" width="128" height="128" alt="Doufu">
</p>

<h1 align="center">Doufu 斗福</h1>

<p align="center">
  一張圖，斗出你的專屬福氣。<br>
  <em>One photo, a blessing made just for you.</em>
</p>

<p align="center">
  <strong>English</strong> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

Doufu is an agent skill that turns a portrait, pet photo, landscape, or brand logo into a personalized Lunar New Year red envelope design. It arranges the artwork and a four-character greeting on a *doufang* (斗方), a square of red paper turned on its point. The name 斗福 (*dòu fú*) joins the 斗 of doufang with 福, good fortune.

## One cat, four styles

<table>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/01-poster.png"><img src="./docs/styles/01-poster.png" alt="A black cat in profile beside two columns of bold ivory type"></a><br>
      <strong>Typographic poster · 字構海報</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/02-riso.png"><img src="./docs/styles/02-riso.png" alt="A blue and apricot halftone cat with the signature inside its curled tail"></a><br>
      <strong>Risograph · 孔版疊印</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/03-jacquard.png"><img src="./docs/styles/03-jacquard.png" alt="A woven leaf pattern echoes the white fur on the cat’s chest"></a><br>
      <strong>Jacquard · 提花織錦</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/04-ink.png"><img src="./docs/styles/04-ink.png" alt="A dry brushstroke sweeps along the tail beneath a widely spaced greeting"></a><br>
      <strong>Ink painting · 留紅水墨</strong>
    </td>
  </tr>
</table>

## Features

- Doufu identifies **distinctive details** to preserve, such as a person’s smile, a cat’s markings, a landmark’s silhouette, or the shape of a logo.
- Doufu recommends a **contemporary style** based on your photo. Choose a typographic poster (字構海報), risograph (孔版疊印), jacquard (提花織錦) or ink painting (留紅水墨). You can also request a traditional New Year print (年畫), papercut (剪紙), gold foil (燙金), chibi (Q 版) or describe your own idea.
- Doufu checks the lunar calendar and suggests **three four-character greetings** based on the zodiac animal and your photo. Pick one or write your own. You can also add a signature of up to 10 characters. The lettering uses Traditional Chinese.
- The subject’s pose, gaze, or silhouette guides the **layout** of the text and decorations.
- Doufu **checks the image** for accurate text, orientation, likeness, and composition. If it spots a problem, it makes up to two more attempts.

## Requirements

Doufu uses the first available option to generate your image.

1. Your agent’s built-in image generation tool.
2. [Codex CLI](https://github.com/openai/codex) with an active login. Check with `codex login status`. Doufu runs `codex exec` to generate the image.
3. If neither is available, Doufu gives you the full prompt. Send it with your photo to ChatGPT or another image tool that accepts reference images.

## Installation

### Claude Code (Plugin Marketplace)

```
/plugin marketplace add justmaocom/doufu
/plugin install doufu@doufu
```

### OpenAI Codex (Plugin Marketplace)

```bash
codex plugin marketplace add justmaocom/doufu
codex plugin add doufu@doufu
```

### Agent Skills CLI

```bash
npx skills add justmaocom/doufu
```

### Claude.ai or Claude Desktop

1. Download this repository and package the skill folder as a ZIP file.

   ```bash
   cd skills && zip -r ../doufu.zip doufu
   ```

2. In Claude, go to **Plugins → Add → Upload plugin** and select `doufu.zip`. If your sidebar shows **Customize**, use **Customize → Skills → + → Create skill → Upload a skill**.

### Manual installation

Copy `skills/doufu` to your personal Claude skills directory.

```bash
cp -R skills/doufu ~/.claude/skills/doufu
```

## Usage

Attach a photo and ask Doufu to turn it into a New Year greeting.

> Turn this photo of my cat into a Lunar New Year doufang red envelope.

For example, try two different layouts for a cat with a curled tail.

> Make a typographic poster. Bring the crop in close and line up the greeting with the cat’s chin.

> Try a risograph print. Show the whole cat and tuck the signature inside the curl of its tail.

Doufu asks about any missing choices in one message. Reply with a greeting number or type your own four characters. If you already have a greeting in mind, include it with your photo. Doufu uses its recommendations for choices you skip, then generates and checks the image.

Doufu defaults to the current lunar year. If you’re preparing for the upcoming Lunar New Year, say so or specify the year or zodiac animal. If Doufu can’t verify the year, it suggests greetings and a signature that work in any year.

## Privacy

- The image model receives your photo for processing.
- If the photo includes people, Doufu asks you to confirm that everyone pictured has consented before generating the image.
- The model redraws logos. If your brand guidelines require a pixel-perfect copy of the original, Doufu may be unsuitable.

## Project structure

```text
.
├── .claude-plugin/
│   ├── plugin.json          # Claude Code plugin manifest
│   └── marketplace.json     # Claude Code marketplace manifest
├── .codex-plugin/
│   └── plugin.json          # OpenAI Codex plugin manifest
├── .agents/plugins/
│   └── marketplace.json     # OpenAI Codex marketplace manifest
├── docs/styles/              # Style previews for the README
└── skills/doufu/
    ├── SKILL.md             # Skill workflow
    ├── agents/
    │   └── openai.yaml      # Codex display name, icons, and default prompt
    ├── assets/              # Transparent icons for the skill and both plugins
    └── references/
        ├── subjects.md      # Portrait, pet, landscape, and logo details
        ├── styles.md        # Style selection, media and lettering
        ├── phrases.md       # Lunar year lookup, greeting suggestions and signature
        └── format.md        # Composition guidelines
```

## Releasing updates

When publishing a new version, set the same version in `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, and `metadata.version` in `skills/doufu/SKILL.md`.

## License

[MIT](LICENSE)
