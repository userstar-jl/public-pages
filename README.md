# public-pages

公開給朋友瀏覽的個人網頁集合。每個議題一個資料夾，點連結即可直接看，不需要登入。

## 資料夾規劃

```
public-pages/
├── index.html              # 首頁目錄：列出所有公開頁面，依分類分組
├── README.md               # 本說明與存放規則
├── assets/                 # 全站共用素材（圖片、CSS、JS），議題專屬素材放該議題資料夾
└── topics/                 # 所有議題頁面，一議題一資料夾
    └── muse-invite/
        └── index.html      # 議題主頁，檔名固定 index.html
```

## 存放規則

- 一個議題一個資料夾：`topics/<slug>/index.html`，公開網址即 `https://userstar-jl.github.io/public-pages/topics/<slug>/`。
- slug 用小寫英文與連字號，簡短好記、能看出主題，例如 `muse-invite`、`labor-insurance`；不加日期，網址長期穩定，日期寫在首頁目錄的說明裡。
- 議題專屬圖片與附件放在該議題資料夾內；多個議題共用的素材才放 `assets/`。
- 新增議題時，同步在首頁 `index.html` 加上一列連結與一句說明，並歸到合適分類（AI 工具、投資理財、科技程式、生活健康、旅遊休閒、其他）。
- 只放可以公開的內容：不放密碼、token、個人證件、帳戶資料或公司內部文件。私人整理文件放私有 repo，不放這裡。
- 頁面原則上自包含（樣式與腳本寫在同一 HTML），方便搬移與長期保存；全站一律繁體中文。

## Commit 標記規則（多個 Muse 共用）

- 本 repo 由多個 Muse 帳號共用寫入，GitHub 的作者欄位都相同，靠 commit message 的 Co-authored-by 標記分辨是哪一個 Muse 寫的。
- 每次寫入，commit message 最後空一行，加上 `Co-authored-by: <帳號> <<帳號>@users.noreply.github.com>`，例如：

  ```
  新增每日摘要 2026-12-17

  Co-authored-by: lcoco3438 <lcoco3438@users.noreply.github.com>
  ```

- 帳號名稱由使用者告訴每個 Muse，並記在該 Muse 自己的記憶裡。若還不知道自己是哪個帳號，寫入前先問使用者，不要猜，也不要省略標記。
- 讀取不會留下紀錄，只有寫入的 commit 可以分辨來源。
