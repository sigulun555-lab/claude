# 第1684回 totoGOAL3（Claude側予測、2026-12-25 締切前日自動配信）

`round1683_totoGOAL3_claude_predictions.json`（既存）に続くtotoGOAL3（指定3試合のみ・
ホーム/アウェイそれぞれのチームの自チーム得点数0点/1点/2点/3点以上を当てる方式）の予測です。
今回追加した `round1684_totoGOAL3_claude_predictions.json` も同じ方式で、probabilitiesのキーが
`{"0","1","2","3"}`（4バケット）です。

- 対象：第1684回 totoGOAL3、指定3試合（すべて海外toto＝イングランド・プレミアリーグ、
  開催 2026-12-26〜28頃、締切 2026-12-26T10:00:00Z＝JST 12/26(土) 19:00・ネット決済、
  toto.rakuten.co.jp/toto/schedule/1684/ の公式販売スケジュールで確認済み）
  - アストン・ヴィラ(home) vs リーズ・ユナイテッド(away) ※mini toto A組の1試合目
  - ハル・シティ(home) vs リヴァプール(away) ※mini toto A組の4試合目
  - コヴェントリー・シティ(home) vs チェルシー(away) ※mini toto A組の5試合目

  今回は通常toto13試合の開催が無く、mini toto A組＋B組側の第1684回と同一回・同一締切で、
  対象3試合も mini toto A組の1試合目・4試合目・5試合目と同じ組み合わせです
  （toto.rakuten.co.jp/toto/schedule/1684/ で確認、2026-12-25確認）。

- 確率値：totoGOALアプリ（claude.ai/code/artifact/2d0d0f2e-aece-437a-9bac-ea829805d7c4）本番モデルの
  predictScore()をPlaywrightでアプリのHTMLファイルをそのまま開いて呼び出し、戻り値の
  homeProbs/awayProbs（calculateScoreProbabilities()・poissonProbability()を使用）を転記した
  実際の値（アプリ自体のロジックは変更していない）。

- **teamDatabaseへの追加について**：チェルシーは本タスク実行時点でteamDatabaseに未登録だったため、
  matchdaylab.eu（プレミアリーグ ホーム/アウェイ別成績表、2026-12-22時点チェック）等の公開スタッツを
  もとに、既存エントリと同じ形式で基本データのみを追加して計算しました。Playwright経由でその場限りの
  計算に使っただけで、本番Artifact自体への恒久的な変更・publishは行っていません。アストン・ヴィラ／
  ハル・シティ／リヴァプール／コヴェントリー・シティ／リーズ・ユナイテッドは既存teamDatabase登録値を
  そのまま使用しました（一部は以前の開催回向けに登録された時点の成績のままで、現在の順位表と必ずしも
  一致しない可能性があります。teamDatabase自体の更新は別タスクの担当です）。

- 同じ内容を、Claude/ChatGPT比較基盤リポジトリ `sigulun555-lab/toto-lab` にも
  totoGOAL3専用スキーマ形式で保存済み（`predictions/round_1684_Claude_goal3.jsonl`）。
  比較・採点はtoto-lab側で行う。このリポジトリ（`claude`）への保存は、ChatGPT側リポジトリ
  （`sigulun555-lab/gpt`）との直接比較に使っていた既存の`toto/`フォルダの運用パターンに
  揃えるためのもの。

- matchNumber（1〜3）は、mini toto A組側の表示順と対応（1=アストン・ヴィラvsリーズ、
  2=ハルvsリヴァプール、3=コヴェントリーvsチェルシー。mini toto A組の試合番号では
  それぞれ1・4・5試合目）。

- 本ファイルは、締切前日22時頃に実行される自動配信タスクによって生成されました
  （売上・投票率などの確定後の情報は一切使用せず、締切前の時点での予測を確定・保存したものです）。

- 補足：アプリ内部のroundsData（第1684回）には、本タスク実行時点で `injuryPresets` の登録が
  無かったため、怪我人補正は適用されていません（対象0名のため、アプリ本番値と同一）。
  負傷・出場停止情報の追加調査はこのタスクの担当外（別スケジュールタスクが対象）です。
