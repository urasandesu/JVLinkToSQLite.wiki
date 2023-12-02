※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_BN_BANUSI (
  -- 馬主マスタ
  --   1.   . レコード種別ID:"BN" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:新規登録 2:更新 0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 馬主コード:
  --   5.   . 馬主名(法人格有):全角32文字 ～ 半角64文字 （全角と半角が混在） 外国馬主の場合は、8.馬主名欧字の頭64バイトを設定。
  --   6.   . 馬主名(法人格無):全角32文字 ～ 半角64文字 （全角と半角が混在） 株式会社、有限会社などの法人格を示す文字列が頭もしくは末尾にある場合にそれを削除したものを設定。また、外国馬主の場合は、8.馬主名欧字の頭64バイトを設定。
  --   7.   . 馬主名半角ｶﾅ:半角50文字 日本語半角ｶﾅを設定(半角ｶﾅ以外の文字は設定しない)　外国馬主については設定しない。
  --   8.   . 馬主名欧字:全角50文字 ～ 半角100文字 (全角と半角が混在) アルファベット等以外の特殊文字については、全角で設定。
  --   9.   . 服色標示:全角30文字　馬主毎に指定される騎手の勝負服の色・模様を示す (レーシングプログラムに記載されているもの） (例)"水色，赤山形一本輪，水色袖　　　"
  --    .   . 
  --  10.   . <本年･累計成績情報>:本年・累計の順に設定
  --    .  a. 設定年:成績情報に設定されている年度(西暦)
  --    .  b. 本賞金合計:単位：百円　（中央の本賞金の合計）
  --    .  c. 付加賞金合計:単位：百円　（中央の付加賞金の合計）
  --    .  d. 着回数:1着～5着及び着外(6着以下)の回数（中央のみ)
  --    .   . 
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , BanusiCode text not null -- 馬主コード
  , BanusiName_Co text -- 馬主名(法人格有)
  , BanusiName text -- 馬主名(法人格無)
  , BanusiNameKana text -- 馬主名半角ｶﾅ
  , BanusiNameEng text -- 馬主名欧字
  , Fukusyoku text -- 服色標示
  , HonRuikei0SetYear text -- <本年・累計成績情報> 設定年
  , HonRuikei0HonSyokinTotal text -- <本年・累計成績情報> 本賞金合計
  , HonRuikei0FukaSyokin text -- <本年・累計成績情報> 付加賞金合計
  , HonRuikei0ChakuKaisu0 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei0ChakuKaisu1 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei0ChakuKaisu2 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei0ChakuKaisu3 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei0ChakuKaisu4 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei0ChakuKaisu5 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei1SetYear text -- <本年・累計成績情報> 設定年
  , HonRuikei1HonSyokinTotal text -- <本年・累計成績情報> 本賞金合計
  , HonRuikei1FukaSyokin text -- <本年・累計成績情報> 付加賞金合計
  , HonRuikei1ChakuKaisu0 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei1ChakuKaisu1 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei1ChakuKaisu2 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei1ChakuKaisu3 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei1ChakuKaisu4 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , HonRuikei1ChakuKaisu5 text -- <本年・累計成績情報> M+1着の回数(6以上は着外を積算)
  , primary key (BanusiCode))
```
