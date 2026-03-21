> [!IMPORTANT]
> このコマンドは [Claude-Code-Session-Management](https://github.com/GoukiKatagiri/Claude-Code-Session-Management) に統合されました。最新版はそちらを参照してください。

# /retro - Claude Code Session Retrospective Command

セッション終了時にワークフローを振り返り、改善提案を行う [Claude Code](https://docs.anthropic.com/en/docs/claude-code) のカスタムスラッシュコマンドです。

## 概要

`/retro` は、Claude Code のセッション全体を分析し、以下を自動で行います:

1. **セッション分析** — 作業内容・ツール利用傾向・手戻り箇所を整理
2. **既存リソース確認** — コマンド・スキル・エージェントの未活用を検出
3. **改善機会の特定** — 4カテゴリ（未活用リソース / 新規候補 / CLAUDE.md改善 / ワークフロー改善）で整理
4. **レポート出力** — 優先度・コスト付きのテーブルで表示
5. **ユーザーとの相談** — どの改善を今すぐ実行するか選択
6. **改善実行** — 選択した項目をその場で適用

## インストール

`retro.md` を Claude Code のコマンドディレクトリにコピーします:

```bash
# グローバルコマンドとして追加（全プロジェクトで使用可能）
cp retro.md ~/.claude/commands/retro.md
```

プロジェクト固有のコマンドとして追加する場合:

```bash
# プロジェクトのルートで実行
mkdir -p .claude/commands
cp retro.md .claude/commands/retro.md
```

## 使い方

Claude Code のセッション中に以下を入力:

```
/retro
```

セッション終了前の振り返りとして使うのが効果的です。

## 前提条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI がインストール済みであること

## License

[MIT](LICENSE)
