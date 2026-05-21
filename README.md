# パーソナル図解（AI-ZEMI 配布版）

自分の仕事に特化した図解スキルを作るためのリポジトリです。

汎用の図解ツール（[aizemi-zukai-tool](https://github.com/rafau1784-blip/aizemi-zukai-tool)）は、誰の仕事にも使えるツールです。パーソナル図解スキルは、その汎用ツールに「読者は誰か」「どう伝えるか」を書き込んだものです。

## この課題でやること

自分の仕事に最適化した図解スキルを作り、毎回同じ品質で文脈に合った図解を AI に作らせます。

## リポジトリの取得

講師から共有された GitHub の URL からクローンしてください。

```bash
git clone https://github.com/rafau1784-blip/aizemi-personal-visual-explainers.git
cd aizemi-personal-visual-explainers
```

Cursor でこのフォルダを開き、以降の手順に進みます。

### Cursor のチャットでクローンする場合

チャットに次を貼り付けて送信してください。

```text
https://github.com/rafau1784-blip/aizemi-personal-visual-explainers をクローンして。
保存場所を聞かれたら、わからなければ「おまかせ」と答えてください。
完了したら、そのフォルダを Cursor の新しいウィンドウで開いてください。
```

## 前提知識（先に済ませておくこと）

- Cursor のセットアップ
- 汎用図解ツール [aizemi-zukai-tool](https://github.com/rafau1784-blip/aizemi-zukai-tool) のクローンと「自己紹介の図解を作ってみる」
- 図解ツールの使い方（上記リポジトリの README）

## フォルダの中身

```
aizemi-personal-visual-explainers/
├── .claude/skills/
│   ├── creating-skills/                  ← スキルの作り方ガイド
│   └── creating-visual-explainers/       ← 図解を生成するスキル
├── sample/
│   └── majiai-diagram/                   ← 作成例（本気AIの図解スキル）
├── output/                               ← 生成した図解の保存先
├── .cursor/rules/                        ← AI-ZEMI 向けの Cursor ルール
└── README.md                             ← この説明書
```

| フォルダ | 説明 |
|---------|------|
| `.claude/skills/creating-skills/` | スキル設計の原則・パターン集 |
| `.claude/skills/creating-visual-explainers/` | 図解 HTML を生成するスキル |
| `sample/majiai-diagram/` | 本気AIの図解スキル（構造の参考例） |
| `output/` | 生成した図解の保存先 |

`.claude/` が見えないときは、チャットで「`.claude/skills/` の中身を見せて」と依頼してください。

## まず作成例を見る

`sample/majiai-diagram/.claude/skills/diagram-maji/` の `SKILL.md` と `references/` を読み、スキルの全体像をつかんでください。

## パーソナル図解スキルの作り方

### 学習の流れ（5ステップ）

```
  ① パーソナル図解スキルの仕組みを理解する
              ↓
  ② スキル設計のポイントを押さえる（creating-skills/）
              ↓
  ③ このリポジトリを開き、sample/ を確認する
              ↓
  ④ 最重要 — ヒアリングシートで「誰のどんな課題を解くか」を言語化する
              ↓
  ⑤ ヒアリングシートを AI に渡してスキルを生成する
```

### ヒアリングシート（4問）

1. **あなたの仕事** — 業界・職種・主な業務
2. **誰が図解を見るか** — 読者は誰か。どの程度の知識があるか
3. **最近、図解があれば助かった場面** — 1〜2ヶ月以内の具体例
4. **読み終わったあとの状態** — 「〇〇な人が△△を見て、□□できる状態」

### AI に渡してスキルを作る（方法A：新規・推奨）

```text
以下のヒアリングシートをもとに、.claude/skills/ 内にパーソナル図解スキルを作成してください。sample/majiai-diagram/.claude/skills/diagram-maji/ を参考に、同様の構造で作ってください。

【ここに記入済みヒアリングシートを貼る】
```

### AI に渡してスキルを作る（方法B：既存をカスタマイズ）

```text
以下のヒアリングシートをもとに、.claude/skills/creating-visual-explainers/ をカスタマイズしてください。ヒアリングシートの内容を references/ に追加し、SKILL.md のワークフローにも反映してください。

【ここに記入済みヒアリングシートを貼る】
```

ファイル作成の許可を求められたら **Accept** を押してください。

### 生成されたファイルを確認・育てる

| ファイル | 役割 |
|----------|------|
| `SKILL.md` | 全体設計 |
| `references/` | ヒアリング内容・用語ルール・デザイン指示 |

`SKILL.md` と `references/` に同じ情報が重複していないか確認し、ズレがあればチャットで修正を依頼してください。

## 図解を作る

パーソナル図解スキルができたら、チャットで「○○を図解して」と依頼します。生成物は `output/` に保存されます。

## 図解を共有する

- **手元で見る** — `output/` 内の HTML をブラウザで開く（準備不要）
- **PDF** — 図解ページ下部の「PDF」ボタン
- **URL で共有** — Node.js + Surge（初回のみ AI が案内）

URL 公開の詳細は [aizemi-zukai-tool の README](https://github.com/rafau1784-blip/aizemi-zukai-tool/blob/main/README.md) の「図解を共有するには」を参照してください。

## 提出物と発表（月次課題）

1. パーソナル図解スキルで作った図解の URL
2. （任意）スキル作成の工夫をまとめた図解の URL

発表は 1 人 3 分程度。利用シーンとスキル設計の工夫を話してください。

## 困ったとき

1. **AI に聞く** — エラー文やスクリーンショットをチャットに貼る
2. **AI-ZEMI Slack の質問チャンネル** — 「AI にこう聞いたが解決しなかった」と経緯を添えて相談
3. **問い合わせフォーム** — 試したことをすべて書いて運営に連絡

- Slack の DM・メンションでの個別質問には対応していません
- 運営への連絡は**必ずフォーム**から

### 図解の出力が想定と違う

スキルへの文脈不足の可能性があります。足りない情報を AI に渡し、スキルファイルに追加してください。

### Surge へのデプロイでエラー

[aizemi-zukai-tool の README「困ったとき」](https://github.com/rafau1784-blip/aizemi-zukai-tool/blob/main/README.md) を確認し、解決しなければ上記の相談フローへ。

---

Mac / Windows どちらでも使えます。AI-ZEMI 運営が動作確認済みです。
