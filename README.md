# 乘乘熱氣球｜給初學孩子的九九乘法遊戲

給小朋友背熟九九乘法表的網頁小遊戲，主題是熱氣球嘉年華。
全部程式都在一個 `index.html` 裡，不需要安裝或編譯。

- 線上：https://slowlywithlili.github.io/mul99/
- 受眾：**六到八歲的小孩**。每個決定的判準都是「七歲看得懂嗎？」
- 七個遊戲：這是幾乘幾、翻翻樂、乘法實戰家（含比快挑戰）、配對消消樂、尋寶找數字、彩虹貪食蛇、Catch me!
- 全站標注音、不用 emoji（每個符號都是手繪 SVG）、固定白天模式、沒有廣告也沒有外部追蹤

## 執行

直接用瀏覽器打開 `index.html` 即可。

部署到 GitHub Pages：推到 repo 後，在 Settings → Pages 選擇從 `main` 分支根目錄發布。

遊戲本體全部在 `index.html` 裡；根目錄另外的 `icon.svg`、`icon-180/192/512.png`、`manifest.webmanifest`
只是「加到主畫面」用的圖示，拿掉也不影響遊戲。

重出圖示（改完 `icon.svg` 之後）：

```sh
cd <repo 根目錄>
for n in 180 192 512; do
  printf '<!doctype html><meta charset=utf-8><style>html,body{margin:0;width:%dpx;height:%dpx;overflow:hidden;background:#FDFAF0}img{display:block;width:%dpx;height:%dpx}</style><img src="icon.svg">' $n $n $n $n > _r.html
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
    --hide-scrollbars --force-device-scale-factor=1 --virtual-time-budget=2500 \
    --window-size=$n,$n --screenshot=icon-$n.png "file://$PWD/_r.html"
done
rm _r.html
```

（`_r.html` 要跟 `icon.svg` 放在同一層，`<img>` 才找得到圖。）

## 測試

```sh
cd ~/personal/mul99-tests
./run.sh              # 完整矩陣（26 支）
./run.sh r3.html      # 只跑一支
```

`run.sh` 會先跑 `rebuild.py`，把 `tails/*.txt` 接到**當下的** index.html 後面再跑，
所以程式一改直接跑就好。新增測試要把檔名加進 `run.sh` 的 `LIST`，忘了加就是靜靜地不跑。

## 注音字型

字型是從 index.html 出現過的漢字 subset 出來的，**改到任何畫面上的中文字就一定要重建**，
不然漏掉的字在畫面上會變成空格。指令和比對腳本在 `notes/文案字型與版面.txt`。

## 文件放哪

開發規約（六條硬規則、改動流程）在 `.claude/skills/mul99/SKILL.md`——每次開工都會讀，所以刻意壓在 5,000 字內。

各主題的細節在 `notes/`，用到才讀：

| 檔 | 內容 |
|---|---|
| `index-地圖與已定案設計.txt` | index.html 每個東西在哪一行；所有「不要推翻」的設計決定 |
| `金幣經濟.txt` | 金幣怎麼來、每天 14 枚怎麼算、為什麼要自己按一下才入帳 |
| `七個遊戲.txt` | 七個遊戲的玩法、難度、出題規則、尋寶的 17 個場景 |
| `catch-me.txt` | 第七個遊戲的全部設計（速度為什麼寫 px/s）|
| `補氣站.txt` | 錯題隔天回想的機制 |
| `貼紙轉蛋與攤子.txt` | 66 張貼紙、轉蛋機、每日任務、小綠點 |
| `畫面與視覺.txt` | 草原主視覺、配色、首頁氣球、聲音 |
| `文案字型與版面.txt` | 文案審定標準的細節、注音字型重建 |
| `給大人的說明.txt` | 「給大人的說明」那一頁 |
| `分享存檔與更新.txt` | og 預覽圖、SEO、紀錄存在哪裡、更新怎麼送出去 |
| `測試與-headless-chrome.txt` | 測試矩陣各管什麼、Chrome 踩過的坑 |
| `待討論與待辦.txt` | 還沒結論的事項 |

歷次進度看 `git log`。

## 授權與致謝

注音字型來自 [ButTaiwan/bpmfvs](https://github.com/ButTaiwan/bpmfvs)（SIL OFL 1.1）。
製作：利利寫生活。
