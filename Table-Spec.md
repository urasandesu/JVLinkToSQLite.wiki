JVLinkToSQLite が扱う SQLite のテーブルには、以下の 2 種類があります：
* JV-Data テーブル
* 管理用テーブル

各テーブルについて、以下で説明します。





## JV-Data テーブル
JV-Data テーブルは、JV-Data を変換した情報を保持するテーブル群です。これらのテーブルは、`＜配信タイミングを表す識別子＞_＜レコード種別 ID＞_＜サフィックス＞` のように、JV-Data が持つ情報から 3 つの構成要素を抽出し、`_`（アンダーバー）で連結した命名規則で作られます。各構成要素の説明は以下になります：
* 配信タイミングを表す識別子  
蓄積系データおよびセットアップデータには `NL`、速報系データには `RT` が設定されます。
* レコード種別 ID  
レコード種別 ID がそのまま設定されます。各レコード種別 ID が何を指すのかは、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」のシート「データ種別一覧」などをご参照ください。
* サフィックス  
テーブル名を一意にするための追加文字列です。基本的には、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data構造体\C#版\JVData_Struct.cs」のネストした型名に相当するものが設定されます。ただし、レコード種別によっては、カラムが多くなりすぎて 1 つのテーブルに変換できなかったため、繰り返し項目となっているプロパティ名をサフィックスにした子テーブル<sup>※1</sup>も同時に生成されるようになっています。

各テーブルの内容については、以下をご参照ください：
* [NL_TK_TOKUUMA テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_TK_TOKUUMA)
* [NL_TK_TokuUmaInfo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_TK_TokuUmaInfo)
* [NL_RA_RACE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_RA_RACE)
* [NL_SE_RACE_UMA テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_SE_RACE_UMA)
* [NL_HR_PAY テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_HR_PAY)
* [NL_H1_HYOSU_ZENKAKE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H1_HYOSU_ZENKAKE)
* [NL_H1_HyoTansyo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H1_HyoTansyo)
* [NL_H1_HyoFukusyo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H1_HyoFukusyo)
* [NL_H1_HyoWakuren テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H1_HyoWakuren)
* [NL_H1_HyoUmaren テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H1_HyoUmaren)
* [NL_H1_HyoWide テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H1_HyoWide)
* [NL_H1_HyoUmatan テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H1_HyoUmatan)
* [NL_H1_HyoSanrenpuku テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H1_HyoSanrenpuku)
* [NL_H6_HYOSU_SANRENTAN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H6_HYOSU_SANRENTAN)
* [NL_H6_HyoSanrentan テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_H6_HyoSanrentan)
* [NL_O1_ODDS_TANFUKUWAKU テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_O1_ODDS_TANFUKUWAKU)
* [NL_O2_ODDS_UMAREN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_O2_ODDS_UMAREN)
* [NL_O3_ODDS_WIDE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_O3_ODDS_WIDE)
* [NL_O4_ODDS_UMATAN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_O4_ODDS_UMATAN)
* [NL_O5_ODDS_SANREN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_O5_ODDS_SANREN)
* [NL_O5_OddsSanrenInfo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_O5_OddsSanrenInfo)
* [NL_O6_ODDS_SANRENTAN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_O6_ODDS_SANRENTAN)
* [NL_O6_OddsSanrentanInfo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_O6_OddsSanrentanInfo)
* [NL_WF_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_WF_INFO)
* [NL_JG_JOGAIBA テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_JG_JOGAIBA)
* [NL_UM_UMA テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_UM_UMA)
* [NL_KS_KISYU テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_KS_KISYU)
* [NL_CH_CHOKYOSI テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_CH_CHOKYOSI)
* [NL_BR_BREEDER テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_BR_BREEDER)
* [NL_BN_BANUSI テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_BN_BANUSI)
* [NL_RC_RECORD テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_RC_RECORD)
* [NL_HN_HANSYOKU テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_HN_HANSYOKU)
* [NL_SK_SANKU テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_SK_SANKU)
* [NL_BT_KEITO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_BT_KEITO)
* [NL_DM_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_DM_INFO)
* [NL_TM_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_TM_INFO)
* [NL_CK_CHAKU テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_CK_CHAKU)
* [NL_CK_KisyuChaku テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_CK_KisyuChaku)
* [NL_CK_ChokyoChaku テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_CK_ChokyoChaku)
* [NL_CK_BanusiChaku テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_CK_BanusiChaku)
* [NL_CK_BreederChaku テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_CK_BreederChaku)
* [NL_HC_HANRO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_HC_HANRO)
* [NL_YS_SCHEDULE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_YS_SCHEDULE)
* [NL_HS_SALE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_HS_SALE)
* [NL_HY_BAMEIORIGIN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_HY_BAMEIORIGIN)
* [NL_CS_COURSE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_CS_COURSE)
* [NL_WC_WOOD テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_WC_WOOD)
* [RT_RA_RACE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_RA_RACE)
* [RT_SE_RACE_UMA テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_SE_RACE_UMA)
* [RT_HR_PAY テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_HR_PAY)
* [RT_O1_ODDS_TANFUKUWAKU テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_O1_ODDS_TANFUKUWAKU)
* [RT_O2_ODDS_UMAREN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_O2_ODDS_UMAREN)
* [RT_O3_ODDS_WIDE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_O3_ODDS_WIDE)
* [RT_O4_ODDS_UMATAN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_O4_ODDS_UMATAN)
* [RT_O5_ODDS_SANREN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_O5_ODDS_SANREN)
* [RT_O5_OddsSanrenInfo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_O5_OddsSanrenInfo)
* [RT_O6_ODDS_SANRENTAN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_O6_ODDS_SANRENTAN)
* [RT_O6_OddsSanrentanInfo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_O6_OddsSanrentanInfo)
* [RT_H1_HYOSU_ZENKAKE テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H1_HYOSU_ZENKAKE)
* [RT_H1_HyoTansyo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H1_HyoTansyo)
* [RT_H1_HyoFukusyo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H1_HyoFukusyo)
* [RT_H1_HyoWakuren テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H1_HyoWakuren)
* [RT_H1_HyoUmaren テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H1_HyoUmaren)
* [RT_H1_HyoWide テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H1_HyoWide)
* [RT_H1_HyoUmatan テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H1_HyoUmatan)
* [RT_H1_HyoSanrenpuku テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H1_HyoSanrenpuku)
* [RT_H6_HYOSU_SANRENTAN テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H6_HYOSU_SANRENTAN)
* [RT_H6_HyoSanrentan テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_H6_HyoSanrentan)
* [RT_WH_BATAIJYU テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_WH_BATAIJYU)
* [RT_WE_WEATHER テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_WE_WEATHER)
* [RT_AV_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_AV_INFO)
* [RT_JC_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_JC_INFO)
* [RT_TC_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_TC_INFO)
* [RT_CC_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_CC_INFO)
* [RT_DM_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_DM_INFO)
* [RT_TM_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_TM_INFO)
* [RT_WF_INFO テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/RT_WF_INFO)





