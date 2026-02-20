---
description: セッション振り返り（包括分析 + バックログ蓄積）
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion
---

セッション全体を振り返り、改善機会を5カテゴリで特定し、トリアージ型フローで実行・蓄積してください。

## Step 1. セッション分析

**会話の全履歴を振り返り**、以下を整理する:

- 今回のセッションで行った作業の概要
- 使ったツール、スキル、コマンドの傾向
- 繰り返し行った操作パターン
- 時間がかかった作業や手戻りがあった箇所
- 手動で行ったが自動化できそうな操作

## Step 2. 既存リソースの確認

使えたのに使わなかったものがないか検出する。以下をすべて読み込む:

```bash
ls ~/.claude/commands/
ls ~/.claude/skills/
ls ~/.claude/agents/
```

- 各コマンドの description を確認（frontmatter の description 行）
- プロジェクトの `CLAUDE.md` の設定を確認
- Claude Code のプロジェクト memory（`MEMORY.md`）の記録を確認

## Step 3. 改善機会の特定

以下の5つの視点で改善機会を整理する:

- **未活用**: 既存コマンド/スキル/エージェントで代替・効率化できた作業
- **新規候補**: 繰り返しパターンを自動化するスキル/コマンド/エージェントの候補
- **CLAUDE.md**: ルール追加・修正が有益な項目
- **ワークフロー**: 作業順序・ツールの使い分け・エージェント活用など、プロセス面の改善
- **原子的クレーム抽出**: セッション中の非自明な発見・判断基準・パターンを抽出

## Step 4. レポート出力

5カテゴリに分類したテーブル + Insight 詳細で出力する:

```
# Retro: {セッション概要}

## セッションサマリー
- 作業内容の要約（2-3行）

## 改善提案

| # | 種別 | タイトル | 影響度 | 工数 |
|---|------|---------|--------|------|
| 1 | Quick Fix | {内容} | 低 | 即時 |
| 2 | Action | {内容} | 高 | 中 |
| 3 | Tension | {内容} | 中 | - |
| 4 | Candidate | {内容} | 高 | 高 |
| 5 | Insight | {要約} | 中 | 低 |

## Insight 詳細

### #5: {タイトル}
- **Claim**: {原子的クレーム}
- **Evidence**: {根拠・背景}
- **Connections**: 既存ノート (強化), 別ノート (拡張)

{閾値発火チェック結果}
```

### 種別の決定基準

- **Quick Fix**: 1-2分で終わる変更。コンテキストを汚染しない（MEMORY.md 1行追記、既存ルールの軽微な追記、既知のtypo修正等）
- **Action**: CLAUDE.md 更新、設定変更等。設計判断を含むもの
- **Tension**: 摩擦・手戻り・非効率の記録
- **Candidate**: 新規コマンド/スキル/エージェントのアイデア
- **Insight**: 再利用可能な構造知・判断基準（原子的クレーム）

### 閾値発火チェック

`~/.claude/sessions/backlog.md` を読み、提案に関連するノードの既存 Tension 件数（status: todo）を確認。同一ノードに2件以上ある場合、新たに Tension を追加すると3件以上になるケースを検出し、レポート末尾に表示:

```
> **[閾値発火]** node: {id} に Tension が {N} 件蓄積。改善を強く推奨。
```

### 制約

- 提案数上限: **10件**（超過時は優先度で絞り込む）
- Insight は一覧テーブルではタイトル要約のみ、別セクションで詳細表示

## Step 5. トリアージ

推奨をベースに、ユーザーが承認 or カスタマイズする。

```
AskUserQuestion:
  question: "トリアージを確認してください（上のテーブル参照）"
  options:
    - label: "推奨通り蓄積"
      description: "Quick Fix はその場実行、他は backlog へ蓄積します"
    - label: "カスタマイズ"
      description: "番号で種別変更を指定します（例: 2→Quick Fix 4→Skip）"
    - label: "全スキップ"
      description: "何も実行せず完了レポートへ進みます"
  multiSelect: false
```

- **推奨通り蓄積**: 推奨に従って Step 6 へ
- **カスタマイズ**: ユーザーが自由入力で変更を指定。未指定の番号は推奨通り
- **全スキップ**: 何もせず Step 7 へ

## Step 6. 実行・蓄積

### Quick Fix（その場実行）

- MEMORY.md への1行追記、既存ルールへの軽微な追記、既知のtypo修正等
- **基準**: ファイル新規作成・設計判断を含まない

### Action / Tension / Candidate / Insight（backlog に蓄積）

`~/.claude/sessions/backlog.md` に追記する。ファイルが存在しない場合は以下のテンプレートで新規作成:

```markdown
# Backlog

/retro で蓄積した改善材料。/backlog で消化する。

## Items
```

追記フォーマット（1件1行）:
```
- id: B-{YYYYMMDD}-{seq} | type: {Action/Tension/Candidate/Insight} | status: todo | impact: {high/medium/low} | title: "{タイトル}" | detail: "{詳細}" | node: "{ノードID}" | links: "{関連ノート}" | source: "{セッション日時}"
```

- `seq`: その日の通番（01, 02, ...）。既存エントリの B-{YYYYMMDD} の最大値 +1
- Insight の `links` フィールド: 接続先ノート（強化/矛盾/拡張/新規）を保持
- Tension 追記後に閾値発火チェック（同一 node で status: todo が3件以上で強調表示）

## Step 7. 完了レポート

```
## /retro 完了

### その場で実施 (Quick Fix)
- {実施内容}（なければ「なし」）

### バックログに蓄積 ({N} 件)
- Action: {a} 件
- Tension: {t} 件（閾値発火: {f} 件）
- Candidate: {c} 件
- Insight: {i} 件

`/backlog` で蓄積を確認・消化できます。
`/handoff` でセッションを終了できます。
```
