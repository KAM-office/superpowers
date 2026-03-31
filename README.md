# superpowers

Claude Code用スキル集。コード品質向上・開発効率化・AI機能追加を1コマンドで実現します。

## インストール

このリポジトリをCloneして、`.claude/skills/superpowers.md` をプロジェクトまたはグローバルのスキルディレクトリに配置します。

```bash
# プロジェクト単位で使う場合
cp .claude/skills/superpowers.md /your-project/.claude/skills/superpowers.md

# 全プロジェクトで使う場合
cp .claude/skills/superpowers.md ~/.claude/skills/superpowers.md
```

## 使い方

Claude Codeのチャットで以下を入力します。

```
/superpowers quality   # コード品質向上
/superpowers dev       # Issue → 実装 → テスト → PR の自動ワークフロー
/superpowers ai        # AI機能（Claude API）追加
/superpowers           # モードを対話的に選択
```

---

## 機能詳細

### quality — コード品質向上

`git diff` で変更差分を自動取得し、以下を実行します。

1. **コードレビュー** — バグ・セキュリティ・パフォーマンス・可読性を検査
2. **リファクタリング適用** — 問題箇所を直接修正
3. **テスト生成・実行** — 未テストの関数にテストを追加し、既存テストも実行
4. **品質レポート** — 発見・修正内容をまとめて報告

### dev — 開発効率化

Issue番号を渡すだけで、以下のワークフローを自律的に実行します。

1. Issue調査（タイトル・説明・コメントを読む）
2. 実装計画の立案
3. ブランチ作成
4. 実装
5. テスト
6. コミット & PR作成

```
/superpowers dev 42   # Issue #42 に対応
```

### ai — AI機能追加

プロジェクトにClaude APIを使った機能（チャット・要約・分析など）を素早く追加します。

1. 要件ヒアリング
2. Anthropic SDKのセットアップ
3. 機能実装（ストリーミング対応）
4. 環境変数の安全な設定
5. テスト・ドキュメント追加

---

## 必要環境

- [Claude Code](https://claude.ai/code) CLI または IDE拡張
- Git

`dev` モードでGitHub操作を行う場合は `gh` CLIも必要です。

`ai` モードを使う場合は `ANTHROPIC_API_KEY` 環境変数が必要です。

---

## ライセンス

MIT
