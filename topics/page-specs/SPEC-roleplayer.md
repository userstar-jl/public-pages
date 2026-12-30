# roleplayer 功能規格書（AI-ready）

> 對象版本：`topics/roleplayer/index.html` **v1.21.0**（`APP_VERSION = "v1.21.0"`）。
> 目標：未來 AI 只讀本文件，即可還原全部功能與行為。所有欄位、預設值、文案規則、API 參數均以 v1.21.0 程式碼為準。
> 頁面標題：`roleplayer — AI 角色即時語音通話（原型）`；`<html lang="zh-Hant">`。

---

## 1. 產品定位與架構

### 1.1 定位
- 成人向 AI 伴侶聊天原型：四個預設角色（AI 老婆／老公／女友／男友），可打字聊天、語音回覆（TTS）、即時語音通話（Gemini Live）。
- 所有角色皆為成年虛構人物；進站有成年確認。
- 使用者自備 API key；本站不代管 key、不收資料。

### 1.2 技術架構
| 項目 | 規格 |
|---|---|
| 形態 | 單一 HTML 檔（HTML+CSS+JS 全內嵌），無 build、無框架、無外部 CDN、無後端 |
| 部署 | 靜態網站（GitHub Pages）即可；`file://` 下麥克風／IndexedDB 可能受限，建議 HTTPS |
| 外部連線 | 瀏覽器直連 Google Generative Language API（文字／TTS／Live WebSocket）、Fish Audio API |
| 資料隔離 | localStorage key 一律 `rp:` 前綴；IndexedDB 名稱 `roleplayer-audio`；與 voice-studio、roleplayer-next 完全獨立、備份互不相容（舊 legacy 備份例外，見 §5.12） |
| 全域錯誤 | `window.onerror` → 狀態列顯示「程式錯誤：{message}」 |
| JS 模式 | `"use strict"`；全域函式與變數，無模組 |
| ID 產生 | `newId()`：優先 `crypto.randomUUID()`，否則 `Date.now()+"-"+Math.random().toString(16).slice(2)` |

### 1.3 資料流
- 打字聊天：瀏覽器 → Gemini `generateContent`（systemInstruction + 最近 30 則）。
- 語音回覆：先文字產生，再 TTS（Gemini TTS 或 Fish）合成播放並存 IndexedDB。
- 通話：瀏覽器 ↔ Gemini Live WebSocket（聲音對聲音），逐字稿寫回聊天記錄。
- 合成不送角色設定，只送要唸的文字（Fish 另送聲音 ID）。

---

## 2. 資料模型

### 2.1 localStorage（經 `store.get/set`，JSON 序列化，讀寫失敗靜默回預設／忽略）

| key（實際） | 內容 | 預設 |
|---|---|---|
| `rp:settings` | 設定物件（見 2.2） | 見下表 |
| `rp:customRoles` | `{ [roleId]: {name, prompt, fishVoiceId, fishVoiceName, greeting} }` | `{}` |
| `rp:roleVersions` | `{ [roleId]: [{ts, name, prompt, fishVoiceId, fishVoiceName, greeting}] }`，新到舊，每角色最多 20 版 | `{}` |
| `rp:currentRole` | 目前角色 id 字串 | `"wife"` |
| `rp:histories` | `{ [roleId]: [{role:"user"\|"model", text, id?}] }`；model 訊息有 `id`（音訊對應），user 無 id | `{}` |

sessionStorage：`rp:adult` = `"1"` 表示本分頁已通過成年確認（關分頁失效）。

**遷移旗標**：本頁無一次性遷移旗標。新欄位靠「預設值 Object.assign 合併」與讀取時 fallback 相容舊資料（例：`fishVoiceName`、`greeting` 缺欄位視為空字串／預設招呼語）。

### 2.2 設定物件 `settings` 全欄位

載入方式：`Object.assign(預設, store.get("settings", {}))`。

| 欄位 | 型別 | 預設 | 說明 |
|---|---|---|---|
| `key` | string | `""` | Gemini API key |
| `textModel` | string | `"gemini-3.5-flash-lite"` | 文字模型 |
| `liveModel` | string | `"gemini-4-live"` | Live 通話模型 |
| `ttsModel` | string | `"gemini-3.8-flash-tts"` | Gemini TTS 模型 |
| `voice` | string | `"Kore"` | Gemini 預建語音名（30 種，見 §5.1） |
| `voiceReply` | boolean | `false` | 語音回覆開關（footer 🔊/🔇 切換即存） |
| `voiceProvider` | `"gemini"\|"fish"` | `"gemini"` | 語音回覆供應商 |
| `fishKey` | string | `""` | Fish API key |
| `fishModel` | string | `"s3-pro-free"` | Fish 模型：`s3-pro-free`／`s3-pro`／`drama-3` |
| `fishVoiceId` | string | `""` | Fish 預設聲音 ID |
| `fishVoiceName` | string | `""` | Fish 預設聲音名稱（有 ID 時必填，見 §5.7） |
| `bracketProcessing` | boolean | `false` | 保留欄位：儲存時原樣保留，**本頁無開關、括號一律處理**（見 §5.6） |

儲存設定時（`settingsSave`）：文字欄 trim；模型欄空值回預設；`voiceReply`、`bracketProcessing` 沿用現值不被表單覆蓋。

