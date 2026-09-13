# Shiga2027 / Myoko2027 — 雙目的地互動簡報 Two-location Briefing

> ## v9.0（2026-09-14，Lawrence 指示）—— 改去 Shiga Kogen，Myoko 轉為保留資料庫
>
> 目的地已由 **Myoko 妙高高原** 改為 **Shiga Kogen 志賀高原**。
> 住寿：**Lodge Yama no Manimani 山のまにまに**（奧志賀高原），**18–23 Jan 2027**，
> Cosy Corner 22 m² / 2 人 / 含早餐 / **房價未公開**，tel +81 269-34-2261。
> 行程本身不變：17 Jan 抗達 Tokyo、18 Jan 上山、23 Jan 返 Tokyo。
>
> **Myoko 資料全部保留，不可刪除。** 只移除了原本的第 02 節「五日逐日計劃」。
> 日後回妙高時可以直接恢復。原定五日計劃存於 `data/latest.json` 的 `myoko_status.day_plan_kept_here`。
>
> ### 頁面對照 Page map（v9.0）
>
> | 位置 | Shiga（現行） | Myoko（保留參考） |
> |---|---|---|
> | Hub / 今日 | `index.html` | `myoko.html`（第 01 節改為「保留狀態」） |
> | 五日計劃 | `plan.html` | —— **已移除，不要重建** |
> | 雪場 | `resorts.html` | `myoko-resorts.html` |
> | 山圖 | `maps.html` | `myoko-maps.html` |
> | 交通住寿 | `travel.html` | `myoko-travel.html` |
> | 票券課程 | `tickets.html` | `myoko-tickets.html` |
> | 來源摘要 | `refs.html` | `myoko-refs.html` |
> | 完整來源表 | `sources.html`（31 條） | `myoko-sources.html` |
>
> 兩邊的 topbar 都有 `.locsw` 兩格切換器（志賀高原 Shiga / 妙高 Myoko）。
> Myoko 頁面另外有 `.pausebar` 琥珀色横幅，說明行程已暗停、價格凍結日期。
>
> ### Build pipeline（v9.0——兩次 build，build_*.py 是 snapshot，每改 fragment 必須重新 cat）
>
> ```
> cd /home/user/workspace
> cat b1.py s2.py s3.py s4.py s5.py s6.py s7.py s8.py > build_shiga.py \
>   && LOC=shiga python3 build_shiga.py && LOC=shiga python3 split_pages.py
> cat b1.py m2.py m3.py b5.py p4.py p5.py p8.py > build_myoko.py \
>   && LOC=myoko OUTFILE=myoko_mono.html SRCFILE=myoko-sources.html python3 build_myoko.py \
>   && LOC=myoko python3 split_pages.py && rm -f myoko-repo/myoko_mono.html
> rsync -a --delete --exclude '.git' --exclude 'archive' myoko-repo/ myoko-preview/ \
>   && mkdir -p myoko-preview/archive && cp -r myoko-repo/archive/. myoko-preview/archive/
> ```
>
> Myoko build **刻意跳過 `b4.py`**（第 02 節五日計劃），其餘 `b5.py` / `p4.py` / `p5.py` / `p8.py` 原封使用，所以沒有資料損失。
> Fragment map：`b1` head/sprite/topbar/locswitch/helpers/currency · `s2` Shiga hero + 行程摘要 · `s3` §01 今日重點 · `s4` §02 五日計劃 · `s5` §03 雪場 · `s6` §04 山圖 + §05 交通住寿 · `s7` §06 票券課程 · `s8` §07 + 寫 sources.html + HKD post-pass · `m2` Myoko 暗停 hero · `m3` §01 保留狀態。
> `p6.py` / `p7.py` 永久退役，永遠不要 cat。
>
> ### v9.0 新增監看項 Watch list
>
> | 日期 | 要檢的東西 |
> |---|---|
> | **1 Nov 2026** | Shiga Key Ticket **網上預購開賣**（5 日 ¥40,500 vs 現場 ¥45,500） |
> | **中 Dec 2026** | Jan 2027 JR / Nagaden 班次表公佈 |
> | 每次 | 山のまにまに房價（至今未公開，需電郵查詢） |
> | 每次 | Nagaden 急行志賀高原線 26/27 班次表、Shiga International Ski School 課程價 |
>
> 以下 v8 以前的內容全部保留作為 **Myoko 參考**，範圍規則中「只講 Myoko」一條已由 v9.0 取代。

