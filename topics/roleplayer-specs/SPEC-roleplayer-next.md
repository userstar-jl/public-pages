# roleplayer-next 功能規格書（AI-ready）

> 基準版本：**v0.18.2**（`APP_VERSION = "v0.18.2"`，2026-12-31 男主角句子庫上站升版 v0.18.0，lineUsage 進備份 v0.18.1，漸進強度加權 v0.18.2）
> 基準檔案：`topics/roleplayer-next/index.html`（單檔，約 3,900 行）＋ `topics/roleplayer-next/data/scripts.json` ＋ `topics/roleplayer-next/data/characters.json` ＋ `topics/roleplayer-next/data/lines.json`（句子庫，2026-12-31 新增，commit `754ac940`）
> 增補說明：句子庫相關章節（§1.2、§2.1、§2.2、§2.5、§2.7、§3.5、§5.16、§7、§8.1）於 2026-12-31 依線上實作增補並驗證，版本由 v0.17.2 升至 v0.18.0（lineUsage 進備份 v0.18.1、漸進強度加權 v0.18.2）；其餘章節原基準為 v0.12.6，v0.12.6→v0.17.2 之間的功能變化尚未全面校對，待另行處理。
> 用途：未來 AI 只讀本文件，即可還原全部功能、UI/UX、RWD、資料格式與外部 API 串接。文案若標「原文」必須逐字照用；prompt 句標「原文」者不得改寫。
> 線上路徑：`https://userstar-jl.github.io/public-pages/topics/roleplayer-next/`

---

## 1. 產品定位與架構

### 1.1 定位

- 「劇本角色聊天」：先選劇本（場景），再用劇本出演角色（或更換 1–3 位角色）開對話；角色以屬性滑桿＋MBTI＋個性描述編譯成 system prompt。
- 支援打字聊天、語音回覆（TTS）、Gemini Live 即時通話、多角色同場、語音產生分頁、長期記憶摘要、用量統計、多文字模型供應商、Fish 聲音庫。
- 含成人向（NSFW）劇本，進站有成年確認。

### 1.2 技術架構

| 項目 | 規格 |
|---|---|
| 形態 | 純靜態頁面，無後端、無框架、無 build step；原生 HTML/CSS/JS，`<script>"use strict"; …</script>` 單檔 |
| 檔案 | `index.html` ＋ `data/scripts.json` ＋ `data/characters.json` ＋ `data/lines.json`（相對路徑） |
| 內建資料載入 | 頁面開啟時 `Promise.all([fetch("data/scripts.json",{cache:"no-cache"}), fetch("data/characters.json",{cache:"no-cache"})])`；任一 `!res.ok` 丟錯「劇本庫資料載入失敗（HTTP {a}／{b}）」，init 捕捉後 alert「📚 劇本庫載入失敗\n\n{msg}\n\n請確認網路後重新整理。」句子庫 `data/lines.json` 在劇本/角色載入後另外 fetch，**失敗不擋站**：`LINES=null`，🎲 骰子自動退回原本 30 句隨機話題（見 §5.16） |
| 使用者資料 | 只存本機瀏覽器：localStorage（`rn:` 前綴）＋ IndexedDB（已存語音）＋ sessionStorage（成年確認） |
| API key | 使用者自備（Gemini、Fish、各 OpenAI 相容供應商），只存 localStorage，瀏覽器直連供應商，不經本站伺服器 |
| 與舊兩頁隔離 | 舊 `roleplayer`（`rp:` 前綴）、`voice-studio`（`vs:` 前綴）資料與備份互不相容；本頁匯入舊頁備份會被擋下並提示（見 §5.14） |
| 語言 | `<html lang="zh-Hant">`，UI 全繁體中文（台灣用語） |
| ID 產生 | `newId() = Date.now().toString(36) + Math.random().toString(36).slice(2,9)` |
| XSS 防護 | 所有動態插入 HTML 的使用者/資料文字經 `escapeHtml`（`&<>"'` → entity） |

### 1.3 啟動流程（init）

1. `$("ver").textContent = APP_VERSION`（logo 小字顯示版本）。
2. `updateVoiceBtn()` → 狀態列「載入劇本庫中…」→ `loadLibraryData()` → 清狀態列；失敗 alert（見上）。
3. `renderChat()`、`updateVoiceBtn()`。
4. 若無可用文字 key（`hasActiveTextKey()` 為 false）：狀態列「先到 ⚙️ 設定填 Gemini API key（或選用其他文字模型供應商），就能打字聊天。」
5. 成年確認：`sessionStorage.getItem("rn:ageOk") !== "1"` 時開 `ageOverlay`。
6. 註冊 Android 返回鍵攔截（見 §3.9）。

---

## 2. 資料模型

### 2.1 內建資料統計（v0.12.6 當下，句子庫欄位為 v0.18.0 增補）

`data/scripts.json`：`{ categories: string[10], scripts: Script[139] }`

- categories 順序：`["男女","老師","專家","家人","公司","生活","政治","個性","職業","NSFW"]`
- 劇本數：九個非 NSFW 分類各 10 部，NSFW 49 部，合計 **139**。
- `adult:true` 共 51 部（NSFW 49 ＋ 男女類 2 部）。
- 有 `greeting` 覆寫 68 部；有 `castIds` 7 部（全部是三人劇本）。
- NSFW 49 部另有句子庫欄位 `tags`／`lineVars`／`intensityCap`（見 §2.2、§2.7）；非 NSFW 劇本無此三欄。

`data/characters.json`：`{ characters: Character[75], mbtiDesc: {16 型: 一句描述} }`

- 角色分類分布：NSFW 22、男女 9、公司 7、老師 6、專家 6、家人 6、生活 5、政治 5、職業 5、個性 4，合計 **75**。
- 全部內建角色 `builtin:true`，欄位齊全（見 2.3）。

### 2.2 Script（劇本）

```jsonc
{
  "id": "s-home-wife",          // string，唯一；慣例 s-*、s-av-*、s-nsfw2-*、s-nsfw3-*
  "category": "男女",            // 必須 ∈ categories
  "title": "下班回家的晚餐",
  "scene": "忙了一天回到家，另一半已經準備好晚餐。",   // 卡片與選角頁顯示的一到兩句場景
  "opening": "場景：晚上七點，…",                     // 進 system prompt 的情境指示（見 2.6）
  "tone": "溫馨",               // 一詞基調，顯示為 tag
  "adult": true,                // boolean；NSFW 分類必須 true
  "characterIds": ["char-wife","char-husband"],  // 候選角色（更換角色清單來源），至少 1 位
  "castIds": ["c-nsfw2-nianci","c-nsfw2-pinyan"], // 選填：寫死出演組合（1–3 位）；無此欄位出演＝characterIds[0]
  "greeting": "（靠過來）寶貝…",  // 選填：劇本招呼語覆寫，優先於角色 greeting
  "tags": ["third_party","married","neighbor","at_home","affair"], // 選填，僅 NSFW：句子庫前提標籤（見 §2.7）
  "lineVars": { "第三方": "老公", "道具": "味噌湯", "場景": "她家" }, // 選填，僅 NSFW：句子模板變數值
  "intensityCap": 5             // 選填，僅 NSFW：句子庫強度上限 1–5，目前 49 部皆 5
}
```

招呼語優先序 `greetingOf(script, character)`：`script.greeting` ＞ `character.greeting` ＞ `"你好。"`。

### 2.3 Character（角色）

```jsonc
{
  "id": "char-wife",            // 內建慣例 char-*、c-nsfw2-*；自訂為 newId()
  "name": "小柔",
  "gender": "女",               // "女" | "男"（頭像 👩/🧑）
  "category": "男女",            // 十類之一
  "attrs": { "lively":55, "gentle":90, "humor":45, "proactive":60 },  // 各 0–100
  "mbti": "ISFJ",               // 16 型或 ""（無）
  "personality": "溫柔體貼的新婚妻子，…",   // 個性描述，進 prompt
  "greeting": "老公，你回來啦，今天累不累？",
  "voice": {
    "geminiVoice": "Kore",      // Gemini 預建語音名
    "fishVoiceName": "",        // 綁定 Fish 聲音名稱（空＝用預設）
    "fishVoiceId": ""           // 綁定 Fish 聲音 ID（空＝用預設）
  },
  "builtin": true,              // 內建 true；自訂 false
  "advancedPrompt": ""          // 選填（自訂角色才有）：非空時覆寫屬性編譯（見 §5.1）
}
```

`mbtiDesc` 原文（16 型）：ISTJ 做事有條理、重承諾／ISFJ 溫和守護、記性好／INFJ 洞察人心、理想主義／INTJ 冷靜規劃、獨立思考／ISTP 動手能力強、隨機應變／ISFP 溫和隨和、重視感受／INFP 溫柔理想、共感力強／INTP 好奇愛探究、邏輯清晰／ESTP 行動派、享受當下／ESFP 熱情外放、感染力強／ENFP 創意熱情、愛探索／ENTP 機智好辯、點子多／ESTJ 果斷務實、重視秩序／ESFJ 熱心照顧、重人情／ENFJ 溫暖領導、善於鼓舞／ENTJ 目標導向、決策明快。

### 2.4 Conversation（對話）與 Message（訊息）

