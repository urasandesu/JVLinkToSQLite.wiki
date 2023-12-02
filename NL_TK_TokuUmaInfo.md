※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_TK_TokuUmaInfo (
  -- 登録馬毎情報
  -- xx_TK_TOKUUMA テーブルの<登録馬毎情報>の説明を参照
  idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , TokuUmaInfoIdx text not null -- インデックス
  , TokuUmaInfoNum text --  連番
  , TokuUmaInfoKettoNum text --  血統登録番号
  , TokuUmaInfoBamei text --  馬名
  , TokuUmaInfoUmaKigoCD text --  馬記号コード
  , TokuUmaInfoSexCD text --  性別コード
  , TokuUmaInfoTozaiCD text --  調教師東西所属コード
  , TokuUmaInfoChokyosiCode text --  調教師コード
  , TokuUmaInfoChokyosiRyakusyo text --  調教師名略称
  , TokuUmaInfoFutan text --  負担重量
  , TokuUmaInfoKoryu text --  交流区分
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,TokuUmaInfoIdx))
```
