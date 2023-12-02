※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_BT_KEITO (
  -- 系統情報
  --   1.   . レコード種別ID:"BT"をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:新規登録 2:更新 0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 繁殖登録番号:
  --   5.   . 系統ID:2桁ごとに系譜を表現するID。詳しくは特記事項を参照
  --   6.   . 系統名:"サンデーサイレンス"系など、その系統の名称
  --   7.   . 系統説明:テキスト文
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , HansyokuNum text not null -- 繁殖登録番号
  , KeitoId text -- 系統ID
  , KeitoName text -- 系統名
  , KeitoEx text -- 系統説明
  , primary key (HansyokuNum))
```
