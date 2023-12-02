※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_H1_HyoUmaren (
  -- 馬連・ワイド・馬単向け票数情報
  -- xx_H1_HYOSU_ZENKAKE テーブルの<馬連票数><ワイド票数><馬単票数>の説明を参照
  idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , HyoUmarenIdx text not null -- インデックス
  , HyoUmarenKumi text --  組番
  , HyoUmarenHyo text --  票数
  , HyoUmarenNinki text --  人気順
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,HyoUmarenIdx))
```