## 管理用テーブル
JV-Data の再変換必要性など、管理する情報を保持するテーブル群です。これらのテーブルは、`SY_＜管理する情報を表す識別子＞` のような命名規則で作られます。

各テーブルの内容については、以下をご参照ください：
* [SY_PROC_FILES テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/SY_PROC_FILES)

=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=*=

※1）テーブルの内容のページで「＜親テーブル名＞テーブルの＜親テーブルの説明欄の項目名＞の説明を参照」のような説明がされているもの。例えば、[NL_TK_TokuUmaInfo テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_TK_TokuUmaInfo)の説明を見ると、「xx_TK_TOKUUMA テーブルの&lt;登録馬毎情報&gt;の説明を参照」の記載があるが、ここで [NL_TK_TOKUUMA テーブル](https://github.com/urasandesu/JVLinkToSQLite/wiki/NL_TK_TOKUUMA) の説明を「登録馬毎情報」で探すと、以下のような繰り返し項目だったものであることがわかる：
```sql
  --  37.   . <登録馬毎情報>:
  --    .  a. 連番:連番1～300
  --    .  b. 血統登録番号:生年(西暦)4桁＋品種1桁<コード表2201.品種コード>参照＋数字5桁 
  --    .  c. 馬名:全角18文字
  --    .  d. 馬記号コード:<コード表 2204.馬記号コード>参照
  --    .  e. 性別コード:<コード表 2202.性別コード>参照 初招待となる競走馬については初期値の場合有り
  --    .  f. 調教師東西所属コード:<コード表 2301.東西所属コード>参照  初招待となる競走馬については初期値の場合有り
  --    .  g. 調教師コード:調教師マスタへリンク　 初招待となる競走馬については初期値の場合有り
  --    .  h. 調教師名略称:全角4文字  初招待となる競走馬については初期値の場合有り
  --    .  i. 負担重量:単位:0.1kg　ハンデキャップレースについては月曜以降に設定
  --    .  j. 交流区分:中央交流登録馬の場合に設定　0:初期値　1:地方馬　2:外国馬
  --    .   . 
  --    .   . 連番002情報:以下、該当連番がない場合は全項目(37a～37j)に半角ｽﾍﾟｰｽを設定
  --    .   . 連番003情報:
  --    .   . ・:
  --    .   . 連番300情報:
```

