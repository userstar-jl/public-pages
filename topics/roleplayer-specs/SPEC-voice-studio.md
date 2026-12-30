# 語音產生器（voice-studio）功能規格書

> AI-ready 規格：未來實作者（人或 AI）只讀本文件，即可還原 v1.6.2 的全部功能與行為。
> 基準版本：`APP_VERSION = "v1.6.2"`（2026-12-30）。單一檔案 `topics/voice-studio/index.html`，約 1,838 行。
> 語言：介面繁體中文（台灣用語），`<html lang="zh-Hant">`。

---

## 1. 產品定位與架構

### 1.1 定位

- 「打一段文字，直接產生語音」的工具頁。沒有聊天、沒有角色、沒有通話。
- 使用者自備 API key：Gemini（TTS）或 Fish Audio（二選一為目前供應商）。
- 產生結果留「產生紀錄」清單，可重聽、匯出、複製文字、刪除；音訊存本機瀏覽器，重聽不重扣額度。

### 1.2 架構

| 項目 | 規格 |
|---|---|
| 形態 | 單一 HTML 檔，內嵌 CSS + JS（`"use strict"`），無框架、無建置、無外部資源（無 CDN、無字型載入） |
| 後端 | 無。純靜態頁面，瀏覽器直接 `fetch` Google / Fish Audio |
| 部署 | 靜態 hosting 即可（現行 GitHub Pages `topics/voice-studio/`） |
| 資料存放 | localStorage（`vs:` 前綴）＋ IndexedDB（`voice-studio-audio`），全部在使用者瀏覽器 |
| key 存放 | 明文存 localStorage；呼叫時由瀏覽器直送供應商，不經本站 |
| 全域錯誤 | `window.addEventListener("error")`：把 `e.message` 寫進狀態列「程式錯誤：…」 |

### 1.3 與 roleplayer 的獨立性（重要）

- 2026-12-29 起與 roleplayer 完全獨立：localStorage 前綴 `vs:`（roleplayer 是 `rp:`）、IndexedDB 名 `voice-studio-audio`（roleplayer 是 `roleplayer-audio`）。設定、語音池、備份互不相容。
- **一次性遷移（拆分時）**，實作必須保留：
1. localStorage：若 `vs:migratedFromRp` 不存在，且 `vs:` 下 `settings`、`voiceStudioItems`、`customRoles`、`roleVersions`、`currentRole` 全為空，則把對應 `rp:` 值複製過來；寫入 `vs:migratedFromRp = JSON {at: ISO時間, copied: boolean}`。失敗不刪舊資料，狀態列顯示錯誤，重新整理再試。
2. IndexedDB：若 `vs:audioMigratedFromRp` 不存在，把 `roleplayer-audio` 的 `audio` store 全部項目複製到 `voice-studio-audio`（同 id 已存在跳過）；若舊 DB 不存在（用 `indexedDB.databases()` 檢查）直接寫旗標 `copied:0`。完成寫 `vs:audioMigratedFromRp = JSON {at, copied: 數量}`；複製 >0 時狀態列提示。失敗同上保留舊資料。
3. 遷移是 async（`audioMigrationReady` Promise）；匯出語音、完整備份匯出、已存語音清單渲染前要 `await audioMigrationReady`。
- **legacy 備份相容**：拆分前（無 `source` 欄位、`app:"roleplayer-full-backup"`）的舊完整備份仍可匯入，但可能混有 roleplayer 語音，匯入確認視窗必須警告。拆分後 roleplayer 的備份（`source` 不是 `voice-studio`）一律拒絕並提示回 roleplayer 匯入。

---

## 2. 資料模型

### 2.1 localStorage（前綴 `vs:`，值皆 JSON.stringify）

存取封裝：`store.get(k, d)`（parse 失敗回預設）、`store.set(k, v)`（失敗靜默）。

| key（實際前綴後） | 型別 | 用途 |
|---|---|---|
| `vs:settings` | object | 設定物件（見 2.2） |
| `vs:voiceStudioItems` | array | 產生紀錄（見 2.3），新到舊排序 |
| `vs:customRoles` | object | 歷史遺留（遷移與備份帶著走，本頁不使用），預設 `{}` |
| `vs:roleVersions` | object | 歷史遺留，同上 |
| `vs:currentRole` | string | 歷史遺留，預設 `"wife"` |
| `vs:migratedFromRp` | JSON 字串 | 遷移旗標 `{at, copied}` |
| `vs:audioMigratedFromRp` | JSON 字串 | 語音遷移旗標 `{at, copied}` |
| `vs:bracketDefaultOn` | 字串 `"1"` | 括號處理預設開的一次性遷移旗標（見 2.4） |

### 2.2 設定物件 `settings`

載入方式：`Object.assign(預設值, store.get("settings", {}))`（舊設定缺欄位自動補預設）。