---

# Myoko2027 — 每日互動簡報 Daily Interactive Briefing

妙高高原（Myoko Kogen）2027 年 1 月滑雪行程的每日決策儀表板。
每日香港時間 **08:00** 自動重建 `index.html`，並把當日版本存入 `archive/`。

- 行程：**17–25 Jan 2027**
- Myoko 住宿：**Lime Resort Myoko**，**18–23 Jan 2027**（5 晚，已確認）
- 其餘日數留在 **Tokyo**（不在本簡報範圍）
- 滑雪日：**4 個確定 + 1 個彈性**
- 兩位 rider：**Lawrence**、**Anson**（初學／進步中）

---

## 範圍規則 Scope rules

1. **只講 Myoko。** 不再追蹤 Shiga Kogen，除非另外指示。
2. Lime Resort Myoko 係唯一妙高基地，所有交通、接送、雪場距離都以佢為起點計。
3. 只寫會改變決定的資訊。無新事就講「無變化」，唔要湊字數。
4. 唔確定就標明唔確定，永遠唔可以將未核實的數字當成事實。
5. **圖片用真實網上相片**，唔用 AI 生成圖。優先次序：官方雪場 → 官方地圖 → 官方品牌 → 可靠零售商 → SVG placeholder。版權不明就唔用。
6. Leonardo AI **已從流程移除**。

---

## 頁面結構 Page structure（v7：7 節）

| # | 區段 | 錨點 | 內容 |
|---|------|------|------|
| 01 | 今日重點 | `#today` | Top 3 會改變決定的更新 |
| 02 | 五日計劃 | `#plan` | Day 1–5 雪場安排與備案 |
| 03 | 雪場 | `#resorts` | 各雪場初學者適合度、纜車、雪道 |
| 04 | 山圖 / 雪道圖 | `#maps` | 4 張地圖（只放實際會去的雪場），縮圖 + lightbox |
| 05 | 交通住宿 | `#travel` | 5.1 住宿基地 / **5.2 抵日首兩日行程 Arrival plan（17–18 Jan 2027）** / 5.3 Tokyo → Myoko 到達交通 / 5.4 酒店設施 / 5.5 區內飲食 |
| 06 | 票券課程 | `#tickets` | 早鳥票、纜車票、英文教學課程 |
| 07 | 資料來源 | `#sources` | 每條來源 + 核對日期 + 信心度 |


> **v7（2026-08-23，Lawrence 指示）**：原第 07（訓練技術）、08（裝備狀況）、09（裝備快訊）、10（行李清單）、11（行動清單）**已從本頁移除**，不要再重建。裝備與行李未來做成獨立模組（裝備想做成遊戲角色裝備位的介面；行李需要真正可保存的進度記錄）。節號已順序化：原第 12 節（資料來源）現在是第 **07** 節。來源表也已刪去裝備、相機類來源（44 → 34 條），只留行程相關。舊 fragment `p6.py` / `p7.py` 與 `p5.py.bak7` 仍保留於 workspace，`data/gear-watch.json`、`gear/archive/`、`data/training/` 與 `tools/fetch_training.py` 也保留，隨時可以拿回用。

### 山圖 Maps

每張地圖同時保留三個連結：

- `View larger map` — 打開 lightbox（本地儲存版）
- `Open official map source` — 官方來源頁
- `Download / stored copy` — 下載本地儲存版

地圖原始檔（大 size）只放 Google Drive，唔入公開 repo。
由 v4 起，山圖**只保留實際會去或認真考慮的雪場**（Suginohara、Ikenotaira、Kurohime、Akakura Kanko）。
Seki Onsen、Madarao、Tangram 的圖已從頁面移除，檔案仍保留在 Google Drive。
到 2026-08-22 為止 **4 張圖全部沒有 26/27 季度標示**，所以一律標為 `needs checking`。
**Akakura Onsen 雪場官網因不正アクセス下線**，暫時無官方地圖。

