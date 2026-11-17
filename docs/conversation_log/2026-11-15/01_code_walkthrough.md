# 2026-11-15 main から追うコード解説

開始: 2026-11-15

## 依頼: 勉強したいから、main からコードを追って解説して

- `fly_in.py` の `main()` から、app → map_parser → world → pathfinder → scheduler → engine → 出力 の順に解説した
- subject_example を実行し、flow map(2本の道、last_turn=5)と出発表を実際に出して例に使った
- 調査記録: `docs/research/2026-11-15_code-walkthrough.md`
- コードの変更なし

## 2026-11-17(日付変更)

## 質問: make debug は使えるか

- 回答: Linux(課題の環境)なら使える。`python -m pdb fly_in.py $(MAP)` を実行する。`MAP=...` でマップを変えられる
- この Windows では使えない: `make` が入っておらず、`.venv` は `Scripts/python.exe`(Makefile は `bin/python` を見る)。
  代わりに `.venv/Scripts/python.exe -m pdb fly_in.py maps/subject_example.txt` で同じことができる
- コードを追う用途の pdb の使い方(b / c / s / n / p / w)を説明した