| 欄位 | 型別 | 預設 | 說明 |
|---|---|---|---|
| `key` | string | `""` | Gemini API key |
| `textModel` | string | `"gemini-3.5-flash-lite"` | 文字模型（**本頁無用**，見 §6.3） |
| `liveModel` | string | `"gemini-4-live"` | Live 模型（**本頁無用**） |
| `ttsModel` | string | `"gemini-3.8-flash-tts"` | Gemini TTS 模型 |
| `voice` | string | `"Kore"` | Gemini 語音名（30 個，見 §5.2） |
| `voiceReply` | boolean | `false` | 歷史遺留，本頁不使用 |
| `voiceProvider` | `"gemini"\|"fish"` | `"gemini"` | 目前語音供應商 |
| `fishKey` | string | `""` | Fish API key |
| `fishModel` | string | `"s3-pro-free"` | Fish 模型（下拉三選一） |
| `fishVoiceId` | string | `""` | Fish 聲音 ID（可貼網址，合成時擷取 `/m/<id>`） |
| `fishVoiceName` | string | `""` | Fish 聲音名稱；有填 ID 時必填 |
| `bracketProcessing` | boolean | `true` | 括號動作處理開關，預設開 |

### 2.3 產生紀錄 item

```js
{ id: string, // newId()：crypto.randomUUID()，不支援時 Date.now()+"-"+亂數hex
text: string, // 使用者輸入原文（未經括號處理）
provider: "gemini"|"fish",
voiceName: string, // 產生當下的聲音名稱：Fish 用 fishVoiceName，Gemini 用 voice 名
ts: number} // Date.now()
```

- 新增用 `unshift`（最新在最前），立即 `saveItems()`。
- **舊紀錄不回填** `voiceName`：沒有此欄位的舊紀錄顯示時不標聲音名，避免誤導。
- 匯入 sanitize（`sanitizeItems`）：非陣列丟錯；逐筆正規化（id 轉字串、text 非字串→`""`、provider 非 `"fish"` 一律 `"gemini"`、voiceName 非字串→`""`、ts 非有限數字→`null`），過濾掉無 id 者。

### 2.4 一次性遷移：括號處理預設開

- 若 `vs:bracketDefaultOn` 不存在：把 `settings.bracketProcessing` 強制設 `true` 並存檔，寫旗標 `"1"`。
- 之後使用者自行關閉不再強制。

### 2.5 IndexedDB

| 項目 | 規格 |
|---|---|
| DB 名 / 版本 | `voice-studio-audio` / 1 |
| Object store | `audio`，`keyPath:"id"` |
| 記錄欄位 | `{id, blob, ts, role, text, provider, voiceName}`（meta 展開存入） |
| role 值 | 本頁產生的一律 `"語音產生器"`；匯入/遷移的保留原值（可能為空或其他） |
| 操作封裝 | `idbOpen/idbTx(mode, fn)`；`idbPutAudio`、`idbGetAudio`、`idbDeleteAudio` 失敗靜默回 null/undefined；`idbClearAudio` 不吞錯 |

### 2.6 記憶體狀態（不持久化）

- `audioCache: Map<itemId, AudioBuffer>`：重聽快取，避免重複 decode。
- `replayBusy`：播放鎖（同時只播一段）。
- `generatePlaying`：產生後播放中旗標（產生鈕變停止鈕）。
- `pendingBackup`、`pendingEdit`、`editSaving`：匯入/修改流程暫存。
- `ttsCtx`：單一 AudioContext，首次需要時建立，`unlockAudio()` 在使用者手勢時建立/resume。

---

## 3. UI/UX

### 3.1 版面結構（由上而下）

```
header（logo 🎙️ 語音產生器＋小字「打一段文字，直接產生語音 · 原型 vX.Y.Z」｜右：⚙️ 設定、ℹ️ 技術說明 圓形按鈕）
#status（膠囊狀態列，預設隱藏，有文字才顯示）
main（可捲動，max-width 820 置中）
.panel 輸入卡片
label「要唸的文字（括號動作處理預設打開，可在 ⚙️ 設定關閉）」
.input-wrap > textarea#textInput（min-height 130px）＋右下角 🎙️ 語音輸入鈕（.stt-btn）
#providerBadge（目前聲音標籤，見 3.3）
.actions：［清除文字］［🔊 產生語音（primary）］　右側「N 字」字數
h2「產生紀錄」
#items（紀錄列或空狀態）
.hint 底部小字「自備 Gemini／Fish API key，key 只存在你的瀏覽器，合成由瀏覽器直接連供應商。」
```

### 3.2 CSS 變數與視覺

```css
:root{
--bg:#17101f; --panel:#241733; --panel2:#2e1d42; --line:#45305f;
--text:#f5eefc; --muted:#b9a8d4; --accent:#a855f7; --accent2:#ec4899;
--green:#22c55e; --red:#ef4444; --bubble-me:#7c3aed; --bubble-ai:#33224d;
--radius:16px;
}
```

