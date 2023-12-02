※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_WH_BATAIJYU (
  -- 馬体重
  --   1.   . レコード種別ID:"WH" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . レース番号:該当レース番号
  --  10.   . 発表月日時分:月日時分各2桁
  --    .   . 
  --  11.   . <馬体重情報>:
  --    .   . 馬番:01～18を設定
  --    .   . 馬名:全角18文字　ただし当面は全角9文字のみ設定(9文字を超える馬名は9文字までとする)
  --    .   . 馬体重:単位:kg　002Kg～998Kgまでが有効値 999:今走計量不能　000:出走取消
  --    .   . 増減符号:+:増加 -:減少 スペース:その他
  --    .   . 増減差:単位:kg　001Kg～998Kgまでが有効値 999:計量不能　000:前差なし　スペース:初出走、出走取消
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , HappyoTime text -- 発表月日時分
  , BataijyuInfo0Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo0Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo0BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo0ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo0ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo1Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo1Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo1BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo1ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo1ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo2Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo2Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo2BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo2ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo2ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo3Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo3Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo3BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo3ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo3ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo4Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo4Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo4BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo4ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo4ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo5Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo5Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo5BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo5ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo5ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo6Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo6Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo6BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo6ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo6ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo7Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo7Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo7BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo7ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo7ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo8Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo8Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo8BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo8ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo8ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo9Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo9Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo9BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo9ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo9ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo10Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo10Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo10BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo10ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo10ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo11Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo11Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo11BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo11ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo11ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo12Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo12Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo12BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo12ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo12ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo13Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo13Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo13BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo13ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo13ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo14Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo14Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo14BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo14ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo14ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo15Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo15Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo15BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo15ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo15ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo16Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo16Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo16BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo16ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo16ZogenSa text -- <馬体重情報> 増減差
  , BataijyuInfo17Umaban text -- <馬体重情報> 馬番
  , BataijyuInfo17Bamei text -- <馬体重情報> 馬名
  , BataijyuInfo17BaTaijyu text -- <馬体重情報> 馬体重
  , BataijyuInfo17ZogenFugo text -- <馬体重情報> 増減符号
  , BataijyuInfo17ZogenSa text -- <馬体重情報> 増減差
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum))
```
