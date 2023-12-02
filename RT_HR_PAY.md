※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
CREATE TABLE RT_HR_PAY (
  -- 払戻
  --   1.   . レコード種別ID:"HR" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:速報成績(払戻金確定)　2:成績(月曜) 9:レース中止　0:該当レコード削除(提供ミスなどの理由による)
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . レース番号:該当レース番号
  --  10.   . 登録頭数:出馬表発表時の登録頭数
  --  11.   . 出走頭数:登録頭数から出走取消と競走除外･発走除外を除いた頭数
  --  12.   . 不成立フラグ　単勝:単勝不成立の有無　（0:不成立なし 1:不成立あり） 
  --  13.   . 不成立フラグ　複勝:複勝不成立の有無　（0:不成立なし 1:不成立あり） 
  --  14.   . 不成立フラグ　枠連:枠連不成立の有無　（0:不成立なし 1:不成立あり） 
  --  15.   . 不成立フラグ　馬連:馬連不成立の有無　（0:不成立なし 1:不成立あり） 
  --  16.   . 不成立フラグ　ワイド:ワイド不成立の有無（0:不成立なし 1:不成立あり） 
  --  17.   . 予備:
  --  18.   . 不成立フラグ　馬単:馬単不成立の有無　（0:不成立なし 1:不成立あり） 
  --  19.   . 不成立フラグ　3連複:3連複不成立の有無 （0:不成立なし 1:不成立あり） 
  --  20.   . 不成立フラグ　3連単:3連単不成立の有無 （0:不成立なし 1:不成立あり） 
  --  21.   . 特払フラグ　単勝:単勝特払の有無　（0:特払なし 1:特払あり） 
  --  22.   . 特払フラグ　複勝:複勝特払の有無　（0:特払なし 1:特払あり） 
  --  23.   . 特払フラグ　枠連:枠連特払の有無　（0:特払なし 1:特払あり） 
  --  24.   . 特払フラグ　馬連:馬連特払の有無　（0:特払なし 1:特払あり） 
  --  25.   . 特払フラグ　ワイド:ワイド特払の有無（0:特払なし 1:特払あり） 
  --  26.   . 予備:
  --  27.   . 特払フラグ　馬単:馬単特払の有無　（0:特払なし 1:特払あり） 
  --  28.   . 特払フラグ　3連複:3連複特払の有無 （0:特払なし 1:特払あり） 
  --  29.   . 特払フラグ　3連単:3連単特払の有無 （0:特払なし 1:特払あり） 
  --  30.   . 返還フラグ　単勝:単勝返還の有無　（0:返還なし 1:返還あり） 
  --  31.   . 返還フラグ　複勝:複勝返還の有無　（0:返還なし 1:返還あり） 
  --  32.   . 返還フラグ　枠連:枠連返還の有無　（0:返還なし 1:返還あり） 
  --  33.   . 返還フラグ　馬連:馬連返還の有無　（0:返還なし 1:返還あり） 
  --  34.   . 返還フラグ　ワイド:ワイド返還の有無（0:返還なし 1:返還あり） 
  --  35.   . 予備:
  --  36.   . 返還フラグ　馬単:馬単返還の有無　（0:返還なし 1:返還あり） 
  --  37.   . 返還フラグ　3連複:3連複返還の有無 （0:返還なし 1:返還あり） 
  --  38.   . 返還フラグ　3連単:3連単返還の有無 （0:返還なし 1:返還あり） 
  --  39.   . 返還馬番情報(馬番01～28):（0:返還なし 1:返還あり）　発売後取消しとなり返還対象となった馬番のエリアに "1" を設定 （例）5番取消しの場合 0000100000000000000000000000
  --  40.   . 返還枠番情報(枠番1～8):（0:返還なし 1:返還あり）　発売後取消しとなり返還対象となった枠番のエリアに "1" を設定 （例）10頭だての5番取消しの場合、5枠は5番のみのため5枠はなくなる 00001000
  --  41.   . 返還同枠情報(枠番1～8):（0:返還なし 1:返還あり）　発売後取消しとなり返還対象となった枠番のエリアに "1" を設定 （例）10頭だての8番取消しの場合、7枠は7番、8番の登録があるため7枠は取消しにならない 　　　ただし7-7は取消しになるので同枠のみ取り消しとなる 00000010
  --  42.   . <単勝払戻>:3同着まで考慮し繰返し3回
  --    .  a. 馬番:単勝的中馬番　（00:発売なし、特払、不成立）
  --    .  b. 払戻金:単勝払戻金　（特払、不成立の金額が入る）
  --    .  c. 人気順:単勝人気順
  --  43.   . <複勝払戻>:3同着まで考慮し繰返し5回
  --    .  a. 馬番:複勝的中馬番　（00:発売なし、特払、不成立）
  --    .  b. 払戻金:複勝払戻金　（特払、不成立の金額が入る）
  --    .  c. 人気順:複勝人気順
  --  44.   . <枠連払戻>:3同着まで考慮し繰返し3回
  --    .  a. 組番:枠連的中馬番　（00:発売なし、特払、不成立）
  --    .  b. 払戻金:枠連払戻金　（特払、不成立の金額が入る）
  --    .  c. 人気順:枠連人気順
  --  45.   . <馬連払戻>:3同着まで考慮し繰返し3回
  --    .  a. 組番:馬連的中馬番組合　（0000:発売なし、特払、不成立）
  --    .  b. 払戻金:馬連払戻金　（特払、不成立の金額が入る）
  --    .  c. 人気順:馬連人気順
  --  46.   . <ワイド払戻>:3同着まで考慮し繰返し7回
  --    .  a. 組番:ワイド的中馬番組合　（0000:発売なし、特払、不成立）
  --    .  b. 払戻金:ワイド払戻金　（特払、不成立の金額が入る）
  --    .  c. 人気順:ワイド人気順
  --  47.   . <予備>:
  --    .  a. 予備:
  --    .  b. 予備:
  --    .  c. 予備:
  --  48.   . <馬単払戻>:3同着まで考慮し繰返し6回
  --    .  a. 組番:馬単的中馬番組合　（0000:発売なし、特払、不成立）
  --    .  b. 払戻金:馬単払戻金　（特払、不成立の金額が入る）
  --    .  c. 人気順:馬単人気順
  --  49.   . <3連複払戻>:3同着まで考慮し繰返し3回
  --    .  a. 組番:3連複的中馬番組合　（000000:発売なし、特払、不成立）
  --    .  b. 払戻金:3連複払戻金　（特払、不成立の金額が入る）
  --    .  c. 人気順:3連複人気順
  --  50.   . <3連単払戻>:3同着まで考慮し繰返し6回
  --    .  a. 組番:3連単的中馬番組合　（000000:発売なし、特払、不成立）
  --    .  b. 払戻金:3連単払戻金　（特払、不成立の金額が入る）
  --    .  c. 人気順:3連単人気順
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
  , FuseirituFlag0 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , FuseirituFlag1 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , FuseirituFlag2 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , FuseirituFlag3 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , FuseirituFlag4 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , FuseirituFlag5 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , FuseirituFlag6 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , FuseirituFlag7 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , FuseirituFlag8 text -- 不成立フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag0 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag1 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag2 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag3 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag4 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag5 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag6 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag7 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , TokubaraiFlag8 text -- 特払フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag0 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag1 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag2 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag3 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag4 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag5 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag6 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag7 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
  , HenkanFlag8 text -- 返還フラグ。N:0-8、0: 単勝、1: 複勝、2: 枠連、3: 馬連、4: ワイド、5: 予備、6: 馬単、7: 3連複、8: 3連単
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
  , HenkanUma18 text -- 返還馬番情報(馬番N+1)
  , HenkanUma19 text -- 返還馬番情報(馬番N+1)
  , HenkanUma20 text -- 返還馬番情報(馬番N+1)
  , HenkanUma21 text -- 返還馬番情報(馬番N+1)
  , HenkanUma22 text -- 返還馬番情報(馬番N+1)
  , HenkanUma23 text -- 返還馬番情報(馬番N+1)
  , HenkanUma24 text -- 返還馬番情報(馬番N+1)
  , HenkanUma25 text -- 返還馬番情報(馬番N+1)
  , HenkanUma26 text -- 返還馬番情報(馬番N+1)
  , HenkanUma27 text -- 返還馬番情報(馬番N+1)
  , HenkanWaku0 text -- 返還枠番情報(枠番N+1)
  , HenkanWaku1 text -- 返還枠番情報(枠番N+1)
  , HenkanWaku2 text -- 返還枠番情報(枠番N+1)
  , HenkanWaku3 text -- 返還枠番情報(枠番N+1)
  , HenkanWaku4 text -- 返還枠番情報(枠番N+1)
  , HenkanWaku5 text -- 返還枠番情報(枠番N+1)
  , HenkanWaku6 text -- 返還枠番情報(枠番N+1)
  , HenkanWaku7 text -- 返還枠番情報(枠番N+1)
  , HenkanDoWaku0 text -- 返還同枠情報(枠番N+1)
  , HenkanDoWaku1 text -- 返還同枠情報(枠番N+1)
  , HenkanDoWaku2 text -- 返還同枠情報(枠番N+1)
  , HenkanDoWaku3 text -- 返還同枠情報(枠番N+1)
  , HenkanDoWaku4 text -- 返還同枠情報(枠番N+1)
  , HenkanDoWaku5 text -- 返還同枠情報(枠番N+1)
  , HenkanDoWaku6 text -- 返還同枠情報(枠番N+1)
  , HenkanDoWaku7 text -- 返還同枠情報(枠番N+1)
  , PayTansyo0Umaban text -- <単勝払戻> 馬番もしくは組番（枠連の場合）
  , PayTansyo0Pay text -- <単勝払戻> 払戻金
  , PayTansyo0Ninki text -- <単勝払戻> 人気順
  , PayTansyo1Umaban text -- <単勝払戻> 馬番もしくは組番（枠連の場合）
  , PayTansyo1Pay text -- <単勝払戻> 払戻金
  , PayTansyo1Ninki text -- <単勝払戻> 人気順
  , PayTansyo2Umaban text -- <単勝払戻> 馬番もしくは組番（枠連の場合）
  , PayTansyo2Pay text -- <単勝払戻> 払戻金
  , PayTansyo2Ninki text -- <単勝払戻> 人気順
  , PayFukusyo0Umaban text -- <複勝払戻> 馬番もしくは組番（枠連の場合）
  , PayFukusyo0Pay text -- <複勝払戻> 払戻金
  , PayFukusyo0Ninki text -- <複勝払戻> 人気順
  , PayFukusyo1Umaban text -- <複勝払戻> 馬番もしくは組番（枠連の場合）
  , PayFukusyo1Pay text -- <複勝払戻> 払戻金
  , PayFukusyo1Ninki text -- <複勝払戻> 人気順
  , PayFukusyo2Umaban text -- <複勝払戻> 馬番もしくは組番（枠連の場合）
  , PayFukusyo2Pay text -- <複勝払戻> 払戻金
  , PayFukusyo2Ninki text -- <複勝払戻> 人気順
  , PayFukusyo3Umaban text -- <複勝払戻> 馬番もしくは組番（枠連の場合）
  , PayFukusyo3Pay text -- <複勝払戻> 払戻金
  , PayFukusyo3Ninki text -- <複勝払戻> 人気順
  , PayFukusyo4Umaban text -- <複勝払戻> 馬番もしくは組番（枠連の場合）
  , PayFukusyo4Pay text -- <複勝払戻> 払戻金
  , PayFukusyo4Ninki text -- <複勝払戻> 人気順
  , PayWakuren0Umaban text -- <枠連払戻> 馬番もしくは組番（枠連の場合）
  , PayWakuren0Pay text -- <枠連払戻> 払戻金
  , PayWakuren0Ninki text -- <枠連払戻> 人気順
  , PayWakuren1Umaban text -- <枠連払戻> 馬番もしくは組番（枠連の場合）
  , PayWakuren1Pay text -- <枠連払戻> 払戻金
  , PayWakuren1Ninki text -- <枠連払戻> 人気順
  , PayWakuren2Umaban text -- <枠連払戻> 馬番もしくは組番（枠連の場合）
  , PayWakuren2Pay text -- <枠連払戻> 払戻金
  , PayWakuren2Ninki text -- <枠連払戻> 人気順
  , PayUmaren0Kumi text -- <馬連払戻> 組番
  , PayUmaren0Pay text -- <馬連払戻> 払戻金
  , PayUmaren0Ninki text -- <馬連払戻> 人気順
  , PayUmaren1Kumi text -- <馬連払戻> 組番
  , PayUmaren1Pay text -- <馬連払戻> 払戻金
  , PayUmaren1Ninki text -- <馬連払戻> 人気順
  , PayUmaren2Kumi text -- <馬連払戻> 組番
  , PayUmaren2Pay text -- <馬連払戻> 払戻金
  , PayUmaren2Ninki text -- <馬連払戻> 人気順
  , PayWide0Kumi text -- <ワイド払戻> 組番
  , PayWide0Pay text -- <ワイド払戻> 払戻金
  , PayWide0Ninki text -- <ワイド払戻> 人気順
  , PayWide1Kumi text -- <ワイド払戻> 組番
  , PayWide1Pay text -- <ワイド払戻> 払戻金
  , PayWide1Ninki text -- <ワイド払戻> 人気順
  , PayWide2Kumi text -- <ワイド払戻> 組番
  , PayWide2Pay text -- <ワイド払戻> 払戻金
  , PayWide2Ninki text -- <ワイド払戻> 人気順
  , PayWide3Kumi text -- <ワイド払戻> 組番
  , PayWide3Pay text -- <ワイド払戻> 払戻金
  , PayWide3Ninki text -- <ワイド払戻> 人気順
  , PayWide4Kumi text -- <ワイド払戻> 組番
  , PayWide4Pay text -- <ワイド払戻> 払戻金
  , PayWide4Ninki text -- <ワイド払戻> 人気順
  , PayWide5Kumi text -- <ワイド払戻> 組番
  , PayWide5Pay text -- <ワイド払戻> 払戻金
  , PayWide5Ninki text -- <ワイド払戻> 人気順
  , PayWide6Kumi text -- <ワイド払戻> 組番
  , PayWide6Pay text -- <ワイド払戻> 払戻金
  , PayWide6Ninki text -- <ワイド払戻> 人気順
  , PayReserved10Kumi text -- <予備> 組番
  , PayReserved10Pay text -- <予備> 払戻金
  , PayReserved10Ninki text -- <予備> 人気順
  , PayReserved11Kumi text -- <予備> 組番
  , PayReserved11Pay text -- <予備> 払戻金
  , PayReserved11Ninki text -- <予備> 人気順
  , PayReserved12Kumi text -- <予備> 組番
  , PayReserved12Pay text -- <予備> 払戻金
  , PayReserved12Ninki text -- <予備> 人気順
  , PayUmatan0Kumi text -- <馬単払戻> 組番
  , PayUmatan0Pay text -- <馬単払戻> 払戻金
  , PayUmatan0Ninki text -- <馬単払戻> 人気順
  , PayUmatan1Kumi text -- <馬単払戻> 組番
  , PayUmatan1Pay text -- <馬単払戻> 払戻金
  , PayUmatan1Ninki text -- <馬単払戻> 人気順
  , PayUmatan2Kumi text -- <馬単払戻> 組番
  , PayUmatan2Pay text -- <馬単払戻> 払戻金
  , PayUmatan2Ninki text -- <馬単払戻> 人気順
  , PayUmatan3Kumi text -- <馬単払戻> 組番
  , PayUmatan3Pay text -- <馬単払戻> 払戻金
  , PayUmatan3Ninki text -- <馬単払戻> 人気順
  , PayUmatan4Kumi text -- <馬単払戻> 組番
  , PayUmatan4Pay text -- <馬単払戻> 払戻金
  , PayUmatan4Ninki text -- <馬単払戻> 人気順
  , PayUmatan5Kumi text -- <馬単払戻> 組番
  , PayUmatan5Pay text -- <馬単払戻> 払戻金
  , PayUmatan5Ninki text -- <馬単払戻> 人気順
  , PaySanrenpuku0Kumi text -- <3連複払戻> 組番
  , PaySanrenpuku0Pay text -- <3連複払戻> 払戻金
  , PaySanrenpuku0Ninki text -- <3連複払戻> 人気順
  , PaySanrenpuku1Kumi text -- <3連複払戻> 組番
  , PaySanrenpuku1Pay text -- <3連複払戻> 払戻金
  , PaySanrenpuku1Ninki text -- <3連複払戻> 人気順
  , PaySanrenpuku2Kumi text -- <3連複払戻> 組番
  , PaySanrenpuku2Pay text -- <3連複払戻> 払戻金
  , PaySanrenpuku2Ninki text -- <3連複払戻> 人気順
  , PaySanrentan0Kumi text -- <3連単払戻> 組番
  , PaySanrentan0Pay text -- <3連単払戻> 払戻金
  , PaySanrentan0Ninki text -- <3連単払戻> 人気順
  , PaySanrentan1Kumi text -- <3連単払戻> 組番
  , PaySanrentan1Pay text -- <3連単払戻> 払戻金
  , PaySanrentan1Ninki text -- <3連単払戻> 人気順
  , PaySanrentan2Kumi text -- <3連単払戻> 組番
  , PaySanrentan2Pay text -- <3連単払戻> 払戻金
  , PaySanrentan2Ninki text -- <3連単払戻> 人気順
  , PaySanrentan3Kumi text -- <3連単払戻> 組番
  , PaySanrentan3Pay text -- <3連単払戻> 払戻金
  , PaySanrentan3Ninki text -- <3連単払戻> 人気順
  , PaySanrentan4Kumi text -- <3連単払戻> 組番
  , PaySanrentan4Pay text -- <3連単払戻> 払戻金
  , PaySanrentan4Ninki text -- <3連単払戻> 人気順
  , PaySanrentan5Kumi text -- <3連単払戻> 組番
  , PaySanrentan5Pay text -- <3連単払戻> 払戻金
  , PaySanrentan5Ninki text -- <3連単払戻> 人気順
  , primary key (idYear,idMonthDay,idJyoCD,idKaiji,idNichiji,idRaceNum))
```
