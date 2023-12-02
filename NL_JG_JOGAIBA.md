※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE NL_JG_JOGAIBA (
  -- 競走馬除外情報
  --   1.   . レコード種別ID:"JG"をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . レース番号:該当レース番号
  --  10.   . 血統登録番号:生年(西暦)4桁＋品種1桁<コード表2201.品種コード>参照＋数字5桁
  --  11.   . 馬名:全角18字
  --  12.   . 出馬投票受付順番:同一業務日付で、同一馬を受付（出馬投票の追加、再投票）した順番
  --  13.   . 出走区分:1:投票馬 2:締切での除外馬 4:再投票馬 5:再投票除外馬  6:馬番を付さない出走取消馬 9:取消馬
  --  14.   . 除外状態区分:1:非抽選馬  2:非当選馬
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , KettoNum text not null -- 血統登録番号
  , Bamei text -- 馬名
  , ShutsubaTohyoJun text not null -- 出馬投票受付順番
  , ShussoKubun text -- 出走区分
  , JogaiJotaiKubun text -- 除外状態区分
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,KettoNum,ShutsubaTohyoJun))
```
