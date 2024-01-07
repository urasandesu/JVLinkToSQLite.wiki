※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE SY_PROC_FILES( 
  -- 処理済みファイル情報 
  --   1.   . ファイル名:処理したデータ ファイル名（*.jvd ファイル）。 
  --   2.   . データ種別 ID: 処理したデータ ファイルに含まれるであろうデータ種別 ID。 
  --   3.   . レコード種別 ID: データ ファイルのレコード種別 ID。 
  --   4.   . 区分 ID: データ ファイルの区分 ID。 
  --   5.   . 保存 ID: データ ファイルの保存 ID。 
  --   6.   . 日時キー: データ ファイルの日時キー。 
  --   7.   . 公開日時: データ ファイルの公開日時。 
  --   8.   . 処理日時: データ ファイルを処理した日時。 
  --   9.   . 有効期限: 処理済みファイル情報の有効期限日時。 
  FileName text primary key, 
  DataSpec text, 
  RecordSpec text, 
  CategorySpec text, 
  SaveSpec text, 
  DatetimeKey text, 
  PublishedDateTime datetime, 
  ProcessedAt datetime, 
  ExpirationDate datetime 
)
```
