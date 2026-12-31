---
title: "演習 2 - Copilot Agent モードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さなアプリの変更でも、通常は複数ファイルを更新し、テストなどの操作を実行する必要があります。必要なファイルを探し、変更し、テストを実行し、失敗を調査して、見落としたファイルを特定して再度変更する、という作業が続きます。

こうした作業には Copilot Agent モードが役立ちます。

Copilot Agent モードは IDE 内でより自律的に作業します。開発者と同様に、プロジェクト構造を調べ、必要なファイルを更新し、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent モードでサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、Agent モードと cloud agent は異なる用途向けです。Agent モードは IDE 内で実行され、素早くフィードバックを得ながら対話できます。Cloud agent はチーム メンバーのように非同期で作業し、Issue とプルリクエストを通じてやり取りします。

この演習では、次のことを学びます。

- Copilot Agent モードでプロジェクトを調べ、関連ファイルを特定し、複数ファイルを連携して変更する方法。
- UI とデータ層にまたがる新機能を実装する方法。
- コードベースにマージする前に、Copilot が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリとパブリッシャーで絞り込めるようにします。前の演習でパブリッシャー ヘルパーを追加しました。今回は Copilot Agent モードで残りのデータ層、UI、テストを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Web サイトを確認して現在の機能を理解します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング サービスです。ゲームの一覧と詳細を表示します。単一の Astro アプリであり、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

1. 前の演習後の `main` ブランチにいることを確認し、Codespace に戻ります。
2. Codespace のターミナルで <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーの URL `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択してサイトを開きます。Codespace では localhost のリンクが `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。

### Web サイトを確認する

- **ホーム ページ**には、ボードゲームの一覧、タイトル、画像、説明が表示されます。
- **ゲーム詳細ページ**では、タイトル、説明、パブリッシャー、カテゴリなどの情報を確認できます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の手順を始める前に Codespace に戻り、Copilot Chat を開いて **New Chat** を選択します。モードとモデルの選択は演習によって異なります。

Web サイトの初期実装は動作しますが、新機能を追加します。テンプレートからプロジェクトを作成すると、Issue のバックログも自動的に作成されています。GitHub Copilot に内容を表示してもらいましょう。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選択します。Agent は複数ファイルにわたって自律的に計画・実装し、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)
2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップは特定のモデルを推奨するものではありません。作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。提案を揃えやすくするためですが、LLM は確率的に動作するため、記載内容と異なる提案が出ても正常です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信して、バックログについて尋ねます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. すべての Issue を一覧表示するコマンドを実行するため **Continue** を選択します。
5. Copilot が作成した Issue の一覧を確認します。

Copilot がユーザーに最も役立つと考えた項目を優先順位付けしたことを確認してください。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、Copilot にコンテキストを与える指示ファイルを確認します。Web サイトの機能追加方法に関するコンテキストを含む [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関する全体的なガイダンスを確認します。アーキテクチャ、コンポーネントの設計、テスト可能性、アクセシビリティの原則、Astro、Tailwind CSS、Drizzle などの個別指示へのリンクが含まれます。

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用しやすい小さな単位に分け、コード生成の例やテンプレートを示せます。

## フィルタリング機能を実装する

フィルタリングの完成には、少なくとも次の更新が必要です。

- データ層 (`src/lib/`) のフィルタリング ロジックを追加または調整します。
- フィルタリングの動作をテストするテストを追加または更新します。
- ゲーム一覧ページにフィルタリング UI を追加します。

マージ前にテストが成功する必要があります。Copilot Agent モードにこの作業を任せます。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルを選択する例を示すスクリーンショット。](../../../_images/ex3-select-instructions-file.png)

3. エージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント ピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)
4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトで依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査して関連ファイルを探し、データ層のヘルパー、UI、テストを更新し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトを調査する様子を示すスクリーンショット。](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更し、テストを実行します。複雑さによっては数分かかります。エディターに **Keep** と **Undo** が表示されても、作業中に選択する必要はありません。完了すると、すべての変更に対する選択肢が表示されます。

7. Copilot に求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat でテスト実行を許可するよう求めるダイアログのスクリーンショット。](../../../_images/ex3-agent-mode-run-tests.png)
8. 処理中に一時停止したり、テストが失敗したりしても問題ありません。Copilot はコード生成とテストを繰り返し、エラーがないと判断するまで作業します。

   ![Copilot Agent モードのチャット セッションが完了した状態を示すスクリーンショット。](../../../_images/ex3-agent-mode-proposed-changes.png)
9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot や他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新機能を試します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

Copilot Agent モードで Tailspin Toys の UI とデータ層に新機能を追加しました。この演習では次のことを学びました。

- Copilot Agent モードで UI とデータ層にまたがる機能を実装する方法。
- Copilot でプロジェクトを調査し、関連ファイルを特定し、複数の変更を連携させる方法。
- コードベースにマージする前に、生成された変更とテストをレビューする方法。

次は[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### おまけ: ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要です。この演習で学んだことを使い、Copilot にページネーションを実装するよう依頼します。既存の指示ファイルを使い、ページ サイズをユーザーが選べるようにするか固定するかを決め、必要なガイダンスをプロンプトで伝えてください。希望する実装になるよう Copilot に追加の変更やコンテキストを伝えることもできます。これは Copilot を使う通常の作業方法です。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code の Agent モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
