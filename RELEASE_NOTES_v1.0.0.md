# 📷 Photo Review System v1.0.0

**AI-powered photo review and caption generation system for Claude Code**

---

## 🎉 Initial Release / 初回リリース

Photo Review Systemの最初のリリースです。Claude CodeのカスタムコマンドとしてAIによる写真分析・評価機能を提供します。

This is the first public release of Photo Review System, an AI-powered photo analysis toolkit built as custom commands for Claude Code.

---

## ✨ Features / 主な機能

### `/photo-review` — 包括的写真レビュー / Comprehensive Photo Review

- **EXIF情報の自動抽出** — exiftool, Python/Pillow, Claude Vision による3段階フォールバック
- **マルチエージェント並列分析** — 構図・技術・内容の3観点を専門エージェントが同時評価
- **定量スコアリング** — 各観点を5段階（または10段階）で評価
- **改善提案** — 具体的な後処理・撮影テクニックのアドバイス
- **日英バイリンガル対応** — `config.yaml`で言語切り替え

**EXIF extraction** — 3-tier fallback: exiftool → Python/Pillow → Claude Vision estimation
**Multi-agent parallel analysis** — Composition, technical quality, and content evaluated by specialized agents
**Quantitative scoring** — 5 or 10-point scale per aspect
**Improvement suggestions** — Actionable advice on post-processing and shooting techniques
**Bilingual support** — Japanese/English via `config.yaml`

### `/photo-caption` — SNS用キャプション生成 / Social Media Caption Generator

- **タイトル生成** — 30文字以内の簡潔なタイトル
- **キャプション生成** — 約200文字の説明文
- **SNSプラットフォーム別最適化** — Instagram / Twitter / Facebook 向けバリエーション

**Title generation** — Concise titles (≤30 chars)
**Caption generation** — ~200 character descriptions
**Platform-optimized variants** — Instagram / Twitter / Facebook

---

## 📦 Supported Formats / 対応フォーマット

| Category | Formats |
|---|---|
| **Common images** | JPEG, PNG, WEBP, HEIC, TIFF |
| **RAW files** | ARW (Sony), CR2 (Canon), NEF (Nikon), DNG (Adobe/Universal), ORF (Olympus), RW2 (Panasonic) |

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/KurouzuSetsuna/photoReview.git
cd photoReview

# Open with Claude Code
claude .

# Run a review
/photo-review /path/to/photo.jpg

# Generate a caption
/photo-caption /path/to/photo.jpg
```

---

## 🔧 Requirements / 必要要件

- **Claude Code** — [Get it here](https://claude.ai/code)
- **Anthropic API Key** — [Sign up](https://console.anthropic.com/)
- **Optional for better EXIF:** `exiftool` or Python `Pillow`

---

## 🎨 Customization / カスタマイズ

すべてのエージェントプロンプトと評価基準は `agents/` ディレクトリで編集可能です。
All agent prompts and evaluation criteria are editable in the `agents/` directory.

出力設定やスコアリング方法は `config.yaml` で調整できます。
Output settings and scoring methods can be adjusted in `config.yaml`.

---

## 📄 License

MIT License — See [LICENSE](LICENSE)

---

## 🙏 Credits

Built with [Claude Code](https://claude.ai/code) by Anthropic
Developed by [@KurouzuSetsuna](https://github.com/KurouzuSetsuna)

---

## ⚠️ Privacy Notice / プライバシーに関する注意

**本ツールは写真をClaude AIに送信して解析します。人物が写った写真の使用は、ご自身の責任において慎重に判断してください。**

**This tool sends photos to Claude AI for analysis. Use photos of identifiable individuals at your own discretion and responsibility.**

詳細は [Anthropic Privacy Policy](https://www.anthropic.com/privacy) をご確認ください。
For details, see [Anthropic's Privacy Policy](https://www.anthropic.com/privacy).

---

*First release: 2026-06-18*