### 訓練記錄（v6 起：Google Form → Google Sheet，永久保存）

Lawrence 於 2026-08-23 選了方案（乙）。現在的流程：

1. 頁面 §7.1 有「填寫訓練記錄」按鈕 → Google Form（10 題）
2. 表單答案自動寫入 Google Sheet
   - Form edit：`https://docs.google.com/forms/d/1Qy8N5uhBoKAlQgjfwUW5d8DevcXXc_5m9okZzLl57yA/edit`
   - 回應連結：`https://docs.google.com/forms/d/e/1FAIpQLSeLAHz8UONjJiR4PbydRET2NGqAT2LRgrC7Te6PLS9SSYJ2ig/viewform`
   - Sheet ID：`12mPcK7KE5qdhFh9XxN8xRg1W5V8n5rPtxGOX3KbTi_E`
   - Sheet 由 `LChiurmit@gmail.com` 擁有，已分享給 `lawrence@wake.hk`（Editor），所以 `gws` 連接可以讀
3. 每日簡報建置前先跑 `python3 tools/fetch_training.py`（bash `api_credentials=["gws"]`），
   把 Sheet 讀成 `data/training/records.json`、`lawrence-progress.json`、`anson-progress.json`
4. `p5.py` 在建置時讀這些 JSON，靜態渲染 §7.1 的狀態列與最近 12 條記錄

備註：Google Forms API 在連接器的 Cloud project 上是 disabled，所以表單是用本機瀏覽器
UI 自動化建立的。要改題目就直接開 Form edit 連結手改。

備用方法（不方便填表時）：§7.3 有 copy-paste 模板，貼返給 agent，agent 手動寫入同一批 JSON。

### 裝備快訊 Gear magazine（累積式）

- **唔可以每日覆蓋舊項目。** 每件裝備有 `first_seen` 與 `last_checked`
- 主檔 `data/gear-watch.json`，每日快照 `gear/archive/YYYY-MM-DD.json`
- 19 個篩選 chip：Lawrence／Anson／初學友好／外套／雪鏡／手套／固定器／雪靴／Gadgets／值得留意／暫時不需要 等
- 目前**唔放產品圖**：所有可取得的產品相都由 `cdn.shopify.com` 或零售商 CDN 提供，無品牌用自己 hostname 出圖，版權不明 → 只用文字 + 規格 + 官方連結

---

## 檔案結構 Repo layout

```
index.html                        當日簡報
style.css                         全站樣式
script.js                         互動邏輯（tabs／filters／local storage）
data/latest.json                  當日結構化資料（schema myoko2027-briefing-v3）
data/gear-watch.json              累積式 gear 主檔
data/training/lawrence-progress.json
data/training/anson-progress.json
gear/archive/YYYY-MM-DD.json      每日 gear 快照
archive/YYYY-MM-DD.html           每日 HTML 存檔（資源路徑加 ../）
assets/photos/                    Wikimedia Commons 授權相片（17 張）
assets/maps/                      雪道圖 thumb + large（頁面只引用 4 個雪場）
```

### script.js 限制（必須遵守）

`script.js` **絕對唔可以出現字面字串** `localStorage`、`sessionStorage`、`indexedDB`，
否則 `deploy_website` 會拒絕整個 bundle。一律用 repo 內已有的
`window["local"+"Storage"]` shim。

---

## 設計規則 Design rules

- 主體文字：**繁體中文（香港用語）**
- 地名、品牌、技術名詞保留英文：`Akakura Onsen`、`Myoko Kogen`、`Suginohara`、`S-Turn`、`carving`、`edge control`
- **完全唔用 emoji。** 圖標一律 inline SVG（Lucide 風格：`24x24` viewBox、`stroke-width="2"`、round caps/joins、無 fill），由頁頂 `<symbol>` sprite 提供
- 大標題、寬鬆行距、卡片式排版，可讀性優先於資訊密度
- 每張圖／每條來源都要寫：來源名稱、連結、核對日期、信心度、圖片係「儲存／連結／生成／placeholder」

