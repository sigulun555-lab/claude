# 第1683回 totoGOAL3（Claude側予測、2026-12-22 締切前日自動配信）

`round1682_totoGOAL3_claude_predictions.json`（既存）に続くtotoGOAL3（指定3試合のみ・
ホーム/アウェイそれぞれのチームの自チーム得点数0点/1点/2点/3点以上を当てる方式）の予測です。
今回追加した `round1683_totoGOAL3_claude_predictions.json` も同じ方式で、probabilitiesのキーが
`{"0","1","2","3"}`（4バケット）です。

- 対象：第1683回 totoGOAL3、指定3試合（天皇杯準々決勝、開催 2026-12-23(水)、
  締切 2026-12-23T09:20:00Z＝JST 12/23(水) 18:20・ネット決済目安）
  - FC町田ゼルビア(home) vs 柏レイソル(away)
  - サンフレッチェ広島(home) vs ガンバ大阪(away)
  - 清水エスパルス(home) vs 鹿島アントラーズ(away)

  この回はtoto13・mini totoの販売が無く、totoGOAL3のみの販売です。対象3試合は天皇杯
  準々決勝4試合（もう1試合は横浜FC vs 横浜F・マリノス）のうち3試合で、キックオフは
  町田vs柏・広島vsＧ大阪が18:30、清水vs鹿島が19:00（jleague.jp等で確認）。
  締切時刻は公式スケジュールページでの直接確認ができなかったため、最も早いキックオフ
  （18:30）の10分前を近似値として扱っています（この点は東海林さんへの報告にも明記）。

- 確率値：totoGOALアプリ（claude.ai/code/artifact/2d0d0f2e-aece-437a-9bac-ea829805d7c4）本番モデルの
  predictScore()をPlaywrightでアプリのHTMLファイルをそのまま開いて呼び出し、戻り値の
  homeProbs/awayProbs（calculateScoreProbabilities()・poissonProbability()・teamDatabaseの
  該当6クラブの既存登録値を使用）を転記した実際の値（アプリ自体は変更していない）。

- 同じ内容を、Claude/ChatGPT比較基盤リポジトリ `sigulun555-lab/toto-lab` にも
  totoGOAL3専用スキーマ（`schemas/prediction_goal3.schema.json`）形式で保存済み
  （`predictions/round_1683_Claude_goal3.jsonl`）。比較・採点はtoto-lab側で行う。
  このリポジトリ（`claude`）への保存は、ChatGPT側リポジトリ（`sigulun555-lab/gpt`）との
  直接比較に使っていた既存の`toto/`フォルダの運用パターンに揃えるためのもの。

- matchNumber（1〜3）は、アプリの比較タブ（⚔️ GOAL3比較）に既に登録されていた第1683回の
  表示順と同一：1試合目=町田vs柏、2試合目=広島vsＧ大阪、3試合目=清水vs鹿島。

- 本ファイルは、締切前日22時頃に実行される自動配信タスクによって生成されました
  （売上・投票率などの確定後の情報は一切使用せず、締切前の時点での予測を確定・保存したものです）。

- 補足：アプリ内部のroundsDataには第1683回のエントリが無いため（この回はGOAL3のみで
  通常toto13の13試合データとしては管理されていません）、チーム名・対戦カードは
  アプリの比較タブ内データとteamDatabaseの登録チームキー（machida/kashiwa/hiroshima/gamba/
  shimizu/kashima）から直接指定してpredictScore()を呼び出しています。天皇杯のため、
  出場停止・先発メンバーの変動（カップ戦特有のターンオーバー）はモデルに未反映です。
