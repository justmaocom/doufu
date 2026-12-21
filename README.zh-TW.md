<p align="center">
  <img src="./skills/doufu/assets/doufu-512.png" width="128" height="128" alt="Doufu">
</p>

<h1 align="center">Doufu 斗福</h1>

<p align="center">
  一張圖，斗出你的專屬福氣。
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  <strong>繁體中文</strong> ·
  <a href="./README.zh-CN.md">简体中文</a>
</p>

Doufu 能把人像、寵物照片、風景照或品牌 Logo 設計成專屬的農曆新年斗方紅包圖。它會將方形紅紙轉成菱形，依照照片安排主體和四字吉祥話的位置。「斗福」取斗方的「斗」，加上福氣的「福」。

## 功能

- Doufu 會找出並保留**主體特徵**，例如人物的笑容、貓咪的花紋、地標的輪廓或 Logo 的外形。
- 你可以從年畫、剪紙、燙金、Q 版**四種風格**中挑選，也可以讓 Doufu 依照片推薦。
- **吉祥話**可選當年生肖的諧音祝福、家庭祝福或商務賀詞，另可自訂最多 10 個字的落款。圖中文字使用繁體中文。
- Doufu 會依照片中的姿態、視線或輪廓**安排文字與裝飾的位置**。
- 產圖後，Doufu 會**自動檢查**文字、方向、主體特徵與版面，發現問題時最多重試兩次。

## 需求

Doufu 會依序選用第一個可用的產圖方式。

1. 執行環境內建的圖像生成工具。
2. 已登入的 [Codex CLI](https://github.com/openai/codex)。可用 `codex login status` 確認登入狀態，Doufu 會透過 `codex exec` 產圖。
3. 若兩者都無法使用，Doufu 會提供完整提示詞。請將提示詞和照片一起交給 ChatGPT 或其他支援參考圖的圖像工具。

## 安裝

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

1. 下載本專案，將技能資料夾打包成 ZIP 檔。

   ```bash
   cd skills && zip -r ../doufu.zip doufu
   ```

2. 在 Claude 選擇 **Plugins → Add → Upload plugin**，上傳 `doufu.zip`。若側邊欄顯示 **Customize**，請選擇 **Customize → Skills → + → Create skill → Upload a skill**。

### 手動安裝

將 `skills/doufu` 複製到個人的 Claude 技能目錄。

```bash
cp -R skills/doufu ~/.claude/skills/doufu
```

## 使用方式

附上一張照片，然後告訴 Doufu 你想做什麼。

> 幫我把這張貓咪照片做成新年斗方紅包。

Doufu 會一次詢問尚未指定的風格、吉祥話與落款，跳過的選項會用預設值，接著產圖並檢查。

## 隱私

- 照片會送到圖像模型處理。
- 如果照片中有人物，產圖前 Doufu 會先請你確認已取得每個人的同意。
- 圖像模型會重繪 Logo，結果可能與原始檔有差異。若品牌規範要求原樣使用 Logo，Doufu 就不適合這項用途。

## 目錄結構

```text
.
├── .claude-plugin/
│   ├── plugin.json          # Claude Code plugin 清單
│   └── marketplace.json     # Claude Code marketplace 清單
├── .codex-plugin/
│   └── plugin.json          # OpenAI Codex plugin 清單
├── .agents/plugins/
│   └── marketplace.json     # OpenAI Codex marketplace 清單
└── skills/doufu/
    ├── SKILL.md             # Skill 主流程
    ├── agents/
    │   └── openai.yaml      # Codex 介面資訊（顯示名稱、圖示、預設提示）
    ├── assets/              # Skill、Codex 外掛與 Claude 外掛共用的透明底圖示
    └── references/
        ├── subjects.md      # 人像／寵物／風景／Logo 的主體描述
        ├── styles.md        # 四種風格
        ├── phrases.md       # 吉祥話與落款（每年更新）
        └── format.md        # 構圖原則
```

## 每年維護

只有 [phrases.md](skills/doufu/references/phrases.md) 含年份相關內容，包括生肖、干支、春節日期與預設落款。每年更新後，請將 `.claude-plugin/plugin.json`、`.codex-plugin/plugin.json` 的 `version` 與 `skills/doufu/SKILL.md` 的 `metadata.version` 同步調高至相同版本，已安裝的使用者才能收到更新。

## 授權

[MIT](LICENSE)