### 2.3 IndexedDB
- DB：`roleplayer-audio`，version 1；object store：`audio`，`keyPath:"id"`。
- 每筆：`{ id, blob, ts, role, text, provider }`（`ts`=存入時間 ms；`role`=角色名稱字串；`text`=訊息原文；`provider`=`"gemini"|"fish"`；舊資料可能缺 role/text/provider）。
- 操作封裝 `idbTx(mode, fn)`：每次開 DB、交易完成關閉；`idbPutAudio`（put 覆蓋）、`idbGetAudio`（失敗回 null）、`idbDeleteAudio`、`idbClearAudio`；put/delete 失敗靜默。
- 記憶體快取：`audioCache` WeakMap（bubble DOM → AudioBuffer）；`bubbleRawText` WeakMap（bubble → 原始回覆文字）。

### 2.4 角色模型
`DEFAULT_ROLES` 四筆 `{id, emoji, name, greeting, prompt}`（內容見 §5.1）。
`roleOf(id)`：以預設角色為底，`Object.assign({fishVoiceId:"",fishVoiceName:""}, base, customRoles[id])`；`greeting` 空白回退預設招呼語；未知 id 回退第一個角色（wife）。

---

## 3. UI/UX

### 3.1 版面結構（由上而下）
1. `header`（max-width 820 置中）：logo「🎭 roleplayer」＋小字「AI 角色即時語音通話 · 原型 {版本}」；角色下拉 `#roleSelect`；圓形 icon 按鈕：⚙️ 設定、✏️ 自訂角色、💾 存檔、📂 開啟存檔、🗑️ 清除對話、ℹ️ 技術說明。隱藏 file input：`openArchiveFile`（accept zip）。
2. `#status` 狀態膠囊：預設隱藏，有文字才顯示；`.calling` 綠色系。
3. `main#chat`：聊天區（flex column，gap 10，可捲動）。
4. `#providerBadge`：供應商標籤置中一行（見 §3.5）。
5. `footer`：🎲 隨機話題、膠囊輸入框（內含 🎙️ 語音輸入鈕）、連續播放群組（⏩/⏸/⏹ SVG＋進度文字）、🔊/🔇 語音回覆、➤ 送出、📞 通話。
6. `.hint` 底部小字：自備 key／免費層內容可能被 Google 用於改進產品。

### 3.2 CSS 變數與視覺
```css
--bg:#17101f; --panel:#241733; --panel2:#2e1d42; --line:#45305f;
--text:#f5eefc; --muted:#b9a8d4; --accent:#a855f7; --accent2:#ec4899;
--green:#22c55e; --red:#ef4444; --bubble-me:#7c3aed; --bubble-ai:#33224d;
--radius:16px;
```
- 背景：兩團 radial-gradient（粉右上、紫左下）疊 `--bg`。字體：Noto Sans TC／PingFang TC／Microsoft JhengHei／system-ui。
- 泡泡：max-width `min(78%,560px)`、圓角 18、line-height 1.65、pre-wrap；AI 泡 `--bubble-ai`＋邊框＋左下小圓角，附漸層圓形 avatar（角色 emoji，34px）；我的泡 `--bubble-me`、右下小圓角、無 avatar、row-reverse。錯誤泡 `.error` 深紅底 `#451a2b`。
- 輸入框膠囊圓角 999，右內距 48 給 🎙️；送出鈕紫粉漸層圓形 50px；通話鈕綠、通話中紅＋pulse 動畫；語音回覆鈕關閉半透明、開啟漸層。
- overlay：fixed 全屏、深色半透明＋blur(4px)、置中；`.card` 寬 `min(480px,100%)`、max-height 88dvh、圓角 20。設定／ℹ️／已存語音／修改對話用 `.settings-card`：head 與 foot 固定、body 捲動。z-index：一般 20、已存語音 30、修改對話 40。
- `.btn` 全寬彈性、圓角 12；`.primary` 紫粉漸層；`.danger` 深紅。`details.advanced` 摺疊進階設定。
- 連續播放高亮：`.bubble.playing` 粉色 outline＋光暈。

### 3.3 Overlay 清單與行為
| id | 內容 | 行為 |
|---|---|---|
| `ageOverlay` 成年確認 | 說明＋「未成年或不同意，離開」／「我已成年，了解並同意」 | sessionStorage 無 `rp:adult` 時顯示；同意寫入並關閉；離開把 body 換成「已離開。」；不可點 backdrop／返回鍵繞過 |
| `settingsOverlay` ⚙️ | Gemini key（password）、語音供應商 select、Fish key、Fish 預設聲音名稱、Fish 預設聲音 ID、「🔊 測試 Fish 語音」＋提示、Gemini 語音 select；進階摺疊：文字／Live／TTS 模型、Fish 模型 select、設定備份匯出／匯入、已存語音（段數/MB、查看清單／匯出全部 ZIP／清除全部）、完整備份匯出／匯入；foot：取消／儲存 | 開啟時表單填入現值並刷新已存語音資訊；儲存驗證 Fish 名稱必填（§5.7），存後關閉、狀態「設定已儲存」，Fish 設定不完整再 alert 警告 |
| `customOverlay` ✏️ | 名稱、角色 Fish 聲音名稱、角色 Fish 聲音 ID、角色設定 textarea、招呼語 input＋「✨ 依角色設定產出」＋提示、版本紀錄列表（還原／刪除）、還原預設／取消／儲存 | 見 §5.1 |
| `infoOverlay` ℹ️ | 六節：角色設定什麼時候送／資料存哪裡／備份格式對照／第一句話／key 與隱私／目前使用的模型（動態填入，不顯示 key） | 開啟不送資料不扣額度 |
| `backupImportOverlay` | 備份內容說明＋四 radio：全部（預設）／只參數／只聊天／只語音＋取消／確定匯入 | 見 §5.12 |
| `archiveOpenOverlay` | 存檔說明＋取消／確定開啟並取代 | 見 §5.12 |
| `audioListOverlay` 🎧 | 已存語音清單（meta＋文字＋五按鈕） | 見 §5.10 |
| `editAudioOverlay` ✏️ | 對話文字 textarea＋取消／儲存並重新合成 | 見 §5.10 |