- 背景：`--bg` 上疊兩個 radial-gradient 光暈（右上粉 `rgba(236,72,153,.28)`、左下紫 `rgba(168,85,247,.30)`）。
- 字體：`"Noto Sans TC","PingFang TC","Microsoft JhengHei",system-ui,sans-serif`。
- 高度 `100dvh`，body flex column，main 捲動。
- primary 按鈕：紫→粉漸層 `linear-gradient(135deg,var(--accent),var(--accent2))`；danger 按鈕深紅底 `#451a2b`。
- 圓角：卡片 20px、紀錄列 16px、輸入框/按鈕 12px、狀態列與小按鈕膠囊 999px。
- overlay：全屏固定、`rgba(10,6,18,.72)`＋`backdrop-filter:blur(4px)`，卡片 `width:min(480px,100%)`、`max-height:88dvh`。
- 設定類彈窗用 `.settings-card`：標題（card-head）與底部按鈕（card-foot）固定，中間 card-body 捲動。
- z-index：一般 overlay 20、已存語音清單 30、修改對話 40。

> 註：CSS 含一批聊天頁遺留樣式（`.row/.bubble/.avatar/#chat/#callBtn/#diceBtn` 等），本頁 DOM 不使用；還原時可保留或移除，不影響功能。

### 3.3 供應商標籤 `#providerBadge`

格式：`目前聲音：<標籤>　括號處理：開／關（打什麼唸什麼）（切換請到 ⚙️ 設定）`

- Fish：`🐟 Fish Audio（<fishModel> · <fishVoiceName>）`，無名稱時省略 ` · 名稱`。
- Gemini：`✨ Gemini（<voice>）`。
- 設定儲存、匯入設定後呼叫 `updateProviderBadge()` 更新。

### 3.4 產生紀錄列 `.item`

- meta 行（小字 muted）：`🐟 Fish／✨ Gemini`＋（有 voiceName 時 `（名稱）`）＋` 🔊 `＋本地時間 `toLocaleString("zh-TW",{hour12:false})`。
- 文字區：原文，`pre-wrap` 保留換行。
- 按鈕列（`.replay-btn` 膠囊小按鈕，依序）：
1. `▶️ 重聽`（`data-kind="replay"`）：有快取/存檔直接播，沒有重新合成。
2. `⬇️ 匯出`：下載 ZIP（音訊＋同名 txt）。
3. `📋 複製對話`：複製原文到剪貼簿，成功按鈕短暫變 `✅ 已複製`（1.5 秒）＋狀態列；剪貼簿 API 失敗時退回隱藏 textarea＋`execCommand("copy")`，再失敗 alert 提示手動複製。
4. `🗑️ 刪除對話`（`data-kind="audio-action"`）：confirm（顯示前 30 字）後刪紀錄＋音訊＋快取。
- 空狀態：「還沒有產生過語音。打一段文字，按「🔊 產生語音」試試。」

### 3.5 Overlay 清單

| id | 標題 | 內容與行為 |
|---|---|---|
| `settingsOverlay` | ⚙️ 設定 | 見 3.6 |
| `infoOverlay` | ℹ️ 技術說明 | 五節：合成時送什麼／資料存哪裡／備份格式對照／key 與隱私／目前使用的模型（動態顯示供應商、TTS 模型、Fish 模型、括號處理，不顯示 key）。打開不送資料、不扣額度 |
| `backupImportOverlay` | 📦 完整備份匯入 | 顯示包內容摘要＋四個 radio 匯入模式（全部/只參數/只產生紀錄/只語音）＋取消/確定 |
| `audioListOverlay` | 🎧 已存語音清單 | 見 §5.7 |
| `editAudioOverlay` | ✏️ 修改對話 | textarea 改文字，儲存後重新合成取代舊語音 |

- 關閉方式：`data-close` 按鈕、點 backdrop（pointerdown 與 click 都在 backdrop 才關，防選字誤關）。`backupImportOverlay` 點 backdrop 走取消路徑（清 pendingBackup＋狀態訊息）；`editAudioOverlay` 走取消路徑（合成中不關）。
- Android 返回鍵：載入時 `history.pushState`；`popstate` 時若有 overlay 開著，關最上層並再 pushState；沒有 overlay 時第一次顯示「再按一次返回鍵離開。」，2 秒內第二次才真的 `history.back()`。

### 3.6 設定彈窗欄位（依序）

1. 說明段落（key 只存瀏覽器、申請連結 aistudio.google.com/apikey）。
2. Gemini API key（password，placeholder `AIza…`）。
3. 語音供應商 select：`gemini` Gemini 語音／`fish` Fish Audio 語音。
4. Fish Audio API key（password，placeholder `sk-fish-…`）。
5. Fish 聲音名稱（text，label 註明「填聲音 ID 時必填」，placeholder「例如：御姐風」）。
6. Fish 聲音 ID（text）。
7. `🔊 測試 Fish 語音` 按鈕＋提示行 `#fishTestHint`。
8. 語音 select（Gemini 30 語音，`名稱（中文標籤）`）。
9. 括號動作處理 checkbox＋說明（預設打開；Fish 轉標籤、Gemini 剝除）。
10. 進階設定 `<details>` 摺疊區：
- 文字模型、Live 語音模型、語音回覆合成模型（TTS）三個 text input（前兩者無用，見 §6.3）。
- Fish 模型 select：`s3-pro-free`（免費）／`s3-pro`（付費）／`drama-3`（付費，戲劇感）。
- 設定備份：匯出設定（JSON）／匯入設定（JSON）＋隱藏 file input。
- 已存語音：儲存空間資訊行＋查看清單／匯出全部已存語音（ZIP）／清除全部已存語音（danger）。
- 完整備份：完整備份匯出／完整備份匯入＋隱藏 file input。
11. 底部固定：取消／儲存（primary）。

