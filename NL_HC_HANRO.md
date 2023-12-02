※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_HC_HANRO (
  -- 坂路調教
  --   1.   . レコード種別ID:"HC" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . トレセン区分:0:美浦　1:栗東
  --   5.   . 調教年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   6.   . 調教時刻:時分各2桁
  --   7.   . 血統登録番号:生年(西暦)4桁＋品種1桁＋数字5桁
  --    .   . 
  --    .   . <4ハロン800M>:
  --   8.   . 4ハロンタイム合計(800M～0M):単位:999.9秒　測定不良時は　0000　をセット
  --   9.   . ラップタイム(800M～600M):単位:99.9秒　測定不良時は　000　をセット
  --    .   . 
  --    .   . <3ハロン600M>:
  --  10.   . 3ハロンタイム合計(600M～0M):単位:999.9秒　測定不良時は　0000　をセット
  --  11.   . ラップタイム(600M～400M):単位:99.9秒　測定不良時は　000　をセット
  --    .   . 
  --    .   . <2ハロン400M>:
  --  12.   . 2ハロンタイム合計(400M～0M):単位:999.9秒　測定不良時は　0000　をセット
  --  13.   . ラップタイム(400M～200M):単位:99.9秒　測定不良時は　000　をセット
  --    .   . 
  --    .   . <1ハロン200M>:
  --  14.   . ラップタイム(200M～0M):単位:99.9秒　測定不良時は　000　をセット
  --    .   . 
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , TresenKubun text not null -- トレセン区分
  , ChokyoDate text not null -- 調教年月日
  , ChokyoTime text not null -- 調教時刻
  , KettoNum text not null -- 血統登録番号
  , HaronTime4 text -- 4ハロンタイム合計(800M～0M)
  , LapTime4 text -- ラップタイム(800M～600M)
  , HaronTime3 text -- 3ハロンタイム合計(600M～0M)
  , LapTime3 text -- ラップタイム(600M～400M)
  , HaronTime2 text -- 2ハロンタイム合計(400M～0M)
  , LapTime2 text -- ラップタイム(400M～200M)
  , LapTime1 text -- ラップタイム(200M～0M)
  , primary key (TresenKubun,ChokyoDate,ChokyoTime,KettoNum))
```
