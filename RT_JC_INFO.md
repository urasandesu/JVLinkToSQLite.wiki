※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_JC_INFO (
  -- 騎手変更
  --   1.   . レコード種別ID:"JC"をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . レース番号:該当レース番号
  --  10.   . 発表月日時分:月日時分各2桁
  --  11.   . 馬番:該当馬番01～18
  --  12.   . 馬名:全角18文字　ただし当面は全角9文字のみ設定(9文字を超える馬名は9文字までとする)
  --    .   . 
  --    .   . <変更後情報>:
  --  13.   . 負担重量:単位0.1kg
  --  14.   . 騎手コード:騎手マスタへリンク　変更後の騎手が未定の場合はALL0を設定
  --  15.   . 騎手名:全角17文字ただし当面は全角8文字のみ設定(8文字を超える騎手名は8文字までとする) 変更後の騎手が未定の場合は "未定" を設定
  --  16.   . 騎手見習コード:<コード表 2303.騎手見習コード>参照
  --    .   . 
  --    .   . <変更前情報>:
  --  17.   . 負担重量:単位0.1kg
  --  18.   . 騎手コード:騎手マスタへリンク
  --  19.   . 騎手名:全角17文字ただし当面は全角8文字のみ設定(8文字を超える騎手名は8文字までとする)
  --  20.   . 騎手見習コード:<コード表 2303.騎手見習コード>参照
  --    .   . 
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , HappyoTime text not null -- 発表月日時分
  , Umaban text not null -- 馬番
  , Bamei text -- 馬名
  , JCInfoAfterFutan text -- <変更後情報> 負担重量
  , JCInfoAfterKisyuCode text -- <変更後情報> 騎手コード
  , JCInfoAfterKisyuName text -- <変更後情報> 騎手名
  , JCInfoAfterMinaraiCD text -- <変更後情報> 騎手見習コード
  , JCInfoBeforeFutan text -- <変更前情報> 負担重量
  , JCInfoBeforeKisyuCode text -- <変更前情報> 騎手コード
  , JCInfoBeforeKisyuName text -- <変更前情報> 騎手名
  , JCInfoBeforeMinaraiCD text -- <変更前情報> 騎手見習コード
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,HappyoTime,Umaban))
```
