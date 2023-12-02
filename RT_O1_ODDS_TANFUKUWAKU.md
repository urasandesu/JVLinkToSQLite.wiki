※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_O1_ODDS_TANFUKUWAKU (
  -- オッズ1（単複枠）
  --   1.   . レコード種別ID:"O1"(オー･イチ) をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:中間　2:前日売最終　3:最終　4:確定　5:確定(月曜) 9:レース中止　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . レース番号:該当レース番号
  --  10.   . 発表月日時分:月日時分各2桁 中間オッズのみ設定 時系列オッズを使用する場合のみキーとして設定
  --  11.   . 登録頭数:出馬表発表時の登録頭数
  --  12.   . 出走頭数:登録頭数から出走取消と競走除外･発走除外を除いた頭数
  --  13.   . 発売フラグ　単勝:単勝発売の有無　（0:発売なし 1:発売前取消 3:発売後取消 7:発売あり） 
  --  14.   . 発売フラグ　複勝:複勝発売の有無　（0:発売なし 1:発売前取消 3:発売後取消 7:発売あり） 
  --  15.   . 発売フラグ　枠連:枠連発売の有無　（0:発売なし 1:発売前取消 3:発売後取消 7:発売あり） 
  --  16.   . 複勝着払キー:複勝の着払キー　（0:複勝発売なし 2:2着まで払い 3:3着まで払い）
  --  17.   . <単勝オッズ>:28頭立てまで考慮し繰返し28回　馬番昇順01～28
  --    .  a. 馬番:該当馬番
  --    .  b. オッズ:999.9倍で設定 "9999":999.9倍以上　"0000":無投票　"----":発売前取消　"****":発売後取消　"    ":登録なし(sp)
  --    .  c. 人気順:スペース:登録なし '--':発売前取消 '**':発売後取消  無投票の時は発売されている組合せの最大値を設定
  --  18.   . <複勝オッズ>:28頭立てまで考慮し繰返し28回　馬番昇順01～28
  --    .  a. 馬番:該当馬番
  --    .  b. 最低オッズ:999.9倍で設定　ただし2004年8月13日以前は99.9倍が設定できる最高値とする "0999":99.9倍以上　"0000":無投票　"----":発売前取消　"****":発売後取消　"    ":登録なし(sp)
  --    .  c. 最高オッズ:999.9倍で設定　ただし2004年8月13日以前は99.9倍が設定できる最高値とする "0999":99.9倍以上　"0000":無投票　"----":発売前取消　"****":発売後取消　"    ":登録なし(sp)
  --    .  d. 人気順:スペース:登録なし '--':発売前取消 '**':発売後取消  無投票の時は発売されている組合せの最大値を設定
  --  19.   . <枠連オッズ>:組番昇順　1-1～8-8
  --    .  a. 組番:該当枠番
  --    .  b. オッズ:9999.9倍で設定　ただし2004年8月13日以前は999.9倍が設定できる最高値とする "09999":999.9倍以上　"00000":無投票　"-----":発売前取消 "*****":発売後取消　"     ":登録なし(sp)
  --    .  c. 人気順:スペース:登録なし '--':発売前取消 '**':発売後取消  無投票の時は発売されている組合せの最大値を設定
  --  20.   . 単勝票数合計:単位百円 単勝票数の合計（返還分票数を含む）
  --  21.   . 複勝票数合計:単位百円 複勝票数の合計（返還分票数を含む）
  --  22.   . 枠連票数合計:単位百円 枠連票数の合計（返還分票数を含む）
  headRecordSpec text -- <レコードヘッダー> レコード種別ID
  , headDataKubun text -- <レコードヘッダー> データ区分
  , headMakeDate text -- <レコードヘッダー> データ作成年月日
  , idYear text not null -- <競走識別情報> 開催年
  , idMonthDay text not null -- <競走識別情報> 開催月日
  , idJyoCD text not null -- <競走識別情報> 競馬場コード
  , idKaiji text not null -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null -- <競走識別情報> レース番号
  , HappyoTime text not null -- 発表月日時分
  , TorokuTosu text -- 登録頭数
  , SyussoTosu text -- 出走頭数
  , TansyoFlag text -- 発売フラグ　単勝
  , FukusyoFlag text -- 発売フラグ　複勝
  , WakurenFlag text -- 発売フラグ　枠連
  , FukuChakuBaraiKey text -- 複勝着払キー
  , OddsTansyoInfo0Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo0Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo0Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo1Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo1Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo1Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo2Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo2Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo2Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo3Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo3Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo3Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo4Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo4Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo4Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo5Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo5Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo5Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo6Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo6Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo6Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo7Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo7Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo7Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo8Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo8Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo8Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo9Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo9Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo9Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo10Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo10Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo10Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo11Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo11Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo11Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo12Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo12Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo12Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo13Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo13Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo13Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo14Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo14Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo14Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo15Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo15Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo15Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo16Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo16Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo16Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo17Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo17Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo17Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo18Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo18Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo18Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo19Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo19Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo19Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo20Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo20Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo20Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo21Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo21Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo21Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo22Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo22Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo22Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo23Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo23Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo23Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo24Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo24Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo24Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo25Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo25Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo25Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo26Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo26Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo26Ninki text -- <単勝オッズ> 人気順
  , OddsTansyoInfo27Umaban text -- <単勝オッズ> 馬番
  , OddsTansyoInfo27Odds text -- <単勝オッズ> オッズ
  , OddsTansyoInfo27Ninki text -- <単勝オッズ> 人気順
  , OddsFukusyoInfo0Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo0OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo0OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo0Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo1Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo1OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo1OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo1Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo2Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo2OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo2OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo2Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo3Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo3OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo3OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo3Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo4Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo4OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo4OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo4Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo5Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo5OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo5OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo5Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo6Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo6OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo6OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo6Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo7Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo7OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo7OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo7Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo8Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo8OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo8OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo8Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo9Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo9OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo9OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo9Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo10Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo10OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo10OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo10Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo11Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo11OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo11OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo11Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo12Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo12OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo12OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo12Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo13Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo13OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo13OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo13Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo14Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo14OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo14OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo14Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo15Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo15OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo15OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo15Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo16Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo16OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo16OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo16Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo17Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo17OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo17OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo17Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo18Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo18OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo18OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo18Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo19Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo19OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo19OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo19Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo20Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo20OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo20OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo20Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo21Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo21OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo21OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo21Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo22Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo22OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo22OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo22Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo23Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo23OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo23OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo23Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo24Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo24OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo24OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo24Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo25Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo25OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo25OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo25Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo26Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo26OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo26OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo26Ninki text -- <複勝票数オッズ> 人気順
  , OddsFukusyoInfo27Umaban text -- <複勝票数オッズ> 馬番
  , OddsFukusyoInfo27OddsLow text -- <複勝票数オッズ> 最低オッズ
  , OddsFukusyoInfo27OddsHigh text -- <複勝票数オッズ> 最高オッズ
  , OddsFukusyoInfo27Ninki text -- <複勝票数オッズ> 人気順
  , OddsWakurenInfo0Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo0Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo0Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo1Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo1Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo1Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo2Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo2Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo2Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo3Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo3Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo3Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo4Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo4Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo4Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo5Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo5Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo5Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo6Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo6Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo6Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo7Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo7Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo7Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo8Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo8Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo8Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo9Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo9Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo9Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo10Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo10Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo10Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo11Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo11Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo11Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo12Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo12Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo12Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo13Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo13Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo13Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo14Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo14Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo14Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo15Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo15Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo15Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo16Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo16Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo16Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo17Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo17Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo17Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo18Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo18Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo18Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo19Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo19Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo19Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo20Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo20Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo20Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo21Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo21Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo21Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo22Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo22Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo22Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo23Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo23Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo23Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo24Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo24Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo24Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo25Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo25Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo25Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo26Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo26Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo26Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo27Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo27Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo27Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo28Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo28Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo28Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo29Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo29Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo29Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo30Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo30Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo30Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo31Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo31Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo31Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo32Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo32Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo32Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo33Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo33Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo33Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo34Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo34Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo34Ninki text -- <枠連票数オッズ> 人気順
  , OddsWakurenInfo35Kumi text -- <枠連票数オッズ> 組番
  , OddsWakurenInfo35Odds text -- <枠連票数オッズ> オッズ
  , OddsWakurenInfo35Ninki text -- <枠連票数オッズ> 人気順
  , TotalHyosuTansyo text -- 単勝票数合計
  , TotalHyosuFukusyo text -- 複勝票数合計
  , TotalHyosuWakuren text -- 枠連票数合計
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum,HappyoTime))
```
