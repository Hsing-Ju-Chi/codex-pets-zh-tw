# Codex Pets 繁中懶人包 codex-pets-zh-tw

不用懂技術，上傳圖片、取名字、選風格，就能在 ChatGPT 桌面版的 Codex 做出自己的電子寵物。

這是給一般人用的繁中版 Codex Pets skill。做法參考 ChatGPT 桌面版官方的 Pets 功能，但把圖片規格、檔案格式這些技術細節都藏起來了，你只要準備參考圖、寵物名字和想要的風格，Codex 就會用繁體中文一步步帶你完成角色設計、生成與套用。

介紹頁：https://hsingdaily.com/resources/codex-pets-zh-tw

## 安裝

### 最快的方法：把網址貼給 Codex

打開 ChatGPT 桌面版，切到 Codex，把這段貼進去送出：

```text
請把 https://github.com/Hsing-Ju-Chi/codex-pets-zh-tw 安裝成 skill，放在 ~/.agents/skills/codex-pets-zh-tw/，完成後要有 ~/.agents/skills/codex-pets-zh-tw/SKILL.md。
```

裝好之後如果叫不出來，把 Codex 關掉重開一次。

### 自己裝

會用終端機的話：

```bash
git clone https://github.com/Hsing-Ju-Chi/codex-pets-zh-tw.git ~/.agents/skills/codex-pets-zh-tw
```

不想碰指令：按這個頁面上方綠色的「Code」按鈕 → Download ZIP → 解壓縮，把資料夾改名成 `codex-pets-zh-tw`，放進 `~/.agents/skills/`。

## 怎麼用

裝好之後，上傳參考圖片，再貼這段：

```text
Use $codex-pets-zh-tw to guide me in Traditional Chinese through creating a custom Codex Pet from my images.

我的寵物名字叫：「OO」
我會上傳幾張參考圖。
我想要的風格是：軟萌療癒、像素遊戲、品牌吉祥物，或其他我指定的風格。
```

它會照順序問你三件事：名字、圖片、風格，再帶你做完。

## 出處

阿幸 hsing.daily 製作，免費提供。

- Instagram：[@hsing.daily](https://www.instagram.com/hsing.daily/)
- 資源中心：https://hsingdaily.com