```jsonc
// Conversation（存 rn:conversations 陣列，新對話 unshift 到最前）
{
  "id": "…", "scriptId": "s-…",
  "characterId": "char-…",          // 第一位角色（相容舊格式／通話主講）
  "characterIds": ["id1","id2"],    // 1–3 位；舊對話只有 characterId 時視為 [characterId]
  "title": "劇本名 · 角色名、角色名",
  "createdAt": 1730000000000, "updatedAt": 1730000000000,
  "messages": [ Message ],
  "memory": "…",                    // 選填：長期記憶摘要
  "memoryAtCount": 60,              // 選填：上次摘要時的訊息數
  "scriptSnapshot": { },            // 選填：存檔匯入時劇本快照（scriptOf 找不到時回退）
  "characterSnapshot": { },         // 選填：第一位角色快照
  "characterSnapshots": [ { } ]     // 選填：全部角色快照陣列
}
// Message
{
  "id": "…",                        // 同時是 IndexedDB 已存語音的 key
  "role": "user" | "model",
  "text": "…",                      // 原文（含括號動作）；顯示時才分行
  "speakerId": "char-…",            // 選填，model 訊息的說話者；缺省視為第一位角色
  "voiceLabel": "🐟 Fish · 御姐風"   // 選填，合成當下存入的聲音標示；未合成不標、舊訊息不回填
}
```

角色解析順序 `charactersForConv(conv)`：`characterIds`（上限 3）逐一在「內建＋自訂」找 → 找不到用 `characterSnapshots` 同 id → 再用同索引快照 → 全空回退 `characterForConv`（`characterId` 對應角色或 `characterSnapshot` 或第一位內建角色）。

### 2.5 localStorage / sessionStorage / IndexedDB

`store.get(k,d)` / `store.set(k,v)`：key 一律加 `rn:` 前綴、JSON 序列化；讀取 parse 失敗回預設值，寫入失敗靜默。

| Key | 型別 | 預設 | 說明 |
|---|---|---|---|
| `rn:settings` | object | 見 2.5.1 | 全域設定 |
| `rn:characters` | Character[] | `[]` | 自訂角色 |
| `rn:conversations` | Conversation[] | `[]` | 全部對話 |
| `rn:currentConv` | string | `""` | 目前對話 id |
| `rn:fishVoices` | `{id,name,voiceId}[]` | `[]` | Fish 聲音庫 |
| `rn:textProviders` | `{id,name,type:"openai",baseUrl,apiKey,model}[]` | `[]` | 自訂文字模型供應商 |
| `rn:voiceItems` | `{id,text,voiceName,provider,ts}[]` | `[]` | 語音產生紀錄（新到舊） |
| `rn:usage` | 見 §5.10 | 全 0 | 用量統計 |
| `rn:lineUsage` | `{[sentenceId]: 次數}` | `{}` | 🎲 句子庫抽句次數（加權降頻用，見 §5.16）；跟著設定 payload 進完整備份匯出／匯入 |
| `rn:bracketDefaultOn` | `"1"` | 不存在 | 一次性遷移旗標：首次載入把 `bracketProcessing` 強制設 true 並寫旗標，之後使用者自行開關不再強制 |
| `rn:ageOk`（sessionStorage） | `"1"` | 不存在 | 成年確認，關分頁失效 |

IndexedDB：資料庫名 **`roleplayer-next-audio`**，version 1，object store **`audio`**，`keyPath:"id"`。每筆：`{ id, blob, ts, role?, text?, provider?, voiceName? }`（`role`=角色名或「語音產生」，`provider`=`"fish"|"gemini"`）。操作：put/get/delete/clear/getAll；put/get/delete 失敗靜默回 null/undefined。

#### 2.5.1 settings 全欄位與預設值

```js
{
  key: "",                          // Gemini API key
  textModel: "gemini-3.5-flash-lite",
  liveModel: "gemini-4-live",
  ttsModel: "gemini-3.8-flash-tts",
  voice: "Kore",                    // Gemini 預設語音
  voiceReply: false,                // 語音回覆開關（footer 🔊/🔇）
  voiceProvider: "gemini",          // "gemini" | "fish"
  fishKey: "", fishModel: "s3-pro-free",  // fishModel ∈ s3-pro-free/s3-pro/drama-3
  fishVoiceId: "", fishVoiceName: "",     // Fish 預設聲音（有 ID 必填名稱）
  bracketProcessing: true,          // 括號動作處理
  actionRatio: 30,                  // 對話/動作比例滑桿 0–100（step 5），值＝動作%
  multiReplyMode: "one",            // "one" 一輪一位 | "all" 一輪全部
  activeTextProviderId: "gemini"    // "gemini" 或 textProviders 的 id
}
```

載入時 `Object.assign(預設, store.get("settings",{}))`。另：若 `fishVoiceName && fishVoiceId` 且聲音庫無此 voiceId，自動收進聲音庫第一筆並存檔。

### 2.6 內建內容規則（NSFW 與三人劇本）

- NSFW 劇本（49 部）：`category:"NSFW"`、`adult:true`；全成年、同意框架，場景文字以曖昧邀請為主、不寫露骨器官細節。
- NSFW opening 結尾統一句式（原文要點）：「氛圍曖昧、主動表達好感與親密邀請，但尊重對方意願；所有角色都是成年人，雙方同意，對方說停就停。回覆請多說一點：每次至少三到六句，不要只回一兩句。主動推進情節、主動表達好感與親密邀請，不要被動等對方開口。對話與括號動作的比例依系統指示調整。」
- 49 部 NSFW opening 末尾另加情節走向句（原文）：「情節走向：從曖昧試探自然升溫，最後走向性愛情節，不要一直停在曖昧或中途收尾；節奏由角色主動推進，對方同意就繼續，說停就停。」
- 三人劇本 7 部（`s-nsfw3-*`，含「老婆與閨蜜的深夜小酌」「女友與閨蜜的週末夜」）：2 女 1 男，opening 開頭明寫「這是三人情節：使用者是男性，…兩位女性角色與他同場。」並寫明兩人個性、互相逗弄吃醋、輪流親近輪流接話、不搶話、被點名優先回應、另一人可短句插話；`castIds` 寫死兩位出演，`characterIds` 含第三位備選，`greeting` 覆寫以第一位說話者口吻帶三人場景。
- 政治類只做里長／幕僚／記者／協會等角色扮演情境。
- 角色 personality 尾常帶：「繁體中文口語短句，帶括號動作描寫；雙方都是成年人、同意的親密關係，對方說停就停。」（NSFW 角色）。

### 2.7 句子庫（data/lines.json，僅 NSFW 劇本）

```jsonc
{
  "library": "roleplayer-next-lines",
  "version": 2,
  "scope": "NSFW scripts only",
  "variables": { "name": "女主角名字", "稱呼": "…", "場景": "…", "衣物": "…", "道具": "…",
                 "第三方": "丈夫／男友／室友等不在場的人", "觀察": "…", "身體反應": "…", "角色稱呼": "主管／老師／女將…" },
  "parts": {                       // 組合零件，每件 {text, requires[], excludes[]}
    "actionOpeners": [ /* 10 件 */ ],
    "observations": [ /* 10 件 */ ],
    "hooks": [ /* 8 件，結尾鉤子 */ ]
  },
  "packs": {
    "male": [ /* 男主角句 72 句 */ ],
    "female": []                   // 女版預留，尚未實作；格式與 male 相同
  }
}
// packs.male[] 每句：
{
  "id": "flirt_jealous_01",
  "phase": "flirt",        // opening|flirt|foreplay|sex|climax|aftercare|risk
  "intent": "jealous",     // observe|tease|command|comfort|confess|jealous|praise|invite|check
  "tone": "dominant",      // gentle|dominant|playful|devoted
  "intensity": 2,          // 1–5，抽句不得超過劇本 intensityCap
  "template": "{第三方}也看過妳這樣笑嗎？",  // {變數} 填值；{a|b|c} 同義變體本地隨機選一
  "slots": ["第三方"],      // 模板用到的變數，缺值整句跳過
  "speaker": "male",
  "requires": ["third_party"],   // 劇本 tags 必須全部命中才可抽
  "excludes": ["partner_present"], // 劇本 tags 命中任一即排除
  "repeatGroup": "jealous_smile",  // 同組不連抽
  "tags": ["嫉妒"]
}
```

- 規模（2026-12-31）：male 包 72 句（opening 12／flirt 16／foreplay 14／sex 8／climax 6／aftercare 9／risk 7）；條件句（requires 非空）34 句，其中 third_party 7 句。
- 劇本標籤分布（NSFW 49 部）：after_hours 27、at_home 14、shop_after_close 7、multi 7、hotel_trip 6、service_host 6、teacher_student 5、workplace／onsen／bar_night 各 4、third_party 僅 1（隔壁人妻的味噌湯）。
- `partner_present`（伴侶在場的多人局）與 `third_party`（伴侶不在場的偷情）必須互斥：第三方句一律 `excludes:["partner_present"]`。
- 句子庫**永遠不送給模型**：只有使用者選定送出的那一句進對話。抽句全在瀏覽器本地完成，零 token、零 API 呼叫。
- 新增 NSFW 劇本：不掛 tags 也能用（只抽通用核心句）；掛 tags＋lineVars 才啟用條件句。新增句子：照上格式加進 packs.male，requires 標籤必須是既有劇本標籤詞彙。

---

## 3. UI/UX

### 3.1 版面與 CSS 變數

```css
:root{
  --bg:#17101f; --panel:#241733; --panel2:#2e1d42; --line:#45305f;
  --text:#f5eefc; --muted:#b9a8d4; --accent:#a855f7; --accent2:#ec4899;
  --green:#22c55e; --red:#ef4444; --bubble-me:#7c3aed; --bubble-ai:#33224d;
  --radius:16px;
}
```

