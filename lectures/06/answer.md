# 第6回 解答

## 演習

- STEP 1 のツールの名前：
  - glossary_search_glossary
  - 変更前の公開ツールは1個だった。
  - queryは文字列型で、ツールの説明と引数が一覧に表示された。

- STEP 2 の [tool call]：
  - [tool call]   glossary_search_glossary({'query': '3レベル'})
  - 質問：AIE2026の講座の宿題にある「3レベル」とは何ですか？
  - 用語集の結果を使い、基礎・実装・発展の3段階について回答した。
  - 入力715 tokens、出力145 tokens、モデル応答2回。

- STEP 3 の [tool call]：
  - 未実施。

- STEP 4 の [tool call]：
  - 未実施。

- 気づき・疑問：
  - MCP経由では、設定ファイルのサーバー名を付けたglossary_search_glossaryという名前でツールが公開された。
  - エージェントがサーバーを起動し、ツールの情報を受け取って利用する流れを確認できた。
  - ツールを呼ぶモデル応答と、結果を受け取って回答するモデル応答があり、今回の質問ではモデル応答が2回だった。

## 宿題

- 取り組んだレベル：基礎

- やったこと：
  - app/mcp_server.pyに次の1行を追加した。
    `server.tool()(tools.get_lecture_summary)`
  - 変更前後にツール一覧を表示し、公開ツールが増えることを確認した。
  - 「第2回では何を学びますか？」と質問し、追加したツールが呼ばれることをtraceで確認した。
  - app/mcp_agent.pyとapp/mcp_servers.jsonは変更していない。

- 結果：
  - 変更前の公開ツールはglossary_search_glossaryの1個だった。
  - 変更後はglossary_get_lecture_summaryが増え、公開ツールは2個になった。
  - 追加したツールの引数lectureは整数型として表示された。
  - 実際の呼び出し：
    [tool call]   glossary_get_lecture_summary({'lecture': 2})
  - ツールが第2回の要点を返し、エージェントはファインチューニング、SFT、PEFT・LoRA、過学習の注意点などを説明した。
  - 入力1,274 tokens、出力286 tokens、モデル応答2回。
  - uv run pytest -qの結果は21 passedだった。
  - 解答を編集する前のgit diffでは、app/mcp_server.pyへの1行追加だけであることを確認した。

- 気づき・疑問：
  - エージェント本体や接続設定を変更せず、サーバー側で公開するツールを増やすだけで、エージェントから利用できた。
  - エージェントが起動時にサーバーからツール一覧を取得するため、公開ツールの変更が反映されることを実際に確認できた。
  - 関数のdocstringと型ヒントが、モデルに渡るツールの説明と引数の情報になる点を理解できた。
  - ツール一覧への追加だけでなく、traceで実際の呼び出しまで確認することが大切だと感じた。