※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_O5_OddsSanrenInfo (
  -- 3連複オッズ
  -- xx_O5_ODDS_SANREN テーブルの<3連複オッズ>の説明を参照
  idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , OddsSanrenInfoIdx text not null -- インデックス
  , OddsSanrenInfoKumi text --  組番
  , OddsSanrenInfoOdds text --  オッズ
  , OddsSanrenInfoNinki text --  人気順
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,OddsSanrenInfoIdx))
```