- body：`100dvh` flex column；背景深紫底＋兩團 radial-gradient 光暈（粉 `rgba(236,72,153,.28)` 右上、紫 `rgba(168,85,247,.30)` 左下）。
- 字體：`"Noto Sans TC","PingFang TC","Microsoft JhengHei",system-ui,sans-serif`。
- 主欄寬：header／sceneBar／status／chat／footer／hint 皆 `max-width:820px` 置中。
- 元件：圓形 icon-btn 40px；膠囊 sceneBar/status；聊天 row＋漸層 avatar 34px（♀👩／♂🧑）；泡泡圓角 18px、AI 左下角 6px、使用者右下角 6px、`max-width:min(78%,560px)`、`white-space:pre-wrap`；footer 膠囊輸入框（🎙️ 在框內右側）＋圓形按鈕；overlay 全屏 `rgba(10,6,18,.72)`＋`backdrop-filter:blur(4px)`，card `width:min(560px,100%)`、圓角 20px、`max-height:88dvh` 可捲；settings-card 為 head/body/foot 三段、body 捲動；btn 圓角 12px，primary 紫粉漸層；分類 pill（active 漸層）；劇本/角色卡 `panel2` 圓角 14px，grid `repeat(auto-fill,minmax(200px,1fr))`；conv-row 列表列圓角 14px；tag 小膠囊（adult 粉字粉框）。

### 3.2 頂欄（header）

左：logo「🎭 劇本角色聊天」＋小字「劇本＋角色庫 · {APP_VERSION}」。右十顆圓形按鈕（順序固定）：

| 按鈕 | id | 行為 |
|---|---|---|
| 📚 | libraryBtn | 劇本庫 |
| 💬 | convBtn | 對話列表 |
| 👥 | charLibBtn | 角色庫 |
| 🎙️ | voiceGenBtn | 語音產生 |
| ⚙️ | settingsBtn | 設定 |
| 💾 | saveArchiveBtn | 目前對話存檔 ZIP 下載 |
| 📂 | openArchiveBtn | 開啟存檔（隱藏 file input `openArchiveFile`，accept zip） |
| 🗑️ | clearBtn | 清除目前對話訊息＋語音（對話保留） |
| 🧠 | memoryBtn | 長期記憶摘要 |
| ℹ️ | infoBtn | 技術說明 |

### 3.3 場景列、狀態列、供應商標籤

- `#sceneBar`：無對話時「尚未選擇劇本，點「📚 劇本庫」開始。」；有對話時「🎬 **{劇本名}** · 與 {角色膠囊}、{角色膠囊} 對話中」。每個角色名是 `.scene-char-btn` 小膠囊按鈕，點了開該角色編輯器（即時修改，見 §5.3）；劇本找不到顯示「自由對話」。
- `#status`：膠囊狀態列，有文字才顯示（`.show`）；通話中加 `.calling`（綠字綠框）。`setStatus(text, calling)`。
- `#providerBadge`（footer 上方小字）：「語音回覆：關閉（打字回文字）」或「語音回覆：🐟 Fish Audio（{fishModel} · {聲音名}）／✨ Gemini（{語音名}）　括號處理：開/關」＋「　文字模型：{供應商顯示名}」。

### 3.4 聊天區與泡泡

- 無對話：空狀態「🎭 先選一個劇本，再選角色／就可以開始對話了」＋「📚 打開劇本庫」按鈕。
- 對話無訊息：顯示招呼語泡泡（暫時泡泡，不進記錄、無按鈕）；第一則送出時才正式寫入（見 §5.4）。
- 泡泡內容：`formatBubbleText` 顯示分行——正則 `\s*([（(][^）)]{1,60}[）)])\s*` 全域替換為 `\n$1\n`、連續換行壓成一個、trim。只改顯示，不動原文/複製/合成。注意：顯示分行上限 60 字，合成括號處理上限 200 字（不同）。
- 多角色時 model 泡泡上方小字 `.speaker-name` 顯示說話者名。
- 有 `voiceLabel` 的 model 泡泡下方小字 `.voice-label` 顯示聲音標示（如「🐟 Fish · 御姐風」「✨ Gemini · Kore」）。
- model 泡泡按鈕列：外層「▶️ 重聽」或「🔊 合成」（依 IndexedDB 是否有該 id 音訊，渲染時 async 查；沒有顯示「🔊 合成」，title 註明扣一次額度；合成完成後自動變「▶️ 重聽」）＋「…」；點「…」展開 `.more-acts`（同時只展開一則，再點收起），內含：⬇️ 匯出（音訊+txt ZIP）、🎙️ 重新產出語音、✏️ 修改對話、📋 複製、🗑️ 刪除。
- 使用者泡泡：「…」展開 ✏️ 修改對話（不重合成）、📋 複製、🗑️ 刪除。
- 複製成功按鈕短暫變「✅ 已複製」（1.5 秒）；剪貼簿被擋 alert 提示手動複製。
- 刪除訊息：confirm 後刪訊息＋已存語音＋audioCache，播放中不可刪。
- 播放中泡泡 `.playing` 粉色 outline＋光暈（連續播放用）；輸入中提示 `.typing`「{角色名} 輸入中…（等模型回覆，逾時會自動換備援）」。
- 暫時泡泡（招呼語、通話逐字稿）不掛按鈕：`addBubble` 僅在訊息存在於目前對話 messages 時才 append 按鈕列。

### 3.5 Footer

由左到右：🎲 骰子（填輸入框、可修改再送；目前劇本為 NSFW 且句子庫載入成功時抽男主角句子庫，見 §5.16，否則抽 30 句通用隨機話題、不重複上一句）；膠囊輸入框 `#textInput`（textarea rows=1、placeholder「打字聊天，或按 📞 講電話…」、Enter 送出、Shift+Enter 換行）內含 🎙️ 語音輸入鈕；連續播放列（⏩ 播放/停止切換、⏸️ 暫停/▶️ 繼續、⏹️ 停止、進度「第 N / M 段」）；🔇/🔊 語音回覆開關（開時漸層底）；➤ 送出（紫粉漸層）；📞 通話（綠底，通話中變紅 📵＋pulse 動畫）。
下方 hint 行：「自備 Gemini／Fish API key，key 只存在你的瀏覽器，聊天與語音由瀏覽器直接連 Google／Fish Audio。免費層的對話內容可能被 Google 用於改進產品。」

### 3.6 各 overlay

| Overlay | 內容與行為 |
|---|---|
| `ageOverlay` 成年確認 | 文案說明含成人向劇本、資料只存本機；「未成年或不同意，離開」→ `location.href="../"`；「我已成年，了解並同意」→ 寫 sessionStorage 關閉。點外面不關、返回鍵不關 |
| `libraryOverlay` 劇本庫 | Step1：搜尋框（標題/scene/分類子字串）＋分類 pill（全部＋十類）＋劇本卡 grid（標題、scene、分類/tone tag、adult 顯示「成人向」tag）。Step2（點劇本）：標題「🎬 {劇本名}」、scene＋（分類 · tone）、「出演：{名、名}」、▶️ 開始對話／🔄 更換角色；更換展開勾選清單（劇本 characterIds＋全部自訂角色，卡片含 personality、MBTI、四屬性，selected 紫框，最多 3 位，開始鈕「開始對話（已選 N 位）」，0 位 disabled）。底部「← 回劇本列表」（Step2 才顯示）＋關閉 |
| `convOverlay` 對話列表 | 依 updatedAt 新到舊；列：標題、副標「劇本名 · 角色名們 · N 則 · 時間（zh-TW 24h）」；點列開啟（停連續播放、掛通話）；✏️ 改名（prompt）；🗑️ 刪除（confirm，連已存語音刪，刪目前對話切到第一串）。底部「＋ 開新對話（選劇本）」＋關閉。空清單提示文字 |
| `charLibOverlay` 角色庫 | 說明 hint＋搜尋框（名稱/分類/MBTI，不分大小寫）＋分類 pill（全部＋十類，狀態保留）＋角色列（名稱＋內建/自訂 tag、分類 · MBTI · 屬性摘要、✏️ 編輯／📋 複製／🗑️ 刪除（僅自訂））。底部「＋ 新增角色」＋關閉 |
| `charEditorOverlay` 屬性編輯器 | 名稱（必填）、性別、分類（十類）、四屬性滑桿 0–100＋數值、MBTI（無＋16 型含描述）、個性描述、招呼語＋「✨ 依屬性產出招呼語」、Gemini 語音下拉（30 個）、Fish 聲音下拉（用預設／目前未入庫聲音／聲音庫）、進階 system prompt（details 摺疊）、即時編譯預覽（compilePrompt(temp,null)）。任一欄位 input/change 即刷新預覽。z-index 25 |
| `voiceGenOverlay` 語音產生 | textarea＋字數、供應商顯示、聲音依供應商選（Gemini 30 語音／Fish 聲音庫＋預設）、🔊 產生語音、清除文字、產生紀錄列表（文字、聲音名 · 供應商 · 時間、▶️ 播放／📋 複製對話／🗑️ 刪除對話） |
| `settingsOverlay` 設定 | head/body/foot 三段。欄位見 §3.7 |
| `memoryOverlay` 長期記憶 | 說明（標題、訊息數、上次摘要則數、觸發規則）、textarea rows=8、🔄 立即重新摘要／清除／取消／儲存 |
| `revoiceOverlay` 重新產出語音 | 列 Fish 聲音（預設聲音排第一標「預設」tag＋聲音庫去重），每列「🎙️ 用這個聲音」；聲音庫空顯示引導文字 |
| `infoOverlay` ℹ️ 技術說明 | 可捲動說明卡，八節：角色設定什麼時候送、資料存哪裡、備份格式對照、第一句話（招呼語）、📊 用量統計與 🧠 長期記憶、👥 多角色對話、🤖 文字模型供應商、key 與隱私、目前使用的模型（動態顯示文字/Live/TTS 模型與語音供應商，不顯示 key）。打開不送資料、不扣額度 |
| `backupImportOverlay` | 完整備份匯入確認：資訊文案＋四個 radio（全部 both／只參數 settings／只對話 conversations／只語音 audio）＋取消/確定匯入 |
| `archiveOpenOverlay` | 開啟存檔確認：資訊文案＋取消/確定開啟為新對話 |
| `audioListOverlay` 已存語音清單 | head（標題＋總段數/大小）/body 列表/foot 關閉；每項 meta（角色 · 時間 · 供應商 · 大小）、文字、▶️ 播放／⬇️ 匯出／✏️ 修改對話／🗑️ 刪除語音／🗑️ 刪除對話（找不到對應對話時 disabled）。z-index 30 |
| `editAudioOverlay` 修改對話 | 說明文案依情境、textarea（min-height 120px）、取消／儲存（使用者訊息）或儲存並重新合成（model）。z-index 40 |

