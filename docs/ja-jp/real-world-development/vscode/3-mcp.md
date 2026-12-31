---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent モード][previous-lesson] · [次のレッスン: カスタム エージェント →][next-lesson]

Agent モードでフィルタリング機能を作成しました。プルリクエストを作成する前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot にブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する方法を学び、Playwright MCP サーバーをワークスペースに追加し、ブラウザーで機能を手動テストしてからブランチを公開し、フィルタリングの PR を作成します。

## Model Context Protocol (MCP) とは

Agent モードはエディターの外部に接続できると、さらに便利になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスと通信するための標準です。

![Agent モードの内部構造と、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとのやり取りを示す図。](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部ツールやサービスと通信できます。リソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わって操作したりできます。

ツールやリソースへのアクセスは、AI エージェントと外部ツールやサービスをつなぐ MCP サーバーを通じて行われます。MCP サーバーは既存 API や NPM パッケージなどのローカル ツールとの通信を管理し、それぞれ異なるツールとリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリ、Issue、プルリクエストなどを管理する API を提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。Web ページへの移動、フォームの入力、ボタンの選択などを実行できます。

ほかにもさまざまな MCP サーバーがあります。GitHub は見つけやすさとエコシステムへの貢献を促進するため、[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP サーバーも他の依存関係と同様に扱ってください。ソース コードを慎重に確認し、発行元を検証し、セキュリティ上の影響を考慮します。信頼できる MCP サーバーのみを使い、機密リソースや操作へのアクセスを許可する際は注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで使える MCP サーバーを構成します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクト テンプレートに含まれています。そのため、前の演習で Copilot がバックログの Issue を読み取れました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を HTTP 経由で使い、最初に GitHub で認証します。ローカルへのインストールは不要です。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]は Copilot が制御できるブラウザーを提供します。機能をテストするため、2 つ目のサーバーを追加します。

1. `.vscode/mcp.json` で `github` の隣に `playwright` エントリを追加し、次のようにします。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` はローカル サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行します。デスクトップ画面がない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys では E2E テストに Playwright を使うため、通常は必要なブラウザーがすでにインストールされています。Copilot がブラウザーがないと報告した場合は、`npx playwright install chromium` を実行して再試行してください。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。Copilot が初めてサーバーのツールを必要とするときにサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に表示される **Start** を選択し、サーバーを起動します。構成が正しいことも確認できます。
2. サーバーを信頼するか確認されたら、構成を確認して信頼を選択します。

手動で起動する手順は省略できます。その場合、次の手順で Copilot がツールを必要としたときに VS Code が起動し、信頼するか確認します。

## フィルタリング機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot が実際のブラウザーを操作できます。エージェントがページを開き、移動し、フィルターを適用し、結果を読み取って報告するため、会話を離れずに機能をすばやく確認できます。

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティ ツリー][playwright-mcp-server]を利用します。ボタン、リンク、リスト項目など、ラベル付きの構造化要素を使ってエージェントが判断します。機能確認と同時に、アクセシビリティの簡単な確認にもなります。

サーバーを接続し、アプリを実行した状態で、次のプロンプトを Copilot に送信します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件に照らし合わせます。問題があれば、PR を作成する前に追加の質問をするか、コードを修正するよう依頼してください。

> [!NOTE]
> このテストには `http://localhost:4321` でアプリが実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。Copilot が Playwright MCP サーバーを初めて使うと、ブラウザーをダウンロードする場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行して再試行してください。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたら、チームのレビュー用にプルリクエスト (PR) を作成します。最初に `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動して、Copilot が行った変更を確認します。

   ![変更されたファイルが表示されている Source Control パネルのスクリーンショット。](../../../_images/ex3-source-control-changes.png)

2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミット メッセージを生成します。
4. **Publish** を選択して、リポジトリにブランチをプッシュします。

## プルリクエストを作成する

PR は github.com や GitHub CLI など複数の方法で作成できます。GitHub Copilot を使っているので、PR の作成も依頼しましょう。Copilot は関連する Issue を探し、関連付けて PR を作成できます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. GitHub ツールを使用できるよう、エージェント ドロップダウンで **Agent** を選択します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を収集して操作を行うときに **Continue** を選択します。GitHub ツールを初めて使う場合は GitHub への認証を求められることがあります。
5. Copilot が Issue を検索し、該当するものを見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択して PR をレビューします。ただし、まだマージしないでください。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol と、MCP サーバーが Copilot にツールを追加する方法を学びました。
- Playwright MCP サーバーをワークスペースに追加しました。
- リリース前にブラウザーで機能を手動テストしました。
- ブランチを公開してフィルタリングの PR を作成しました。

機能のテストに MCP サーバーを使いましたが、MCP は Copilot を拡張する方法のひとつです。次は[カスタム エージェント][next-lesson]を作成し、アクセシビリティ レビューなどに特化したタスクを効率化します。

## リソース

- [MCP とは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
