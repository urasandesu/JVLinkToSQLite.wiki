# NL_CC_INFO テーブル
※コメント内の「コード表」は、[JRA-VAN Data Lab. SDK](https://jra-van.jp/dlb/sdv/sdk.html)に同梱されている「JV-Data 仕様書」の「コード表」を指していますので、そちらをご参照ください。
```sql
create table if not exists NL_CC_INFO( 
  -- コース変更
  --   1.   . レコード種別ID:"CC" をセットレコードフォーマットを特定する
  --   2.   . データ区分:1:初期値
  --   3.   . データ作成年月日:西暦4桁＋月日各2桁 yyyymmdd 形式
  --   4.   . 開催年:該当レース施行年 西暦4桁 yyyy形式
  --   5.   . 開催月日:該当レース施行月日 各2桁 mmdd形式
  --   6.   . 競馬場コード:該当レース施行競馬場 <コード表 2001.競馬場コード>参照
  --   7.   . 開催回[第N回]:該当レース施行回 その競馬場でその年の何回目の開催かを示す
  --   8.   . 開催日目[N日目]:該当レース施行日目 そのレース施行回で何日目の開催かを示す
  --   9.   . レース番号:該当レース番号
  --  10.   . 発表月日時分:月日時分各2桁
  --    .   .
  --    .   . <変更後情報>:
  --  11.   . 変更後 距離:単位：メートル
  --  12.   . 変更後 トラックコード:<コード表 2009.トラックコード>参照
  --    .   .
  --    .   . <変更前情報>:
  --  13.   . 変更前 距離:単位：メートル
  --  14.   . 変更前 トラックコード:<コード表 2009.トラックコード>参照
  --    .   .
  --  15.   . 事由区分:1:強風　2:台風　3:雪　4:その他
  headRecordSpec text                             -- <レコードヘッダー> レコード種別ID
  , headDataKubun text                            -- <レコードヘッダー> データ区分
  , headMakeDate text                             -- <レコードヘッダー> データ作成年月日
  , idYear text not null                          -- <競走識別情報> 開催年
  , idMonthDay text not null                      -- <競走識別情報> 開催月日
  , idJyoCD text not null                         -- <競走識別情報> 競馬場コード
  , idKaiji text not null                         -- <競走識別情報> 開催回[第N回]
  , idNichiji text not null                       -- <競走識別情報> 開催日目[N日目]
  , idRaceNum text not null                       -- <競走識別情報> レース番号
  , HappyoTime text                               -- 発表月日時分
  , CCInfoAfterKyori text                         -- <変更後情報> 距離
  , CCInfoAfterTruckCd text                       -- <変更後情報> トラックコード
  , CCInfoBeforeKyori text                        -- <変更前情報> 距離
  , CCInfoBeforeTruckCd text                      -- <変更前情報> トラックコード
  , JiyuCd text                                   -- 事由区分
  , primary key ( 
    idYear
    , idMonthDay
    , idJyoCD
    , idKaiji
    , idNichiji
    , idRaceNum
  )
)

```