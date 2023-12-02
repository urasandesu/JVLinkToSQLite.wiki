※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_HS_SALE (
  -- 競走馬市場取引価格
  --   1.   . レコード種別ID:"HS" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 血統登録番号:血統登録番号を設定 競走馬マスタへリンク
  --   5.   . 父馬 繁殖登録番号:繁殖馬マスタへリンク
  --   6.   . 母馬 繁殖登録番号:繁殖馬マスタへリンク
  --   7.   . 生年:XXXX年 競走馬の生年を設定
  --   8.   . 主催者・市場コード:主催者・市場毎にユニークとなる値を設定する。
  --   9.   . 主催者名称:市場の主催者の名称を設定
  --  10.   . 市場の名称:市場の名称を設定
  --  11.   . 市場の開催期間(開始日):市場の開催期間（開始日)を設定。XXXX年XX月XX日 同一馬が複数回取引されることを考慮してキー設定。
  --  12.   . 市場の開催期間(終了日):市場の開催期間（終了日)を設定。XXXX年XX月XX日
  --  13.   . 取引時の競走馬の年齢:0：0歳　1:1歳　2:2歳　3：3歳など　設定値が年齢に対応
  --  14.   . 取引価格:単位 円
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , KettoNum text not null -- 血統登録番号
  , HansyokuFNum text -- 父馬 繁殖登録番号
  , HansyokuMNum text -- 母馬 繁殖登録番号
  , BirthYear text -- 生年
  , SaleCode text not null -- 主催者・市場コード
  , SaleHostName text -- 主催者名称
  , SaleName text -- 市場の名称
  , FromDate text not null -- 市場の開催期間(開始日)
  , ToDate text -- 市場の開催期間(終了日)
  , Barei text -- 取引時の競走馬の年齢
  , Price text -- 取引価格
  , primary key (KettoNum,SaleCode,FromDate))
```
