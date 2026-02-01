# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

ユーザー定義CSSをウェブサイトに注入するChrome拡張機能。現在はJ-Grants Portal（jgrants-portal.go.jp）向けのダークモードCSSを提供。

## アーキテクチャ

- **manifest.json**: 拡張機能のマニフェスト（Manifest V2）。`content_scripts`でURLパターンとCSSファイルのマッピングを定義
- **style/**: サイトごとのCSSファイルを格納。ファイル名は対象ドメイン名を使用（例：`jgrants-portal.go.jp.css`）

## 新しいサイト用CSSの追加方法

1. `style/`に`{ドメイン名}.css`ファイルを作成
2. `manifest.json`の`content_scripts`配列に新しいエントリを追加:
   ```json
   {
     "matches": ["http://{ドメイン}/*", "https://{ドメイン}/*"],
     "css": ["{ドメイン名}.css"]
   }
   ```

## CSS設計規約

- CSS変数（`:root`）でカラーテーマを定義
- `!important`を使用してサイトのスタイルを確実に上書き
- Angular Material（mat-*、mdc-*）コンポーネントへの対応を考慮
