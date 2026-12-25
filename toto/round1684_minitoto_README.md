# 第1684回 mini toto A組＋B組（10試合・1X2方式、Claude側予測、2026-12-25 締切前日自動配信）

`round1684_minitoto_claude_predictions.json` は、第1684回のmini toto A組5試合＋B組5試合（計10試合、ホーム勝ち/引き分け/
アウェイ勝ちの1X2方式）のClaude側予測です。第1684回は通常toto13試合の開催が無く、
mini toto A組＋B組（計10試合）＋totoGOAL3（指定3試合）のみの開催回のため、round1682などの
`_toto13_` ファイルとは別に、本回専用の `_minitoto_` ファイルとして保存しています。

計算方法は従来回と同じで、totoGOALアプリ（本番モデル・公開Artifact）の実コード
（`predictScore()` / `calculateOutcomeProbabilitiesCore()`（V2＝Dixon-Coles低スコア補正＋drawBoost込み） /
`poissonProbability()` / `teamDatabase`の該当各クラブのエントリ）を、アプリのソースから
忠実に転記・再現して計算した実際の値です（アプリ自体のロジックは変更していません）。

- 対象：第1684回 mini toto A組＋B組、10試合（すべて海外toto＝イングランド・プレミアリーグ、
  開催 2026-12-26〜28頃、締切 2026-12-26T10:00:00Z＝JST 12/26(土) 19:00・ネット決済、
  toto.rakuten.co.jp/toto/schedule/1684/ の公式販売スケジュールで確認済み）
  1. アストン・ヴィラ(home) vs リーズ・ユナイテッド(away) 【mini toto A組】
  2. フラム(home) vs ブライトン(away) 【mini toto A組】
  3. イプスウィッチ・タウン(home) vs ブレントフォード(away) 【mini toto A組】
  4. ハル・シティ(home) vs リヴァプール(away) 【mini toto A組】
  5. コヴェントリー・シティ(home) vs チェルシー(away) 【mini toto A組】
  6. エヴァートン(home) vs サンダーランド(away) 【mini toto B組】
  7. トテナム・ホットスパー(home) vs ＡＦＣボーンマウス(away) 【mini toto B組】
  8. ニューカッスル(home) vs マンチェスター・シティ(away) 【mini toto B組】
  9. クリスタルパレス(home) vs アーセナル(away) 【mini toto B組】
  10. マンチェスター・ユナイテッド(home) vs ノッティンガム・フォレスト(away) 【mini toto B組】

  totoGOAL3の指定3試合（`round1684_totoGOAL3_claude_predictions.json`）は、このうち
  1試合目・4試合目・5試合目（アストン・ヴィラ×リーズ／ハル×リヴァプール／コヴェントリー×チェルシー）
  と同一の組み合わせです。toto.rakuten.co.jp/toto/schedule/1684/ で確認済み。

- probabilitiesのキー規約：`{"1": ホーム勝ち, "0": 引き分け, "2": アウェイ勝ち}`
  （`toto-lab`リポジトリの既存1X2スキーマ・採点スクリプトと同じ規約）。

- **teamDatabaseへの追加について**：チェルシー・エヴァートン・サンダーランド・ニューカッスル・
  クリスタルパレス・ブレントフォード・ノッティンガム・フォレストの7チームは、本タスク実行時点で
  本番アプリ（Artifact）のteamDatabaseに未登録だったため、matchdaylab.eu（プレミアリーグ
  ホーム/アウェイ別成績表、2026-12-22時点チェック）等の公開スタッツをもとに、既存エントリと
  同じ形式で基本データ（home/away成績・goalDist・defensePower等の概算値）のみを追加して計算しました。
  これはPlaywright経由でその場限りの計算に使っただけで、本番Artifactのteamdatabase自体への
  恒久的な変更・publishは行っていません。負傷・出場停止情報の調査は本タスクの担当外です。

- アストン・ヴィラ／ハル・シティ／リヴァプール／コヴェントリー・シティ／リーズ・ユナイテッド／
  チェルシー等、既存teamDatabaseに登録済みだったチームについては、登録済みの値をそのまま使用しました
  （一部のチームは以前の開催回向けに登録された時点のホーム/アウェイ成績のままで、現在の順位表と
  必ずしも一致しない可能性があります。teamDatabase自体の更新は別タスク「新開催回チェック＆自動更新」
  の担当であり、本タスクでは一切変更していません）。

- アプリ内部のroundsData（第1684回）には、本タスク実行時点で `injuryPresets` の登録が
  無かったため、怪我人補正は適用されていません（補正対象0名のため、`predictScore()` の
  生の出力と同じ値になります）。

- 同じ内容を、Claude/ChatGPT比較基盤リポジトリ `sigulun555-lab/toto-lab` にも、既存の
  1X2用スキーマ形式で保存済み（`predictions/round_1684_Claude.jsonl`、10件、
  `modelVersion: "minitoto-v1"`）。比較・採点はtoto-lab側で行う。このリポジトリ（`claude`）
  への保存は、ChatGPT側リポジトリとの直接比較に使っていた既存の`toto/`フォルダの運用パターン
  に揃えるためのもの。

- 本ファイルは、締切前日22時頃に実行される自動配信タスクによって生成されました
  （売上・投票率などの確定後の情報は一切使用せず、締切前の時点での予測を確定・保存したものです）。