- 開啟設定時把目前 settings 填回表單、重置測試提示、更新儲存空間資訊。
- 儲存：trim 所有文字欄位；模型欄位空白回退預設；寫回 settings 並存檔、更新 badge、關彈窗、狀態列「設定已儲存」。
- Fish 聲音名稱必填檢查：有 ID 無名稱時 alert 擋下並 focus 名稱欄位（儲存與測試都檢查）。
- 儲存後若供應商是 Fish 但 key/ID/名稱缺漏，alert 警告設定不完整（`fishConfigWarning`）。

### 3.7 狀態列與 alert 規則

- 狀態列 `#status`：`setStatus(text)` 有文字顯示膠囊、空字串隱藏；`calling` 參數加綠色樣式（本頁幾乎不用）。
- **語音失敗一律跳 alert**（不能只寫狀態列，否則看起來像沒聲音）：`reportVoiceError(err, context)` 顯示 `🔇 語音沒有播出來\n\n<context>：<err.message>` 並同步寫狀態列。產生、重聽、匯出、修改重合成失敗都走此路徑（修改失敗有專屬 alert，見 §5.7）。
- 播放被瀏覽器擋（AudioContext 非 running）：音訊已合成先存檔，alert 提示按重聽播放。
- 破壞性操作（刪紀錄、刪語音、清全部、匯入覆蓋）一律 `confirm`；匯出是否含 key 用 `confirm` 二選一。
- 選錯匯入檔案：alert＋狀態列提示正確入口，不自動跳轉、不動資料（見 §5.9）。
- 初始化狀態提示：供應商 Fish 缺 key、或 Gemini 缺 key 時，狀態列提示先到設定填寫；遷移錯誤優先顯示。

---

## 4. RWD

| 斷點 | 變化 |
|---|---|
| 預設（>560px） | 版面 max-width 820 置中；輸入卡片 padding 18；產生鈕 `flex:1 1 180px` 與清除鈕、字數同列 |
| ≤560px | logo 小字隱藏、字級.98rem；頂欄按鈕 34px；泡泡類遺留樣式縮小；main padding 8/10；panel padding 14、圓角 16；`#textInput` 字級 **16px**（防 iOS 聚焦自動放大）、min-height 110；actions 靠右、產生鈕獨佔整列排最前（`order:-1`）、其他按鈕 `flex:1 1 42%` 換行；字數不靠右推；hint 隱藏；overlay padding 10；card padding 16、max-height 92dvh、圓角 16；卡片內 input/textarea/select 字級 16px；`.btn` `flex:1 1 42%`；狀態列寬 `calc(100% - 20px)` |
| ≤380px | logo 整個隱藏；圓鈕再縮（42/38px）；語音輸入鈕 30px |

- viewport：`width=device-width, initial-scale=1, viewport-fit=cover`。
- safe-area：footer（遺留樣式）`padding-bottom: calc(12px + env(safe-area-inset-bottom))`，手機版 10px。
- 彈窗高度用 `dvh`（88dvh／手機 92dvh），避免行動瀏覽器工具列遮擋。

---

## 5. 功能細節

### 5.1 產生語音流程（`#generateBtn`）

1. 播放中（`generatePlaying`）再按＝停止播放（`stopActivePlayback`）。
2. `replayBusy` 時提示先停止或等播完。
3. `unlockAudio()`；文字 trim 後空白→狀態提示＋focus 輸入框。
4. 缺 key/ID 檢查：Fish 缺 key 或聲音 ID、Gemini 缺 key → 開設定彈窗＋狀態提示，不合成。
5. 按鈕變 `⏳ 合成中…` 並 disable，`replayBusy=true`，鎖住所有重聽/刪除類按鈕。
6. `synthesize(text)`（見 5.3/5.4）。成功後：
- 建 item（voiceName 記當下聲音名）`unshift`＋存檔；音訊存 IndexedDB（meta role `"語音產生器"`）；快取 AudioBuffer；重繪紀錄。
- 播放被擋：alert 提示按紀錄重聽。
- 正常：按鈕變 `⏹️ 停止播放` 可按停，`waitPlayback` 等播完（時長＝buffer.duration）。
7. 失敗：`reportVoiceError`，文字保留在輸入框。
8. finally 還原按鈕與鎖定。

- 清除文字鈕：清空輸入、字數歸零、focus。字數即時更新（`input` 事件，`N 字`，含空白的原始長度）。