### 3.7 設定 overlay 欄位（由上而下）

1. Gemini API key（password）
2. 語音回覆供應商 select（✨ Gemini／🐟 Fish Audio）
3. Fish Audio API key（password）
4. Fish 預設聲音名稱（填 ID 時必填）、Fish 預設聲音 ID
5. 「🔊 測試 Fish 語音」＋ hint（用表單未儲存值測試）
6. 🐟 Fish 聲音庫：列表（名稱＋使用中 tag、ID 前 8 後 4 碼、👉 選用/✔️ 使用中、✏️ 修改、🗑️ 刪除）＋名稱/ID 表單＋🔊 測試這個聲音／＋ 新增到聲音庫（disabled 直到可新增）／取消修改＋hint
7. 🤖 文字模型供應商：列表（Gemini 內建列＋自訂列，👉 選用/✔️ 使用中、✏️ 修改、🗑️ 刪除）＋名稱/類型（固定 OpenAI 相容 API）/Base URL/API key（password）/模型名稱表單＋🧪 測試這個供應商／＋ 新增供應商／取消修改＋hint
8. Gemini 語音 select（30 個，`{名}（{中文標籤}）`）
9. 括號動作處理 checkbox（文案原文：「括號動作處理（預設打開）打開時：Fish 把括號動作轉成情緒標籤（輕笑→[laugh]、耳邊小聲→[whisper] 等），Gemini 剝除括號動作不唸。關閉時原封不動唸出。」）
10. 對話／動作比例滑桿（0–100 step 5）＋標籤「動作 X%（描述）」；拖動即存檔（input 事件直接寫 settings.actionRatio 並 saveSettings，不等按儲存）
11. 多人回覆模式 select（一輪一位／一輪全部）
12. details「進階設定（模型名稱、備份與已存語音）」摺疊：文字模型、Live 語音模型、TTS 模型、Fish 模型 select（s3-pro-free 免費／s3-pro 付費／drama-3 付費戲劇感）、設定備份匯出/匯入 JSON、已存語音（儲存空間資訊＋查看清單/匯出全部 ZIP/清除全部）、完整備份匯出/匯入、📊 用量統計（今日/累計＋清除統計）
13. foot：取消／儲存。儲存驗證：有 Fish 聲音 ID 無名稱 → alert 擋下並 focus 名稱欄；儲存後若 Fish 設定不完整（供應商為 Fish 但缺 key/ID/名稱）alert 警告但已儲存。

### 3.8 彈窗通用行為

- `data-close` 按鈕關閉對應 overlay。
- 點彈窗外空白關閉（pointerdown 與 click 都落在 backdrop 才算，避免拖選誤關）；`ageOverlay` 除外；backupImport/archiveOpen/editAudio 改觸發各自取消邏輯。
- 開啟設定時同步填表單、渲染聲音庫/供應商/用量/儲存空間；開啟 ℹ️ 時填動態模型資訊。

### 3.9 Android 返回鍵

載入時 `history.pushState` 埋一筆；`popstate` 時依序：成年確認開著→不關、再埋一筆；有 overlay 開→關最上層、再埋；通話中→掛斷、再埋、狀態「已掛斷通話。」；否則 2 秒內連按兩次才真的 `history.back()`，第一次提示「再按一次返回鍵離開。」

---

## 4. RWD

| 斷點 | 變化 |
|---|---|
| 預設（>560px） | 主欄 max-width 820 置中；泡泡 `min(78%,560px)`；footer 單列 flex-wrap，輸入框 `flex:1 1 180px` |
| ≤560px | logo 字縮小、logo 小字隱藏；icon-btn 34px；header gap/padding 縮小；chat padding 縮小；avatar 30px；泡泡 max-width 86%、字 .96rem；footer 輸入框獨佔一行在上（`flex:1 1 100%;order:-1`）、按鈕列靠右在下；`#textInput` 字體 16px（防 iOS 聚焦自動放大）、padding 調整；round-btn 44px，voice/dice/playall 40px，stt-btn 32px；hint 行隱藏；overlay padding 10px；card padding 16px、`max-height:92dvh`、圓角 16px（settings-card 內距分段調整）；card 內 input/textarea/select 字體 16px；`.btn{min-width:0;flex:1 1 42%}`（彈窗底部按鈕兩顆一列）；**列內按鈕 `.btn.row-btn{flex:none;padding:9px 10px}` 且 `.row-btn .btn-label{display:none}`——手機只顯示圖示**，避免擠壓列內名字/摘要；sceneBar/status 寬 `calc(100% - 20px)`、字 .8rem |
| ≤380px | logo 整個隱藏（給頂欄十按鈕讓路）；round-btn 42px；voice/dice/playall 38px；泡泡 max-width 88% |

- 列內按鈕一律經 `setRowBtn(btn, icon, label)`：加 `row-btn` class，文字包 `<span class="btn-label">`，無 title 時以 label 當 title。套用處：角色庫、語音產生紀錄、Fish 聲音庫、文字供應商、重新產出清單、對話列表。
- footer 底部 padding 含 `env(safe-area-inset-bottom)`；高度用 `100dvh`。
- viewport meta：`width=device-width, initial-scale=1`。

---

## 5. 功能細節

### 5.1 屬性編譯 compilePrompt(character, script)

- `character.advancedPrompt` 非空 → 直接回傳它（不附劇本 opening、不附 actionRatio 句、多人指示與記憶仍由外層附加）。
- 否則組行（filter 空行後 `\n` join）：
  1. `你扮演「{name}」。{personality}`
  2. `個性特質：{lively句}；{gentle句}；{humor句}；{proactive句}。`——每屬性依值分三段：`>=67` 高、`>=34` 中、其餘低；缺值用 50。對照表原文：
     - lively：語氣沉穩安靜，不搶話／語氣自然，適度活潑／語氣活潑外向，常用感嘆與玩笑
     - gentle：說話直接俐落，不拐彎／態度友善，帶點體貼／非常溫柔體貼，處處替對方著想
     - humor：態度認真，不太開玩笑／偶爾幽默一下／幽默感強，常逗對方笑
     - proactive：被動回應，等對方開話題／會適度延續話題／主動開啟話題、追問對方近況
  3. 有 MBTI：`MBTI 是 {mbti}（{mbtiDesc}），言行符合這個類型。`
  4. `script.opening`（無劇本時省略，如編輯器預覽/招呼語產出傳 null）
  5. NSFW 劇本：「用繁體中文自然對話，不要提自己是 AI，不要用條列式回答。本劇本回覆請寫長一點，不要只回一兩句。」；非 NSFW：「用繁體中文自然對話，像真人聊天，不要提自己是 AI，不要用條列式回答。回覆長度適中，一到四句為主。」
  6. `actionRatioSentence()`（見下）
- actionRatio 五段 prompt 原文（v=settings.actionRatio，預設 30）：
  - `v<=15`：回覆以對話為主，幾乎不要寫括號動作，頂多偶爾一個短動作。把話說多一點、說完整。
  - `v<=35`：回覆以對話為主，括號動作只作點綴（每次回覆一到兩個短動作即可），不要長篇描寫動作。把話說多一點。
  - `v<=55`：回覆對話與括號動作各半，動作描寫簡潔有畫面，不要蓋過對話。
  - `v<=75`：回覆多寫括號動作描寫（眼神、表情、手勢、距離、觸碰、氛圍），對話穿插其中，細節具體有臨場感。
  - `v>75`：回覆以括號動作與感受描寫為主、寫得詳細具體，對話為輔，畫面感強。
- 滑桿標籤描述：≤15 對話為主，幾乎沒動作／≤35 對話多，動作點綴／≤55 對話與動作各半／≤75 動作描寫多／>75 動作描寫為主。調整後打字聊天下一則生效（每則重送 system prompt）；通話中不生效需重撥；進階 prompt 角色除外。

### 5.2 劇本庫與開新對話

- 搜尋/分類即時過濾；點劇本進 Step2。
- 出演決定：`castIds`（去重、過濾不存在 id、上限 3）優先；無 castIds 用 `characterIds[0]`；castIds 全無效 fallback `characterIds[0]`。
- 「▶️ 開始對話」用出演組合直接開始；「🔄 更換角色」展開勾選（預勾出演組合，候選＝劇本 characterIds＋全部自訂角色標「自訂」tag，1–3 位，超過提示「最多選 3 位角色。」）。
- `startConversation(script, chars)`：停連續播放、掛通話；新 conv `{characterId:chars[0].id, characterIds:全部 id, title:"{劇本名} · {名、名}", messages:[]}` unshift、設為目前、存檔、關劇本庫、renderChat、狀態「新對話開始：{title}」、focus 輸入框。

### 5.3 角色庫與屬性編輯器

