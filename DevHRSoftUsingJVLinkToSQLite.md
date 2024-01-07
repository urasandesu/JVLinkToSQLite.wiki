ここでは、新しく競馬ソフトを開発する際、JVLinkToSQLite を使って JV-Data を SQLite データベースに変換し、ご自分で開発された予想理論のソフトで活用するための手順を説明します。
* ビルド手順
* 活用の流れ



## ビルド手順
### 前提条件
#### Visual Studio 2022 のインストール
JVLinkToSQLite のビルドには、Visual Studio 2022 以降で、Professional エディション相当の機能を持つ開発環境が必要になります。競馬ソフトであれば、基本的に「個人開発」が想定される使用シナリオになると思いますので、[以下のページから無料のコミュニティ エディションなどを入手](https://visualstudio.microsoft.com/ja/vs/compare/)していただければと思います。


#### Chocolatey のインストール
Windows 向けのパッケージ マネージャーとして [Chocolatey](https://chocolatey.org/) をインストールします。


#### NuGet コマンド ライン インターフェイス (CLI) のインストール
Chocolatey のインストールが終わっていれば、以下の手順でインストール可能です：
1. 管理者権限で PowerShell を実行します。
2. 以下のコマンドを投入します：

```powershell
PS C:\> choco install nuget.commandline -y
```


#### 7-Zip のインストール
Chocolatey のインストールが終わっていれば、以下の手順でインストール可能です：
1. 管理者権限で PowerShell を実行します。
2. 以下のコマンドを投入します：

```powershell
PS C:\> choco install 7zip -y
```



### 手順
1. JVLinkToSQLite のソース コードを clone するなどして取得します（以下、`C:\git\JVLinkToSQLite` フォルダに取得したものとして説明しています）。
2. 「開発者コマンド プロンプト for VS 2017」を起動し、取得したフォルダに移動します。

```cmd
**********************************************************************
** Visual Studio 2022 Developer Command Prompt v17.8.3
** Copyright (c) 2022 Microsoft Corporation
**********************************************************************

C:\Program Files\Microsoft Visual Studio\2022\Professional>cd "C:\git\JVLinkToSQLite"

C:\git\JVLinkToSQLite>

```

3. 「開発者コマンド プロンプト for VS 2017」内で PowerShell を起動します。

```powershell

C:\git\JVLinkToSQLite>powershell
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

新しいクロスプラットフォームの PowerShell をお試しください https://aka.ms/pscore6

PS C:\git\JVLinkToSQLite>

```