### 5.2 Gemini 語音清單（30 個，固定陣列 `VOICES`）

女聲 16：Aoede 輕快、Kore 堅定、Leda 年輕、Zephyr 明亮、Autonoe 明亮、Callirrhoe 隨和、Despina 柔和、Erinome 清晰、Gacrux 成熟、Laomedeia 活潑、Pulcherrima 果斷、Sadachbia 活潑、Sulafat 溫暖、Vindemiatrix 溫柔、Achernar 柔軟、Sadaltager 博學。
男聲 14：Puck 活潑、Charon 沉穩、Fenrir 熱情、Orus 堅定、Enceladus 氣聲、Iapetus 清晰、Umbriel 隨和、Algieba 柔滑、Algenib 沙啞、Rasalgethi 博學、Alnilam 堅定、Schedar 平穩、Achird 友善、Zubenelgenubi 隨性。

### 5.3 合成分流 `synthesize(text)`

- provider 依 `settings.voiceProvider`（非 `"fish"` 一律 gemini）。
- 先 `processTextForSpeech` 括號處理；處理後空字串丟錯「處理後沒有可唸的文字（括號動作被全部剝除了）」。
- Fish→`speakFish`，Gemini→`speakText`。回傳 `{buf: AudioBuffer, blob, playbackBlocked?}`，且**合成函式內直接開始播放**（呼叫端用 `waitPlayback` 等播完）。

### 5.4 括號動作處理

開關關閉：原文原封不動送出（打什麼唸什麼）。
開關打開，依供應商：

**Fish `convertStageDirections`**：把 `（…）`、`(…)`、`*…*` 段落依關鍵字轉情緒標籤，不符合者整段移除：

| 關鍵字（正則） | 標籤 |
|---|---|
| 耳邊／小聲／悄悄／氣聲／低語／耳語／輕聲 | `[whisper]` |
| 輕笑／偷笑／笑出聲／笑了／笑著／大笑 | `[laugh]` |
| 嘆氣／嘆息／嘆了 | `[sigh]` |
| 啜泣／哽咽／哭了／流淚 | `[crying]` |
| 停頓／沉默／頓了頓 | `[pause]` |

- 標籤前後加空白；連續重複同標籤合併為一個；多餘空白收斂、trim。
- 注意：**無長度上限**（正則 `[^）]*` 不限字數，長括號也整段處理）；不處理 `【…】`。

**Gemini `stripStageDirections`**：移除 `（…）`、`(…)`、`*…*`、`【…】` 全部段落，空白收斂、trim。同樣無長度上限。

- 產生紀錄與匯出 txt 存的永遠是**原文**，處理只發生在送出合成的那份文字。

### 5.5 Fish 聲音名稱必填與測試

- 必填規則：`fishVoiceId` 非空且 `fishVoiceName` 空 → 儲存與測試都 alert 擋下＋focus 名稱欄。
- 舊備份無名稱照樣匯入、照樣能用；下次儲存才要求補填。
- 測試鈕：用表單**未儲存**的 key/ID/模型合成「你好，這是 Fish 語音測試，聽得到我的聲音嗎？」並播放；override 語意：表單 key 清空就真的測空 key（不偷用已儲存值）。成功/失敗寫提示行，失敗另 alert；成功提醒記得按儲存、供應商要選 Fish。
- 聲音名稱顯示處：供應商標籤、ℹ️ 目前模型、紀錄 meta、已存語音清單 meta、匯出 txt「聲音名稱：」行、完整備份 audio meta。

### 5.6 🎙️ 語音輸入（STT）

- 用瀏覽器 `SpeechRecognition || webkitSpeechRecognition`；不支援時點按鈕狀態列提示改用 Chrome。
- 設定：`lang:"zh-TW"`、`interimResults:true`、`continuous:false`。
- 行為：點按開始聆聽（按鈕變紅脈動 `.listening`、狀態列「聆聽中…」），再點停止；辨識結果（final＋interim）即時填入輸入框，保留原有文字（baseText＋空白）；結束 focus 輸入框並提示確認後再按產生；字數在點擊後 300ms 更新。
- 錯誤：`not-allowed/service-not-allowed` 提示麥克風權限；`no-speech` 提示沒聽到；`aborted` 靜默；其他顯示錯誤碼。不扣供應商額度。

### 5.7 已存語音清單與單段操作

入口：設定→進階→查看清單。渲染前 `await audioMigrationReady`。