- 列表：內建＋自訂合併，搜尋（名稱/分類/MBTI）＋分類 pill 過濾；列顯示名稱、內建/自訂 tag、分類 · MBTI · 「活潑 X／溫柔 X／幽默 X／主動 X」。
- 新增：預設 女/男女/四屬性 50/無 MBTI/Gemini 語音用設定值。
- 編輯內建：另存自訂副本（新 id、builtin:false），不動內建；編輯自訂：原地更新。
- 複製：深拷貝、新 id、名稱加「（副本）」、builtin:false，立即存檔重繪。
- 刪除：僅自訂；confirm，若有對話 `characterId` 引用加警告（那些對話改用快照或回退預設角色）。
- 編輯器欄位見 §3.6；Fish 聲音下拉：用預設（空）／目前綁定但不在聲音庫的聲音（`__current__` 保留）／聲音庫各筆（value=庫 id，存檔時轉 name+voiceId 寫入 `voice.fishVoiceName/fishVoiceId`）。
- 即時預覽：`compilePrompt(臨時角色, null)`，不含劇本情境。
- ✨ 依屬性產出招呼語：需先填名稱；以 `compilePrompt(temp,null)` 為 system、user 訊息要求只輸出一句招呼語（可帶括號動作）；取回覆第一行、去頭尾引號填入欄位；失敗 alert 且不覆蓋原欄位；扣一次文字額度（走目前文字供應商）。
- 儲存：名稱必填（alert＋focus）。
- 從場景列膠囊進來（`ceEditingFromConv={convId,origId}`）：儲存後把目前對話 `characterIds` 中 origId 換成新 id（內建另存副本時）、`characterId` 同步第一位、角色快照與舊訊息 `speakerId` 一併對應、存檔、renderChat、不跳回角色庫，下一則回覆與綁定聲音立刻生效。從角色庫進來儲存後回角色庫列表。

### 5.4 打字聊天 sendText

1. 無對話 → alert「先選劇本和角色開始對話。」並開劇本庫。空文字或 `sending` 中直接 return。
2. 鎖送出鈕、清輸入框。
3. 對話無訊息時：先 push 招呼語 model 訊息（`greetingOf(script, chars[0])`，speakerId=第一位）並重繪，再 push 使用者訊息——招呼語正式進記錄、備份帶上。
4. push 使用者訊息、更新 updatedAt、存檔、顯示泡泡。
5. 通話中（ws OPEN）：文字以 `{realtimeInput:{text}}` 送進通話，解鎖 return。
6. 決定說話者（§5.5）；逐位：顯示 typing → `callTextModel(promptWithMemory(conv, multiPrompt(speaker,chars,script)), contentsForSpeaker(conv,speaker))` → push model 訊息（speakerId）→ 存檔 → 顯示泡泡。
7. 語音回覆開時：文字泡泡出現後語音合成＋播放改**背景 async**，不擋送出下一則；合成用 speaker 角色聲音；完成 `stampVoiceLabel`＋存 IndexedDB＋快取 AudioBuffer；若已有語音在播（replayBusy）只存檔不搶播；失敗 `reportVoiceError` 跳提示、文字保留。
8. 錯誤：單人模式 throw → alert「💬 送出失敗\n\n{msg}」；一輪全部模式單一位失敗 alert「💬 {名} 回覆失敗…（繼續下一位）」繼續下一位。
9. finally：`sending=false`、送出鈕啟用、focus 輸入框；有成功回覆時 `maybeAutoSummarize(conv)`。
- contents：最近 30 則（`messages.slice(-30)`），role 直接用 user/model，parts=[{text}]。
- 角色設定送出時機：打字聊天每則都送（systemInstruction）；通話連線時送一次；招呼語產出按一次送一次（表單未儲存內容）；TTS 不送角色設定只送要唸文字（Fish 另送聲音 ID）。

### 5.5 多角色系統

- 對話 1–3 位角色；`characterIds` 為準，`characterId`=第一位。
- 說話者決定 `nextSpeaker(chars, messages, userText)`：單人直接回該位；**點名優先**——使用者訊息包含某角色名者回（多個取最長名字，避免子字串誤判）；否則上一則 model 訊息 speaker 的下一位（無上一則或找不到從第一位），循環。
- 一輪一位（`multiReplyMode:"one"` 預設）：只回決定的一位。
- 一輪全部（`"all"`）：從決定者開始依序每位各回一則（循環排序），逐則顯示、各自背景語音、單一位失敗 alert 後繼續；送出鎖定到全部文字回完（語音仍背景）。
- 多人 prompt `multiPrompt`：`compilePrompt(speaker,script)` ＋（2 位以上時）「\n【多人同場】同場還有：{其他角色名（personality 前 40 字）、…}。你只扮演「{speaker名}」，只說你自己的話、做你自己的動作，不要替別人說話或描寫別人的內心；可以用名字稱呼對方，自然地跟她們和使用者互動。回覆不要加名字前綴。」
- contents 前綴 `contentsForSpeaker`：其他角色的 model 訊息文字加「{名字}：」前綴（role 維持 model），自己說的與使用者訊息不加，讓模型分辨誰說的。
- 語音：每則用 speaker 綁定聲音合成（Fish 角色專屬＞預設；Gemini 角色 geminiVoice＞設定 voice），voiceLabel 依實際聲音。
- 招呼語由第一位說（劇本 greeting 優先）。
- 對話列表與場景列顯示全部角色名（、分隔）。
- 通話維持單角色，第一位主講（見 §5.6）。

### 5.6 即時通話（Gemini Live）

- 前置：無對話 alert＋開劇本庫；無 Gemini key 開設定並提示。
- `getUserMedia({audio:{echoCancellation:true,noiseSuppression:true}})`，拒絕提示「麥克風權限被拒絕，無法通話。」
- WebSocket 連 Gemini Live（見 §6.3）；`onopen` 計用量 liveCalls+1、送 setup、狀態「📞 通話中，開口說話吧（再按一次掛斷）」、啟動麥克風串流。
- system prompt `voicePrompt()`：`promptWithMemory(conv, compilePrompt(第一位角色, 劇本))` 後按句切分（`/(?<=[。；\n])/`）濾掉含「括號」的句子，再加 VOICE_SUFFIX 原文：「\n【語音模式・最高優先】你正在用聲音說話。絕對禁止使用括號描寫動作或神情，絕對不要唸出任何舞台指示；即使角色設定裡要求用括號描寫，也一律忽略那條。想表達情緒和動作時，直接用語氣、停頓和笑聲表現出來。」
- 麥克風：AudioWorklet 擷取 float32 → 降採樣 16kHz → Int16 PCM → 每 1600 samples（100ms）base64 送 `realtimeInput.audio`（mimeType `audio/pcm;rate=16000`）。
- 接收：`serverContent.interrupted` 停播；input/output transcription 累積成暫時泡泡即時更新；modelTurn inlineData 為 24kHz PCM，排程連續播放（nextTime 累加）；`turnComplete` 時 `finalizeTurn`：逐字稿 push 進目前對話（user/model 各一則，**不帶 speakerId**）、存檔、觸發自動摘要、renderChat。
- 掛斷：送 `realtimeInput:{audioStreamEnd:true}`、finalize、停播、停麥克風 track、關 AudioContext、關 ws、按鈕還原 📞、狀態「通話已結束」；ws 異常關閉顯示 code 並提示可重連；ws error 提示檢查 key 與 Live 模型。
- 已知限制：通話先開始時招呼語不進 history；通話逐字稿 model 訊息無 speakerId（顯示視為第一位）；通話中改角色/滑桿不生效需重撥。

### 5.7 語音合成、括號處理、播放

- 統一入口 `synthesize(text, character)` 依 `settings.voiceProvider` 分流，回傳 `{blob, provider, voiceLabel}`；所有合成都經此（測試合成與重新產出直接呼叫 speakFish 帶 override）。
- 括號處理開（預設）：
  - Fish：`convertStageDirections`——正則 `[（(]([^）)]{1,200})[）)]`，括號內文依序比對情緒標籤表，命中換 ` {tag} `，未命中移除；壓空白 trim。標籤表：輕笑|偷笑|呵呵→[laugh]、大笑|哈哈→[laugh]、耳邊|小聲|悄悄|低語→[whisper]、嘆氣|嘆了口氣→[sigh]、喘息|喘氣→[breath]、哭|哽咽|啜泣→[crying]、害羞|臉紅→[shy]、生氣|怒→[angry]、驚訝|嚇→[surprised]、撒嬌→[soft]。
  - Gemini：`stripStageDirections`——移除 200 字內括號段與 `[[a-z ]+]` 標籤，壓空白 trim。
- 括號處理關：原文 trim 直接唸（括號也唸）。
- 處理後無可唸文字 → 丟錯「括號動作處理後沒有可唸的文字，所以沒有合成語音。」
- 聲音選擇優先序：單則重新產出指定聲音 ＞ 角色綁定（`voice.fishVoiceId`／`voice.geminiVoice`）＞ 全域預設（`settings.fishVoiceId`／`settings.voice`）。
- voiceLabel：Fish「🐟 Fish · {角色綁定名或預設名，無名用「預設聲音」}」；Gemini「✨ Gemini · {語音名}」。`stampVoiceLabel` 存入訊息、存檔、更新泡泡標示、把按鈕標籤改回「▶️ 重聽」。
- 播放：WebAudio `decodeAudioData`＋BufferSource；`audioCache` WeakMap（bubble→AudioBuffer）；`replayBusy` 全域鎖，播放時鎖其他 replay/audio-action 按鈕，播放中按鈕變「⏹️ 停止」可再按停止；播放 Promise 以 onended 或 duration+1.5 秒逾時 resolve（防卡死）。
- 重聽 `replayMessage`：快取 → IndexedDB 已存 → 都沒有才合成（扣額度）並存檔；失敗 `reportVoiceError`（alert＋狀態列，絕不只寫狀態列）。
- 修改對話重合成：按儲存文字立即更新、對話框直接關閉，背景重合成（該則按鈕顯示「⏳ 合成中…」），完成自動播放並存檔；失敗跳提示、文字保留、舊語音不刪。使用者訊息只改文字。
- 重新產出語音（…→🎙️）：只列 Fish 聲音（預設＋聲音庫）；選定後背景以該 voiceId 合成（括號處理依設定）、取代 IndexedDB 舊語音、更新 voiceLabel、自動播放；文字不變、不改全域設定；失敗跳提示、舊語音保留。
- 連續播放：收集目前對話 AI 泡泡中已有音訊（快取或 IndexedDB）者依序播放，跳過沒音訊不重合成；播放中泡泡高亮＋scrollIntoView；進度「第 N / M 段」；暫停記 offset 續播、停止；無可播提示先用語音回覆或重聽存檔。
- 🎙️ 語音輸入：Web Speech API（`SpeechRecognition||webkitSpeechRecognition`），`lang:"zh-TW"`、interimResults、非 continuous；辨識文字填輸入框（接在既有文字後）不自動送出；不支援提示改用 Chrome；權限拒絕/沒聲音/失敗各有狀態提示；聆聽中按鈕紅底 pulse。

