# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・git add app/mcp_server.py lectures/06/answer.md
git commit -m "Complete Day6 basic homework"
git push -u origin lec06

発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  app/mcp_server.pyにget_lecture_summaryを追加した。
- 結果：
  ツール一覧に2つのツールが表示された。第2回の講義内容を質問すると、追加したツールが正常に呼び出された。pytestでは全21件のテストが成功した。
- 気づき・疑問：
  エージェント側のコードを変更せず、サーバー側だけの変更でツールを追加できることを確認した。MCPを利用することで、ツールの拡張や管理が容易になると感じた。