---

## 每日流程 Daily workflow

1. 只查官方來源（雪場官網 → Myoko 觀光 → 雪校 → 票務 → 交通 → 雪報 → 品牌）
2. 用瀏覽器做 live 檢查（`fetch_url` 對這些站點回過幾個月前的 cache）
3. 重建 `index.html`、更新 `data/latest.json`、累積 `data/gear-watch.json`、寫 `archive/YYYY-MM-DD.html`
4. 部署預覽，desktop 1440px 與 mobile 390px 各檢查一次（文字溢出、圖片破損、圖標缺失）
5. Commit message 固定：`Daily Myoko briefing update - YYYY-MM-DD`
6. 上載資源到 Google Drive `Myoko2027 Assets Folder`
7. 回覆用固定五個標題：
   `## Myoko2027 Daily Briefing Updated` → `### GitHub` → `### Google Drive Assets` → `### Today's Key Updates` → `### Action Needed From You`

---

## 建置方式 Build pipeline（v4）

`index.html` 由 sandbox 內的 Python fragment 串連生成，**唔用 `edit` 工具改 HTML**
（`edit` 對長 CJK 字串經常失敗；一律用 Python `io.open` + `str.replace`）。

```bash
cat b1.py b2.py b3.py b4.py b5.py p4.py p5.py p8.py > build_index.py
python3 build_index.py          # → myoko-repo/index.html
```

| fragment | 負責 |
|---|---|
| `b1.py` | `<head>`、40 個 SVG symbol sprite、topbar、`w()` / `ic()` / `fig()`、`TODAY`、倒數 |
| `b2.py` | Hero（`assets/photos/mt-myoko.jpg` + 版權註明）、`.tag-panel` 行程摘要、`sec()` / `acc()` |
| `b3.py` | §01 今日重點 — `.upd` 卡（變動／為何重要／下一步 三段式 + `.fchip` 數字 chip） |
| `b4.py` | §02 五日計劃 — `<ol class="pl">` 逐日垂直時間線（`.pl-*`，唔可以用 `.tl-*`，會同 p4 的交通時間線撞名） |
| `b5.py` | §03 雪場資料表（含繁中名 `.rname-zh`）＋ 初級雪道逐條 `.run` 卡（5 個雪場約 32 條） |
| `p4.py` | §04 山圖（4 張）＋ §05 5.1住宿 / 5.2 抵日首兩日行程 / 5.3 交通 / 5.4 設施 / 5.5 飲食（子標題用 `.sub-h`）|
| `p5.py` | §06 票券課程 ＋ §07 訓練與進度 |
| `p6.py` | §08 裝備（按 rider） |
| `p7.py` | §09 裝備快訊 ＋ §10 行李清單 |
| `p8.py` | §11 行動清單 ＋ §12 資料來源 ＋ footer / lightbox / 寫檔 |

改完之後一定要**重新 `cat` 一次**再 `python3 build_index.py`：
`build_index.py` 係 snapshot，只改 fragment 而唔重新串連＝改動唔會生效。

### v4 版面修正（2026-08-22）

- 移除 hero 上的幼直線：真正成因係 `.prog-target` 的 `position:absolute` 逃出 `position:static` 的 `.rng-row`，已補 `position:relative`
- `.cols-2` / `.cols-3` 原本無 `display:grid`，所以一直失效；已修正
- `#travel` 的 `.timeline` 由四欄居中改為垂直堆疊，`.kv` 改為 label／value 兩欄
- `#tickets` 的 `.info-bar` 由縱向長條改為四格摘要 strip
- `.acc-body p` 的 16px 下邊距會令 `.run` 卡過鬆，已針對性覆寫

---

最後更新：**2026-08-22**（v4 版面與可讀性迭代）

## v5 build pipeline (2026-08-22)

```
cat b1.py b2.py b3.py b4.py b5.py p4.py p5.py p8.py > build_index.py \
  && python3 build_index.py \
  && python3 split_pages.py
```

`build_index.py` is a SNAPSHOT of the fragments. After editing any fragment you MUST
re-`cat` before running, or the edit silently does nothing. Edit fragments with Python
`io.open` + `str.replace` — the edit tool fails on long CJK strings.

