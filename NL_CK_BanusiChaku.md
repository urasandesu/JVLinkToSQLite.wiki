※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_CK_BanusiChaku (
  -- 出走別着度数 馬主情報
  -- xx_CK_CHAKU テーブルの<馬主情報>の説明を参照
  idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , UmaChakuKettoNum text not null -- <出走別着度数 競走馬情報> 血統登録番号
  , BanusiChakuIdx text not null -- インデックス
  , BanusiChakuBanusiCode text --  馬主コード
  , BanusiChakuBanusiName_Co text --  馬主名(法人格有)
  , BanusiChakuBanusiName text --  馬主名(法人格無)
  , BanusiChakuHonRuikei0SetYear text --  <馬主本年･累計成績情報> 設定年
  , BanusiChakuHonRuikei0HonSyokinTotal text --  <馬主本年･累計成績情報> 本賞金合計
  , BanusiChakuHonRuikei0FukaSyokin text --  <馬主本年･累計成績情報> 付加賞金合計
  , BanusiChakuHonRuikei0ChakuKaisu0 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei0ChakuKaisu1 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei0ChakuKaisu2 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei0ChakuKaisu3 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei0ChakuKaisu4 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei0ChakuKaisu5 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei1SetYear text --  <馬主本年･累計成績情報> 設定年
  , BanusiChakuHonRuikei1HonSyokinTotal text --  <馬主本年･累計成績情報> 本賞金合計
  , BanusiChakuHonRuikei1FukaSyokin text --  <馬主本年･累計成績情報> 付加賞金合計
  , BanusiChakuHonRuikei1ChakuKaisu0 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei1ChakuKaisu1 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei1ChakuKaisu2 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei1ChakuKaisu3 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei1ChakuKaisu4 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , BanusiChakuHonRuikei1ChakuKaisu5 text --  <馬主本年･累計成績情報> M+1着の回数(6以上は着外を積算)
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,UmaChakuKettoNum,BanusiChakuIdx))
```
