※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_WE_WEATHER (
  -- 天候馬場状態
  --   1.   . レコード種別ID:"WE" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . 発表月日時分:月日時分各2桁
  --  10.   . 変更識別:1:天候馬場初期状態　2:天候変更　3:馬場状態変更 1:初期状態の時は天候・馬場ともに有効値を設定。 2:天候変更の時は天候(変更後・変更前)のみ有効値を設定。(馬場は初期値) 3:馬場状態変更の時は馬場(変更後・変更前)のみ有効値を設定。(天候は初期値)
  --    .   . 
  --    .   . <現在状態情報>:現在の天候馬場の状態を設定
  --  11.   . 天候状態:<コード表 2011.天候コード>参照
  --  12.   . 馬場状態・芝:<コード表 2010.馬場状態コード>参照
  --  13.   . 馬場状態・ダート:<コード表 2010.馬場状態コード>参照
  --    .   . 
  --    .   . <変更前状態情報>:変更前直前の天候馬場状態を設定
  --  14.   . 天候状態:<コード表 2011.天候コード>参照
  --  15.   . 馬場状態・芝:<コード表 2010.馬場状態コード>参照
  --  16.   . 馬場状態・ダート:<コード表 2010.馬場状態コード>参照
  --    .   . 
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , HappyoTime text not null -- 発表月日時分
  , HenkoID text not null -- 変更識別
  , TenkoBabaTenkoCD text -- <現在状態情報> 天候コード
  , TenkoBabaSibaBabaCD text -- <現在状態情報> 芝馬場状態コード
  , TenkoBabaDirtBabaCD text -- <現在状態情報> ダート馬場状態コード
  , TenkoBabaBeforeTenkoCD text -- <変更前状態情報> 天候コード
  , TenkoBabaBeforeSibaBabaCD text -- <変更前状態情報> 芝馬場状態コード
  , TenkoBabaBeforeDirtBabaCD text -- <変更前状態情報> ダート馬場状態コード
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,HappyoTime,HenkoID))
```
