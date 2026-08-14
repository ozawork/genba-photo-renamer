# Claude Code × GitHub 実践プレイブック

Claude Code と GitHub を「掛け算」で使うための実践パターン集です。上から順に、導入が簡単なものから並べています。

## パターン0: 正式な接続を作る(すべての土台)

Claude と GitHub の連携には3つの入口があります。

**Claude Code on the web (claude.ai/code)** — ブラウザで https://claude.ai/code を開き、GitHubアカウントを連携して Claude GitHub App をインストールし、対象リポジトリへのアクセスを許可します。以後、リポジトリを選んでタスクを依頼するだけで、Claudeがクラウド上でclone・実装・テスト・PR作成まで行います。PCが不要で、スマホからも依頼できるのが強みです。

**Claude Code CLI(ローカル)** — 自分のPCにインストールして使う本来のClaude Codeです。`gh auth login` でGitHub CLIを認証しておけば、Claudeが `gh` コマンドを通じてIssue・PR・リリースまで操作できます。手元のエディタやツールと組み合わせられるのが強みです。

**claude-code-action(GitHub Actions)** — このリポジトリの `.github/workflows/claude.yml` がそれです。Issueに `@claude` とコメントするだけで、GitHub上でClaudeが起動し実装・PR作成まで行います。チームの誰でも(Claudeの契約がなくても)Claudeに仕事を頼めるようになるのが強みです。

## パターン1: Issue駆動開発

やりたいことをすべてIssueに書き溜め、Claudeに「Issue #12 を実装して」と頼むスタイルです。ポイントは、Issueに「やりたいこと」だけでなく「背景・現場でどう困っているか」を書くこと。Claudeは背景を知ると仕様の判断が格段に良くなります。PRの説明に `Closes #12` と書かせれば、マージ時にIssueが自動で閉じ、要望と実装の対応関係が記録として残ります。

## パターン2: PRレビューの自動化

人間が書いたPRでも、Claudeが書いたPRでも、マージ前にClaudeへ「このPRをレビューして」と頼みます。CLIなら:

```
claude "gh pr diff 15 でPR #15の差分を見て、バグ・セキュリティ・設計の観点でレビューし、gh pr review でコメントを付けて"
```

claude-code-action を入れていれば、PRに `@claude このPRをレビューして` とコメントするだけです。

## パターン3: 定期メンテナンスの仕組み化

「毎週月曜の朝、依存ライブラリの更新を確認してPRを作る」「毎朝、未対応Issueを整理して優先度ラベルを付ける」といった定型作業は、GitHub Actionsの `schedule` トリガーとclaude-code-actionの組み合わせ、またはClaudeアプリの「スケジュールされたタスク」で自動化できます。人間は結果のPRを眺めて承認するだけになります。

## パターン4: CLAUDE.md を育てる

リポジトリ直下の `CLAUDE.md` は、Claudeが作業のたびに最初に読む「引き継ぎ書」です。設計方針・触ってはいけない場所・レビューの観点を書いておくと、誰がいつClaudeに頼んでも同じ品質が出るようになります。Claudeの作業で「それは違う」と思った点は、その場で `CLAUDE.md` に追記していくのが育て方のコツです。

## パターン5: ブランチ保護と組み合わせる

Settings → Branches でmainへの直接pushを禁止し、PR必須にしておくと、Claudeの作業も必ずPR経由になります。「AIに任せる」と「人間が最終確認する」を仕組みで両立でき、安心して任せられる範囲が広がります。

---

### このリポジトリで最初に試すこと

1. GitHub Pagesを有効化(Settings → Pages → Branch: main)して、アプリを公開URLで開く
2. Issueを1つ立てる(例: 「連番を日付ごとにリセットする機能が欲しい」)
3. claude.ai/code でこのリポジトリを選び、「Issue #1 を実装してPRを作って」と頼む
4. できたPRをスマホから眺めてマージする

この4ステップが回った瞬間が、「Claude Code × GitHub」が掛け算になった瞬間です。
