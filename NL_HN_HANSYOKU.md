※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_HN_HANSYOKU (
  -- 繁殖馬マスタ
  --   1.   . レコード種別ID:"HN" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:新規登録 2:更新 0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 繁殖登録番号:同一馬で、繁殖登録番号が複数ある場合がある
  --   5.   . 予備:
  --   6.   . 血統登録番号:外国の繁殖馬等の理由で血統登録番号が初期値の場合がある
  --   7.   . 予備:"0"を設定
  --   8.   . 馬名:全角18文字 ～ 半角36文字 （全角と半角が混在） 外国の繁殖馬の場合は、10.馬名欧字の頭36バイトを設定。
  --   9.   . 馬名半角ｶﾅ:半角40文字 日本語半角ｶﾅを設定(半角ｶﾅ以外の文字は設定しない)　外国繁殖馬については設定しない。
  --  10.   . 馬名欧字:全角40文字 ～ 半角80文字 (全角と半角が混在) アルファベット等以外の特殊文字については、全角で設定。
  --  11.   . 生年:西暦4桁
  --  12.   . 性別コード:<コード表 2202.性別コード>参照
  --  13.   . 品種コード:<コード表 2201.品種コード>参照
  --  14.   . 毛色コード:<コード表 2203.毛色コード>参照
  --  15.   . 繁殖馬持込区分:0:内国産 1:持込 2:輸入内国産扱い 3:輸入　9:その他
  --  16.   . 輸入年:西暦4桁
  --  17.   . 産地名:全角10文字
  --  18.   . 父馬繁殖登録番号:
  --  19.   . 母馬繁殖登録番号:
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , HansyokuNum text not null -- 繁殖登録番号
  , reserved text -- 予備
  , KettoNum text -- 血統登録番号
  , DelKubun text -- 予備
  , Bamei text -- 馬名
  , BameiKana text -- 馬名半角ｶﾅ
  , BameiEng text -- 馬名欧字
  , BirthYear text -- 生年
  , SexCD text -- 性別コード
  , HinsyuCD text -- 品種コード
  , KeiroCD text -- 毛色コード
  , HansyokuMochiKubun text -- 繁殖馬持込区分
  , ImportYear text -- 輸入年
  , SanchiName text -- 産地名
  , HansyokuFNum text -- 父馬繁殖登録番号
  , HansyokuMNum text -- 母馬繁殖登録番号
  , primary key (HansyokuNum))
```