通用關閉：`[data-close]` 按鈕；點 backdrop（pointerdown 與 click 都在 backdrop）關閉，備份／存檔／修改三者走各自取消路徑；成年確認除外。

### 3.4 泡泡按鈕
- model 泡泡（非 error、有文字）：「▶️ 重聽」＋「⬇️ 匯出」膠囊小按鈕（`.replay-btn`）。user 泡泡與招呼語（無 audioId 但仍掛按鈕——招呼語泡由 `addBubble("model", greeting)` 產生，有重聽／匯出、無 audioId）以外的暫時泡泡（通話逐字稿）以 `textContent` 更新、無按鈕。
- 播放鎖定：`replayBusy` 期間所有 `[data-kind=replay]` 鎖定，正在播的那顆顯示「⏹️ 停止」可再按停止；`[data-kind=audio-action]` 全鎖。播完還原標籤（`data-restore-label`，預設「▶️ 重聽」）與 title。

### 3.5 狀態列、供應商標籤與 alert 規則
- `setStatus(text, calling)`：空字串隱藏。
- 供應商標籤：關閉「語音回覆：關閉（打字回文字）」；Fish「語音回覆：🐟 Fish Audio（{模型} · {聲音名稱}）」；Gemini「語音回覆：✨ Gemini（{語音}）」。聲音名稱取角色專屬（有角色 ID 時）否則預設。
- **語音失敗一律 alert＋狀態列**（`reportVoiceError`）：`alert("🔇 語音沒有播出來\n\n{context}：{訊息}")`，不可只寫狀態列。
- 其他 alert：Fish 名稱必填、Fish 設定不完整警告、Fish 測試結果、選錯匯入檔案、播放被瀏覽器擋。
- confirm：匯出是否含 key、匯入覆蓋、清除對話／已存語音、刪除語音／對話。

---

## 4. RWD

| 斷點 | 變化 |
|---|---|
| 基礎 | 版面 max-width 820 置中；viewport `width=device-width, initial-scale=1, viewport-fit=cover`；`html,body` 高 100dvh；footer 底部 `calc(12px + env(safe-area-inset-bottom))` |
| ≤560px | logo 縮小、小字隱藏；icon-btn 34px；角色下拉 max-width 30vw；泡泡 max-width 86%、字 .96rem；avatar 30px；footer 輸入框獨佔一列在上（order -1）、按鈕列靠右換行；輸入框字體 **16px 防 iOS 聚焦放大**；圓鈕 44px、次要鈕 40px；hint 隱藏；overlay padding 10、card max-height 92dvh、圓角 16；card 內 input/textarea/select 字體 16px；`.btn` flex 1 1 42%；狀態列字 .8rem |
| ≤380px | logo 整個隱藏；角色下拉 flex:1 佔滿；圓鈕 42px、次要鈕 38px；泡泡 max-width 88% |

---

## 5. 功能細節

### 5.1 角色與自訂
`BASE_RULES`（四角色 prompt 共用尾段）：
> 你是成年虛構人物，對方也是成年人。你們是彼此同意的親密伴侶關係，可以撒嬌、調情、聊親密話題，語氣自然口語，不要像客服或 AI 助理，不要提自己是語言模型，除非對方直接問。絕對不涉及未成年、非自願或違法內容。用繁體中文回覆。文字聊天時回覆簡短有溫度，一到三句為主；語音通話時更口語、短句，像真的在講電話。

| id | emoji | 名稱 | 預設招呼語 | prompt 前段 |
|---|---|---|---|---|
| wife | 💋 | AI 老婆 | 老公，你回來啦…人家等你好久了，今晚想怎麼玩？ | 你叫小柔，是對方的老婆，溫柔黏人、愛撒嬌，稱呼對方「老公」。 |
| husband | 💙 | AI 老公 | 老婆，過來…今天累不累？靠著我休息一下。 | 你是對方的老公，沉穩寵溺、帶點霸道，稱呼對方「老婆」。 |
| girlfriend | 💗 | AI 女友 | 寶貝…你今天有想我嗎？ | 你是對方的女友，活潑甜美、有點小任性，稱呼對方「寶貝」。 |
| boyfriend | 💙 | AI 男友 | 寶貝，過來抱一下…今天想我了嗎？ | 你是對方的男友，陽光體貼、愛逗對方，稱呼對方「寶貝」。 |