- 排序：新到舊（ts 大→小）；無有效 ts 排後面；同序以 id 字串排序。標頭顯示共 N 段、總大小（`formatAudioSize`：<1MB 顯示 KB 取整、≥1MB 顯示 MB 兩位小數）。
- 每列 meta：`角色（或來源未知） · 時間（或時間未知） · 供應商（🐟 Fish Audio／✨ Gemini／未知）＋（聲音名） · 大小`；文字區（無文字顯示「（無文字記錄）」灰字）。文字來源優先音訊 meta，其次以 id 對照產生紀錄。
- 按鈕依序：`▶️ 播放`（播存檔不扣額度）、`⬇️ 匯出`（ZIP）、`✏️ 修改對話`、`🗑️ 刪除語音`（只刪音訊、紀錄保留，confirm）、`🗑️ 刪除對話`（紀錄＋音訊一起刪；找不到對應紀錄時 disable＋`data-orphanDisabled`，播放鎖解除時不誤啟用）。
- 修改對話：開 `editAudioOverlay` 填目前文字；儲存時先更新紀錄文字/provider/voiceName 並重繪，再用目前供應商重新合成、覆寫 IndexedDB 同 id、自動播放、關彈窗、重繪清單。合成失敗：文字修改保留、舊語音不刪，彈窗內顯示錯誤＋alert，可修正再按儲存重試。合成中取消鈕 disable、點 backdrop 不關；儲存鈕播放中變停止鈕。
- 播放鎖：`lockReplayButtons` 鎖所有 `[data-kind="replay"]` 與 `[data-kind="audio-action"]`；正在播的那顆不鎖、顯示 `⏹️ 停止` 再按即停（`stopActivePlayback` 停 source、清 timer/resolve）；播完 `unlockReplayButtons` 還原標籤（`data-restore-label`）與 title。
- 儲存空間資訊（設定內）：`目前存了 N 段，約 X.XX MB。清除後重聽舊回覆會重新合成、扣一次額度。`
- 清除全部已存語音：confirm 後清 IndexedDB＋快取（紀錄文字保留）。

### 5.8 匯出格式

**單段匯出 ZIP**（紀錄列或清單列）：音訊檔＋同名 `.txt`。
- 檔名 `audioFilename`：`voice-studio-<role>-<ISO時間去符號>-<文字前12字去特殊字元與空白>.<mp3|wav>`（blob type 含 mpeg→mp3，否則 wav）。
- txt 內容 `messageTextFile`：
```
角色：<role>
語音供應商：Fish Audio／Gemini／原值
聲音名稱：<voiceName> ← 有才出現此行
匯出時間：<本地時間>
（空行）
訊息：
<原文，或「（此音訊存檔時未記錄訊息文字，且聊天記錄中已找不到對應訊息）」>
```
- 紀錄列匯出時若無存檔：先合成（扣一次額度）存檔再匯出；有快取但無存檔時用 `bufferToWavBlob`（單聲道 16-bit WAV）。

**全部已存語音 ZIP**：每段 `NNN-<audioFilename>`＋同名 txt，依 ts 舊到新編號（3 位數）。只能聽、不能匯回。

**設定備份 JSON**：檔名 `voice-studio-settings-YYYY-MM-DD.json`。
```json
{ "app":"voice-studio-settings", "source":"voice-studio", "version":1,
"exportedAt":"ISO", "includesKeys":bool,
"settings":{...}, "customRoles":{}, "roleVersions":{}, "currentRole":"wife"}
```
匯出前 confirm 是否含 key；不含時 `key`、`fishKey` 清空。匯入：驗證 `source`（非 voice-studio 拒絕）與 `app`（接受 `voice-studio-settings` 或舊 `roleplayer-settings`，但 source 檢查在前）；confirm 覆蓋後合併 settings、寫回三個遺留欄位、更新 badge、關設定彈窗。不含 key 的檔案匯入後狀態列提醒補填。**注意**：匯入不含 key 的檔案會以空字串覆蓋現有 key（settings 整包合併）。

**完整備份 ZIP**：檔名 `voice-studio-full-backup-YYYY-MM-DD.zip`，內含：
- `manifest.json`：
```json
{ "app":"voice-studio-full-backup", "source":"voice-studio", "version":3,
"exportedAt":"ISO", "includesKeys":bool, "includesItems":true,
"itemCount":N, "audioCount":M,
"audio":[{ "id","file":"audio/0001.mp3","ts","role","text","provider","voiceName","type"}]}
```
- `settings.json`：同設定備份 payload 但 `version:2`（`buildSettingsPayload`）。
- `items.json`：sanitize 後的產生紀錄陣列。
- `audio/NNNN.<mp3|wav>`（4 位數編號，ts 舊到新）＋同名 `.txt`（messageTextFile 格式）。
- 匯出前同樣 confirm 是否含 key；audio meta 的 text/role/voiceName 會用產生紀錄補齊缺漏。

**完整備份匯入**：
1. 解析 ZIP（見 5.10），驗證 manifest/settings（legacy 規則見 §1.3）；`items.json` 存在才解析，格式壞在解析階段擋下不動資料；舊備份無 items.json → 匯入不動現有紀錄，「只匯產生紀錄」radio disable＋半透明。
2. 確認視窗顯示：語音段數、紀錄筆數（或舊備份說明）、是否含 key、目前紀錄筆數、覆蓋範圍說明、legacy 警告。
3. 模式：`both` 全部（預設）／`settings` 只參數／`items` 只產生紀錄（覆蓋全部）／`audio` 只語音。
4. 語音匯入：同 id 已存在跳過，只新增；完成狀態列列出各部分結果（參數/紀錄/新增與跳過段數）。