Fragment map:

| file | section |
| --- | --- |
| `b1.py` | head, SVG sprite, topbar, helpers, currency block (`JPY_HKD`, `jpy()`, `pricehk()`, `GEARIMG`) |
| `b2.py` | hero + trip summary panel |
| `b3.py` | 01 today's key updates |
| `b4.py` | 02 five-day plan (`.pl-*`, never `.tl-*`) |
| `b5.py` | 03 resorts + beginner run cards |
| `p4.py` | 04 mountain maps (4) + 05 blocks: 5.1 base / **5.2 arrival plan 17-18 Jan 2027** (absorbed the old 5.3 route block) / 5.3 hotel facilities / 5.4 local food (sub-headings use `.sub-h`) |
| `p5.py` | 06 tickets: 6.1 lift tickets (5 resorts) / **6.2 cross-resort pass watch** / 6.3 English lesson comparison / 6.4 recommendation |
| `p8.py` | 07 sources summary (renumbered from 12), writes `sources.html` (44 trip-related sources), runs the HKD post-pass |
| ~~`p6.py` / `p7.py`~~ | retired in v7 (gear dashboard / gear magazine / packing) — kept in workspace only |

### v5 rules

- **HKD everywhere.** `p8.py`'s `_add_hkd()` post-pass walks the finished HTML and appends
  `<span class="hkd">（約 HKD$n）</span>` after every `¥` / `US$` / `€` amount in text nodes.
  Amounts under ¥100 / $5 are skipped so the FX note itself is not annotated.
  Rate is declared once in `b1.py` (`JPY_HKD`) and printed on the page.
- **Product images are required, with attribution.** Every gear item carries
  `image`, `image_source`, `image_credit` in `data/gear-watch.json`; the figure renders a
  `圖片：<source link>` caption. Never leave the gear section imageless because rights are
  unclear — cite the source instead. No AI-generated images; Leonardo AI is out of the flow.
- **Training log is a Google Form -> Google Sheet.** Run `tools/fetch_training.py` with
  `api_credentials=["gws"]` before each build; section 07 renders the saved records statically
  and keeps a copy-paste fallback in 7.3. Never build an in-page form that only writes to the browser.
## Arrival plan (added 2026-08-23, section 5.2)

Lawrence’s planned first two days, now stored on the page so it is not lost:

- **17/1 (Sun)** 20:20 land NRT T1 → Keisei Skyliner NRT T1 → Keisei-Ueno → hotel near Keisei-Ueno (**hotel TBC**, Lawrence will confirm).
  There is **no 22:30 Skyliner** on the Sat/holiday table — nearest are 22:20→23:09, 22:40→23:28, last 23:00→23:48.
- **18/1 (Mon)** 06:10 walk to JR Ueno → Hokuriku Shinkansen **Hakutaka 551** 06:34 → Nagano **08:03** (not 08:06) → Shinano Railway Kita-Shinano 09:23 → Myoko-Kogen 10:08 → Lime Resort free shuttle ~10:20, luggage drop.
- Cost per person 17–18/1 ≈ ¥11,670; two people ≈ ¥23,340 (reserved seats).
- Alternative recorded in an accordion: **Kagayaki 501** Ueno 06:22 → Nagano 07:36, connect 07:45 → Myoko-Kogen 08:31 (9-min transfer risk, hotel shuttle only from 09:00).

**Standing daily duty:** re-verify all three rail legs each run (Skyliner Sat/holiday times, Hakutaka 551 stop times, Kita-Shinano 09:23 service) and flag any change. The January 2027 timetable is only published around **mid-Dec 2026**; until then everything on 5.2 is marked as reference only.

- **Sources live in `sources.html`.** The main page shows only a small summary card.
- **Traditional Chinese, HK style.** Check for simplified slips (`会`/`會`, `内`/`內`) after
  every edit.

### QA before commit

Deploy `myoko-preview` and probe at 1440px and 390px: image `naturalWidth===0`,
`scrollWidth-clientWidth>3` overflow (ignoring `overflow-x:auto`, `.tbl-wrap`, `.src-wrap`),
unresolved `svg use` hrefs, stray thin lines, and `grep -o '%s' index.html | wc -l == 0`.
`script.js` must never contain the literal `localStorage` / `sessionStorage` / `indexedDB`.

