※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_CS_COURSE (
  -- コース情報
  --   1.   . レコード種別ID:"CS"をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:新規登録 2:更新 0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 競馬場コード:<コード表 2001.競馬場コード>参照
  --   5.   . 距離:単位：メートル
  --   6.   . トラックコード:<コード表 2009.トラックコード>参照
  --   7.   . コース改修年月日:西暦4桁＋月日各2桁 yyyymmdd 形式　(コース改修後、最初に行われた開催日）
  --   8.   . コース説明:テキスト文
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , JyoCD text not null -- 競馬場コード
  , Kyori text not null -- 距離
  , TrackCD text not null -- トラックコード
  , KaishuDate text not null -- コース改修年月日
  , CourseEx text -- コース説明
  , primary key (JyoCD,Kyori,TrackCD,KaishuDate))
```
