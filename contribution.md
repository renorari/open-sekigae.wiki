# コントリビューションガイド

貢献を歓迎します！  
バグ報告、機能リクエスト、プルリクエストなど、どんな形でも構いません。

## 📝 開発の流れ

1. このリポジトリをフォークする
2. 機能ブランチを作成する (`git checkout -b jane/amazing-feature`)
3. 変更をコミットする (`git commit -m '✨ add: add some amazing feature'`)
4. ブランチにプッシュする (`git push origin jane/amazing-feature`)
5. プルリクエストを開く

## 📏 コミット・プルリクエストのガイドライン

### コミットメッセージ

コミットメッセージは以下の形式に従ってください：

```text
<絵文字> <type>: <説明>
```

**Type一覧:**

- `✨ add`: 新機能の追加
- `🐛 fix`: バグ修正
- `📝 docs`: ドキュメントの更新
- `♻️ refactor`: リファクタリング
- `💄 style`: コードの見た目の変更（スペース、フォーマット等）
- `⚡ perf`: パフォーマンスの改善
- `✅ test`: テストの追加・修正
- `🔧 chore`: ビルドプロセスやツールの変更

などわかりやすく書いてください。

**例:**

```text
✨ add: implement automatic seat lottery animation
🐛 fix: resolve seat assignment conflict in manual mode
📝 docs: update installation instructions
```

### ブランチ命名規則

ブランチ名は以下の形式にしてください：

```text
<ユーザー名>/<機能名>
```

**例:**

- `jane/lottery-animation`
- `john/responsive-design`
- `alex/export-feature`

### プルリクエスト

```text
<ユーザー名>/<機能名>
```

- **タイトル**: 変更内容を簡潔に表現
- **説明**: 以下の項目を含める
  - 変更の目的・背景
  - 実装した機能の詳細
  - テスト方法
  - 関連するIssue番号（あれば）
  - スクリーンショット（UI変更の場合）

### コード品質

- ESLintのルールに従ってください
- TypeScriptの型チェックを通してください
- 可読性の高いコードを心がけてください
- 適切なコメントを記述してください

## 🧹 カスタムESLintルール

このプロジェクトでは、以下のカスタムESLintルールを使用しています：

- `@renorari/no-unquoted-keys`: オブジェクトのキーに引用符の使用を強制