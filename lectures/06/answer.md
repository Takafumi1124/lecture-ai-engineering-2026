# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[search_materials]
- STEP 2 の [tool call]：

  ```txt
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  [tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
  [usage] 入力 715 tokens / 出力 173 tokens / モデル応答 2 回
  ```

- STEP 3 の [tool call]：

  ```txt
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  [tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
  > ## Documentation Index
  > Fetch the complete documentation index at: http…
  [usage] 入力 2,230 tokens / 出力 116 tokens / モデル応答 2 回
  ```

- STEP 4 の [tool call]：

  ```txt
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
  [tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'What is Amazon S3?', 'context': '### S3 Versioning\n\nYou can use S3…
  [usage] 入力 11,153 tokens / 出力 143 tokens / モデル応答 3 回
  ```

- 気づき・疑問：
  - 入力トークン数がツールが増えるごとに増加していることが分かる
  - モデル応答の数は、ツールの数に関係はないということも確認できる

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` を編集し、 `server.tool()(tools.get_lecture_summary)` を追加することで、 MCPサーバーにツールを追加した。
- 結果：
  - モデルに見えているツールが8個に増加した。
  - glossary_get_lecture_summary がツール一覧に追加された。
- 気づき・疑問：
  - ツールにより検索を行い、想定通りに回答を行っている。
  - この回のねらいの文章が "..." と一部省略されているため、プロンプトの調整をした方が良いかもしれない。
