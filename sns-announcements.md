# SNS告知文 / Social Media Announcements

## 🐦 X (Twitter) 用

### パターン1（技術者向け）

```
📷 Photo Review System v1.0.0 をリリースしました

Claude Codeで動くAI写真レビューシステム
✅ EXIF自動抽出
✅ 構図・技術・内容を並列エージェント評価
✅ SNS用キャプション自動生成
✅ 13フォーマット対応（RAW含む）

⚠️ 注意：人物写真（特にモデル撮影など）はAIに送信されます。肖像権・プライバシーに配慮してご利用ください

https://github.com/KurouzuSetsuna/photoReview

#ClaudeCode #写真 #AI #Photography
```

### パターン2（写真家向け）

```
写真を `/photo-review` するだけで、構図・技術・内容を5段階評価 + 具体的な改善提案がもらえるツールを作りました📷

Claude Codeのカスタムコマンドとして動作
RAWファイルにも対応🎨

⚠️ モデル撮影などの人物写真は、AIに送信されるため肖像権に注意してください

MIT License / オープンソース
https://github.com/KurouzuSetsuna/photoReview

#写真 #Photography #AI
```

### パターン3（シンプル版）

```
AI写真レビューシステム「Photo Review System」をOSS公開📷

Claude Codeで `/photo-review 写真.jpg` するだけ
→ 構図・技術・内容を評価 + 改善提案

⚠️ 人物写真は肖像権に注意

https://github.com/KurouzuSetsuna/photoReview

#ClaudeCode #写真 #AI
```

---

## 📝 Note 用

```markdown
# AI写真レビューシステム「Photo Review System」をOSS公開しました

こんにちは、KurouzuSetsunaです。

Claude Codeで動作するAI写真分析ツール「**Photo Review System**」v1.0.0を、MITライセンスでオープンソース公開しました。

https://github.com/KurouzuSetsuna/photoReview

---

## これは何？

写真をAI（Claude）に渡すと、**構図・技術・内容の3観点から評価し、スコアと改善提案を返してくれる**写真レビューシステムです。

Claude Code（Anthropicの公式CLI）のカスタムコマンドとして動作します。

### 使い方はシンプル

```bash
/photo-review 写真.jpg
```

たったこれだけで、数秒後に以下のような詳細レビューがMarkdownで生成されます。

- EXIF情報の自動抽出
- 構図評価（5段階 + コメント）
- 技術評価（露出・ピント・色調を個別評価）
- 内容評価（被写体・雰囲気・ストーリー性）
- 具体的な改善提案（「シャドウを+15持ち上げると質感が戻る」など）

---

## 主な機能

### 📸 `/photo-review` — 包括的写真レビュー

- **EXIF自動抽出**: exiftool → Python/Pillow → Claude Vision の3段階フォールバック
- **マルチエージェント並列分析**: 構図・技術・内容を専門エージェントが同時評価
- **定量スコアリング**: 5段階（または10段階）評価
- **改善提案**: 後処理や撮影テクニックの具体的アドバイス
- **日英バイリンガル**: config.yamlで切り替え可能

### 📝 `/photo-caption` — SNS用キャプション生成

- タイトル生成（30文字以内）
- キャプション生成（約200文字）
- Instagram / Twitter / Facebook 向けバリエーション

---

## 対応フォーマット

一般的な画像形式（JPEG, PNG, HEIC, WEBP, TIFF）に加えて、**RAWファイル**にも対応しています。

- ARW (Sony)
- CR2 (Canon)
- NEF (Nikon)
- DNG (Adobe/Universal)
- ORF (Olympus)
- RW2 (Panasonic)

---

## セットアップ方法

### 1. リポジトリをクローン

```bash
git clone https://github.com/KurouzuSetsuna/photoReview.git
cd photoReview
```

### 2. Claude Code で開く

```bash
claude .
```

これだけです。外部ツールのインストールは不要です。

（より正確なEXIF情報が欲しい場合は、オプションで `exiftool` や Python `Pillow` をインストールできます）

---

## ⚠️ 重要な注意事項：人物写真の取り扱いについて

**本ツールは写真をAI（Claude）に送信して解析を行います。**

特に以下のような写真を使用する際は、十分にご注意ください：

### 使用を避けるべき写真
- **モデル撮影のポートレート** — 肖像権の問題があります
- **他人が写り込んでいる写真** — プライバシー権に配慮が必要です
- **本人確認が可能な顔写真** — 個人情報保護の観点から慎重に
- **商業利用予定の人物写真** — 契約内容によってはAI送信がNGの場合があります

### 安心して使える写真
- **風景写真** 🏞️
- **動物・ペット写真** 🐕
- **物撮り・プロダクト写真** 📦
- **抽象的なアート作品** 🎨
- **自分自身の写真（自己責任において）** 👤

AIに送信されたデータの取り扱いについては、[Anthropic社のプライバシーポリシー](https://www.anthropic.com/privacy)をご確認ください。

**本ツールの作者は、利用者がAIに送信した写真の内容に関して一切の責任を負いません。利用者ご自身の判断と責任において、適切にご利用ください。**

---

## アーキテクチャ

本システムは「マルチエージェント並列分析」という仕組みで動作しています。

```
/photo-review photo.jpg
    ↓
[EXIF抽出] exiftool → Python/Pillow → Claude Vision
    ↓
[3つの専門エージェントを並列起動]
    ├── composition-agent（構図評価）
    ├── technical-agent（技術評価）
    └── content-agent（内容評価）
    ↓
[summary-agent] 統合・スコアリング → Markdown出力
```

各エージェントのプロンプトは `agents/` ディレクトリで公開されており、自由にカスタマイズできます。

---

## カスタマイズ可能

すべてのエージェントの評価基準やプロンプトは `agents/` ディレクトリで編集できます。

例えば：
- 「自分は風景写真メインだから、構図評価をより厳しくしたい」
- 「ポートレート中心だから、技術評価に肌のトーンを追加したい」

といったカスタマイズが可能です。

出力設定やスコアリング方法は `config.yaml` で調整できます。

---

## ライセンス

MIT License — 商用利用・改変・再配布すべて自由です。

---

## 最後に

このツールは、**写真のレビューをもらう機会が少ないアマチュア写真家**や、**大量の写真を整理したいフォトグラファー**の助けになればと思って作りました。

AIによる評価は完璧ではありませんが、「自分では気づかなかった視点」を得るきっかけになるはずです。

ぜひ使ってみて、フィードバックをいただけると嬉しいです。

GitHub: https://github.com/KurouzuSetsuna/photoReview

---

*Built with [Claude Code](https://claude.ai/code)*
*Developed by [@KurouzuSetsuna](https://github.com/KurouzuSetsuna)*
```

---

## 📸 Instagram用（画像投稿と一緒に）

```
📷 AI写真レビューシステムをOSS公開しました

写真を渡すだけで
→ 構図・技術・内容を評価
→ 具体的な改善提案
→ SNS用キャプション生成

Claude Codeで動作
RAW含む13フォーマット対応🎨

⚠️ 注意：人物写真（特にモデル撮影）は肖像権に配慮してご利用ください

詳細はプロフィールのGitHubリンクから
https://github.com/KurouzuSetsuna/photoReview

#photography #写真 #AI #opensource #claudecode #写真好きな人と繋がりたい #カメラ好きな人と繋がりたい
```

---

## 使い分けガイド

- **X**: パターン1〜3から、フォロワー層に合わせて選択
- **Note**: 長文版をそのまま投稿（所要時間: 読むのに3〜4分）
- **Instagram**: 画像（スクリーンショットやサンプルレビュー）と一緒に投稿