### 5.8 Fish 聲音庫（測試成功才能新增）

- 資料 `{id,name,voiceId}` 存 `rn:fishVoices`；voiceId 經 `extractFishVoiceId` 正規化（字串中抓 24+ 位 hex，貼聲音頁網址也可）。
- 新增：名稱＋ID 必填；按「🔊 測試這個聲音」用設定表單未儲存的 fishKey/fishModel 合成「你好，我是{name}，這是聲音測試，聽得到嗎？」並播放；成功才解鎖新增鈕（`fvTestedFor` 綁定 name+voiceId 組合，改內容失效需重測）。
- 修改：只改名稱可直接儲存；換 ID 要重測；改使用中聲音同步更新 settings 預設名稱/ID 與表單。
- ID 重複擋下（提示已存在的名稱）。
- 選用：同步到 settings.fishVoiceName/fishVoiceId 與表單，標「使用中」（名稱+ID 都相同才算）。
- 刪除：confirm；刪使用中不自動清 settings 名稱/ID（confirm 文案註明）。
- 設定儲存/測試 Fish 時：有預設聲音 ID 無名稱 → alert 擋下 focus 名稱欄。舊備份無名稱照樣匯入可用，下次儲存才要求補填。
- 「🔊 測試 Fish 語音」（設定區）：用表單未儲存 key/名稱/ID/模型合成「你好，這是 Fish 語音測試，聽得到我的聲音嗎？」播放，hint 顯示成功/失敗。

### 5.9 多文字模型供應商（OpenAI 相容）

- 內建 Gemini 不可刪；自訂供應商 `{id,name,type:"openai",baseUrl,apiKey,model}` 存 `rn:textProviders`；`settings.activeTextProviderId` 決定使用中（"gemini" 或自訂 id；id 不在清單退回 Gemini）。
- 新增/修改表單：名稱、類型（固定 OpenAI 相容 API）、Base URL、API key（password）、模型。**測試成功才能新增**：送短訊息（system「你是連線測試助手，只回一句短話。」user「請回覆：連線成功」，temperature 0、maxTokens 32、timeout 30 秒）；`tpTestedFor` 綁定 baseUrl+model+apiKey，改任一需重測；只改名稱可直接儲存。
- 修改時 key 欄留空＝不變更已存 key（placeholder「留空＝不變更已存 key」），已存 key 不回填不顯示。
- Base URL 正規化：trim、去尾斜線、誤貼完整路徑時去掉尾端 `/chat/completions`；驗證須 `https?://` 開頭。
- 刪除：confirm；刪使用中自動回 Gemini。
- 路由：`callTextModel` 依使用中供應商分流；聊天/招呼語產出/記憶摘要都吃新供應商；通話仍需 Gemini key、TTS 仍 Gemini/Fish。沒 Gemini key 也能用其他供應商聊天（key 檢查依使用中供應商）。
- 供應商顯示名：`{name}（{model}）` 或 `Gemini（{textModel}）`，顯示於 providerBadge 與 ℹ️。

### 5.10 用量統計

- 資料：`{textCalls,textCharsIn,textCharsOut,ttsGeminiCalls,ttsGeminiChars,ttsFishCalls,ttsFishChars,liveCalls,byDay:{"YYYY-MM-DD":同欄位 bucket}}`；`sanitizeUsage` 只收正有限數、byDay key 須符合日期格式。
- 計數時機（成功才計，`bumpUsage` try/catch 不影響主流程）：文字模型成功（Gemini/OpenAI 皆計，字數＝system+contents 字元數／回覆字元數；聊天、招呼語、摘要、供應商測試都涵蓋）、Fish/Gemini TTS 成功（測試合成也計，字數＝處理後送出文字長度）、通話 ws onopen（liveCalls+1）。
- 顯示：⚙️ 設定進階區「📊 用量統計」今日（本地日期）／累計，註明字數估算非官方計費；清除統計 confirm。
- 跟著設定備份與完整備份（有才覆蓋）。

### 5.11 長期記憶摘要

- 每串對話 `memory`＋`memoryAtCount`；`promptWithMemory` 在 system prompt 後附「\n【長期記憶摘要】\n{memory}\n自然地運用這些記憶，不要逐條複誦。」接打字聊天與通話 voicePrompt。
- 自動觸發 `maybeAutoSummarize`：訊息數 >40 且距上次摘要新增 ≥20、且有文字 key、且該對話不在摘要中（Set 防重複）→ 背景執行（sendText 有回覆後、通話 finalizeTurn 後）；失敗只 console.warn 不 alert、不擋聊天；成功狀態列提示。
- 摘要產生：舊摘要＋最近 40 則逐字稿（使用者/各 speaker 名）→ system 指示濃縮成繁中條列（關係/喜好習慣/重要事件/約定待辦）、只寫真的出現的事、200 字內、只輸出摘要；扣一次文字額度。
- 🧠 手動：查看/編輯/清除（confirm）/立即重新摘要（失敗 alert）；手動儲存把 memoryAtCount 設為目前訊息數。
- 跟著完整備份（conversations 內）與 💾 存檔（manifest 帶 memory/memoryAtCount，📂 還原）。

### 5.12 語音產生分頁

- 頂欄 🎙️ 開 overlay；textarea＋即時字數；供應商與括號處理沿用設定（顯示供應商與括號開關狀態）。
- 聲音選擇依供應商：Gemini 30 語音（預設 settings.voice）／Fish 聲音庫＋預設選項；以暫時 character 物件帶所選聲音呼叫 `synthesize`，不改全域 settings。
- 產生：合成中按鈕 disabled「⏳ 合成中…」；完成存紀錄＋IndexedDB（meta role:"語音產生"、voiceName）、自動播放、狀態提示；失敗 `reportVoiceError`。空文字 alert。
- 紀錄 `voiceItems`：`{id,text,voiceName,provider,ts}` 新到舊；每筆 ▶️ 播放（找不到音訊 alert 引導重新產生）／📋 複製對話（✅ 已複製回饋）／🗑️ 刪除對話（confirm，連音訊刪）。
- voiceItems 跟著設定備份與完整備份（有才覆蓋）；音訊在已存語音清單看得到。
- 清除文字鈕清空 textarea 與字數。

### 5.13 已存語音管理

- 設定進階區顯示「目前存了 N 段，約 X MB。清除後重聽舊回覆會重新合成、扣一次額度。」
- 清單：新到舊（無 ts 排後、同 ts 以 id 排序）；每項播放/匯出 ZIP/修改對話/刪除語音/刪除對話（見 §3.6）。
- 匯出全部：ZIP 內每段 `{序號3碼}-{檔名}.mp3|wav`＋同名 txt（角色/供應商/匯出時間/訊息），只能聽不能匯回。
- 清除全部：confirm 後清 IndexedDB＋audioCache。
- 單段/單則匯出檔名：`roleplayer-next-{角色名}-{ISO時間}-{文字前12字去符號}.mp3|wav`，ZIP 同名。

### 5.14 備份、存檔與選錯檔案提示

ZIP 引擎：手寫 store 格式不壓縮（local header＋central directory＋EOCD，UTF-8 flag 0x0800，CRC32）；匯入支援 store(0)/deflate(8，DecompressionStream "deflate-raw")、逐檔 CRC 校驗，損壞丟中文錯誤。語音多時檔案大且全讀進記憶體（已知限制）。

**設定備份 JSON**（匯出檔名 `roleplayer-next-settings-{日期}.json`）：
```jsonc
{ "app":"roleplayer-next-settings", "source":"roleplayer-next", "kind":"data-backup", "version":1,
  "exportedAt":"ISO", "settings":{…}, "characters":[自訂角色], "voiceItems":[], "usage":{},
  "textProviders":[] }
```
匯出 confirm 選是否含 key（明文警告）；不含時 settings.key/fishKey 清空、textProviders apiKey 清空。注意：設定備份 JSON 的 payload 含 fishVoices 與 conversations（v0.12.6 補齊）；匯入相容舊版含 `conversations` 的檔案（有就一併覆蓋對話）。匯入 confirm 覆蓋警告；source 不是 roleplayer-next 擋下。

**完整備份 ZIP**（`roleplayer-next-full-backup-{日期}.zip`）：`manifest.json`＋`settings.json`＋`conversations.json`＋`audio/0001.mp3|wav`＋同名 txt。
- manifest：`{app:"roleplayer-next-full-backup", source:"roleplayer-next", version:1, exportedAt, includesKeys, includesConversations, conversationCount, messageCount, audioCount, audio:[{id,file,ts,role,text,provider,type}]}`。
- settings.json payload：`{app:"roleplayer-next-settings", source, version:1, exportedAt, includesKeys, settings, characters, fishVoices, voiceItems, usage, textProviders}`（含 key 與否同上）。
- conversations.json：`{app:"roleplayer-next-conversations", version:1, conversations:[sanitize 後]}`。
- 匯入：先解析驗證（manifest/settings/conversations 格式、音訊檔齊全）才開確認 overlay 顯示語音段數、對話串數/則數、是否含 key、現有對話數與覆蓋範圍；四種模式：全部（預設）／只參數／只對話（覆蓋全部對話，停播放掛通話）／只語音（同 id 已存在跳過、不覆蓋）。無 conversations.json 的舊包「只匯對話」disabled、不動對話。中途失敗訊息列已完成部分。
- sanitize：messages 只收 role user/model＋text 字串，保留 voiceLabel/speakerId，缺 id 補新 id；conversations 保留 characterIds（上限 3）、memory、快照等欄位，格式錯誤在解析階段擋下不動資料。

