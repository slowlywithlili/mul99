---
name: mul99
description: 乘乘熱氣球（Chengcheng Hot Air Balloon）— 給小一到小三的九九乘法練習網頁遊戲，單一檔案 index.html，部署在 GitHub Pages。Use this skill before touching anything in ~/personal/mul99 — editing index.html, changing any on-screen Chinese copy, adjusting game rules or coin economy, writing or running tests, rebuilding the 注音 subset font, or pushing/deploying. 六條硬規則寫在這裡；各主題的細節在 ~/personal/mul99/notes/*.txt，用到才讀。
---

# 乘乘熱氣球 開發規約

| | |
|---|---|
| 程式碼 | `~/personal/mul99/index.html` — **單一檔案**，CSS / JS / SVG 全部內嵌，約 365 KB |
| 線上 | https://slowlywithlili.github.io/mul99/ |
| repo | `slowlywithlili/mul99`，分支 `main`，GitHub Pages 自動部署（約 30 秒）|
| 測試 | `~/personal/mul99-tests/`，`./run.sh` 跑完整矩陣（26 支）|
| 細節筆記 | `~/personal/mul99/notes/*.txt`（見最後一節）|
| 使用者 | 「利利寫生活」，一人開發，自己在真機上實測。用**繁體中文**溝通與回覆 |

受眾是**六到八歲的小孩**。任何決定有疑慮時，判準是「七歲看得懂嗎？」「這樣講會不會讓他覺得被罰？」

---

## 一、動工前必讀的六條硬規則

### 1. 全站不用 emoji

每個符號都是**手繪的內嵌 SVG**（`ICON` 表、`ic('name')`）。文案要用符號走 `MK_IC` / `mk()` 查表，
**不要直接輸出 emoji 字元**。使用者在需求裡寫 emoji（「歡迎回來🎉」）的意思是「這裡要一個這種感覺的符號」，
去 `ICON` 找或新畫一個。

### 2. 改到任何畫面上的中文字 → 一定要重建注音字型

字型是從 index.html 出現過的漢字 subset 出來的，漏字就掉字。

```bash
OLD=$(for d in /private/tmp/claude-*/*/*/scratchpad; do [ -x "$d/fontenv/bin/python3" ] && echo "$d" && break; done)
cd ~/personal/mul99
$OLD/fontenv/bin/python3 make-font.py \
  $OLD/fontdl/BpmfGenSenRounded-M.ttf $OLD/fontdl/BpmfGenSenRounded-B.ttf
```

- 目前 **1235 字**（2026-12-10）。**重建完要比對新舊字集，「消失」那一欄永遠要是空的。**
- `$OLD` 是更早 session 的暫存區，**隨時會被清掉**；清掉就自己重建，不用問人。
- 注音**不是 `<ruby>`**，是 Unicode 變體選擇子畫進字形裡。`nozy` 不會讓注音消失，
  它只是讓多音字拿不到選擇子、退回預設讀音——**那段字裡有破音字就不能加 `nozy`**，
  要去 `zhuyin.txt` 的 `[詞]` 區補讀音。
- 指令全文、比對腳本、重建 venv 的步驟 → `notes/文案字型與版面.txt`

### 3. 給小孩的文案：六條審定標準

每一句玩家看得到的字都要同時過這六關。**改任何一句之前先對一遍。**

| 標準 | 具體做法 |
|---|---|
| 簡短好讀、六歲看得懂 | 一句一件事；不用「首次通關」「熟練度」「賺取」這種大人詞 |
| 符合兒童心理學 | 不用「死」「失敗」「錯」；卡住要講成「正常的事」 |
| 成長型心態 | 誇**努力和方法**，不誇聰明和結果；**不預言結果**；不評價人 |
| 正向語言 | 錯誤訊息一律用「慢慢來」開頭；斷掉不歸零、改說「歡迎回來」 |
| 刪贅字贅句 | 同一個意思只留一句 |
| 標點要正確 | **標題不加句號**；敘述句結尾一定要有 `。`／`！`／`？` |

不算敘述句、不加句號的：按鈕、標籤、貼紙和場景名稱、狀態列、難度短詞、對話泡泡、`PRAISE` 的歡呼句。

再三條：玩家看得到的字寫「**不熟**」不寫「答錯」；**給大人的小字不受此限**（標點一樣要對）；
**當下的驚嘆**（「答對了！」）可以留，**對未來的保證**（「下次就會答對」）和**對人的評價**（「你好厲害」）不可以。

改文案時順手刪掉多餘和重複的句子——使用者每次都會要求這件事。

### 4. 解說句一律放在標題下面

小孩的視線由上往下，解說擺在最底下等於沒寫。全站「怎麼玩」都放進標題下那塊 `helper()`。
底下只留狀態、不留說明。**一個畫面只留一句灰字**：提示句出現時要*取代*說明句，不要疊第二行。

### 5. 存檔是不可信輸入

`localStorage` 跟著 origin 走，同一個 GitHub Pages origin 下**別人的頁面也寫得進來**。
每個欄位白名單驗證（`fixPlayer` / `fixP` / `okSave`），玩家名字顯示前一定 `esc()`。
新增欄位要 `blankPlayer()` 和 `fixPlayer()` **兩邊都加**。**全站沒有備份／還原功能。**

### 6. 推送要用 `ppmonkeyLiao` 這個 gh 帳號

**使用者已授權助理直接推（2026-11-25：「之後也都直接推」），不用再問。**

```bash
gh auth status | grep -A1 ppmonkeyLiao      # 要看到 Active account: true
cd ~/personal/mul99 && git push origin main
```

作用中帳號變成 `dcardphilipliao` 時**助理自己切不了**（會被權限分類器擋），要請使用者自己打：
`! gh auth switch -u ppmonkeyLiao && git push origin main`

---

## 二、標準改動流程

1. 改 `index.html`（腳本批次替換時**每條都加 assert**，整批成功才寫檔）
2. 動到畫面上的中文字 → **重建注音字型**
3. `cd ~/personal/mul99-tests && ./run.sh` → 全部要綠
4. 本輪新行為 → **補一支回歸測試**，而且要先驗證「把改好的地方改回去會紅」
5. 需要時截圖目視確認
6. 更新 `README.md` 或對應的 `notes/*.txt`，要寫**為什麼**，不只寫改了什麼
7. commit（中文、條列）→ push → **驗證線上**

驗證線上用 Python 比對關鍵字串，**不要用 shell 的 grep 吃中文變數**（zsh 會丟 `character not in range`）。

---

## 三、細節在哪（第二層，用到才讀）

`~/personal/mul99/notes/`：

| 檔 | 什麼時候讀 |
|---|---|
| `index-地圖與已定案設計.txt` | **動手改 index.html 之前**。想「改回去」某個設計之前一定要讀 |
| `金幣經濟.txt` | 改任何跟金幣有關的數字之前（改一個會連動轉蛋成本）|
| `測試與-headless-chrome.txt` | 寫測試、或看不懂測試結果 |
| `七個遊戲.txt` / `catch-me.txt` / `補氣站.txt` | 改某個遊戲的規則或難度 |
| `畫面與視覺.txt` | 改畫面、配色、首頁排版、音效 |
| `貼紙轉蛋與攤子.txt` | 加貼紙、改轉蛋成本、改攤子任務 |
| `文案字型與版面.txt` | 改畫面上的中文字（重建字型的完整指令在這）|
| `給大人的說明.txt` | 改「給大人的說明」那一頁 |
| `分享存檔與更新.txt` | 改 title／og／預覽圖，或擔心更新弄壞紀錄 |
| `待討論與待辦.txt` | 開新一輪。歷次進度看 `git log` |

---

## 四、回報與溝通

- **用繁體中文回覆。**
- 問「你覺得適合嗎／給我一點意見」時要給**明確建議和理由**，不要只列選項。建議「不要做」可以，但要給替代方案。
- 回報症狀（「沒有金幣跑出來」）時**先找根因再改文案**——很可能是規則壞了，不是說明不清楚。
- 改完要說：commit hash、線上驗證結果、測試矩陣狀態。數字用量出來的，不要用估的。
