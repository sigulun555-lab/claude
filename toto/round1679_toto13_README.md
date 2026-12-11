# 第1679回 通常toto（13試合・1X2方式、Claude側予測、2026-12-11 締切前日自動配信）

`round1679_toto13_claude_predictions.json` は、第1679回の通常toto13試合（ホーム勝ち/引き分け/
アウェイ勝ちの1X2方式）のClaude側予測です。round1677・round1676・round1675・round1674・round1668・round1665と
同じ構造・同じ生成方法で、totoGOALアプリ（本番モデル）の実コード（`predictScore()` /
`calculateOutcomeProbabilitiesCore()`のV2＝Dixon-Coles低スコア補正＋drawBoost込み /
`poissonProbability()` / `teamDatabase`の該当各クラブのエントリ）を、アプリのソースから忠実に
転記・再現して計算した実際の値です（アプリ自体のロジックは変更していません。外部で同一ロジック
を複製して実行したのみ）。

- 対象：第1679回 通常toto、13試合（開催 2026-12-12(土)・2026-12-13(日)、締切
  2026-12-12T04:50:00Z＝JST 12/12 13:50・ネット決済）
  1. セレッソ大阪(home) vs FC町田ゼルビア(away)
  2. 京都サンガF.C.(home) vs ジェフユナイテッド千葉(away)
  3. サンフレッチェ広島(home) vs 鹿島アントラーズ(away)
  4. 浦和レッズ(home) vs 川崎フロンターレ(away)
  5. 名古屋グランパス(home) vs 水戸ホーリーホック(away)
  6. 清水エスパルス(home) vs ヴィッセル神戸(away)
  7. 横浜F・マリノス(home) vs V・ファーレン長崎(away)
  8. ファジアーノ岡山(home) vs 柏レイソル(away)
  9. アビスパ福岡(home) vs FC東京(away)
  10. ガンバ大阪(home) vs 東京ヴェルディ(away)
  11. いわきFC(home) vs 徳島ヴォルティス(away)
  12. サガン鳥栖(home) vs 横浜FC(away)
  13. モンテディオ山形(home) vs ヴァンラーレ八戸(away)

  mini toto A組＝試合1〜5、B組＝試合6〜10（試合11〜13は対象外）。
  totoGOAL3の指定3試合（`round1679_totoGOAL3_claude_predictions.json`）は、このうち
  1試合目・4試合目・5試合目（Ｃ大阪×町田／浦和×川崎Ｆ／名古屋×水戸）と同一の組み合わせです。
  いずれも toto公式サイト（store.toto-dream.com、holdCntId=1679）・楽天toto
  （toto.rakuten.co.jp/toto/schedule/1679/）で確認済み（2026-12-11確認）。

- probabilitiesのキー規約：`{"1": ホーム勝ち, "0": 引き分け, "2": アウェイ勝ち}`
  （`toto-lab`リポジトリの既存1X2スキーマ・採点スクリプトと同じ規約）。

- アプリ内部のroundsData（第1679回）には、本タスク実行時点で `injuryPresets` の登録が
  無かったため、怪我人補正は適用されていません（補正対象0名のため、`predictScore()` の
  生の出力と同じ値になります）。負傷・出場停止情報の追加調査はこのタスクの担当外です
  （別タスク「totoGOAL3 新開催回チェック＆自動更新」の担当）。

- 同じ内容を、Claude/ChatGPT比較基盤リポジトリ `sigulun555-lab/toto-lab` にも、既存の
  1X2用スキーマ形式で保存済み（`predictions/round_1679_Claude.jsonl`、13件）。
  比較・採点はtoto-lab側で行う。このリポジトリ（`claude`）への保存は、ChatGPT側リポジトリ
  との直接比較に使っていた既存の`toto/`フォルダの運用パターンに揃えるためのもの。

- 本ファイルは、締切前日22時頃に実行される自動配信タスクによって生成されました
  （売上・投票率などの確定後の情報は一切使用せず、締切前の時点での予測を確定・保存したものです）。
