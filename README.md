# Artifacts

中文 | [English](#english)

這裡收錄可以直接用瀏覽器打開的 HTML 小工具。每個工具都是一個獨立檔案，不用安裝。

**打開清單**：<https://gainshin.github.io/Artifacts/>

## 免演算法健身房

只播自選八個 YouTube 健身頻道。沒有推薦、沒有 Shorts，播完就停。

[打開播放器](https://gainshin.github.io/Artifacts/algorithm-free-gym.html)

- 依類別選片：瑜珈、拳擊、肌力、跑步、舞蹈、皮拉提斯、柔軟度、徒手
- 依長度篩選，也可以自己加影片
- 記錄本週練了多久
- 中文和英文介面

練習紀錄只存在你的瀏覽器裡，換裝置不會同步。廣告由 YouTube 控制，無法關閉。

## 檔案

| 檔案 | 用途 |
|---|---|
| [`index.html`](index.html) | 工具清單 |
| [`algorithm-free-gym.html`](algorithm-free-gym.html) | 健身播放器 |
| [`agent.md`](agent.md) | 教你和 AI 一起做出自己的版本，不需要會設計或寫程式 |

## 在自己的電腦上執行

```sh
git clone https://github.com/gainshin/Artifacts.git
cd Artifacts
python3 -m http.server 8765
```

然後打開 <http://localhost:8765/>。直接點兩下 HTML 檔案，YouTube 影片可能無法播放。

## 新增一個工具

把 HTML 檔案放進這個資料夾，再到 `index.html` 的 `A` 陣列加一筆，中文和英文說明都要寫。

## 授權

程式碼採用 [MIT](LICENSE)，文件（`.md` 檔案）採用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)。YouTube 影片、頻道名稱、字型和開源 skills 屬於各自的作者，不在此授權範圍內。

---

<a id="english"></a>

# Artifacts (English)

[中文](#artifacts) | English

Small HTML tools that open directly in a browser. Each one is a single file with nothing to install.

**Open the list**: <https://gainshin.github.io/Artifacts/>

## Algorithm-Free Gym

Plays only eight hand-picked YouTube fitness channels. No recommendations, no Shorts, and it stops when the video ends.

[Open the player](https://gainshin.github.io/Artifacts/algorithm-free-gym.html)

- Pick by category: yoga, boxing, strength, running, dance, Pilates, mobility and bodyweight
- Filter by length, or add your own videos
- See how long you trained this week
- Chinese and English interface

Your workout log stays in your browser and doesn't sync across devices. YouTube controls the ads, so they can't be turned off.

## Files

| File | What it is for |
|---|---|
| [`index.html`](index.html) | List of tools |
| [`algorithm-free-gym.html`](algorithm-free-gym.html) | The workout player |
| [`agent.en.md`](agent.en.md) | How to make your own version with AI, no design or coding needed |

## Run it on your computer

```sh
git clone https://github.com/gainshin/Artifacts.git
cd Artifacts
python3 -m http.server 8765
```

Then open <http://localhost:8765/>. If you double-click the HTML file instead, YouTube videos may not play.

## Add a tool

Put the HTML file in this folder, then add an entry to the `A` array in `index.html`, with both Chinese and English text.

## License

Code is under [MIT](LICENSE). Documents (`.md` files) are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). YouTube videos, channel names, fonts and open-source skills belong to their own authors and are not covered.
