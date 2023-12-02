※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_RC_RECORD (
  -- レコードマスタ
  --   1.   . レコード種別ID:"RC" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . レコード識別区分:1:コースレコード 2:ＧⅠレコード
  --   5.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   6.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   7.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   8.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   9.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --  10.   . レース番号:該当レース番号
  --  11.   . 特別競走番号:ＧⅠレコードのみのキー
  --  12.   . 競走名本題:全角30文字
  --  13.   . グレードコード:<コード表 2003.グレードコード>参照
  --  14.   . 競走種別コード:<コード表 2005.競走種別コード>参照
  --  15.   . 距離:単位:メートル
  --  16.   . トラックコード:<コード表 2009.トラックコード>参照
  --  17.   . レコード区分:1:基準タイム　2:レコードタイム　3:参考タイム　4:備考タイム
  --  18.   . レコードタイム:9分99秒9
  --  19.   . 天候コード:<コード表 2011.天候コード>参照
  --  20.   . 芝馬場状態コード:<コード表 2010.馬場状態コード>参照
  --  21.   . ダート馬場状態コード:<コード表 2010.馬場状態コード>参照
  --    .   . 
  --  22.   . <レコード保持馬情報>:同着を考慮し繰返し3回
  --    .  a. 血統登録番号:生年(西暦)4桁＋品種1桁＋数字5桁
  --    .  b. 馬名:全角18文字
  --    .  c. 馬記号コード:<コード表 2204.馬記号コード>参照
  --    .  d. 性別コード:<コード表 2202.性別コード>参照
  --    .  e. 調教師コード:
  --    .  f. 調教師名:全角17文字　姓＋全角空白1文字＋名　外国人の場合は連続17文字
  --    .  g. 負担重量:単位:0.1kg
  --    .  h. 騎手コード:
  --    .  i. 騎手名:全角17文字　姓＋全角空白1文字＋名　外国人の場合は連続17文字
  --    .   . 
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , RecInfoKubun text not null -- レコード識別区分
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , TokuNum text not null -- 特別競走番号
  , Hondai text -- 競走名本題
  , GradeCD text -- グレードコード
  , SyubetuCD text not null -- 競走種別コード
  , Kyori text not null -- 距離
  , TrackCD text not null -- トラックコード
  , RecKubun text -- レコード区分
  , RecTime text -- レコードタイム
  , TenkoBabaTenkoCD text -- <天候・馬場状態コード> 天候コード
  , TenkoBabaSibaBabaCD text -- <天候・馬場状態コード> 芝馬場状態コード
  , TenkoBabaDirtBabaCD text -- <天候・馬場状態コード> ダート馬場状態コード
  , RecUmaInfo0KettoNum text -- <レコード保持馬情報> 血統登録番号
  , RecUmaInfo0Bamei text -- <レコード保持馬情報> 馬名
  , RecUmaInfo0UmaKigoCD text -- <レコード保持馬情報> 馬記号コード
  , RecUmaInfo0SexCD text -- <レコード保持馬情報> 性別コード
  , RecUmaInfo0ChokyosiCode text -- <レコード保持馬情報> 調教師コード
  , RecUmaInfo0ChokyosiName text -- <レコード保持馬情報> 調教師名
  , RecUmaInfo0Futan text -- <レコード保持馬情報> 負担重量
  , RecUmaInfo0KisyuCode text -- <レコード保持馬情報> 騎手コード
  , RecUmaInfo0KisyuName text -- <レコード保持馬情報> 騎手名
  , RecUmaInfo1KettoNum text -- <レコード保持馬情報> 血統登録番号
  , RecUmaInfo1Bamei text -- <レコード保持馬情報> 馬名
  , RecUmaInfo1UmaKigoCD text -- <レコード保持馬情報> 馬記号コード
  , RecUmaInfo1SexCD text -- <レコード保持馬情報> 性別コード
  , RecUmaInfo1ChokyosiCode text -- <レコード保持馬情報> 調教師コード
  , RecUmaInfo1ChokyosiName text -- <レコード保持馬情報> 調教師名
  , RecUmaInfo1Futan text -- <レコード保持馬情報> 負担重量
  , RecUmaInfo1KisyuCode text -- <レコード保持馬情報> 騎手コード
  , RecUmaInfo1KisyuName text -- <レコード保持馬情報> 騎手名
  , RecUmaInfo2KettoNum text -- <レコード保持馬情報> 血統登録番号
  , RecUmaInfo2Bamei text -- <レコード保持馬情報> 馬名
  , RecUmaInfo2UmaKigoCD text -- <レコード保持馬情報> 馬記号コード
  , RecUmaInfo2SexCD text -- <レコード保持馬情報> 性別コード
  , RecUmaInfo2ChokyosiCode text -- <レコード保持馬情報> 調教師コード
  , RecUmaInfo2ChokyosiName text -- <レコード保持馬情報> 調教師名
  , RecUmaInfo2Futan text -- <レコード保持馬情報> 負担重量
  , RecUmaInfo2KisyuCode text -- <レコード保持馬情報> 騎手コード
  , RecUmaInfo2KisyuName text -- <レコード保持馬情報> 騎手名
  , primary key (RecInfoKubun,idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,TokuNum,SyubetuCD,Kyori,TrackCD))
```
