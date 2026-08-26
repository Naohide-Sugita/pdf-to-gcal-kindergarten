# 園だより PDF → Google カレンダー

幼稚園のお知らせ（PDF）をGeminiで解析しタスク化。ウェブアプリ上で確認、必要に応じて編集したうえで Googleカレンダーに反映する **Google Apps Script（GAS）** の個人向けツール。

> **学習用リポジトリ** — 設計の記録。実装コードは GitHub には含めない。

---

## 解決したいこと

毎月届く園だより PDF から、行事・休み・遠足など必要な予定だけを Google カレンダーに入れたい。  
PDF のアップロードと最終確認だけ手動、それ以外は GAS が自動処理する。

---

## 画面イメージ

### インプット — Drive に PDF を置く

![Drive 受信フォルダに PDF を置いた状態](./docs/images/input-drive.png)

### 通知 — Gmail でプレビュー URL を受け取る

![Gmail のプレビュー通知](./docs/images/gmail-notify.jpg)

### プレビュー — Web App で確認・編集

![プレビュー Web App の画面](./docs/images/webapp-preview.png)

### アウトプット — Google カレンダーに反映

![Google カレンダーに登録された予定](./docs/images/output-calendar.png)

---

## フロー

```mermaid
flowchart TD
  A(["保護者｜PDF を Drive に置く"])

  subgraph GAS ["Google Apps Script が担当する範囲"]
    direction TB

    B["Drive: 新着 PDF を検知"]

    C["Gemini API 連携<br/>PDF を解析 → PreviewJob を生成"]

    D["Gmail 通知<br/>プレビュー URL を送信"]

    subgraph WEB ["Web App（プレビュー）"]
      E["予定一覧を表示"]
      F["編集・チェック"]
      G{"実行 / 却下"}
      E --> F --> G
    end

    H["Google カレンダーに登録<br/>チェック ON の予定のみ"]

    B --> C --> D --> E
    G -->|実行| H
  end

  GEMINI[(Gemini API)]
  C <-->|UrlFetchApp| GEMINI

  A --> B
  G -->|却下| END(["終了（登録しない）"])
```

丸枠 = 保護者の操作。AI の抽出結果はそのまま登録せず、Web App で確認してから「実行」する。
