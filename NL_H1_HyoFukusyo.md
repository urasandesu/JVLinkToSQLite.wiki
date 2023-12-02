※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_H1_HyoFukusyo (
  -- 単勝・複勝・枠連向け票数情報
  -- xx_H1_HYOSU_ZENKAKE テーブルの<単勝票数><複勝票数><枠連票数>の説明を参照
  idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , HyoFukusyoIdx text not null -- インデックス
  , HyoFukusyoUmaban text --  馬番もしくは組番（枠連の場合）
  , HyoFukusyoHyo text --  票数
  , HyoFukusyoNinki text --  人気順
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,HyoFukusyoIdx))
```
