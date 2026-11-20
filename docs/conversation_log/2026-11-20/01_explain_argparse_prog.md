# 2026-11-20 argparse の prog の解説

開始: 2026-11-20

## 依頼: コード解説して(`app.py:72` の `parser = argparse.ArgumentParser(prog="fly_in.py")`)

- `ArgumentParser` は引数の定義と解析を受け持つオブジェクト。`prog` は使い方・エラーメッセージに出るプログラム名
- `prog` を省くと `sys.argv[0]` の basename になる。`python fly_in.py` なら同じ `fly_in.py` だが、
  pytest から `parse_args(argv)` を呼ぶと `pytest` などになる。固定しているので、どこから呼んでも
  `usage: fly_in.py ...` / `fly_in.py: error: ...` になり、`tests/test_cli.py:77-78` はこれを前提にしている
- `parse_args` が `fly_in.py` ではなく `app.py` にあるので、名前を明示しておく意味がある
- コードの変更なし
