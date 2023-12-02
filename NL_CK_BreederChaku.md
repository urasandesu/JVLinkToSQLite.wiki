※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_CK_BreederChaku (
  -- 出走別着度数 生産者情報
  -- xx_CK_CHAKU テーブルの<生産者情報>の説明を参照
  idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , UmaChakuKettoNum text not null -- <出走別着度数 競走馬情報> 血統登録番号
  , BreederChakuIdx text not null -- インデックス
  , BreederChakuBreederCode text --  生産者コード
  , BreederChakuBreederName_Co text --  生産者名(法人格有)
  , BreederChakuBreederName text --  生産者名(法人格無)
  , BreederChakuHonRuikei0SetYear text --  <生産者本年・累計成績情報> 設定年
  , BreederChakuHonRuikei0HonSyokinTotal text --  <生産者本年・累計成績情報> 本賞金合計
  , BreederChakuHonRuikei0FukaSyokin text --  <生産者本年・累計成績情報> 付加賞金合計
  , BreederChakuHonRuikei0ChakuKaisu0 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei0ChakuKaisu1 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei0ChakuKaisu2 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei0ChakuKaisu3 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei0ChakuKaisu4 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei0ChakuKaisu5 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei1SetYear text --  <生産者本年・累計成績情報> 設定年
  , BreederChakuHonRuikei1HonSyokinTotal text --  <生産者本年・累計成績情報> 本賞金合計
  , BreederChakuHonRuikei1FukaSyokin text --  <生産者本年・累計成績情報> 付加賞金合計
  , BreederChakuHonRuikei1ChakuKaisu0 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei1ChakuKaisu1 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei1ChakuKaisu2 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei1ChakuKaisu3 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei1ChakuKaisu4 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , BreederChakuHonRuikei1ChakuKaisu5 text --  <生産者本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,UmaChakuKettoNum,BreederChakuIdx))
```