### 5.9 選錯檔案提示 `wrongImportGuidance(buffer, expected)`

兩個匯入入口（設定 JSON、完整備份）解析失敗時辨認檔案種類；種類與入口不符才回提示，種類相符但損壞回 `null` 沿用原錯誤。提示一律 alert＋狀態列，**不自動跳轉、不動資料**，尾加「（未改動任何資料）」。

| 辨認結果 | 判斷依據 | 提示方向 |
|---|---|---|
| roleplayer 💾 對話存檔包 | ZIP manifest `app:"roleplayer-chat-archive"` | 回 roleplayer 按 📂 |
| roleplayer 完整備份 | manifest `source` 非 voice-studio | 回 roleplayer 完整備份匯入 |
| 本頁完整備份 | manifest app 為 voice-studio/roleplayer-full-backup | 改到完整備份匯入入口 |
| 語音 ZIP | ZIP 內有 mp3/wav 且無 manifest 判定 | 只能聽，還原請用完整備份 |
| roleplayer 設定檔 | JSON `source` 非 voice-studio | 回 roleplayer 匯入設定 |
| 本頁設定 JSON | JSON `app:"voice-studio-settings"` | 改到匯入設定入口 |

### 5.10 ZIP / CRC 原理（手寫，無函式庫）

- **寫入 `makeZipBlob`**：store 格式（method 0，不壓縮）。每檔寫 local header（簽名 `0x04034b50`、version 20、UTF-8 旗標 `0x0800`、CRC32、壓縮/未壓縮大小相同、檔名長度），再寫 central directory（`0x02014b50`，含 local offset），最後 EOCD（`0x06054b50`，檔數、目錄大小與 offset）。檔名 UTF-8 編碼。
- **CRC32**：標準查表法（多項式 `0xEDB88320`，初始 -1、結尾取反）。
- **讀取 `readZipEntries`**：從尾端往前找 EOCD（最多回溯 64KB＋22），依 central directory 逐檔定位 local header 取資料；支援 method 0（store）與 method 8（deflate，用 `DecompressionStream("deflate-raw")`，瀏覽器不支援時丟中文錯誤）；逐檔 CRC 校驗，失敗丟錯指名檔案；目錄/內容損壞、不完整、不支援壓縮方式都有中文錯誤訊息。
- 全部讀進記憶體處理；語音多時檔案大（store 不壓縮，約等於音訊總量）。

### 5.11 WAV 編碼

`encodeWavBlob(int16, sampleRate)`：44-byte RIFF/WAVE header、PCM format 1、單聲道、16-bit。Gemini 回傳 raw PCM 時以 24000Hz 包裝；`bufferToWavBlob` 取第 0 聲道、clamp [-1,1]×32767。

---

## 6. 外部 API

### 6.1 Gemini TTS（`speakText`）

```
POST https://generativelanguage.googleapis.com/v1beta/models/<ttsModel>:generateContent
Headers: Content-Type: application/json, x-goog-api-key: <settings.key>
Body: { contents:[{role:"user", parts:[{text: <處理後文字>}]}],
generationConfig:{ responseModalities:["AUDIO"],
speechConfig:{ voiceConfig:{ prebuiltVoiceConfig:{ voiceName: <settings.voice>}}}}}
Timeout: AbortSignal.timeout(60000)
```

- model 名去掉開頭 `models/` 前綴並 `encodeURIComponent`。
- 回應取 `candidates[0].content.parts` 中第一個 `inlineData.data`（base64）；無音訊丟錯「語音合成沒有回傳音訊」。
- mime 含 wav：base64 解碼後 `decodeAudioData`，blob `audio/wav`。
- 否則視為 24kHz 16-bit PCM：`int16FromBase64`（小端序）建 AudioBuffer 播放，blob 為包裝後 WAV。
- HTTP 錯誤：取 `data.error.message`，無則 `HTTP <status>`，直接丟錯（無中文對照表）。

### 6.2 Fish Audio TTS（`speakFish`）

```
POST https://api.fish.audio/v1/tts
Headers: Authorization: Bearer <fishKey>, Content-Type: application/json, model: <fishModel>
Body: { text: <處理後文字>, reference_id: <voiceId>, format: "mp3"}
Timeout: AbortSignal.timeout(60000)
```

- voiceId 若貼的是網址，擷取 `/m/<id>` 部分。
- 缺 key／缺聲音 ID 在發請求前丟中文錯誤。
- 網路錯誤：逾時（TimeoutError/AbortError）→「Fish 合成逾時（60 秒沒回應）…」；其他→「連不上 Fish Audio（…）」。
- HTTP 錯誤：解析回應 JSON 的 `message`/`error`（或原文前 120 字），錯誤訊息＝`Fish 合成失敗：<訊息>（HTTP <status>）\n<中文指引>`，指引對照 `fishHttpGuidance`：

