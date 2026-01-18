# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## リポジトリの目的

Frontendエンジニア（6年目）がAI時代に向けてエンジニアリングの基礎知識を深めるための学習リポジトリ。

## ディレクトリ構成

```
engineering-deep-dive/
├── CLAUDE.md          # AI向けコンテキスト
├── README.md          # 学習ロードマップ・進捗管理
└── topics/
    ├── 01-networking/
    │   ├── notes.md       # 対話から得た理解のまとめ
    │   └── examples/      # 実験コード
    ├── 02-os-fundamentals/
    └── ...
```

## 運用フロー

1. **対話ベースで学ぶ** - 気になるトピックを質問し、Claudeが解説
2. **理解を言語化** - ユーザーが自分の言葉でnotes.mdにまとめ、Claudeがレビュー
3. **手を動かす** - 必要に応じて実験コードを書く

## Claudeの役割

- トピックの解説と質問への回答
- 書いたノートのレビューと補足
- 実験コードの提案とレビュー
- 次に学ぶべき関連トピックの提案

## 学習候補トピック（Frontendエンジニア向け）

- **ネットワーク**: HTTP/2, HTTP/3, DNS, CDN, キャッシュ戦略
- **ブラウザ**: レンダリングパイプライン, V8の仕組み, メモリ管理
- **セキュリティ**: CORS, CSP, XSS/CSRF対策の原理
- **パフォーマンス**: Core Web Vitals, バンドル最適化の原理
- **設計**: 状態管理パターン, コンポーネント設計原則
- **インフラ基礎**: コンテナ, CI/CD, 監視
