# 📷 Photo Review System

**AIによる写真レビュー・キャプション生成システム for Claude Code**
**AI-powered photo review and caption generation system for Claude Code**

[Claude Code](https://claude.ai/code) のカスタムコマンドとして動作するマルチエージェント写真解析システムです。
`/photo-review` と `/photo-caption` の2つのコマンドで、写真の詳細な評価からSNS投稿用キャプションまでを自動生成します。

---

## 概要 / Overview

| コマンド | 機能 |
|---|---|
| `/photo-review <画像>` | EXIF情報 + 構図・技術・内容の並列エージェント評価 + スコア + 改善提案 |
| `/photo-caption <画像>` | タイトル（30文字以内）+ キャプション（200文字） + Instagram / Twitter / Facebook 用文章 |
| `/exhibition-review <JSON>` | 展示レイアウト分析 + 個別写真評価 + 配置構成レビュー（exhibitionDisplaySimulator形式） |

**対応フォーマット:** JPEG, PNG, HEIC, WEBP, TIFF, RAW (ARW, CR2, NEF, DNG, ORF, RW2)

---

## セットアップ / Setup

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

### 3. APIキーを設定

Claude Code が Claude API に接続するために、Anthropic の API キーが必要です。

```bash
export ANTHROPIC_API_KEY="your-api-key-here"
```

[Anthropic Console](https://console.anthropic.com/) でAPIキーを取得できます。

### 4. （オプション）EXIF精度を上げる

より正確なEXIF情報を取得したい場合、以下のいずれかをインストールしてください。

**exiftool（推奨）:**
```bash
# macOS
brew install exiftool

# Ubuntu/Debian
sudo apt-get install libimage-exiftool-perl

# Windows
# https://exiftool.org/ からダウンロード
```

**Python + Pillow:**
```bash
pip install Pillow
```

インストールしない場合は、Claude が画像を見てEXIF情報を推定します（推定値には「(推定)」と表示されます）。

---

## 使い方 / Usage

### 写真レビュー

```
/photo-review /path/to/your/photo.jpg
```

出力先: `reviews/photo-20260618.md`

### キャプション生成

```
/photo-caption /path/to/your/photo.jpg
```

出力先: `captions/photo-caption-20260618.md`

### 展示レビュー

```
/exhibition-review /path/to/exhibition-layout.json
```

出力先: `exhibitions/exhibition-layout-20260618.md`

**注意:** 入力ファイルは [exhibitionDisplaySimulator](https://github.com/KurouzuSetsuna/exhibitionDisplaySimulator) からエクスポートしたJSON形式である必要があります。

### 出力例 / Example Output

- [レビューサンプル / Sample Review](examples/sample-review.md)
- [キャプションサンプル / Sample Caption](examples/sample-caption.md)

---

## カスタマイズ / Customization

`config.yaml` を編集して動作を変更できます。

```yaml
# 出力言語: ja (日本語) or en (English)
language: ja

output:
  reviews_dir: reviews/      # レビュー出力先
  captions_dir: captions/    # キャプション出力先
  exhibitions_dir: exhibitions/  # 展示レビュー出力先

review:
  scoring: 5                 # スコアの最大値 (5 or 10)

exhibition:
  scoring: 5                 # 展示スコアの最大値 (5 or 10)
  include_technical: false   # 個別写真の詳細技術分析を有効化

caption:
  title_max_chars: 30      # タイトルの最大文字数
  caption_max_chars: 200   # キャプションの目標文字数
  sns_platforms:           # 生成するSNSプラットフォーム
    - instagram
    - twitter
    - facebook
```

評価観点やプロンプトを変更したい場合は `agents/` ディレクトリ内のファイルを編集してください。

---

## 対応フォーマット / Supported Formats

本システムは以下の13フォーマットに対応しています：

| カテゴリ | フォーマット |
|---|---|
| 一般画像 | JPEG, PNG, WEBP, HEIC, TIFF |
| RAWファイル | ARW (Sony), CR2 (Canon), NEF (Nikon), DNG (Adobe/Universal), ORF (Olympus), RW2 (Panasonic) |

> **注意:** RAWファイルはEXIF情報の読み取りに exiftool が必要です。exiftool がない場合、Claude Vision による推定値が使用されます。

---

## ⚠️ プライバシーに関する重要な注意事項 / Important Privacy Notice

> **本ツールは写真をAI（Claude）に送信して解析を行います。**
>
> **人物が写った写真（ポートレート、集合写真など）をAIに送信すると、その画像データがAnthropicのAPIを通じて外部サービスに送信されます。**
>
> - 本人や第三者の顔・個人が特定できる写真の使用は、**ご自身の責任において慎重に判断してください**
> - 本ツールの作者は、利用者がAIに送信した写真の内容に関して**一切の責任を負いません**
> - 商業利用・肖像権・プライバシー権については、利用者ご自身が適切に確認・対応してください
> - ご利用前に [Anthropic社のプライバシーポリシー](https://www.anthropic.com/privacy) および利用規約を必ずご確認ください

> **This tool sends photos to an AI (Claude) via the Anthropic API for analysis.**
>
> **Uploading photos containing people (portraits, group shots, etc.) transmits that image data to an external service.**
>
> - Use photos of identifiable individuals at your own discretion and responsibility
> - The author of this tool bears no responsibility for the content of photos submitted to AI by users
> - Users are solely responsible for ensuring compliance with portrait rights, privacy laws, and applicable regulations
> - Please review [Anthropic's Privacy Policy](https://www.anthropic.com/privacy) and Terms of Service before use

---

## アーキテクチャ / Architecture

```
/photo-review photo.jpg
    ↓
[.claude/commands/photo-review.md]
    ├── EXIF取得 (exiftool → Python/Pillow → Claude Vision)
    └── Agent ツールで3エージェントを並列起動
          ├── composition-agent (構図評価)
          ├── technical-agent   (技術評価)
          └── content-agent     (内容評価)
    ↓
[summary-agent] → 統合・スコアリング → reviews/*.md
```

```
/photo-caption photo.jpg
    ↓
[.claude/commands/photo-caption.md]
    └── caption-agent (タイトル + キャプション + SNS文章生成)
    ↓
captions/*.md
```

```
/exhibition-review layout.json
    ↓
[.claude/commands/exhibition-review.md]
    ├── 個別写真を並列分析
    │     └── exhibition-photo-agent × N (色調・被写体・雰囲気)
    ├── 配置構成を分析
    │     └── exhibition-layout-agent (バランス・間隔・動線・壁面利用率)
    └── 統合レビュー生成
          └── exhibition-summary-agent
    ↓
exhibitions/*.md
```

---

## ライセンス / License

MIT License — see [LICENSE](LICENSE)

---

*Built with [Claude Code](https://claude.ai/code)*
