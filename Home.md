![JVLinkToSQLite](Images/Home/JVLinkToSQLitePreviewImage.png)

JVLinkToSQLite は、JRA-VAN データラボが提供する競馬データ（JV-Data）を SQLite データベースに変換するツールです。

昨今の機械学習技術の流行により、データ サイエンスを本業とする人間でなくても、簡単にデータ分析ができる環境が整ってきました。ただ現状、業界固有のデータとなると、その業界で昔から使われてきた仕組みや独自性が強いフォーマットで運用されていることが少なくなく、スタンダードな環境でそのまま分析ができないことが問題になりがちでした。

JV-Data も、そのような独自性が強いデータの 1 つですが、JVLinkToSQLite を使用することで、データ分析においてより一般的なフォーマットである SQLite データベースに変換することが可能になります。さらに、JVLinkToSQLite はオープンソースです。新しく競馬ソフトを開発する際、JV-Data を本ツールによって変換させれば、開発者は本当にやりたい予想理論の実装や支援機能の開発に注力できるようになるでしょう。

なお、より汎用的なデータ形式に変換可能なソフト<sup>※1</sup>は、既にいくつか作られています。以下は、そのような機能を持ったソフトと JVLinkToSQLite との比較になります：

|名称                                           |サポートする<br />汎用データ形式   |2023/12/17 現在の<br />サポート JV-Data|利用料金|OSS|備考                |
|---------------------------------------------|----------|--------------------------------|----|:-:|------------------|
|[JVLinkToSQLite](https://github.com/urasandesu/JVLinkToSQLite)|SQLite    |V4.9.0                           |フリーウェア| ○ |　                |
|[EveryDB2](https://everydb.iwinz.net/)       |SQLserver, Access, <br />Oracle, PostgreSQL, <br />SQLite, MySQL, <br />EXCEL, MariaDB|V4.8.0.2                         |フリーウェア| × |2023/1/12以降<br />更新無し|
|[JV2Mongo](https://bitbucket.org/Satachito/jv2mongo/wiki/Home)|MongoDB   |V4.9.0                           |フリーウェア| × |　                |
|[KeiBa DataBase Server](http://www.team-nave.com/)|Firebird  |V4.9.0                           |シェアウェア<br />2,200 円（税込）| × |2024/12/31<br />サポート終了予定|
|[PC-KEIBA Database](https://pc-keiba.com/)   |PostgreSQL|V4.9.0                           |フリーウェア| × |　                |
|[TARGET frontierJV](https://jra-van.jp/target/)|CSV       |V4.9.0                           |フリーウェア| × |　                |
|[this_move](https://www.throwthedice.online/)|CSV, Excel|V4.9.0                           |フリーウェア| × |　                |

---

※1）2023/08/07～2023/12/17 の期間で、JRA-VAN データラボが紹介していたソフトの内、[掲載希望コーナーが「データベース」](https://jra-van.jp/dlb/#db)であり、マニュアルに変換後のデータ仕様が掲載されていたもの。
