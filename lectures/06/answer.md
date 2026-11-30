# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'}) 
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'}) 
- 気づき・疑問：自分の環境で起動するサーバー（glossary・fetch）は `command` で指定し、外部で稼働しているサーバー（aws）は `url` で接続できるが、モデル側からはすべて「サーバー名_ツール名」の同じ形式で扱える点が興味深かった。また、設定ファイル（`app/mcp_servers.json`）に1行書き足すだけで外部サーバーのツールをすぐにエージェントへ組み込める利便性と、その分信頼できる提供元かリスクを事前確認する重要性を実感した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：サーバー側の `app/mcp_server.py` の末尾に `server.tool()(tools.get_lecture_summary)` を1行追加し、エージェント側（`app/mcp_agent.py` や `app/mcp_servers.json`）は一切変更せずにツール一覧の反映と質問応答・テストの実行を確認した。
- 結果：`uv run python -m app.mcp_agent --list-tools` でモデルに見えているツールが7個から8個に増え、`glossary_get_lecture_summary` が追加された。また、`uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"` を実行したところ `[tool call] glossary_get_lecture_summary({'lecture': 2})` が呼ばれて第2回の要点を正しく回答でき、`uv run pytest -q` も `21 passed` で全テストが通過した。
- 気づき・疑問：エージェントは起動時にMCPサーバーへ `tools/list` で利用可能なツール一覧を動的に問い合わせる仕組みのため、サーバー側でツールを追加公開するだけでエージェント側の設定やコードを書き換えずに新機能を利用できる疎結合な設計のメリットを実感した。