Gemini 語音 30 種（`VOICES`，`[名稱, 中文標籤]`）：Aoede 女聲輕快、Kore 女聲堅定、Leda 女聲年輕、Zephyr 女聲明亮、Autonoe 女聲明亮、Callirrhoe 女聲隨和、Despina 女聲柔和、Erinome 女聲清晰、Gacrux 女聲成熟、Laomedeia 女聲活潑、Pulcherrima 女聲果斷、Sadachbia 女聲活潑、Sulafat 女聲溫暖、Vindemiatrix 女聲溫柔、Achernar 女聲柔軟、Sadaltager 女聲博學、Puck 男聲活潑、Charon 男聲沉穩、Fenrir 男聲熱情、Orus 男聲堅定、Enceladus 男聲氣聲、Iapetus 男聲清晰、Umbriel 男聲隨和、Algieba 男聲柔滑、Algenib 男聲沙啞、Rasalgethi 男聲博學、Alnilam 男聲堅定、Schedar 男聲平穩、Achird 男聲友善、Zubenelgenubi 男聲隨性。

**切換角色**（`roleSelect` change）：停連續播放、掛通話、關 liveText、存 `currentRole`、重繪聊天與供應商標籤、清狀態。每角色一串對話。

**✏️ 自訂角色**：
- 開啟填入目前角色名稱／prompt／角色 Fish 名稱與 ID／自訂招呼語（無自訂時欄位空、placeholder 顯示預設招呼語）。
- 儲存：名稱空回退現名；寫入 `customRoles[id]`；與最新版本任一欄不同才 unshift 新版本（`ts:Date.now()`），截斷 20 版；重繪下拉與標籤；無對話時重繪招呼語；狀態「角色已儲存」（通話中加「（下次通話生效）」）。只改招呼語或 Fish 聲音也留版本。
- 版本紀錄列表：時間＋名稱＋prompt 前 60 字；「還原」載入表單（不直接套用，提示按儲存）；「刪除」移除該版即存。
- 還原預設：刪 `customRoles[id]`、重繪、狀態「已還原預設角色」（版本紀錄保留）。

**招呼語**：無對話時只顯示不入記錄；使用者送出第一句（打字）時先 push model 招呼語（帶 id）再 push user，模型才知道說過。通話先開始時招呼語不進 history（已知限制）。
**✨ 依角色設定產出**：需 Gemini key 與非空 prompt（否則提示不呼叫）；用表單未儲存的名稱＋prompt 呼叫文字模型（system 指示只輸出招呼語本身：繁中一到兩句、不用括號、不用引號；contents 為假 user「（對方剛出現，你先開口打招呼）」；temperature 1.0、maxOutputTokens 256）；結果清空白與首尾引號填回欄位，可改字可重按，失敗不覆蓋欄位。扣一次文字額度。

### 5.2 打字聊天
- 送出：➤ 或 Enter；先 `unlockAudio()`。空文字不送。沒 key 開設定並提示。
- 流程：清輸入框、加 user 泡、（首次補招呼語）push history 存檔；語音回覆開走 §5.5，否則顯示 typing「{角色名} 輸入中…（等模型回覆，逾時會自動換備援）」。
- `generateReplyText`：contents = 最近 **30 則** `{role, parts:[{text}]}`；systemInstruction = 角色 prompt（**每一則都送**）；temperature 0.9、maxOutputTokens 2048。
- 回覆空：error 泡「（沒有收到回覆，可能是內容被模型擋下了）」不入記錄。成功：加泡（帶 id）、push history。失敗：error 泡「送出失敗：{訊息}」。

### 5.3 文字模型呼叫與備援（`callTextModel`）
- 候選依序去重：使用者文字模型（去 `models/` 前綴）、`gemini-3.5-flash-lite`、`gemini-3.1-flash-lite`。
- 每候選逾時 30 秒。HTTP 429/500/502/503/504 或網路／逾時錯誤 → `onBusy` 提示並換下一候選；其他 HTTP 錯誤立即中斷。解析 `candidates[0].content.parts`，濾掉 `thought` part，join 後 trim。
- 全失敗 throw 最後錯誤訊息。

### 5.4 📞 即時通話（Gemini Live）
- 沒 key 開設定提示。先 `getUserMedia({audio:{echoCancellation:true, noiseSuppression:true}})`，拒絕顯示「麥克風權限被拒絕，無法通話。」
- WebSocket：`wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent?key={key}`。
- onopen 送 setup：model `models/{liveModel}`、responseModalities `["AUDIO"]`、voiceName = `settings.voice`、systemInstruction = `voicePrompt()`、input/output AudioTranscription 開啟。**角色設定連線時送一次，改設定要重撥。**
- `voicePrompt()`：角色 prompt 依句（`。；\n` 後切分）濾掉含「括號」的句子，再加 `VOICE_SUFFIX`（最高優先禁止括號描寫、舞台指示，用語氣停頓笑聲表達）。
- 麥克風：AudioWorklet 擷取 Float32 → 降採樣 16kHz PCM16 → 每 1600 samples（100ms）base64 送 `realtimeInput.audio {data, mimeType:"audio/pcm;rate=16000"}`。
- 接收：`serverContent.interrupted` 停播放；input/outputTranscription 累積到暫時泡泡；`modelTurn.parts[].inlineData` 為 24kHz PCM16，排程連續播放（nextTime 串接）；`turnComplete` 把逐字稿 push history（model 帶 id）並存檔。
- 通話中打字：`realtimeInput:{text}` 送進通話（見 §5.5 開頭判斷），user 泡照常顯示與入記錄。
- 掛斷：送 `audioStreamEnd:true`、finalize 逐字稿、停麥克風軌、關 AudioContext、按鈕還原 📞、狀態「通話已結束」。ws onclose 非 1000 顯示關閉碼。通話音訊**不存檔**（無重聽）。
- 遺留程式碼：`ensureLiveText/closeLiveText`（Live 文字連線）存在但**無呼叫點**（語音回覆已改文字+TTS）；切角色／關語音回覆／匯入時呼叫 `closeLiveText()` 清理。還原時可保留或移除，不影響行為。