**💾 對話存檔 ZIP**（`roleplayer-next-存檔-{角色名}-{N}則訊息-{M}段語音-{時間}.zip`）：`manifest.json`＋`chat.json`＋`audio/*`。
- manifest：`{app:"roleplayer-next-chat-archive", source, version:1, exportedAt, conversation:{title,scriptId,characterId,characterIds,script:劇本快照,character:第一位快照,characters:全部快照,memory,memoryAtCount}, messageCount, audioCount, audio:[…]}`；chat.json 同 app＋conversation＋messages。
- 📂 開啟：解析驗證 → 確認 overlay（標題、存檔時間、則數、段數、載入為新對話不覆蓋、同 id 語音以存檔覆蓋）→ 語音寫回 IndexedDB（計新增/覆蓋段數）、不在庫的角色補進自訂角色、新 conv（新 id、帶快照與 memory）unshift 並切換。

**選錯檔案提示** `wrongImportGuidance(buffer, expected)`（expected=settings/backup/archive）：三入口（設定 JSON 匯入、完整備份匯入、📂 存檔開啟）辨認檔案種類——完整備份包、💾 存檔包、設定 JSON、語音 ZIP（有 mp3/wav 無 manifest）、舊 roleplayer/其他頁面檔案（source 不符）——選錯時 alert＋狀態列提示正確入口，**不自動跳轉、不動資料**（文案含「（未改動任何資料）」）。種類正確但損壞維持原錯誤訊息；未知檔案維持原訊息。

**清除目前對話**（🗑️）：confirm 後刪訊息＋已存語音、停播放掛通話、對話保留可重新聊（招呼語重現）。

### 5.15 錯誤處理原則

- 語音合成/播放失敗一律 `reportVoiceError`：alert 跳提示＋狀態列，說明可能原因，不只寫狀態列。
- 文字送出失敗 alert；供應商錯誤保留原始訊息（截斷、遮蔽 key）。
- 匯入失敗不動資料並明說；選錯檔案提示正確入口。
- 用量計數、自動摘要、IndexedDB 寫入失敗不擋主流程。
- 劇本庫載入失敗 alert 引導重新整理。

### 5.16 🎲 骰子與男主角句子庫（僅 NSFW 劇本）

- 入口：footer 🎲 `#diceBtn`，title 原文「隨機生成一句話填進輸入框（NSFW 劇本抽男主角句子庫，可修改再送出）」。點按只填 `#textInput` 並 focus，**不自動送出**，使用者可改再送。
- 啟用條件：目前對話劇本 `category==="NSFW"` 且 `LINES.packs.male` 已載入；否則（非 NSFW、無劇本、lines.json 載入失敗）退回原本 30 句 `RANDOM_LINES` 通用話題，不重複上一句。
- 抽句流程（`drawMaleLine()`，全本地、零 token）：
  1. 變數組裝：`name`／`稱呼` 取目前角色名（最後一則 model 訊息含「主人」時稱呼改「主人」）；`角色稱呼` 取 `script.lineVars` 或依劇本標題關鍵字推導（主管／老師／女將／老闆娘…），推導不到用角色名；`場景`／`道具`／`第三方` 取 `script.lineVars`；`衣物`／`觀察`／`身體反應` 有預設值。
  2. 篩選：`requires` 全部命中劇本 tags、`excludes` 全部未命中、`intensity ≤ script.intensityCap`（預設 5）、模板變數全可填（缺值跳過該句）。
  3. 階段推測 `inferLinePhase(conv)`：關鍵字比對最後一則 model 訊息（門鈴／鑰匙／敲門→risk；高潮→climax；進入／喘息→sex；吻／耳邊→foreplay…），無命中依訊息數（≤2 opening、≤8 flirt、其餘 foreplay）。池子由該 phase 起依序併入 flirt／foreplay／opening／sex／aftercare／risk／climax，累積 ≥10 句為止；同 `repeatGroup` 不連抽。
  4. 加權隨機（漸進強度，v0.18.2）：目標強度＝階段基準（opening 1.5／flirt 2.2／foreplay 3.2／sex 4.0／climax 5.0／risk 3.0）＋進度加成 `min(1, 訊息數/40)`，上限 5；aftercare 目標固定 1.5 不跟著爬。每句權重＝使用次數權重（依 `rn:lineUsage` 遞減、最少 1）× 強度權重 `max(1, round(12 − 4×|intensity − 目標|))`，越接近目標越容易抽中、低強度句隨進度退場。抽中後次數 +1 存回。模擬驗證（櫻子劇本各抽 400 次平均強度）：開場 1.61 → 調情 2.00 → 聊 20 則 2.59 → 進行中 3.63 → 高潮 4.51 → 事後 1.74。
  5. 組裝：填變數與 `{a|b}` 同義變體；25% 機率在句尾附加一個合格 hook（句尾已是問號則不加）。
- 驗證（2026-12-31 上站，commit `754ac940`）：49 部 NSFW 劇本每部可抽 38–49 句；partner_present 兩部抽不到 third_party 句；線上以「隔壁人妻的味噌湯」連抽 5 次皆為新版句子、變數正確填入角色名、無錯誤訊息。注意 GitHub Pages 快取：剛推送後線上可能仍是舊版 index.html，加 `?v=<commit>` 參數可強制更新驗證。

---

## 6. 外部 API

### 6.1 Gemini 文字（generateContent）

- `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`
- Header：`Content-Type: application/json`、`x-goog-api-key: {settings.key}`
- Body：`{systemInstruction:{parts:[{text:systemText}]}, contents:[{role:"user"|"model",parts:[{text}]}], generationConfig:{temperature:0.9, maxOutputTokens:2048}}`
- Timeout 30 秒（AbortSignal.timeout）。
- 備援模型鏈：`[settings.textModel（去 models/ 前綴）, "gemini-3.5-flash-lite", "gemini-3.1-flash-lite"]` 去重依序試；HTTP 429/500/502/503/504 或逾時/網路錯誤 → onBusy 提示「模型忙碌/沒回應，自動切換備援模型…」續試下一個；其他錯誤 break。回覆取 `candidates[0].content.parts` 中非 thought 的 text 串接 trim；空回覆視為失敗續試。全部失敗丟最後錯誤。
- 無 key 丟「還沒填 Gemini API key，請到 ⚙️ 設定填寫。」

### 6.2 Gemini TTS

- `POST https://generativelanguage.googleapis.com/v1beta/models/{settings.ttsModel}:generateContent`（ttsModel 不 encodeURIComponent、無 timeout）
- Header 同上。Body：`{contents:[{parts:[{text:cleanText}]}], generationConfig:{responseModalities:["AUDIO"], speechConfig:{voiceConfig:{prebuiltVoiceConfig:{voiceName:voice}}}}}`，voice＝角色 geminiVoice 或 settings.voice 或 "Kore"。
- 回應取 `candidates[0].content.parts` 中 inlineData（base64 PCM 24kHz 16bit mono）→ 包 44-byte WAV header 成 `audio/wav` Blob。
- 非 2xx 丟「Gemini 語音合成失敗（HTTP {status}），請確認 key 與模型名稱。」；無 inlineData 丟「Gemini 沒有回傳音訊，請再試一次。」
- 30 個預建語音（名,中文標籤）：Aoede 女聲輕快、Kore 女聲堅定、Leda 女聲年輕、Zephyr 女聲明亮、Autonoe 女聲明亮、Callirrhoe 女聲隨和、Despina 女聲柔和、Erinome 女聲清晰、Gacrux 女聲成熟、Laomedeia 女聲活潑、Pulcherrima 女聲果斷、Sadachbia 女聲活潑、Sulafat 女聲溫暖、Vindemiatrix 女聲溫柔、Achernar 女聲柔軟、Sadaltager 女聲博學、Puck 男聲活潑、Charon 男聲沉穩、Fenrir 男聲熱情、Orus 男聲堅定、Enceladus 男聲氣聲、Iapetus 男聲清晰、Umbriel 男聲隨和、Algieba 男聲柔滑、Algenib 男聲沙啞、Rasalgethi 男聲博學、Alnilam 男聲堅定、Schedar 男聲平穩、Achird 男聲友善、Zubenelgenubi 男聲隨性。

### 6.3 Gemini Live（WebSocket）

- `wss://generativelanguage.googleapis.com/ws/google.ai.generativelanguage.v1beta.GenerativeService.BidiGenerateContent?key={encodeURIComponent(settings.key)}`
- onopen 送 setup：`{setup:{model:"models/{liveModel 去 models/ 前綴，預設 gemini-4-live}", generationConfig:{responseModalities:["AUDIO"], speechConfig:{voiceConfig:{prebuiltVoiceConfig:{voiceName:第一位角色 geminiVoice 或 settings.voice}}}}, systemInstruction:{parts:[{text:voicePrompt()}]}, inputAudioTranscription:{}, outputAudioTranscription:{}}}`
- 上行：`{realtimeInput:{audio:{data:base64 PCM16 16kHz, mimeType:"audio/pcm;rate=16000"}}}`（每 1600 samples）、`{realtimeInput:{text}}`（通話中打字）、`{realtimeInput:{audioStreamEnd:true}}`（掛斷）。
- 下行：`serverContent.{interrupted, inputTranscription.text, outputTranscription.text, modelTurn.parts[].inlineData.data（PCM16 24kHz）, turnComplete}`；訊息可能是 string 或 Blob（`ev.data.text()`）。

