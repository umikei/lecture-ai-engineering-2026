# 第6回 解答

## 演習

- `uv run python -m app.agent --list-tools` では4個（`search_materials`、`search_glossary`、`get_lecture_summary`、`make_quiz`）が表示された。`uv run python -m app.agent --mcp --list-tools` では3個（`glossary_search_glossary`、`glossary_get_lecture_summary`、`fetch_fetch`）が表示された。MCP経由のツール名にはサーバー名の接頭辞が付く。どちらもモデルにはツール名・説明・引数が渡される。
- `uv run python -m app.agent --mcp --trace "AIE2026の宿題にある「3レベル」とは何ですか？"` を実行した。使用モデルは `gemini-3.5-flash-lite`。
  - `glossary_search_glossary({"query":"3レベル レベル"})`：用語集から「宿題の3レベル」の定義を取得した。
  - `fetch_fetch({"url":"https://raw.githubusercontent.com/sakana-ai/AIE2026/main/lectures/lecture01.md"})`：HTTP 404で取得できなかった。robots.txt と `lecture01.md` へのリクエストも404だった。
  - `glossary_get_lecture_summary({"lecture":1})`：第1回の講義要約を取得した。
  - 最終的には用語集の定義を根拠に回答した。モデル応答は4回、入力4,027 tokens、出力216 tokens、推定APIコストは $0.001748 USD（埋め込み・索引構築分を除く）だった。
- `app/mcp_server.py` では `search_glossary` と `get_lecture_summary` を公開した。前者は講座の用語集から用語を検索して定義と扱う回を返し、後者は指定した回（1始まり）の講義要点を返す。
- fetch サーバーを設定に追加した。公式サイト取得のトレースでは `fetch_fetch({"url":"https://modelcontextprotocol.io/"})` が呼ばれ、ページ取得に成功した。トップページはHTTP 307でリダイレクトし、最終的にドキュメントをHTTP 200で取得した。robots.txt もHTTP 200だった。モデル応答は2回、入力2,486 tokens、出力103 tokens、推定APIコストは $0.001003 USD（埋め込み・索引構築分を除く）。回答は、MCPをAIアプリケーションと外部システムを接続するオープンソース標準と説明し、USB-Cポートになぞらえていた。

## 宿題

- 取り組んだレベル：発展
- やったこと：`.vscode/mcp.json` に `aie-glossary` を stdio サーバーとして設定し、Copilot Chatから用語集サーバーを使った。同じ質問を `app.agent --mcp --trace` でも実行し、ツール呼び出しと戻り値を比較した。
- 結果：
  - Copilot Chatでは `search_glossary` を利用できた。質問の実行前に一度許可を求められたため、許可した。確認画面の詳細な文言は記録していない。`get_lecture_summary` は今回使われず、ツール一覧に表示されていたかは未確認。
  - Copilot Chatでの呼び出しは `search_glossary({"query":"宿題の3レベル"})`。用語集の検索に成功し、「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階で、どれか1つに取り組めばその回の宿題は完了し、原則として採点はないと確認した。
  - `app.agent --mcp --trace` では、用語検索に加えて `fetch_fetch` と `glossary_get_lecture_summary` も呼び出された。fetchの取得失敗は回答の根拠に使われず、最終的には用語集の情報から正しく回答した。モデル応答は4回だった。
- 気づき・疑問：同じMCPサーバーのツールをCopilot Chatと `app.agent` の両方から利用できた。Copilot Chatではツール実行前に人の許可が求められた一方、CLIトレースではモデルが複数のツールを呼び出し、戻り値を見て回答を作る流れを確認できた。質問と直接関係のないfetchや講義要約も呼ばれたため、ツールの説明やエージェントへの指示が、モデルのツール選択に影響することが分かった。

### 検証

- `uv run python -m app.agent --list-tools`：4個のツールを確認。
- `uv run python -m app.agent --mcp --list-tools`：MCP経由の3個のツールを確認。
- `uv run pytest -q`：18件成功。