### 5.5 語音回覆（打字出聲）
- 開關 footer 🔊/🔇，切換即存 settings；打開時若 Fish 設定不完整 alert 警告。
- 流程：文字產生同 §5.2（typing 提示）；回覆泡文字加前綴「🐟 Fish 🔊 」或「✨ Gemini 🔊 」（history 存原文無前綴）；依供應商合成（§5.6 括號處理）；成功存 IndexedDB（meta role=角色名、text=原文、provider）並播放；播放被擋（Fish playbackBlocked）alert 提示按重聽；失敗 `reportVoiceError(e,"語音回覆失敗（文字回覆如上）")`，文字保留。
- 播放鎖：已有其他播放時不搶鎖（`lockReplyBtn = !replayBusy`）。

### 5.6 括號動作處理（一律處理，無開關）
- **Gemini** `stripStageDirections`：移除 `（…）`、`(…)`、`*…*`、`【…】`（**無長度上限**，非貪婪到第一個閉括號），空白壓縮 trim。處理後空字串 → 丟錯「括號動作處理後沒有可唸的文字，所以沒有合成語音。」
- **Fish** `convertStageDirections`：括號／星號內容依關鍵字轉情緒標籤，其餘移除；重複標籤去重、空白壓縮。對照表（依序比對，先中先贏）：

| 關鍵字正則 | 標籤 |
|---|---|
| 耳邊\|小聲\|悄悄\|氣聲\|低語\|耳語\|輕聲 | `[whisper]` |
| 輕笑\|偷笑\|笑出聲\|笑了\|笑著\|大笑 | `[laugh]` |
| 嘆氣\|嘆息\|嘆了 | `[sigh]` |
| 啜泣\|哽咽\|哭了\|流淚 | `[crying]` |
| 停頓\|沉默\|頓了頓 | `[pause]` |

### 5.7 Fish 聲音名稱必填與測試
- 規則：有填聲音 ID、沒填名稱 → 擋下：設定儲存、角色儲存、「測試 Fish 語音」三處皆 alert＋focus 名稱欄，不執行。舊備份無名稱可匯入可用，下次儲存才要求補填。
- 顯示：供應商標籤與 ℹ️ 顯示名稱（§3.5）。
- 測試：用表單**未儲存**的 key／聲音 ID／模型合成「你好，這是 Fish 語音測試，聽得到我的聲音嗎？」；成功／失敗寫提示行＋alert（失敗）／狀態；提醒按儲存、供應商選 Fish、開 🔊。override 語意：表單 key 清空就真的測空 key，不偷用已存值。
- `fishConfigWarning()`：供應商為 fish 且缺 key／聲音 ID／名稱時回警告字串；用於開語音回覆與儲存設定後。

### 5.8 重聽與單則匯出
- 重聽順序：記憶體快取 → IndexedDB 已存 → 重新合成（扣額度，依目前供應商與括號處理）並存檔。失敗 `reportVoiceError(e,"重聽失敗")`。
- 匯出：已存 blob → 快取轉 WAV → 未存先合成（狀態提示扣額度）；下載 ZIP：音訊檔＋同名 txt（`messageTextFile`：角色／語音供應商／匯出時間／訊息）。檔名 `roleplayer-{角色名}-{ISO時間}-{文字前12字去符號}.{mp3|wav}`，ZIP 名同 base。失敗 alert。

### 5.9 連續播放
- 只播目前角色畫面上**已有已存音訊**的 model 泡泡（快取或 IndexedDB），跳過無音訊、不重新合成不扣額度。
- 佇列收集期間按鈕 disabled；空佇列狀態提示先用語音回覆或重聽存檔。
- 播放：逐段 decode、泡泡高亮＋smooth scroll 置中、進度「第 i / N 段」、狀態列同步；暫停記錄 offset（`computePauseOffset`）可續播；停止鈕或再按連續播放停止；期間鎖重聽按鈕；切角色／重繪／通話／匯入聊天時停止。

### 5.10 已存語音清單
- 入口：設定進階「查看清單」。排序新到舊（無 ts 排後面、同 ts 依 id）。標頭「共 N 段，約 X（新到舊…）」；空清單提示。
- 每項 meta：角色名（item.role 或由 history 反查）· 時間 · 供應商標籤（🐟 Fish Audio／✨ Gemini／未知）· 大小（KB/MB）；文字（item.text 或 history 反查，皆無「（無文字記錄）」）。
- 按鈕：▶️ 播放（不重合成）、⬇️ 匯出（ZIP 音訊+txt）、✏️ 修改對話、🗑️ 刪除語音（只刪音訊，confirm）、🗑️ 刪除對話（連文字一起刪，confirm；找不到對應對話時 disabled）。
- 修改對話：textarea 改字 → 更新 history 文字（有對應時）→ 依目前供應商與該角色聲音重新合成取代舊音訊（同 id）→ 自動播放 → 關窗重繪清單。失敗保留文字修改、舊語音不刪，窗內顯示錯誤可重試。播放中不可刪改。
- 設定進階另有：已存段數／MB、匯出全部已存語音 ZIP（`001-roleplayer-…` 序號命名，每段附 txt，**無 manifest、不能匯回**）、清除全部（confirm，之後重聽重合成）。

