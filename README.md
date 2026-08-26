# 園だより PDF → Google カレンダー

毎月または不定期に届く幼稚園のお知らせPDFから、行事・休園日・持ち物などの予定を抽出し、確認・編集後にGoogleカレンダーへ登録する個人向けWebアプリ。

お知らせごとにレイアウトや記載形式が異なるため、固定的なルールによる文字列解析ではなく、Gemini APIを利用して予定情報を構造化する。

Google Apps Script（GAS）を使い、PDFの検知、Gemini APIによる解析、確認依頼の通知、プレビュー画面での編集、Googleカレンダーへの登録までを一連のワークフローとして実装している。

AIの抽出結果をそのまま登録せず、利用者が内容を確認し、必要な予定だけを選択してから反映できる設計とした。

> **学習用リポジトリ** — 設計の記録。実装コードは GitHub には含めない。

---

## 解決したいこと

幼稚園からは、毎月の園だよりに加えて、行事案内や予定変更などのお知らせが不定期にPDFで届く。

これらのPDFは、カレンダー形式、文章形式、表形式など、お知らせによってレイアウトや予定の記載方法が異なる。そのため、決まった位置やキーワードだけを読み取る固定的な処理では対応しにくい。

また、お知らせが届くたびにPDFを読み、子どもに関係する予定を探し、日付や時間を確認しながらGoogleカレンダーへ手入力する必要がある。件数は多くなくても同じ確認・転記作業が繰り返し発生し、予定の見落としや入力ミスも起こり得る。

そこで、本ツールではGemini APIを利用し、形式の異なるPDFから予定名・日付・時間・補足事項を抽出して、共通形式の予定候補へ変換する。そのうえで、一連の作業を次の流れに統一した。

指定したGoogle DriveフォルダへPDFを保存する
Gemini APIで予定候補を抽出・構造化する
GmailでプレビューURLを受け取る
専用画面で内容を確認・修正し、登録する予定を選択する
選択した予定だけをGoogleカレンダーへ登録する

これにより、形式の異なるお知らせが届いた場合でも、毎回同じ手順で内容を確認し、必要な予定をGoogleカレンダーへ登録できる。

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
