---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまでの演習では、ユーザー エクスペリエンスの改善や機能の追加を目的とする 3 つの別々のタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクの管理には、github.com の[エージェント ページ][agents-page]など、多くのツールを利用できます。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに追加のガイダンスを与えたりできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

エージェントにハイ コントラスト モードの作成を依頼した後、チームはライト モードも追加する良い機会だと考えました。サイトのスタイルを更新し、切り替え機能を追加しているため、ライト モードも含めるのが自然です。エージェントの作業に指示を追加し、ハイ コントラストに加えてライト モードも実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインの両方に表示されるタスクの一覧を確認します。たとえば、次のタスクが表示されます。
   - コードベースのドキュメントを更新する
   - ゲーム変更用の API を生成する
   - Web サイトにハイ コントラスト モードを追加する
3. 実行中のタスクを選択し、Copilot が実行した操作を確認します。次のような操作が含まれます。
   - リポジトリからコードをチェックアウトする
   - Copilot が作業する環境を作成する
   - MCP サーバーを設定する
   - 割り当てられたタスクを完了するためのさまざまな手順を実行する

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示される PR ペインも確認してください。追加の監視に使える PR と変更ファイルが表示されます。

## cloud agent の作業に指示を追加する

実行中のタスクを確認できました。次は、エージェントがハイ コントラスト モードに取り組んでいる間に、ライト モードの切り替えも追加するよう依頼します。

1. ハイ コントラスト モードを追加するセッションを選択します。Copilot が付けた名前や作業状況によって、タイトルは異なります。

   ![mission control のアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すまで、数分間セッションを確認します。下に示すようなメッセージが表示されたら作業が開始しています。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページで、作業中の cloud agent に追加の指示を送るダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを確認し、作業フローに取り込むことを確認します。

## Copilot の作業を待つ

Copilot は、更新されたタスクに取り組みます。メッセージを送信した時点で作業中だった手順が完了した後、新しい要求を作業フローに取り込みます。

今回も数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して方向付けする中心的な場所である Copilot agents ページを確認しました。この mission control では、進行中および完了したタスクを追跡し、作業内容をレビューして、進行中のタスクに追加のガイダンスを与えられます。

次のことを確認しました。

- mission control とエージェント ページを使って cloud agent のタスクを監視しました。
- 進行中のセッションに追加の機能を依頼しました。

Copilot がアクセシビリティ機能を実装する間に、Copilot が作成したプルリクエストを[反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