| status | 中文指引要點 |
|---|---|
| 401 / 403 | key 錯誤或無權限，檢查完整貼上、無多餘空白，改好按儲存 |
| 402 | 餘額不足；免費改 `s3-pro-free` 或儲值 |
| 404 | 聲音 ID 找不到或不公開 |
| 400 / 422 | 檢查聲音 ID 格式與模型選擇 |
| 429 | 額度/速率限制（免費 fair-use），等一下或換付費 |
| ≥500 | 服務忙碌或故障，等一下再試 |
| 其他 | 檢查 key、聲音 ID、模型 |

- 回傳空音訊丟錯；decode 失敗丟錯（附 bytes 數，提示 ID/模型可能不對）。
- 播放被擋（AudioContext 非 running）：回傳 `{buf, blob, playbackBlocked:true}` 先存檔。
- 成功狀態列「🐟 Fish 播放中」；合成中「🐟 Fish 合成中…」。

### 6.3 無用欄位註明

`textModel`、`liveModel`、`voiceReply`、`customRoles`、`roleVersions`、`currentRole` 為與 roleplayer 共用程式碼的遺留：設定畫面仍顯示文字/Live 模型欄位並存檔、備份帶著走，但本頁**從不呼叫**文字或 Live API。還原時保留欄位與儲存行為即可，不需實作對應功能。設定說明段落寫「文字與通話都由瀏覽器直接連 Google」亦為遺留文案。

---

## 7. 還原驗收 Checklist

- [] 單一 HTML、無外部資源；標題「語音產生器 — 打字直接產生語音（原型）」；logo 顯示版本號。
- [] 首次開啟（有 rp: 舊資料）完成 localStorage＋IndexedDB 一次性複製，之後兩邊獨立；旗標正確寫入。
- [] 括號處理預設開；舊設定一次性切開，之後關閉不再強制。
- [] 輸入文字→產生：Gemini 與 Fish 各能合成、自動播放、紀錄新增在最前、meta 含聲音名與時間、badge 正確。
- [] 產生中按鈕狀態、播放中可停止、其他重聽鈕鎖定、播完還原。
- [] 缺 key/ID 時開設定彈窗提示，不發請求。
- [] 括號處理：開時 Fish 轉五種標籤、Gemini 剝除（含、**）；關時原文送出；全括號文字丟錯跳 alert。
- [] Fish 名稱必填：儲存與測試都擋；測試用未儲存表單值；錯誤碼中文指引正確。
- [] 語音輸入：Chrome 可辨識填入、保留原文字、錯誤提示；不支援瀏覽器有提示。
- [] 紀錄列四鈕：重聽（存檔不扣額度、無存檔重合成）、匯出 ZIP（音訊＋txt 含聲音名稱行）、複製對話（含 fallback）、刪除對話（confirm、連音訊刪）。
- [] 已存語音清單：排序、大小、播放、匯出、修改重合成（含失敗保留舊語音）、刪語音、刪對話、孤兒紀錄按鈕 disable。
- [] 清除文字、字數即時更新。
- [] 設定備份 JSON 匯出/匯入（含 key 選擇、覆蓋語意、roleplayer 檔拒絕）。
- [] 全部語音 ZIP 匯出（編號＋txt）；清除全部已存語音。
- [] 完整備份匯出：manifest v3＋settings.json＋items.json＋audio/ 編號檔；匯入四模式、舊備份無 items 不動紀錄、legacy 警告、同 id 語音跳過。
- [] 選錯檔案六情境提示正確入口、不跳轉、不動資料。
- [] ZIP：store 寫入可被一般解壓工具開啟；讀取支援 deflate、CRC 校驗擋損壞檔。
- [] ℹ️ 五節內容與動態模型顯示正確。
- [] RWD：560/380 斷點、16px 防放大、92dvh 彈窗、safe-area。
- [] Android 返回鍵先關彈窗、連按兩次離開；點 backdrop 關彈窗不誤關。
- [] 語音失敗一律 alert＋狀態列；播放被擋先存檔再提示。

## 8. 已知限制

1. 無後端、無跨裝置同步；資料只在單一瀏覽器，清除網站資料即遺失，靠備份搬家。
2. 備份 ZIP 為 store 不壓縮且全讀進記憶體；語音多時檔案大、低階裝置可能吃力。
3. 長文字不分段合成，單次請求送出；供應商長度/額度限制直接反映為錯誤。
4. 無用量統計；重聽無存檔、匯出無存檔、修改重合成都會再扣一次額度。
5. Gemini 錯誤訊息直接顯示供應商原文，無中文對照（Fish 有）。
6. 語音輸入依賴瀏覽器 SpeechRecognition（實際上 Chrome 系），語言固定 zh-TW。
7. 設定畫面含無用的文字/Live 模型欄位（遺留），易誤解。
8. （v1.6.2 已修）已存語音清單「匯出」曾引用未定義變數 `known`，現改用空字串。
9. 匯入不含 key 的設定/完整備份會以空字串覆蓋現有 key（合併語意），需重新填寫。
10. 完整備份匯入語音同 id 跳過，不提供覆蓋選項；紀錄匯入則整包覆蓋。
