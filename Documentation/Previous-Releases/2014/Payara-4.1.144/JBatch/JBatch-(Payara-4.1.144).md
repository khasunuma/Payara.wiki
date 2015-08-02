# 目次
* [1. 概要](#1-overview)
* [2. ドキュメント規約](#2-documentation-conventions)
* [3. スキーマ名の定義](#3-defining-a-schema-name)
  * [3.1 管理コンソールからのスキーマ名の定義](#31-defining-a-schema-name-through-the-admin-console)
  * [3.2 asadmin を用いたスキーマ名の定義](#32-defining-a-schema-name-using-asadmin)
  * [3.3 domain.xml ファイルにおけるスキーマ名の定義](#33-defining-a-schema-name-in-the-domainxml-file)
* [4. 代替の asadmin コマンド](#4-altered-asadmin-commands)
  * [4.1 set-batch-runtime-configuration](#41-set-batch-runtime-configuration)
  * [4.2 制限事項](#42-restrictions)

# <a name="1-overview"></a>1. 概要
このページでは、Payara 4.1.144 で導入された新しい JBatch の新機能の使い方について説明します。 

# <a name="2-documentation-conventions"></a>2. ドキュメント規約
_${Product-Root}_ - Payara Server ディレクトリのルートを表します。具体的には Payara をインストールした場所を参照します。  
_${Domain}_ - Payara ドメイン名への参照を表します。  

# <a name="3-defining-a-schema-name"></a>3. スキーマ名の定義
このリリースの Payara にはバッチ・テーブルを保持するデータベース・スキーマ名を定義する機能が含まれています。これは管理コンソール、_domain.xml_ ファイルまたは asadmin コマンドによって設定可能です。

## <a name="31-defining-a-schema-name-through-the-admin-console"></a>3.1 管理コンソールからのスキーマ名の定義
* インスタンスまたはクラスターをクリックして構成ページに移動します。
* _バッチ_ タブを選択し、さらに _構成_ サブタブをクリックします。
* _Database Schema Name_ フィールドに値を入力します。
* 変更を保存します。

## <a name="32-defining-a-schema-name-using-asadmin"></a>3.2 asadmin を用いたスキーマ名の定義
設定には `set-batch-runtime-configuration` コマンドを使用します。
コマンドは特定の Executor またはデータソースのルックアップ名を要求しますので、_-x_ or _-d_ オプションを用いて設定します。 
コマンドはデフォルトで管理サーバーのインスタンス (_server_) を対象とするため、異なるインスタンスまたはクラスターを対象とするには _--target_ オプションを使用します。  
スキーマ名を設定するには _--schemaName_ オプションまたはショートカット _-n_ を使用します。  
サンプルを以下に示します:  

`asadmin set-batch-runtime-configuration -d jdbc/__default --target cluster1 -n test`  

このコマンドは管理サーバーがポート 4848 で待機していることを想定しいます。もし異なる場合は _-p_ オプションでポートを指定します。以下に例を示します:  
`asadmin -p 5048 set-batch-runtime-configuration -d jdbc/__default --target cluster1 -n test`  

## <a name="33-defining-a-schema-name-in-the-domainxml-file"></a>3.3 domain.xml ファイルにおけるスキーマ名の定義
* ドメインの _domain.xml_ ファイルを編集可能な状態で開きます。
  * _${Product\_Root}/glassfish/domains/${Domain}/config/_ 以下を探します。
*  _\<batch-runtime-configuration\>_ タグを _\<config\>_ tag (e.g. _\<config name="server-config"\>_ for the Admin Server) タグ以下で見つけたら、次のようにスキーマ名を入力します:  
`<batch-runtime-configuration schema-name="testSchemaName"></batch-runtime-configuration>`
  * Note - もしドメインの _domain.xml_ ファイルを編集するより前に一度もドメインを起動していない場合、_batch-runtime-configuration_ タグは作成されていませんのでユーザー自身で追加する必要があります。

# <a name-"4-altered-asadmin-commands"></a>4. 代替の asadmin コマンド

## <a name="41-set-batch-runtime-configuration"></a>4.1 set-batch-runtime-configuration
バッチ・ランタイムの構成を設定します。このコマンドを使用するには管理サーバーが起動している必要があります。

| Option | Shortcut | Description | Default | Mandatory |
|-----------------------------|----------|-------------------------------------------------------------------|---------|---------------------------------------------|
| --target |  | The instance or cluster to set the JBatch configuration of. | server | No |
| --datasourcelookupname | -d | Sets the name of the datasource to lookup and use. |  | Yes, or specify _executorServiceLookupName_ |
| --executorservicelookupname | -x | Sets the name of the executor service to lookup and use. |  | Yes, or specify _datasourceLookupName_ |
| --schemaName | -n | Sets the name of the database schema that holds the batch tables. | APP  | No |

## <a name="42-restrictions"></a>4.2 制限事項
JBatch は内部的にはスキーマ当たり 1 つを超えるバッチ・テーブルを作成することはありません。そしてスキーマに prefixes と suffixes がテーブル名に含まれる JBatch テーブルのセットが存在し、 Glassfish のバッチ構成で、異なる名前のバッチ・テーブルを使用する目的で (例えばテーブルの prefix と suffix を設定しない) 同じスキーマを指定している場合には、Jbatch の初期化フェーズ実行中に、JBatch はまだ存在しない場合にはこれらのテーブルの作成を試みます。しかし、テーブルの制約名が同一スキーマ上にある既存のバッチ・テーブルに既に存在している場合には、テーブルの作成は失敗します。1 つの場合はもちろん異なる名前の中から適切なバッチ・スキーマ・オブジェクトを作成する SQL スクリプトが実行されます。
