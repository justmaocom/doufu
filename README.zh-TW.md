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

## 一隻黑貓，十二種風格

<table>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/01-poster.png"><img src="./docs/styles/01-poster.png" alt="黑貓側臉旁，米白粗體吉祥話排成兩欄"></a><br>
      <strong>字構海報</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/02-riso.png"><img src="./docs/styles/02-riso.png" alt="深藍和杏橘網點疊出黑貓的輪廓，落款藏在捲尾裡"></a><br>
      <strong>孔版疊印</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/03-jacquard.png"><img src="./docs/styles/03-jacquard.png" alt="葉形織紋呼應黑貓胸前的白毛"></a><br>
      <strong>提花織錦</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/04-ink.png"><img src="./docs/styles/04-ink.png" alt="枯筆沿著貓尾向左掃開，吉祥話橫排在上方的紅紙留白處"></a><br>
      <strong>留紅水墨</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/05-retro.png"><img src="./docs/styles/05-retro.png" alt="黑貓抬頭望向拱形的手繪招牌字，奶油色筆畫帶著深綠色陰影"></a><br>
      <strong>懷舊招牌</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/06-geometric.png"><img src="./docs/styles/06-geometric.png" alt="圓弧和三角形拼出黑貓的輪廓，直排吉祥話與前腿平行"></a><br>
      <strong>幾何圖形</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/07-crayon.png"><img src="./docs/styles/07-crayon.png" alt="藍紫色蠟筆順著黑貓的毛流塗畫，捲尾上方是兩欄黃色手寫字"></a><br>
      <strong>蠟筆手繪</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/08-clay.png"><img src="./docs/styles/08-clay.png" alt="黑色黏土捲成貓尾，貓掌下方排著立體的米白色吉祥話"></a><br>
      <strong>黏土浮雕</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/09-nianhua.png"><img src="./docs/styles/09-nianhua.png" alt="木刻年畫裡，黑貓腳下的青綠雲紋呼應捲尾，右側是兩欄金黃大字"></a><br>
      <strong>年畫</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/10-papercut.png"><img src="./docs/styles/10-papercut.png" alt="紅紙上剪出一排月牙紋，沿著貓尾繞住「春日」落款"></a><br>
      <strong>剪紙</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="./docs/styles/11-gilded.png"><img src="./docs/styles/11-gilded.png" alt="酒紅紙上以燙金細線勾出貓的側影，旁邊是直排金色吉祥話"></a><br>
      <strong>燙金</strong>
    </td>
    <td align="center" width="50%">
      <a href="./docs/styles/12-chibi.png"><img src="./docs/styles/12-chibi.png" alt="大頭小身的黑貓睜大眼睛，抬頭望向活潑的奶油色手寫字"></a><br>
      <strong>Q 版</strong>
    </td>
  </tr>
</table>

## 功能

- Doufu 會找出並保留**主體特徵**，例如人物的笑容、貓咪的花紋、地標的輪廓或 Logo 的外形。
- 你可以從上方 **12 種風格**中挑選，也可以用自己的話描述想要的效果。沒指定時，Doufu 會依照片從前八款中推薦一款。
- Doufu 會查詢農曆，依當年生肖和照片推薦**三句四字吉祥話**。你可以從中挑選，也可以自行輸入。落款最多 10 個字，圖中文字使用繁體中文。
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

同一張捲尾貓的照片，可以試試不同的構圖。

> 做成字構海報。把貓放大，讓吉祥話的大字沿著下巴排。

> 換成孔版疊印。保留整隻貓，把落款放進尾巴捲起來的空間。

> 想要懷舊一點，像台灣老店的手繪招牌。讓吉祥話在貓耳上方排成弧形。

> 換成幾何圖形。用圓弧畫出捲尾，讓吉祥話沿著前腿直排。

Doufu 會一次詢問尚未指定的風格、吉祥話與落款。你可以回覆吉祥話的編號，或直接輸入四個字。已有喜歡的吉祥話，也可以在傳照片時一併提供。跳過的選項會採用推薦值，接著 Doufu 會產圖並檢查。

Doufu 預設使用目前的農曆年。如果你在為下一個春節準備紅包，可以直接告訴 Doufu。也可以指定年份或生肖。若無法確認年份，Doufu 會推薦不限定年份的吉祥話與落款。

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
├── docs/styles/              # README 風格示意圖
└── skills/doufu/
    ├── SKILL.md             # Skill 主流程
    ├── agents/
    │   └── openai.yaml      # Codex 介面資訊（顯示名稱、圖示、預設提示）
    ├── assets/              # Skill、Codex 外掛與 Claude 外掛共用的透明底圖示
    └── references/
        ├── subjects.md      # 人像／寵物／風景／Logo 的主體描述
        ├── styles.md        # 風格推薦、媒材與字體
        ├── phrases.md       # 農曆年份查詢、吉祥話推薦與落款
        └── format.md        # 構圖原則
```

## 發布更新

發布新版時，請將 `.claude-plugin/plugin.json`、`.codex-plugin/plugin.json` 的 `version` 與 `skills/doufu/SKILL.md` 的 `metadata.version` 同步調高至相同版本。

## 授權

[MIT](LICENSE)
