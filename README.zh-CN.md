<p align="center">
  <img src="./skills/doufu/assets/doufu-512.png" width="128" height="128" alt="Doufu">
</p>

<h1 align="center">Doufu 斗福</h1>

<p align="center">
  一张图，斗出你的专属福气。
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <strong>简体中文</strong>
</p>

Doufu 能把人像、宠物照片、风景照或品牌 Logo 设计成专属的农历新年斗方红包图。它会将方形红纸转成菱形，根据照片安排主体和四字吉祥话的位置。「斗福」取斗方的「斗」，加上福气的「福」。

## 一只黑猫，十二种风格

<table>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/01-poster.png"><img src="./docs/styles/01-poster.png" alt="黑猫侧脸旁，米白粗体吉祥话排成两列"></a><br>
      <strong>字构海报</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/02-riso.png"><img src="./docs/styles/02-riso.png" alt="深蓝和杏橘网点叠出黑猫的轮廓，落款藏在卷尾里"></a><br>
      <strong>孔版叠印</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/03-jacquard.png"><img src="./docs/styles/03-jacquard.png" alt="叶形织纹呼应黑猫胸前的白毛"></a><br>
      <strong>提花织锦</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/04-ink.png"><img src="./docs/styles/04-ink.png" alt="枯笔沿着猫尾向左扫开，吉祥话横排在上方的红纸留白处"></a><br>
      <strong>留红水墨</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/05-retro.png"><img src="./docs/styles/05-retro.png" alt="黑猫抬头望向拱形的手绘招牌字，奶油色笔画带着深绿色阴影"></a><br>
      <strong>怀旧招牌</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/06-geometric.png"><img src="./docs/styles/06-geometric.png" alt="圆弧和三角形拼出黑猫的轮廓，竖排吉祥话与前腿平行"></a><br>
      <strong>几何图形</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/07-crayon.png"><img src="./docs/styles/07-crayon.png" alt="蓝紫色蜡笔画出黑猫的毛发，卷尾上方是两列黄色手写字"></a><br>
      <strong>蜡笔手绘</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/08-clay.png"><img src="./docs/styles/08-clay.png" alt="黑色黏土卷成猫尾，猫爪下方排着立体的米白色吉祥话"></a><br>
      <strong>黏土浮雕</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/09-nianhua.png"><img src="./docs/styles/09-nianhua.png" alt="木刻年画里，黑猫脚下的青绿云纹呼应卷尾，右侧是两列金黄大字"></a><br>
      <strong>年画</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/10-papercut.png"><img src="./docs/styles/10-papercut.png" alt="红纸上剪出一排月牙纹，沿着猫尾环绕「春日」落款"></a><br>
      <strong>剪纸</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/11-gilded.png"><img src="./docs/styles/11-gilded.png" alt="酒红纸上用烫金细线勾出猫的侧影，旁边是竖排金色吉祥话"></a><br>
      <strong>烫金</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/12-chibi.png"><img src="./docs/styles/12-chibi.png" alt="大头小身的黑猫睁大眼睛，抬头望向活泼的奶油色手写字"></a><br>
      <strong>Q 版</strong>
    </td>
  </tr>
</table>

## 功能

- Doufu 会找出并保留**主体特征**，例如人物的笑容、猫咪的花纹、地标的轮廓或 Logo 的外形。
- 你可以从上方 **12 种风格**中挑选，也可以用自己的话描述想要的效果。没指定时，Doufu 会根据照片从前八款中推荐一款。
- Doufu 会查询农历，根据当年生肖和照片推荐**三句四字吉祥话**。你可以从中挑选，也可以自行输入。落款最多 10 个字，图中文字使用繁体中文。
- Doufu 会根据照片中的姿态、视线或轮廓**安排文字与装饰的位置**。
- 生成图片后，Doufu 会**自动检查**文字、方向、主体特征与布局，发现问题时最多重试两次。

## 运行要求

Doufu 会按顺序选择第一种可用的图片生成方式。

