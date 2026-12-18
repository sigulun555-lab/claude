# 第1682回 totoGOAL3（Claude側予測、2026-12-18 締切前日自動配信）

`round1679_totoGOAL3_claude_predictions.json`（既存）に続くtotoGOAL3（指定3試合のみ・
ホーム/アウェイそれぞれのチームの自チーム得点数0点/1点/2点/3点以上を当てる方式）の予測です。
今回追加した `round1682_totoGOAL3_claude_predictions.json` も同じ方式で、probabilitiesのキーが
`{"0","1","2","3"}`（4バケット）です。

- 対象：第1682回 totoGOAL3、指定3試合（開催 2026-12-19(土)〜12-21(月)、締切
  2026-12-19T10:00:00Z＝JST 12/19(土) 19:00・ネット決済）
  - バイヤー・レヴァークーゼン(home) vs アイントラハト・フランクフルト(away) ※toto13の1試合目
  - ＳＣフライブルク(home) vs シュツットガルト(away) ※toto13の3試合目
  - シャルケ０４(home) vs ボルシア・メンヘングラードバッハ(away) ※toto13の5試合目

  今回は通常toto13試合側の第1682回と同一回・同一締切で、対象3試合も13試合中の
  1試合目・3試合目・5試合目と同じ組み合わせです（toto公式サイト store.toto-dream.com・
  楽天toto toto.rakuten.co.jp/toto/schedule/1682/ で確認、2026-12-18確認）。

- 確率値：totoGOALアプリ（claude.ai/code/artifact/2d0d0f2e-aece-437a-9bac-ea829805d7c4）本番モデルの
  predictScore()をPlaywrightでアプリのHTMLファイルをそのまま開いて呼び出し、戻り値の
  homeProbs/awayProbs（calculateScoreProbabilities()・poissonProbability()・teamDatabaseの
  該当6クラブの既存登録値を使用）を転記した実際の値（アプリ自体は変更していない）。

- このGOAL3の指定3試合はいずれも、toto13側で「データ不備により欠番」とした第7試合
  （エルフェアスベルク vs ハンブルガー）を含まないため、その問題の影響を受けていません。
  3試合・6サイドすべて正常に計算できています。

- 同じ内容を、Claude/ChatGPT比較基盤リポジトリ `sigulun555-lab/toto-lab` にも
  totoGOAL3専用スキーマ（`schemas/prediction_goal3.schema.json`）形式で保存済み
  （`predictions/round_1682_Claude_goal3.jsonl`）。比較・採点はtoto-lab側で行う。
  このリポジトリ（`claude`）への保存は、ChatGPT側リポジトリ（`sigulun555-lab/gpt`）との
  直接比較に使っていた既存の`toto/`フォルダの運用パターンに揃えるためのもの。

- matchNumber（1〜3）は、toto公式サイトの第1682回totoGOAL3指定試合表で確認した表示順：
  1試合目=レヴァークーゼンvsフランクフルト、2試合目=フライブルクvsシュツットガルト、
  3試合目=シャルケvsグラートバッハ（いずれも通常toto13試合側の1・3・5試合目と同一カード）。

- 本ファイルは、締切前日22時頃に実行される自動配信タスクによって生成されました
  （売上・投票率などの確定後の情報は一切使用せず、締切前の時点での予測を確定・保存したものです）。

- 補足：アプリ内部のroundsData（第1682回）には、本タスク実行時点で `injuryPresets` の登録が
  無かったため、怪我人補正は適用されていません（対象0名のため、アプリ本番値と同一）。
  負傷・出場停止情報の追加調査はこのタスクの担当外（別スケジュールタスクが対象）です。