### 6.4 Fish Audio TTS

- `POST https://api.fish.audio/v1/tts`，timeout 60 秒。
- Header：`Authorization: Bearer {fishKey}`、`Content-Type: application/json`、`model: {fishModel 或 "s3-pro-free"}`（s3-pro-free/s3-pro/drama-3）。
- Body：`{text: taggedText, reference_id: voiceId, format:"mp3"}`；voiceId 經 extractFishVoiceId（抓 24+ hex）。
- 成功回 mp3 Blob（空 Blob 丟錯）；override 參數可覆寫 key/voiceId/model（測試與重新產出用表單值）。
- 錯誤對照 `fishHttpGuidance`（保留 Fish 原始訊息前 200 字）：
  - 401/403：Fish API key 可能錯誤或沒有權限，請到 ⚙️ 設定確認 key。
  - 402：Fish 帳戶餘額不足。
  - 404：找不到這個 Fish 聲音 ID，請確認聲音 ID 是否正確。
  - 429：Fish 額度或速率限制到了（免費模型有 fair-use 上限）：等一下再試，或換付費模型。
  - 5xx：Fish 服務忙碌中，稍後再試。
  - 其他：Fish 回傳錯誤（HTTP {status}）。
  - 逾時：Fish 合成逾時（60 秒），請再試一次。網路失敗：連不上 Fish Audio，請檢查網路後再試。
  - 缺 key/ID：還沒填 Fish API key／聲音 ID，請到 ⚙️ 設定填寫。

### 6.5 OpenAI 相容文字供應商

- `POST {normalizeBaseUrl(baseUrl)}/chat/completions`，timeout 預設 60 秒（測試 30 秒）。
- Header：`Content-Type: application/json`、`Authorization: Bearer {apiKey}`、`HTTP-Referer: {location.origin}`、`X-Title: roleplayer-next`。
- Body：`{model, messages:[{role:"system",content:systemText}, …contents 轉 user/assistant], temperature:0.9（測試 0）, max_tokens:2048（測試 32）}`。
- 回覆解析：`choices[0].message.content`（字串或陣列 parts 取 text/content 串接）trim。
- 空回覆診斷：顯示實際模型 `data.model` 與 `finish_reason`；length＝被長度上限截斷（推理型模型思考用完額度）、content_filter＝被內容過濾擋下、其他＝可能被過濾或免費路由不穩定。
- 錯誤對照 `openAiErrorGuidance`（附供應商原始訊息前 300 字、遮蔽 key）：
  - 401/403：API key 無效或沒有權限，請確認 key 是否正確、帳號是否開通這個模型
  - 404：找不到模型或端點，請確認 Base URL 與模型名稱是否正確
  - 429：額度用完或請求太頻繁，請稍後再試或確認帳號餘額
  - 400/422：請求參數被供應商拒絕，請確認模型名稱與 Base URL
  - 5xx：供應商服務忙碌或出錯，請稍後再試
  - 逾時：{name} 回應逾時，請稍後再試。網路/CORS：連不上 {name}，可能網路問題，或該供應商不支援瀏覽器直連（CORS）…
- 前提：供應商必須支援瀏覽器直連（CORS）。

---

## 7. 還原驗收 checklist

- [ ] 單檔 index.html＋data 三 JSON（scripts／characters／lines），開啟 fetch 載入（no-cache）；scripts／characters 失敗 alert，lines 失敗靜默退回隨機話題；版本顯示 APP_VERSION
- [ ] 成年確認（sessionStorage）、離開回上層；點外面/返回鍵關不掉
- [ ] 頂欄十按鈕順序與行為；場景列角色膠囊點開編輯、儲存即時套用目前對話
- [ ] 劇本庫：搜尋＋十類 pill＋卡片；點劇本顯示出演（castIds 優先）直接開始；更換角色勾 1–3 位（自訂角色可選）
- [ ] 對話列表：開啟/改名/刪除（連語音）、開新對話
- [ ] 角色庫：搜尋＋分類篩選、新增/編輯（內建另存副本）/複製/刪除；編輯器四滑桿、MBTI、招呼語產出、Gemini/Fish 聲音綁定、進階 prompt 覆寫、即時預覽
- [ ] compilePrompt 三段屬性句、MBTI 句、NSFW/非 NSFW 結尾句、actionRatio 五段原文；滑桿拖動即存、下一則生效
- [ ] 聊天：最近 30 則、招呼語第一則進記錄、typing 提示、文字後背景語音不擋下一則、送出解鎖
- [ ] 多角色：輪流/點名（最長名字）/一輪全部、contents 名字前綴、多人 prompt、泡泡說話者名、各自聲音
- [ ] 泡泡：括號分行（60 字）、voiceLabel、…展開（同時一則）、重聽/合成標籤、匯出/重新產出/修改/複製/刪除
- [ ] 語音：括號處理開關（Fish 標籤表/Gemini 剝除、200 字）、聲音優先序、播放鎖與停止、連續播放（跳過無音訊、暫停續播、高亮進度）、語音輸入 zh-TW
- [ ] 通話：Live setup、16k 上行/24k 下行、逐字稿進對話、打字送通話、掛斷清理、單角色主講
- [ ] Fish 聲音庫：測試成功才能新增、改 ID 重測、ID 重複擋、選用/刪除、名稱必填、測試 Fish
- [ ] 文字供應商：測試成功才能新增、key 不回填留空不變更、選用/刪除回 Gemini、錯誤對照與空回覆診斷
- [ ] 用量統計：成功才計、今日/累計、清除、跟備份
- [ ] 長期記憶：>40 且新增 ≥20 自動摘要、附 prompt、🧠 手動編輯/清除/重摘要、跟存檔
- [ ] 語音產生：字數、依供應商選聲音、紀錄播放/複製/刪除、不改全域設定
- [ ] 備份：設定 JSON（含 fishVoices 與對話、含 key 選項）、完整 ZIP（manifest/settings/conversations/audio、四模式、同 id 語音跳過）、💾 存檔（新對話不覆蓋、角色補庫、memory 還原）、語音 ZIP 只出不進
- [ ] 選錯檔案三入口提示正確入口、不跳轉、不動資料；舊頁備份被擋
- [ ] 已存語音清單：播放/匯出/修改/刪語音/刪對話、儲存空間、匯出全部、清除全部
- [ ] ℹ️ 八節＋動態模型；狀態列/providerBadge 文案；🎲 非 NSFW 抽 30 句話題不重複，NSFW 抽句子庫（標籤篩選、階段推測、變數填值、partner_present 不抽第三方句）
- [ ] RWD：560/380 斷點、列內按鈕手機只顯示圖示、safe-area、16px 防放大、100dvh
- [ ] Android 返回鍵：關彈窗→掛通話→連按兩次離開
- [ ] 資料隔離：rn: 前綴、IndexedDB roleplayer-next-audio、與 rp:/vs: 不互通
- [ ] 錯誤一律跳提示（語音/送出/匯入），不只寫狀態列

---

## 8. 已知限制與資料驗證工具

### 8.1 已知限制

- 純靜態無後端：無跨裝置同步、無帳號；換瀏覽器/清網站資料即遺失，靠備份搬家；備份含 key 時為明文，等同密碼。
- 通話單角色（第一位主講）；通話中改設定/滑桿需重撥；通話先開始招呼語不進記錄；通話逐字稿 model 訊息無 speakerId。
- 聊天只送最近 30 則＋記憶摘要，無完整長期上下文；摘要品質依模型。
- 進階 prompt 角色不吃劇本 opening 與 actionRatio（multiPrompt/記憶仍附加）。
- 備份 ZIP 不壓縮、匯入全讀進記憶體，語音多時檔案大。
- 舊版設定檔匯入仍相容。
- OpenAI 相容供應商須支援 CORS；Gemini 對 NSFW 過濾較嚴（ℹ️ 有提示切換供應商）。
- 語音輸入依瀏覽器 Web Speech API（Chrome 較佳）；麥克風/通話需 HTTPS 與權限。
- 顯示分行括號上限 60 字，超過的長括號不分行（合成處理上限 200 字）。
- 用量為本機字元估算，非供應商計費；清除網站資料即歸零（備份可帶回）。
- 頂欄十按鈕在小手機吃緊（≤380px 隱藏 logo 因應）。
- 句子庫目前只有男主角包（female 包為空陣列預留）；階段推測是關鍵字比對，推測不準時池子會併入相鄰階段，不會抽不到句。句子庫本身不跟備份走（內建靜態檔，換裝置開站就有）；`rn:lineUsage` 抽句次數自 v0.18.1 起跟著備份匯出／匯入（舊備份無此欄位，匯入不動現有次數）。

### 8.2 資料驗證工具

`tools/validate_roleplayer_next_data.py`（擴充劇本/角色庫前先跑）：

```bash
python3 validate_roleplayer_next_data.py scripts.json characters.json
python3 validate_roleplayer_next_data.py --url https://userstar-jl.github.io/public-pages/topics/roleplayer-next/data/
```

- ERROR（exit 1，必須修）：劇本/角色 id 重複或缺 id、`characterIds` 指向不存在角色、劇本分類不在 categories、劇本無 characterIds、NSFW 劇本非 adult:true。
- WARN（只報告）：角色未被任何劇本引用、角色招呼語空白、NSFW 劇本用非 NSFW 分類角色、非 NSFW 劇本標 adult:true、同一角色被多劇本重用且後面劇本無 greeting 覆寫。
- exit code：0 無錯誤（可有警告）、1 有錯誤、2 用法錯誤。流程：改 JSON → 跑驗證 ERROR 清零、WARN 逐條確認 → 推送後 `--url` 再驗線上。
- 註：工具不驗 castIds；新增三人劇本時人工確認 castIds 為 characterIds 子集、2 位出演、opening 寫明使用者男性。
