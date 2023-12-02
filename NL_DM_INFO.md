※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_DM_INFO (
  -- タイム型データマイニング予想
  --   1.   . レコード種別ID:"DM"をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:前日予想(出馬発表後)　2:当日予想(天候馬場発表後) 3:直前予想(馬体重発表後) 7:成績(月曜)　0:該当レコード削除(提供ミスなどの理由による) ※1 7:成績(月曜)は蓄積系データのみ設定されます。     蓄積系データにて7:成績(月曜)提供後も速報系データには3:直前予想(馬体重発表後)が提供されます。
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . レース番号:該当レース番号
  --  10.   . データ作成時分:時分各2桁
  --    .   . 
  --  11.   . <マイニング予想>:
  --    .  a. 馬番:該当馬番01～18
  --    .  b. 予想走破タイム:9分99秒99で設定
  --    .  c. 予想誤差(信頼度)＋:99秒99で設定 予想タイムの＋誤差を設定(＋方向の誤差。予想走破タイムに対して早くなる方向。予想走破タイムからマイナスする。)
  --    .  d. 予想誤差(信頼度)－:99秒99で設定 予想タイムの－誤差を設定(－方向の誤差。予想走破タイムに対して遅くなる方向。予想走破タイムにプラスする。)
  --    .   . 
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , MakeHM text -- データ作成時分
  , DMInfo0Umaban text -- <マイニング予想> 馬番
  , DMInfo0DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo0DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo0DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo1Umaban text -- <マイニング予想> 馬番
  , DMInfo1DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo1DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo1DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo2Umaban text -- <マイニング予想> 馬番
  , DMInfo2DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo2DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo2DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo3Umaban text -- <マイニング予想> 馬番
  , DMInfo3DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo3DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo3DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo4Umaban text -- <マイニング予想> 馬番
  , DMInfo4DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo4DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo4DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo5Umaban text -- <マイニング予想> 馬番
  , DMInfo5DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo5DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo5DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo6Umaban text -- <マイニング予想> 馬番
  , DMInfo6DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo6DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo6DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo7Umaban text -- <マイニング予想> 馬番
  , DMInfo7DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo7DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo7DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo8Umaban text -- <マイニング予想> 馬番
  , DMInfo8DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo8DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo8DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo9Umaban text -- <マイニング予想> 馬番
  , DMInfo9DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo9DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo9DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo10Umaban text -- <マイニング予想> 馬番
  , DMInfo10DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo10DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo10DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo11Umaban text -- <マイニング予想> 馬番
  , DMInfo11DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo11DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo11DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo12Umaban text -- <マイニング予想> 馬番
  , DMInfo12DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo12DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo12DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo13Umaban text -- <マイニング予想> 馬番
  , DMInfo13DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo13DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo13DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo14Umaban text -- <マイニング予想> 馬番
  , DMInfo14DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo14DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo14DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo15Umaban text -- <マイニング予想> 馬番
  , DMInfo15DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo15DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo15DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo16Umaban text -- <マイニング予想> 馬番
  , DMInfo16DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo16DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo16DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , DMInfo17Umaban text -- <マイニング予想> 馬番
  , DMInfo17DMTime text -- <マイニング予想> 予想走破タイム
  , DMInfo17DMGosaP text -- <マイニング予想> 予想誤差(信頼度)＋
  , DMInfo17DMGosaM text -- <マイニング予想> 予想誤差(信頼度)－
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum))
```
