# 教育課程
シンプルなクライアント/サーバ型のプログラムを作成  
今後クラウド型システム開発やWEBアプリケーション開発する際の一番基礎のところ  
マスタ保守機能を作る  
新規登録・コードで呼び出して修正して更新・削除  
  
1. DB構築（SQLServer）
1. プログラム作成（C# WPF）
1. ソース管理（git）


## SQLServerでHello World
1. SSMSインストール  
    SSMS で検索
1. SQLServerに接続  
    172.16.3.141  
    sa/Sapassword1
1. DB作成  
    hon_test_db  
    kan_test_db  
1. SSMSで CREATE INSERT SELECT

## C#でHello World
1. Visual Studio セットアップ  
    2022もあるが一部機能が追いついてないため今回は2019 communityを使用  
1. PrismTemplatePackインストール  
1. C# プロジェクト作成  
1. MVVMでLabelにHello World表示  


## SQLServer  
SQLServerはデータベースソフト 

### データベースとは
データを構造化して複数保持できる仕組み  

- クラウド（cloud）型  
クラウドコンピューティング（Cloud Computing）  
AWS、azure、Firebase  ※それぞれ商品名（サービス名）
  
- オンプレミス（on-premises）型  
プレミス（premises）とは、英語で「建物」「店舗」「施設」  
Oracle、MariaDB（MySQL）、PostgreSQL、**SQLServer**  ※それぞれ商品名  

### SQL  

https://ja.wikipedia.org/wiki/SQL  

SQL文 四天王（DML）
1. **SELECT文** （king of kings）
1. UPDATE文
1. INSERT文
1. DELETE文  

SSMSでそれぞれ実験


## C#
マイクロソフトの.net framework  
C言語とはあまり関係ない  

コンソールアプリケーションで文法に慣れる  
DB接続して、SELECT結果を表示

## WPF
- MVVM
- PRISM

## git
- バージョン管理
- 基本的にはテキストベースでの管理


