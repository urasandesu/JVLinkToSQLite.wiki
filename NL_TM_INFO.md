※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_TM_INFO (
  -- 対戦型データマイニング予想
  --   1.   . レコード種別ID:"TM"をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:前日予想(出馬発表後)　2:当日予想(天候馬場発表後)　3:直前予想(馬体重発表後) 7:成績(月曜)　0:該当レコード削除(提供ミスなどの理由による) ※1 7:成績(月曜)は蓄積系データのみ設定されます。     蓄積系データにて7:成績(月曜)提供後も速報系データには3:直前予想(馬体重発表後)が提供されます。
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
  --    .  b. 予測スコア:000.0～100.0で設定 右から1バイト目を小数点第一位とする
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
  , TMInfo0Umaban text -- <マイニング予想> 馬番
  , TMInfo0TMScore text -- <マイニング予想> 予測スコア
  , TMInfo1Umaban text -- <マイニング予想> 馬番
  , TMInfo1TMScore text -- <マイニング予想> 予測スコア
  , TMInfo2Umaban text -- <マイニング予想> 馬番
  , TMInfo2TMScore text -- <マイニング予想> 予測スコア
  , TMInfo3Umaban text -- <マイニング予想> 馬番
  , TMInfo3TMScore text -- <マイニング予想> 予測スコア
  , TMInfo4Umaban text -- <マイニング予想> 馬番
  , TMInfo4TMScore text -- <マイニング予想> 予測スコア
  , TMInfo5Umaban text -- <マイニング予想> 馬番
  , TMInfo5TMScore text -- <マイニング予想> 予測スコア
  , TMInfo6Umaban text -- <マイニング予想> 馬番
  , TMInfo6TMScore text -- <マイニング予想> 予測スコア
  , TMInfo7Umaban text -- <マイニング予想> 馬番
  , TMInfo7TMScore text -- <マイニング予想> 予測スコア
  , TMInfo8Umaban text -- <マイニング予想> 馬番
  , TMInfo8TMScore text -- <マイニング予想> 予測スコア
  , TMInfo9Umaban text -- <マイニング予想> 馬番
  , TMInfo9TMScore text -- <マイニング予想> 予測スコア
  , TMInfo10Umaban text -- <マイニング予想> 馬番
  , TMInfo10TMScore text -- <マイニング予想> 予測スコア
  , TMInfo11Umaban text -- <マイニング予想> 馬番
  , TMInfo11TMScore text -- <マイニング予想> 予測スコア
  , TMInfo12Umaban text -- <マイニング予想> 馬番
  , TMInfo12TMScore text -- <マイニング予想> 予測スコア
  , TMInfo13Umaban text -- <マイニング予想> 馬番
  , TMInfo13TMScore text -- <マイニング予想> 予測スコア
  , TMInfo14Umaban text -- <マイニング予想> 馬番
  , TMInfo14TMScore text -- <マイニング予想> 予測スコア
  , TMInfo15Umaban text -- <マイニング予想> 馬番
  , TMInfo15TMScore text -- <マイニング予想> 予測スコア
  , TMInfo16Umaban text -- <マイニング予想> 馬番
  , TMInfo16TMScore text -- <マイニング予想> 予測スコア
  , TMInfo17Umaban text -- <マイニング予想> 馬番
  , TMInfo17TMScore text -- <マイニング予想> 予測スコア
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum))
```
