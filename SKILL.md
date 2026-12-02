---
name: codex-pets-zh-tw
description: Use when a Traditional Chinese speaker wants to create, customize, package, or troubleshoot a ChatGPT Desktop Codex Pets electronic pet with minimal technical steps.
---

# Codex Pets 繁中懶人包

## Overview

用繁體中文引導一般使用者建立 ChatGPT Desktop 的 Codex Pets 電子寵物。優先使用官方 Pets / hatch-pet 流程；社群版 codex-pets 只當備援參考，不讓使用者碰 spritesheet、JSON、WebP、路徑或 GitHub 安裝細節。

## Core Rule

使用者看得到的內容要像「懶人包」，不是工程文件。

- 全程使用繁體中文。
- 一次最多問 3 個問題：寵物名字、參考圖片、風格偏好。
- 優先引導 `Settings > Pets > Create your own pet`。
- 若可用，交給官方 hatch-pet / Pets 建立流程完成底層檔案。
- 不要求使用者手動建立資料夾、修改設定檔、處理圖片尺寸或執行指令。
- 除非使用者主動問，避免說 `spritesheet`、`pet.json`、`1536x1872`、`row strip`、`transparent background`。

## Default Flow

When the user wants to make a pet:

1. Ask only for missing essentials:
   - 寵物名字
   - 參考圖片
   - 想要的風格：軟萌、像素、吉祥物、酷帥、手繪、療癒、多巴胺等
2. Give the user a simple prompt they can paste into Codex Pets creation.
3. Tell them to confirm the draft before generating the usable pet.
4. After generation, tell them to return to `Settings > Pets`, press `Refresh`, choose the custom pet, then use `/pet`.

## Prompt Template

Use this style for the paste-ready prompt:

```text
請參考我上傳的圖片，設計一隻 Codex Pets 電子寵物。
名字叫「{寵物名字}」。
風格是「{風格描述}」。
請先給我確認角色設計，不要直接做成最終寵物。
確認後，再幫我做成 ChatGPT Desktop 可以套用的 Codex Pet。
請全程用繁體中文引導我。
```

If the user has no style idea, offer 3 short options:

- 軟萌療癒：圓潤、表情多、像會陪工作的小夥伴。
- 像素遊戲：8-bit / 16-bit 感，適合復古桌機氛圍。
- 品牌吉祥物：乾淨、有辨識度，適合創作者或公司角色。

## Troubleshooting

If the user says they cannot find Pets:

- Confirm they are using ChatGPT Desktop, not web or mobile.
- Ask them to switch to Codex mode.
- Tell them to check `Settings > Pets`.
- If the option is unavailable, say the feature may not be enabled for their current app version or account yet.

If generation is slow:

- Say it is normal for pet generation to take a while because it creates multiple states.
- Avoid promising an exact duration.

If the result looks inconsistent:

- Ask them to revise the draft before finalizing.
- Suggest one concrete change at a time: silhouette, colors, outfit, expression, or accessories.

## Public Explanation

When explaining this skill to a nontechnical audience, use this framing:

"這是繁中懶人版 Codex Pets Skill。你不用懂技術，只要上傳圖片、取名字、選風格，Codex 就會一步步帶你做出自己的電子寵物。"
