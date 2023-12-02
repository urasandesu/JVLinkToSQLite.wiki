※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_SK_SANKU (
  -- 産駒マスタ
  --   1.   . レコード種別ID:"SK" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:新規登録 2:更新 0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 血統登録番号:生年(西暦)4桁＋品種1桁＋数字5桁
  --   5.   . 生年月日:年4桁(西暦)＋月日各2桁 yyyymmdd 形式
  --   6.   . 性別コード:<コード表 2202.性別コード>参照
  --   7.   . 品種コード:<コード表 2201.品種コード>参照
  --   8.   . 毛色コード:<コード表 2203.毛色コード>参照
  --   9.   . 産駒持込区分:0:内国産 1:持込 2:輸入内国産扱い 3:輸入
  --  10.   . 輸入年:西暦4桁
  --  11.   . 生産者コード:生産者マスタにリンク
  --  12.   . 産地名:全角10文字
  --  13.   . 3代血統 繁殖登録番号:父･母･父父･父母･母父･母母･父父父･父父母･父母父･父母母･母父父･母父母･母母父･母母母の順に設定
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , KettoNum text not null -- 血統登録番号
  , BirthDate text -- 生年月日
  , SexCD text -- 性別コード
  , HinsyuCD text -- 品種コード
  , KeiroCD text -- 毛色コード
  , SankuMochiKubun text -- 産駒持込区分
  , ImportYear text -- 輸入年
  , BreederCode text -- 生産者コード
  , SanchiName text -- 産地名
  , HansyokuNum0 text -- 3代血統 繁殖登録番号
  , HansyokuNum1 text -- 3代血統 繁殖登録番号
  , HansyokuNum2 text -- 3代血統 繁殖登録番号
  , HansyokuNum3 text -- 3代血統 繁殖登録番号
  , HansyokuNum4 text -- 3代血統 繁殖登録番号
  , HansyokuNum5 text -- 3代血統 繁殖登録番号
  , HansyokuNum6 text -- 3代血統 繁殖登録番号
  , HansyokuNum7 text -- 3代血統 繁殖登録番号
  , HansyokuNum8 text -- 3代血統 繁殖登録番号
  , HansyokuNum9 text -- 3代血統 繁殖登録番号
  , HansyokuNum10 text -- 3代血統 繁殖登録番号
  , HansyokuNum11 text -- 3代血統 繁殖登録番号
  , HansyokuNum12 text -- 3代血統 繁殖登録番号
  , HansyokuNum13 text -- 3代血統 繁殖登録番号
  , primary key (KettoNum))
```