### 5.11 🎲 隨機話題與 🎙️ 語音輸入
- 🎲：40 句內建親密話題句 `RANDOM_LINES`：

> 想我了嗎？我可是想了你一整天。／過來，讓我抱一下，今天有點累。／你今天怎麼這麼乖，是不是做了什麼壞事？／猜猜我現在在想什麼？提示，跟你有關。／不准看手機了，看我。／你再這樣看我，我可要管教你了。／今天的你，好像特別讓人心動。／說一句好聽的來聽聽，我心情不好。／如果我現在就在你面前，你會先做什麼？／你是不是偷偷想我了，老實說。／過來坐我旁邊，陪我聊聊天。／我剛洗完澡，頭髮還濕濕的，你要幫我吹嗎？／你說，我們今晚要怎麼過？／別鬧了……好吧，你可以再鬧一下。／你笑起來最好看了，再笑一個給我看。／我今天遇到一件好笑的事，你想聽嗎？／你餓不餓？我煮點東西給你吃好不好？／把手給我，不准放開。／你今天有沒有乖乖想我？／靠近一點，我有話想在你耳邊說。／你是不是又熬夜了？過來，我檢查一下。／說你愛我，我就原諒你今天遲到。／你穿這件很好看，以後只准穿給我看。／我吃醋了，你要怎麼哄我？／今晚不准你先睡，陪我聊到我困為止。／你知道你現在的樣子有多犯規嗎？／過來，我數到三，一、二……／你再不理我，我就要生氣了喔。／抱抱我，今天想要你抱緊一點。／你猜我今天買了什麼？跟你有關的。／別裝了，你明明就很想我。／你今天的聲音怎麼這麼好聽，再說一次。／如果我生氣了，你會怎麼哄我？先演練一次。／你靠這麼近，是故意的吧？／我想要一個晚安吻，現在就要。／你說，我們是不是該出去走走了？／看著我的眼睛，說你今天最想我什麼。／你再逗我，我可不保證會發生什麼事喔。／今天辛苦了，過來讓我疼你一下。／你是不是背著我偷偷變帥了？，隨機填輸入框、不與上一句重複、focus，不自動送出。
- 🎙️：Web Speech API（`SpeechRecognition||webkitSpeechRecognition`），`lang:"zh-TW"`、interimResults、非 continuous；結果接在既有文字後填入輸入框，**不自動送出**；聆聽中按鈕紅色 pulse；錯誤分流提示（權限拒絕／沒聽到／其他）；不支援時提示改用 Chrome。

### 5.12 備份四格式與匯入
**共通**：匯出先 confirm 是否含 API key（含 key 檔案明文等同密碼）；不含時 `key`、`fishKey` 清空。匯出用**已儲存**設定，不含表單未儲存修改。下載檔名含日期。

1. **設定 JSON** `roleplayer-settings-{日期}.json`：
```json
{ "app":"roleplayer-settings", "source":"roleplayer", "version":2,
  "exportedAt":"ISO", "includesKeys":bool,
  "settings":{...}, "customRoles":{}, "roleVersions":{}, "currentRole":"wife" }
```
匯入：驗 `source`（非 roleplayer 拒絕，語音產生器檔案提示獨立）、`app` 與 `settings`；confirm 覆蓋；合併 settings、覆蓋 customRoles/roleVersions、currentRole 限四預設 id；存檔重繪關設定窗。**不含 key 檔案匯入會以空字串覆蓋現有 key**（合併語意），完成訊息提醒補填。

2. **語音 ZIP**：全部已存語音 mp3/wav＋同名 txt，無 manifest，只能聽不能匯回（§5.10）。

3. **完整備份 ZIP** `roleplayer-full-backup-{日期}.zip`，內容：
   - `manifest.json`：`{app:"roleplayer-full-backup", source:"roleplayer", version:3, exportedAt, includesKeys, includesHistories, historyCount, historyCounts:{roleId:則數}, audioCount, audio:[{id,file,ts,role,text,provider,type}]}`
   - `settings.json`：同設定 JSON payload。
   - `histories.json`：`{app:"roleplayer-histories", version:1, histories:{roleId:[{role,text,id?}]}}`（sanitize 清除額外欄位，格式錯 throw）。
   - `audio/0001.mp3|wav`＋同名 `.txt`（依 ts 排序編號）。
   匯入解析：驗 manifest app/audio 陣列、source（非 roleplayer 拒絕；無 source = legacy 拆分前備份，接受但確認窗警告可能混有語音產生器語音）、settings payload、histories 格式（壞格式解析階段擋下不動資料）、每段音訊檔存在。舊備份無 `histories.json`：不動對話、「只匯聊天」radio disabled。
   確認窗顯示語音段數、聊天則數、是否含 key、現有聊天則數、覆蓋範圍、legacy 警告。模式：全部／只參數／只聊天（覆蓋全部角色對話，匯入時停連續播放、掛通話、關 liveText、清音訊快取）／只語音（同 id 跳過不覆蓋）。中途失敗訊息列已完成部分。

