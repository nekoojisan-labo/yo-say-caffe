# 🧚 妖精カフェ物語 - 共同開発ルール

> **このドキュメントを読めば、誰でもすぐに開発に参加できます**

---

## 📌 30秒でわかる開発フロー

```
あなたの作業ブランチ              main(本番・GitHub Pagesに自動公開)
       │                               │
       │  ① main から作業ブランチを切る │
       │  ② 作業・コミット              │
       ├────────── ③ PR ─────────────→│
       │                               │
                                  nekoojisan が
                                  レビューしてマージ
```

- 統合用の中間ブランチ（develop / feature/goro-port）は使いません。PR の宛先は常に `main` です
- 1つの PR は「1つのまとまった作業」にします（細かいコミットはブランチ内でまとめてから出す）

---

## 🌳 ブランチ構造

```
main (本番)
 │
 ├── claude/xxx   (Claude Code の作業)
 ├── codex/xxx    (Codex の作業)
 └── feature/xxx  (人間・その他の作業)
```

| ブランチ | 用途 | マージ権限 |
|---------|------|-----------|
| `main` | 安定版。push すると GitHub Pages に自動デプロイ | **nekoojisanのみ** |
| `claude/*`, `codex/*`, `feature/*` | 各自の作業用 | 本人のみ |

---

## 🔄 作業の流れ

### Step 1: 作業開始
```bash
git fetch origin main
git checkout -b claude/あなたのタスク名 origin/main
```

### Step 2: 作業中
- こまめにコミット（1機能 = 1コミット）
- 共有ファイル（types/index.ts等）を触る場合は、PR説明にその旨を書く
- 作業が長引いたら `git merge origin/main` で main に追従する

### Step 3: 作業完了
```bash
npm run build          # ビルドが通ることを確認
git push -u origin claude/あなたのタスク名
# → GitHub で main 宛ての PR を作成
```

### Step 4: マージ
- nekoojisan がレビューして main にマージ
- マージ後、作業ブランチは削除してOK

---

## 📁 担当領域（コンフリクト防止）

### 原則: **1ファイル = 1担当者**

```
src/
├── components/
│   ├── scenario/*      ← UI担当AI
│   ├── gallery/*       ← UI担当AI
│   └── common/*        ← 共有（追記のみ）
│
├── data/
│   └── events/*        ← データ担当AI
│
├── game/
│   └── scenarios/*     ← シナリオ担当AI
│
├── store/*             ← 共有（要相談）
├── types/*             ← 共有（追記のみ）
│
public/assets/          ← 人間（nekoojisan）
```

### 共有ファイルのルール

| ファイル | ルール |
|---------|--------|
| `src/types/index.ts` | **追記のみ**、既存を変更しない |
| `src/App.tsx` | **追記のみ**、編集後すぐpush |
| `src/store/*.ts` | 拡張時は他のAIに通知 |
| `package.json` | 依存追加時は他に通知 |

---

## 🚫 やってはいけないこと

| NG | 理由 |
|----|------|
| ❌ 他の人が担当中のファイルを編集 | コンフリクト発生 |
| ❌ mainに直接push | 絶対NG |
| ❌ 既存の型定義を変更 | 全体に影響する |
| ❌ force push | 履歴が壊れる |

---

## ✅ 作業前チェックリスト

```
□ main から最新を取得した
□ 担当ファイルがTASK_ASSIGNMENTS.mdに記録されている
□ 他の人が同じファイルを触っていない
□ ブランチ名が claude/xxx または codex/xxx 形式
```

---

## 💬 通知が必要な場面

| 場面 | 通知内容 |
|------|---------|
| 作業開始時 | 「○○を担当します」 |
| 共有ファイル編集時 | 「types/index.ts に△△を追加しました」 |
| PR作成時 | 「○○のPRを出しました、レビューお願いします」 |
| 大きな設計変更時 | 事前に相談 |

---

## 📋 現在の担当状況

**→ [TASK_ASSIGNMENTS.md](./TASK_ASSIGNMENTS.md) を確認**

---

## 🛠️ よく使うコマンド

```bash
# 開発サーバー起動
npm run dev

# 型チェック
npm run type-check

# lint
npm run lint

# デスクトップ版ビルド
npm run electron:build:win   # Windows
npm run electron:build:mac   # Mac
npm run electron:build:linux # Linux
```

---

## ❓ 困ったら

1. **コンフリクトが起きた** → 相手のAIに相談、どちらの変更を優先するか決める
2. **どのファイルを触ればいいかわからない** → DEVELOPMENT_GUIDE.md を確認
3. **担当が被った** → TASK_ASSIGNMENTS.md を確認して調整

---

## 📚 関連ドキュメント

| ドキュメント | 内容 |
|-------------|------|
| [DEVELOPMENT_GUIDE.md](./DEVELOPMENT_GUIDE.md) | 開発手順、優先順位、チェックリスト |
| [TASK_ASSIGNMENTS.md](./TASK_ASSIGNMENTS.md) | 誰が何を担当しているか |
| [COLLABORATION_GUIDE.md](./COLLABORATION_GUIDE.md) | 詳細な共同開発ルール |