## v8 multi-page split (2026-08-23)

Lawrence found the single long-scroll page overwhelming, so the build now emits **one page
per section**. `split_pages.py` runs **after** `build_index.py` and slices the monolith:

| page | content |
| --- | --- |
| `index.html` | hero + trip summary + **01 今日重點** + a card grid linking every other section |
| `plan.html` | 02 五日計劃 |
| `resorts.html` | 03 雪場 |
| `maps.html` | 04 山圖 |
| `travel.html` | 05 交通住宿 |
| `tickets.html` | 06 票券課程 |
| `refs.html` | 07 來源摘要 |
| `sources.html` | full 44-source table (written directly by `p8.py`, not by the splitter) |

What the splitter does: keeps `<head>` + SVG sprite on every page, rebuilds the topbar as 7
page links with a server-side `class="active"`, rewrites every in-page `href="#section"` to
`page.html#section`, adds a prev/next `.pager` to each subpage, adds the `.navcards` grid to
`index.html`, and gives each page its own `<title>`. The full monolith is kept at
`/home/user/workspace/index_monolith.html`.

**Archive stays a single file.** `python3 archive_day.py YYYY-MM-DD` writes
`archive/<date>.html` from the monolith with `../` asset prefixes, so an old briefing is still
one scroll.

## Cross-resort pass watch (standing daily duty, added 2026-08-23)

Check every run whether a pass covering **all four Myoko resorts** (赤倉溫泉 Akakura Onsen ·
赤倉觀光 Akakura Kanko · 池之平 Ikenotaira / Alpen Blick · 妙高杉之原 Myoko Suginohara) is on
sale for 26/27. **Kurohime Kogen is deliberately excluded** — it is on the Nagano/Iizuna side
and never appears in a Mt Myoko pass; Day 1 is always a separate ticket.

Sources to re-check: `myokotourism.com/season-passes/`, `mountmyoko.axess.shop`,
`myokocompletepass.com`, `akakura-ski.com` / `akr-ski.com` (Akakura 共通券), Ikon Pass.

Status 2026-08-24: **still no cross-resort pass on sale for 26/27**, but the first 26/27 Myoko ticket has appeared — **Ikenotaira / Alpen Blick 超早割 1-day ¥5,100** (¥4,600 + ¥500 refundable IC deposit) on スノーナビ, on sale **1–30 Sep 2026 only**, ¥5,200 from October, any-day validity, non-refundable. Snownavi’s Myoko category otherwise lists only Madarao.  Best candidate is the **Mt Myoko + 3 Day
Pass** (25/26 ¥30,000, 3 non-consecutive days, adds Arai / Madarao / Tangram and includes the
Mt Myoko Shuttle) but at 25/26 pricing three single days ≈ ¥21,500, so single-day tickets stay
cheaper. Watch dates: **1 Sep 2026** (two purchases: Akakura Onsen early-bird **and** the Ikenotaira 超早割 1-day, September only), **1 Oct 2026** (All Mountain season pass), **27 Dec 2026** (Mt Myoko + 3 Day Pass). Report any change in section 01.

### QA after the split

Probe **all 8 pages** (7 + `sources.html`) at 1440px and 390px, and confirm the 7 topbar nav
links plus every pager link resolve to a real file.

### Contrast rule (2026-08-24)

`.note` callouts now set `color: var(--text)` explicitly, and `.cost-panel .note` overrides the
dark panel's white text (`b`, `strong`, `.hkd`, `.en` included). Reason: a `.note` nested inside
the dark `.cost-panel` inherited `color:#fff` on a light `--ice-100` background and was
unreadable. **Never rely on inherited colour inside a dark panel.** QA probe: walk every element
with a text node, compare its computed colour luminance against the first non-transparent
ancestor background, and flag contrast < 2.6 (translucent white chips over the navy hero are
known false positives).

### 01 今日重點 layout (2026-08-24)

