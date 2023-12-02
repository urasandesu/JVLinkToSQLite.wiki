※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_H6_HYOSU_SANRENTAN (
  -- 票数6（3連単）
  --   1.   . レコード種別ID:"H6" をセットレコードフォーマットを特定する
  --   2.   . データ区分:2:前日売最終　4:確定　5:確定(月曜) 9:レース中止　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . レース番号:該当レース番号
  --  10.   . 登録頭数:出馬表発表時の登録頭数
  --  11.   . 出走頭数:登録頭数から出走取消と競走除外･発走除外を除いた頭数
  --  12.   . 発売フラグ　3連単:3連複発売の有無 （0:発売なし 1:発売前取消 3:発売後取消 7:発売あり） 
  --  13.   . 返還馬番情報(馬番01～18):（0:返還なし 1:返還あり）　発売後取消しとなり返還対象となった馬番のエリアに "1" を設定 （例）5番取消しの場合 000010000000000000
  --  14.   . <3連単票数>:組番昇順　01-02-03～18-17-16
  --    .  a. 組番:該当組番
  --    .  b. 票数:単位百円 ALL0:発売前取消し、発売票数なし　スペース:登録なし
  --    .  c. 人気順:スペース:登録なし '----':発売前取消 '****':発売後取消
  --  15.   . 3連単票数合計:単位百円 3連単票数の合計（返還分票数を含む）
  --  16.   . 3連単返還票数合計:単位百円 3連単返還分票数の合計（合計票数から引くことで有効票数が求まる）
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , TorokuTosu text -- 登録頭数
  , SyussoTosu text -- 出走頭数
  , HatubaiFlag text -- 発売フラグ　3連単
  , HenkanUma0 text -- 返還馬番情報(馬番N+1)
  , HenkanUma1 text -- 返還馬番情報(馬番N+1)
  , HenkanUma2 text -- 返還馬番情報(馬番N+1)
  , HenkanUma3 text -- 返還馬番情報(馬番N+1)
  , HenkanUma4 text -- 返還馬番情報(馬番N+1)
  , HenkanUma5 text -- 返還馬番情報(馬番N+1)
  , HenkanUma6 text -- 返還馬番情報(馬番N+1)
  , HenkanUma7 text -- 返還馬番情報(馬番N+1)
  , HenkanUma8 text -- 返還馬番情報(馬番N+1)
  , HenkanUma9 text -- 返還馬番情報(馬番N+1)
  , HenkanUma10 text -- 返還馬番情報(馬番N+1)
  , HenkanUma11 text -- 返還馬番情報(馬番N+1)
  , HenkanUma12 text -- 返還馬番情報(馬番N+1)
  , HenkanUma13 text -- 返還馬番情報(馬番N+1)
  , HenkanUma14 text -- 返還馬番情報(馬番N+1)
  , HenkanUma15 text -- 返還馬番情報(馬番N+1)
  , HenkanUma16 text -- 返還馬番情報(馬番N+1)
  , HenkanUma17 text -- 返還馬番情報(馬番N+1)
  , HyoTotal0 text -- 票数合計。N:0-1、0: 3連単、1: 3連単返還
  , HyoTotal1 text -- 票数合計。N:0-1、0: 3連単、1: 3連単返還
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum))
```
