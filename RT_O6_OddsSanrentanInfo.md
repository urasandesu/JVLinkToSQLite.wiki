※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_O6_OddsSanrentanInfo (
  -- 3連単オッズ
  -- xx_O6_ODDS_SANRENTAN テーブルの<3連単オッズ>の説明を参照
  idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , OddsSanrentanInfoIdx text not null -- インデックス
  , OddsSanrentanInfoKumi text --  組番
  , OddsSanrentanInfoOdds text --  オッズ
  , OddsSanrentanInfoNinki text --  人気順
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,OddsSanrentanInfoIdx))
```
