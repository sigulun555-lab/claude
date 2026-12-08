# 第1677回 mini toto A組（5試合・1X2方式、Claude側予測、2026-12-08 締切前日自動配信）

`round1677_minitoto_claude_predictions.json` は、第1677回のmini toto A組5試合（ホーム勝ち/引き分け/
アウェイ勝ちの1X2方式）のClaude側予測です。第1677回は通常toto13試合の開催が無く、
mini toto A組（5試合）＋totoGOAL3（指定3試合）のみの開催回のため、round1676などの
`_toto13_` ファイルとは別に、本回専用の `_minitoto_` ファイルとして保存しています。
計算方法はtoto13回と同じで、totoGOALアプリ（本番モデル）の実コード（`predictScore()` /
`calculateOutcomeProbabilitiesCore()`（V2＝Dixon-Coles低スコア補正＋drawBoost込み） /
`poissonProbability()` / `teamDatabase`の該当各クラブのエントリ）を、アプリのソースから
忠実に転記・再現して計算した実際の値です（アプリ自体のロジックは変更していません）。

- 対象：第1677回 mini toto A組、5試合（開催 2026-12-09(水)、締切 2026-12-09T08:50:00Z＝JST 17:50・ネット決済）
  1. ガンバ大阪(home) vs 浦和レッズ(away)
  2. FC町田ゼルビア(home) vs 東京ヴェルディ(away)
  3. 京都サンガ(home) vs サンフレッチェ広島(away)
  4. 鹿島アントラーズ(home) vs セレッソ大阪(away)
  5. 柏レイソル(home) vs ファジアーノ岡山(away)

  mini toto A組＝試合1〜5（B組の開催なし）。
  totoGOAL3の指定3試合（`round1677_totoGOAL3_claude_predictions.json`）は、このうち
  1試合目・2試合目・3試合目（Ｇ大阪×浦和／町田×東京Ｖ／京都×広島）と同一の組み合わせです。
  いずれも toto公式サイト（store.toto-dream.com、holdCntId=1677）・楽天toto
  （toto.rakuten.co.jp/toto/schedule/1677/）で確認済み。

- probabilitiesのキー規約：`{"1": ホーム勝ち, "0": 引き分け, "2": アウェイ勝ち}`
  （`toto-lab`リポジトリの既存1X2スキーマ・採点スクリプトと同じ規約）。

- アプリ内部のroundsData（第1677回）には、本タスク実行時点で `injuryPresets` の登録が
  無かったため、怪我人補正は適用されていません（補正対象0名のため、`predictScore()` の
  生の出力と同じ値になります）。負傷・出場停止情報の追加調査はこのタスクの担当外です。

- 同じ内容を、Claude/ChatGPT比較基盤リポジトリ `sigulun555-lab/toto-lab` にも、既存の
  1X2用スキーマ形式で保存済み（`predictions/round_1677_Claude.jsonl`、5件、
  `modelVersion: "minitoto-v1"`）。比較・採点はtoto-lab側で行う。このリポジトリ（`claude`）
  への保存は、ChatGPT側リポジトリとの直接比較に使っていた既存の`toto/`フォルダの運用パターン
  に揃えるためのもの。

- 本ファイルは、締切前日22時頃に実行される自動配信タスクによって生成されました
  （売上・投票率などの確定後の情報は一切使用せず、締切前の時点での予測を確定・保存したものです）。