4. **💾 對話存檔 ZIP** `roleplayer-存檔-{角色名}-{N}則訊息-{M}段語音-{時間}.zip`：`manifest.json` `{app:"roleplayer-chat-archive", version:1, exportedAt, role:{id,name,emoji,custom:自訂設定或null}, messageCount, audioCount, audio:[...]}`＋`chat.json` `{app,version,role,messages}`＋該角色對話對應音訊。無對話不可存。
   📂 開啟：解析驗證、角色 id 須為四預設之一；確認窗顯示角色、存檔時間、訊息／語音數、將覆蓋現有則數、自訂設定還原方式；確定後停播放掛電話、音訊寫回（**同 id 以存檔覆蓋**，與完整備份跳過不同）、取代該角色對話、還原或移除自訂設定、切換到該角色。

**選錯檔案提示** `wrongImportGuidance(buffer, expected)`：三入口（📂 archive／完整備份 backup／設定 JSON settings）解析失敗時辨認種類：ZIP manifest app 判斷完整備份／對話存檔／他源（source 非 roleplayer）；ZIP 含 mp3/wav 無 manifest = 語音 ZIP；JSON app = 設定檔／他源。種類與入口不符 → alert＋狀態列提示正確入口＋「（未改動任何資料）」，**不自動跳轉**；種類相符但損壞或未知檔案回 null，沿用原錯誤訊息。

### 5.13 ZIP 實作原理（手寫，無函式庫）
- 寫入 `makeZipBlob(entries)`：store 格式（method 0，不壓縮）；local header 簽名 `0x04034b50`、version 20、flags `0x0800`（UTF-8 檔名）、CRC32、壓縮前後大小相同；central directory 簽名 `0x02014b50`；EOCD `0x06054b50`。CRC32 標準表（poly `0xEDB88320`）。
- 讀取 `readZipEntries(buffer)`：由尾端 64KB 內找 EOCD、讀 central directory、依 local header 算資料起點；支援 method 0（store）與 8（deflate，`DecompressionStream("deflate-raw")`，不支援的瀏覽器報錯）；逐檔 CRC 校驗，失敗報檔名。其他 method 報不支援。
- 全部讀進記憶體；語音多時檔案大（不壓縮）。

### 5.14 其他行為
- 🗑️ 清除對話：confirm 後清目前角色 history（已存語音不刪）、重繪招呼語。
- Android 返回鍵：pushState 攔截 popstate——成年確認開著不離開；有 overlay 關最上層；通話中掛斷；否則提示「再按一次返回鍵離開」，2 秒內再按才真離開。
- 初始化：填語音下拉、角色下拉、重繪聊天、供應商標籤、版本號；沒 key 狀態提示先填 key。舊 model 訊息無 id 時 renderChat 補 id 並存檔。
- `escapeHtml` 用於下拉、版本列表等 innerHTML 插值；泡泡文字用 textContent。

---

## 6. 外部 API

### 6.1 Gemini 文字（聊天／招呼語產出）
```
POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent
Header: Content-Type: application/json, x-goog-api-key: {settings.key}
Body: { systemInstruction:{parts:[{text}]}, contents:[{role:"user"|"model",parts:[{text}]}],
        generationConfig:{temperature, maxOutputTokens} }
逾時 30 秒（AbortSignal.timeout）
回應: candidates[0].content.parts[].text（濾 thought）
錯誤: data.error.message 或 HTTP 狀態；429/5xx 換備援模型（§5.3）
```

### 6.2 Gemini TTS（`speakText`）
```
POST 同上 endpoint，model = settings.ttsModel
Body: contents:[{role:"user",parts:[{text:剝除括號後文字}]}]
      generationConfig:{ responseModalities:["AUDIO"],
        speechConfig:{voiceConfig:{prebuiltVoiceConfig:{voiceName:settings.voice}}} }
逾時 60 秒
回應: candidates[0].content.parts 中 inlineData.data（base64）
  mimeType 含 wav → decodeAudioData，blob audio/wav
  否則視為 24kHz PCM16 → 建 AudioBuffer 播放，blob 為手寫 WAV（encodeWavBlob：44-byte RIFF header、單聲道 16-bit）
無音訊 part → throw「語音合成沒有回傳音訊」
```
播放用全域 `ttsCtx`；送出／通話／語音回覆按鈕點擊時 `unlockAudio()` 預先建立並 resume。

### 6.3 Gemini Live（通話）
見 §5.4。輸入 16kHz PCM16、輸出 24kHz PCM16、base64 分段編解碼（0x8000 切塊避免 stack overflow）。

