※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_YS_SCHEDULE (
  -- 開催スケジュール
  --   1.   . レコード種別ID:"YS"をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:開催予定(年末時点)　2:開催予定(開催直前時点)　3:開催終了(成績確定時点) 9:開催中止　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . 曜日コード:該当レース施行曜日 <コード表 2002.曜日コード>参照
  --    .   . 
  --  10.   . <重賞案内>:
  --    .  a. 特別競走番号:重賞レースのみ設定 原則的には過去の同一レースと一致する番号(多数例外有り)
  --    .  b. 競走名本題:全角30文字　レース名の本題
  --    .  c. 競走名略称10文字:全角10文字
  --    .  d. 競走名略称6文字:全角6文字
  --    .  e. 競走名略称3文字:全角3文字
  --    .  f. 重賞回次[第N回]:そのレースの重賞としての通算回数を示す
  --    .  g. グレードコード:<コード表 2003.グレードコード>参照 ※国際グレード表記(G) または その他の重賞表記（Jpn）の判別方法については、特記事項を参照。
  --    .  h. 競走種別コード:<コード表 2005.競走種別コード>参照
  --    .  i. 競走記号コード:<コード表 2006.競走記号コード>参照
  --    .  j. 重量種別コード:<コード表 2008.重量種別コード>参照
  --    .  k. 距離:単位:メートル
  --    .  l. トラックコード:<コード表 2009.トラックコード>参照
  --    .   . 
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , YoubiCD text -- 曜日コード
  , JyusyoInfo0TokuNum text -- <重賞案内> 特別競走番号
  , JyusyoInfo0Hondai text -- <重賞案内> 競走名本題
  , JyusyoInfo0Ryakusyo10 text -- <重賞案内> 競走名略称10文字
  , JyusyoInfo0Ryakusyo6 text -- <重賞案内> 競走名略称6文字
  , JyusyoInfo0Ryakusyo3 text -- <重賞案内> 競走名略称3文字
  , JyusyoInfo0Nkai text -- <重賞案内> 重賞回次[第N回]
  , JyusyoInfo0GradeCD text -- <重賞案内> グレードコード
  , JyusyoInfo0SyubetuCD text -- <重賞案内> 競走種別コード
  , JyusyoInfo0KigoCD text -- <重賞案内> 競走記号コード
  , JyusyoInfo0JyuryoCD text -- <重賞案内> 重量種別コード
  , JyusyoInfo0Kyori text -- <重賞案内> 距離
  , JyusyoInfo0TrackCD text -- <重賞案内> トラックコード
  , JyusyoInfo1TokuNum text -- <重賞案内> 特別競走番号
  , JyusyoInfo1Hondai text -- <重賞案内> 競走名本題
  , JyusyoInfo1Ryakusyo10 text -- <重賞案内> 競走名略称10文字
  , JyusyoInfo1Ryakusyo6 text -- <重賞案内> 競走名略称6文字
  , JyusyoInfo1Ryakusyo3 text -- <重賞案内> 競走名略称3文字
  , JyusyoInfo1Nkai text -- <重賞案内> 重賞回次[第N回]
  , JyusyoInfo1GradeCD text -- <重賞案内> グレードコード
  , JyusyoInfo1SyubetuCD text -- <重賞案内> 競走種別コード
  , JyusyoInfo1KigoCD text -- <重賞案内> 競走記号コード
  , JyusyoInfo1JyuryoCD text -- <重賞案内> 重量種別コード
  , JyusyoInfo1Kyori text -- <重賞案内> 距離
  , JyusyoInfo1TrackCD text -- <重賞案内> トラックコード
  , JyusyoInfo2TokuNum text -- <重賞案内> 特別競走番号
  , JyusyoInfo2Hondai text -- <重賞案内> 競走名本題
  , JyusyoInfo2Ryakusyo10 text -- <重賞案内> 競走名略称10文字
  , JyusyoInfo2Ryakusyo6 text -- <重賞案内> 競走名略称6文字
  , JyusyoInfo2Ryakusyo3 text -- <重賞案内> 競走名略称3文字
  , JyusyoInfo2Nkai text -- <重賞案内> 重賞回次[第N回]
  , JyusyoInfo2GradeCD text -- <重賞案内> グレードコード
  , JyusyoInfo2SyubetuCD text -- <重賞案内> 競走種別コード
  , JyusyoInfo2KigoCD text -- <重賞案内> 競走記号コード
  , JyusyoInfo2JyuryoCD text -- <重賞案内> 重量種別コード
  , JyusyoInfo2Kyori text -- <重賞案内> 距離
  , JyusyoInfo2TrackCD text -- <重賞案内> トラックコード
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji))
```
