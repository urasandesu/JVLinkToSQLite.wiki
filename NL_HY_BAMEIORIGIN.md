※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_HY_BAMEIORIGIN (
  -- 馬名の意味由来
  --   1.   . レコード種別ID:"HY" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 血統登録番号:血統登録番号を設定 競走馬マスタへリンク
  --   5.   . 馬名:全角18文字
  --   6.   . 馬名の意味由来:全角32文字
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , KettoNum text not null -- 血統登録番号
  , Bamei text -- 馬名
  , Origin text -- 馬名の意味由来
  , primary key (KettoNum))
```