1. 运行环境内置的图像生成工具。
2. 已登录的 [Codex CLI](https://github.com/openai/codex)。可用 `codex login status` 确认登录状态，Doufu 会通过 `codex exec` 生成图片。
3. 如果两者都无法使用，Doufu 会提供完整的提示词。请将提示词和照片一起发给 ChatGPT 或其他支持参考图的图像工具。

## 安装

### Claude Code（Plugin Marketplace）

```
/plugin marketplace add justmaocom/doufu
/plugin install doufu@doufu
```

### OpenAI Codex（Plugin Marketplace）

```bash
codex plugin marketplace add justmaocom/doufu
codex plugin add doufu@doufu
```

### Agent Skills CLI

```bash
npx skills add justmaocom/doufu
```

### Claude.ai／Claude Desktop

1. 下载本项目，将技能文件夹打包成 ZIP 文件。

   ```bash
   cd skills && zip -r ../doufu.zip doufu
   ```

2. 在 Claude 中选择 **Plugins → Add → Upload plugin**，上传 `doufu.zip`。如果侧边栏显示 **Customize**，请选择 **Customize → Skills → + → Create skill → Upload a skill**。

### 手动安装

将 `skills/doufu` 复制到个人的 Claude 技能目录。

```bash
cp -R skills/doufu ~/.claude/skills/doufu
```

## 使用方法

附上一张照片，然后告诉 Doufu 你想做什么。

> 帮我把这张猫咪照片做成新年斗方红包。

同一张卷尾猫的照片，可以试试不同的构图。

> 做成字构海报。把猫放大，让吉祥话的大字沿着下巴排。

> 换成孔版叠印。保留整只猫，把落款放进尾巴卷起来的空间。

> 想要怀旧一点，像台湾老店的手绘招牌。让吉祥话在猫耳上方排成弧形。

> 换成几何图形。用圆弧画出卷尾，让吉祥话沿着前腿竖排。

Doufu 会一次询问尚未指定的风格、吉祥话与落款。你可以回复吉祥话的编号，或直接输入四个字。如果已有喜欢的吉祥话，也可以在上传照片时一并提供。跳过的选项会采用推荐值，接着 Doufu 会生成并检查图片。

Doufu 默认使用当前农历年。如果你在为下一个春节准备红包，可以直接告诉 Doufu。也可以指定年份或生肖。若无法确认年份，Doufu 会推荐不限定年份的吉祥话与落款。

## 隐私

- 照片会发送给图像模型处理。
- 如果照片中有人物，生成图片前 Doufu 会先请你确认已获得每个人的同意。
- 图像模型会重绘 Logo，结果可能与原始文件有差异。如果品牌规范要求原样使用 Logo，Doufu 就不适合这项用途。

## 目录结构

```text
.
├── .claude-plugin/
│   ├── plugin.json          # Claude Code 插件清单
│   └── marketplace.json     # Claude Code 插件市场清单
├── .codex-plugin/
│   └── plugin.json          # OpenAI Codex 插件清单
├── .agents/plugins/
│   └── marketplace.json     # OpenAI Codex 插件市场清单
├── docs/styles/              # README 风格示意图
└── skills/doufu/
    ├── SKILL.md             # 技能主流程
    ├── agents/
    │   └── openai.yaml      # Codex 界面信息（显示名称、图标、默认提示词）
    ├── assets/              # 技能与 Codex、Claude 插件共用的透明背景图标
    └── references/
        ├── subjects.md      # 人像、宠物、风景及 Logo 的主体描述
        ├── styles.md        # 风格推荐、媒材与字体
        ├── phrases.md       # 农历年份查询、吉祥话推荐与落款
        └── format.md        # 构图原则
```

## 发布更新

发布新版本时，请将 `.claude-plugin/plugin.json`、`.codex-plugin/plugin.json` 的 `version` 与 `skills/doufu/SKILL.md` 的 `metadata.version` 同步调高至相同版本。

## 许可证

[MIT](LICENSE)