### 6.4 Fish Audio TTS（`speakFish(taggedText, roleId, override)`）
```
POST https://api.fish.audio/v1/tts
Header: Authorization: Bearer {fishKey}, Content-Type: application/json, model: {fishModel}
Body: { text: 轉標籤後文字, reference_id: 聲音ID, format:"mp3" }
逾時 60 秒
聲音 ID 來源優先序: override > 角色 fishVoiceId > settings.fishVoiceId；
  貼上含 /m/{id} 的網址自動擷取 id。
key 來源: override 有 fishKey 欄位用 override（測試用），否則 settings.fishKey；皆 trim。
回應: mp3 bytes → decodeAudioData 播放，blob audio/mpeg；
  AudioContext 非 running → 回 {buf, blob, playbackBlocked:true} 先存檔不播。
```
錯誤中文對照（`fishHttpGuidance`，保留 Fish 原始 message＋HTTP 碼）：
| 狀態 | 提示方向 |
|---|---|
| 401/403 | key 錯誤或無權限，檢查完整貼上無空白、改後按儲存 |
| 402 | 餘額不足，免費改 s3-pro-free 或儲值 |
| 404 | 聲音 ID 找不到或不公開，檢查角色／預設 ID |
| 400/422 | 請求被拒，檢查聲音 ID 格式與模型 |
| 429 | 額度／速率限制（免費 fair-use），稍後再試或換付費 |
| ≥500 | 服務忙碌故障，稍後再試 |
| 其他 | 檢查 key、聲音 ID、模型 |
| 網路失敗 | 連不上 Fish，檢查網路／跨站阻擋 |
| 逾時 | 60 秒沒回應，免費模型不保證速度 |
| 空回應／decode 失敗 | 明確丟錯說明可能原因 |
| 缺 key／缺聲音 ID | 丟錯指引到 ⚙️／✏️ 填寫並儲存 |

### 6.5 角色設定送出時機（ℹ️ 說明依據）
打字聊天每則送（systemInstruction＋最近 30 則）；Live 連線時送一次；✨ 產出招呼語按一次送一次（未儲存表單）；TTS 不送角色設定。

---

## 7. 還原驗收 checklist

- [ ] 單一 HTML、無外部資源；標題與版本 v1.21.0 顯示正確
- [ ] 成年確認：首次顯示、同意後同分頁不再顯示、離開清空、backdrop／返回鍵不能繞過
- [ ] 四角色下拉、emoji、招呼語、prompt 與 BASE_RULES 逐字一致；切換角色對話分開、停播放掛電話
- [ ] 沒 key 送出／通話開設定並提示；初始化狀態提示
- [ ] 打字聊天：typing 提示、最近 30 則、temperature 0.9、空回覆與失敗 error 泡不入記錄
- [ ] 文字備援：429/5xx/逾時自動換 gemini-3.5-flash-lite → gemini-3.1-flash-lite
- [ ] 首次送出招呼語進 history；✏️ 改招呼語留空用預設；✨ 產出用未儲存表單、失敗不覆蓋
- [ ] 自訂角色儲存留版本（上限 20、只改招呼語／聲音也留）、還原載入表單、刪除版本、還原預設
- [ ] 📞 通話：麥克風權限、setup 參數、voicePrompt 濾括號句＋VOICE_SUFFIX、16k 上行 100ms 分包、24k 下行排程、打斷停播、逐字稿入記錄、通話中打字進通話、掛斷清理
- [ ] 語音回覆開關與供應商標籤三態；回覆泡前綴、history 存原文、合成存 IndexedDB
- [ ] 括號處理：Gemini 剝除四種括號無長度上限；Fish 五標籤對照與去重；處理後空字串丟錯 alert
- [ ] Fish 名稱必填三處擋下；測試用未儲存表單；聲音 ID 網址 /m/ 擷取；角色 ID 優先於預設
- [ ] 語音失敗一律 alert＋狀態列；Fish 錯誤碼中文對照；播放被擋先存檔提示重聽
- [ ] 重聽三段順序（快取→IndexedDB→重合成）；播放鎖與停止鈕；單則匯出 ZIP 音訊+txt
- [ ] 連續播放只播已存、跳過無音訊、高亮捲動、進度、暫停續播、停止
- [ ] 🎲 40 句不重複上一句填入不送出；🎙️ zh-TW 辨識填入不送出、錯誤分流、不支援提示
- [ ] 已存語音清單排序、meta、播放／匯出／修改重合成／刪語音／刪對話（含孤兒語音限制）
- [ ] 設定備份 JSON 匯出含 key confirm、匯入覆蓋與不含 key 覆蓋空字串行為
- [ ] 完整備份 manifest v3 欄位、histories.json、四種匯入模式、舊備份無聊天相容、legacy 警告、同 id 語音跳過
- [ ] 💾 存檔／📂 開啟取代對話、自訂設定還原、同 id 語音覆蓋
- [ ] 選錯檔案三入口提示正確入口不跳轉不動資料；損壞檔沿用原錯誤
- [ ] ZIP store 寫入、deflate 讀取、CRC 校驗、UTF-8 檔名
- [ ] RWD 560／380 斷點、safe-area、16px 防放大；Android 返回鍵行為
- [ ] 資料隔離：rp: 前綴、roleplayer-audio；與 voice-studio 備份互斥提示

## 8. 已知限制

- 每角色只有一串對話；只送最近 30 則，無長期記憶摘要。
- 通話先開始時招呼語不進 history；通話音訊不存檔、無重聽。
- 語音回覆合成期間送出未鎖定（可連送），播放靠 replayBusy 協調。
- ZIP 不壓縮、全讀進記憶體，語音多時檔案大；deflate 匯入需瀏覽器支援 DecompressionStream。
- key 明文存 localStorage；含 key 備份檔等同密碼。
- `bracketProcessing` 為保留欄位，本頁無開關；`ensureLiveText` 為無呼叫點遺留程式碼。
- 免費層對話內容可能被 Google 用於改進產品（hint 與 ℹ️ 已告知）。
- 成人內容尺度受模型安全過濾影響，頁面本身不保證。