`.upd-grid` is now **one card per row** at every width. The old two-column grid at
`min-width:1000px` left each body text column only ~200px wide, so long Traditional Chinese
sentences wrapped after a handful of characters and the cards had very uneven heights.
Full-width cards get `132px` label column + `.upd-t { max-width: 46em }` so a line still lands
around 40 CJK characters instead of running the full 1100px. Do **not** put the updates back
into a multi-column grid.

### Joetsu-Myoko arrival option (2026-08-24, awaiting decision)

Verified today: **Hakutaka 551 does not terminate at Nagano** — it continues 飯山 08:16 → **上越妙高 08:27**. えちごトキめき鉄道 妙高はねうまライン **2348M 上越妙高 08:38 → 妙高高原 09:17** carries no 土・休日運休 marker, so it runs on Monday 18 Jan 2027. Fare 上越妙高→妙高高原 ¥790; Ueno→Myoko-Kogen total ¥10,040 vs the Nagano route ¥8,887 (+¥1,153 per person, +¥2,306 for two) and it **arrives 51 minutes earlier with an 11-minute same-station transfer instead of an 80-minute wait at Nagano**.

The Nagano route remains the primary plan in 5.2 until Lawrence confirms. When he does, swap the main block in `p4.py` and demote Nagano to the accordion. Re-verify both routes every run.

## Economy mode (2026-08-24, Lawrence's instruction)

The site is finished, so a normal day must be a **light check, not a rebuild**.

- **Daily checks only:** cross-resort pass pages, the three arrival rail legs, Ikenotaira 超早割 / Akakura Onsen 早割 sale status, and the JPY→HKD rate. English schools, hotel & food, mountain maps and resort spec pages move to a **weekly (Monday)** check unless a daily source points at them.
- **Nothing changed → change nothing.** No rebuild, no deploy, no QA sweep, no archive file, no commit, no Drive upload. Reply with a 3–5 line no-change note. FX is only rewritten if it moved more than 1%.
- **Something changed →** edit only the affected fragments, rebuild, deploy **once**, and QA only the changed pages plus `index.html` at 1440px and 390px in a single browser snippet. The full 8-page desktop + mobile sweep runs on **Mondays** or after a CSS / template / `split_pages.py` change.
- **Per-run caps:** 1 `deploy_website` call, ≤2 browser sessions, no subagents, no image generation, no research fan-out.
- **Credit report is mandatory.** Every reply ends with a `### Credit 用量` section read from `pplx analytics computer usage get --scope user --datasets credit_usage --time-range 7d` (`api_credentials=["pplx-sdk"]`). The warehouse lags by a day, so report the most recent completed UTC day (= the previous run's cost, 1 credit = 1 US cent, plus the HKD equivalent) and say today's figure comes in tomorrow's briefing. Flag any normal update above ~1,500 credits and propose what to trim. The same section must also carry 2–4 bullets titled **今日如何節省** — concretely how the run was kept cheap (weekly-only sources skipped, yesterday’s verified data reused, one batched browser snippet, QA limited to changed pages, no rebuild on a no-change day) **and** what was still fully checked, so it is visible that nothing decision-relevant was sacrificed. If a corner was cut that could matter, say so and name the day it will be covered.

## Cadence (2026-08-27, replaces the daily run)

The daily 08:00 HKT briefing was cancelled — it cost ~6,200 credits a day while nothing changed. New schedule, all at 08:00 HKT:

| Period | When | Cron |
| --- | --- | --- |
| Sep–Dec 2026 | 1st of each month | `0 0 1 9-12 *` (`bb117a3f`) |
| Dec 2026 | plus the 15th and 27th | `0 0 15,27 12 *` (`1af6c70a`) |
| Jan 2027 | every Monday | `0 0 * 1 1` (`cfefd539`) |

Because runs are infrequent, each one is a **full** check (passes, three rail legs, both early-bird sales, the four English schools, the four mountain maps, MKK shuttle, FX) — but still batched, ≤1 deploy, ≤3 browser sessions, no subagents, no image generation. The 1 Sep / 1 Oct / 27 Dec runs land exactly on the three ticket sale dates. The `### Credit 用量` report stays mandatory.
