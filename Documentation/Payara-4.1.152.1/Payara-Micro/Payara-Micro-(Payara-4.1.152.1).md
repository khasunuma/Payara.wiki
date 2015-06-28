# 目次
* [1. 概要](#1-概要)
* [2. ドキュメント規約](#2-ドキュメント規約)
* [3. インスタンスの起動](#3-インスタンスの起動)
  * [3.1 インスタンスをコマンドラインから起動する](#31-インスタンスをコマンドラインから起動する)
  * [3.2 インスタンスをプログラムから起動する](#32-インスタンスをプログラムから起動する)
* [4. アプリケーションのデプロイ](#4-アプリケーションのデプロイ)
  * [4.1 アプリケーションをコマンドラインからデプロイする](#41-アプリケーションをコマンドラインからデプロイする)
    * [4.1.1 複数のアプリケーションをコマンドラインからデプロイする](#411-複数のアプリケーションをコマンドラインからデプロイする)
  * [4.2 アプリケーションをプログラムからデプロイする](#42-アプリケーションをプログラムからデプロイする)
    * [4.2.1 複数のアプリケーションをプログラムからデプロイする](#421-複数のアプリケーションをプログラムからデプロイする)
* [5. インスタンスの構成](#5-インスタンスの構成)
  * [5.1 インスタンスをコマンドラインから構成する](#51-インスタンスをコマンドラインから構成する)
  * [5.2 インスタンスをプログラムから構成する](#52-インスタンスをプログラムから構成する)
* [6. インスタンスの停止](#6-インスタンスの停止)
  * [6.1 インスタンスをコマンドラインから停止する](#61-インスタンスをコマンドラインから停止する)
  * [6.2 インスタンスをプログラムから停止する](#62-インスタンスをプログラムから停止する)
* [7. Payara Micro の自動クラスタリング](#7-payara-micro-の自動クラスタリング)
* [8. Payara Micro と Maven](#8-payara-micro-と-maven)
* [9. 補足事項](#9-補足事項)
  * [9.1 Payara Micro のコマンドライン・オプション](#91-payara-micro-command-line-options)
  * [9.2 Payara Micro API](#92-payara-micro-api)
    * [9.2.1 構成メソッド](#921-構成メソッド)
    * [9.2.2 操作メソッド](#922-操作メソッド)
      * [9.2.2.1 デプロイメソッド](#9221-デプロイメソッド)
      * [9.2.2.2 開始・終了メソッド](#9222-setup-and-shutdown-methods)

# 1. 概要
このページでは、Payara Micro 4.1.152.1 の使用方法について説明します。

Payara Micro は、Payara Embedded Web からビルドした、Payara の埋め込み向けリリースです。Payara Micro は WAR ファイルのデプロイと実行をコマンドライン上での簡単なコマンド実行で実現します。また、Hazelcast による自動的かつ動的なクラスタ機能も有しています。

# 2. ドキュメント規約
いずれのコマンドも Payara Micro の JAR ファイルと同じディレクトリで実行されるものとみなして表記されます。

また、いずれのコマンドも Java がシステム・パス上に存在するようシステム環境変数に設定されているものとみなして表記されます。

いずれのパスもドキュメント全体を通じて Unix/Linux 形式のファイル・パス (スラッシュを前置する) として表されます。

# 3. インスタンスの起動
このセクションでは Payara Micro のインスタンスを起動する基本的な方法について見てゆきます。

## 3.1 インスタンスをコマンドラインから起動する
Payara Micro のインスタンスをコマンドラインから起動する場合は、単純に Payara Micro の JAR ファイルを実行してください。

```Shell
java -jar payara-micro.jar
```

Payara Micro のインスタンスを起動するのに必要なコマンドはこれだけです。これに加え、このコマンドにいくつかのオプションを追加することも可能です。

## 3.2 インスタンスをプログラムから起動する
Payara Micro をプログラムから起動するには、fish.payara.micro パッケージの 2 つのクラスをインポートする必要があります (これらは Payara Micro の JAR ファイルに含まれます。この JAR を Maven でインポートする手順については [section 8](#8-payara-micro-と-maven) を参照してください):  

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;
```

インスタンスを起動するには、PayaraMicro クラスのメソッド `getInstance()` および `bootstrap()` を呼び出します。初期化処理は例外 _BootstrapException_ をスローするかもしれません。そのため、try-catch で囲むか、throws 句で呼び出し元に例外の処理を委ねる必要があります。

簡単な例を以下に示します。

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{ 
    public static void main(String[] args) throws BootstrapException
    {   
        PayaraMicro.getInstance().bootStrap();
    }    
}
```

# 4. アプリケーションのデプロイ
このセクションでは、アプリケーションのデプロイ方法について説明します。

## 4.1 アプリケーションをコマンドラインからデプロイする
[セクション 3.1](#31-インスタンスをコマンドラインから起動する) にも記載したように, すべての Payara Micro への操作は Payara Micro の JAR ファイルに対してすべて 1 つのコマンドで行います。あるコマンドでインスタンスを起動し、別のコマンドでアプリケーションをデプロイする、といったことはできません。

全般的な起動構成としては、起動、構成、アプリケーションのデプロイとなります。下記の例をご覧ください。

```Shell
java -jar payara-micro.jar _--option1_ _--option2_ ...
```

WAR ファイルをインスタンスにデプロイするには、`--deploy` オプションを使用します。その際、デプロイするアプリケーションへのパスも合わせて指定します。 
以下に Payara Micro のインスタンスを起動し、 WAR ファイルをデプロイする例を示します。

```Shell
java -jar payara-micro.jar --deploy /home/user/example.war
```

### 4.1.1 複数のアプリケーションをコマンドラインからデプロイする
もし複数のアプリケーションを 1 つのインスタンスにデプロイする場合には、 `--deploy` オプションをデプロイするアプリケーションの数だけ指定します。ワイルドカードなどは使用できません。

例えば、2 つのアプリケーションをデプロイする場合には以下のようになります。

```Shell
java -jar payara-micro.jar --deploy /home/user/example.war --deploy /home/user/test.war
```

`--deploy` オプションの代わりに '--deploymentDir` オブションを指定することも可能です。`--deploymentDir` オプションは指定したディレクトリで見つかったすべての WAR ファイルについてデプロイを試みます。

```Shell
java -jar payara-micro.jar --deploymentDir /home/user/deployments
```

## 4.2 アプリケーションをプログラムからデプロイする
アプリケーションをプログラムからデプロイする方法には 2 種類あります。`addDeployment(String pathToWar)` または `addDeploymentFile(File file)` です。

最初の方法の `addDeployment(String pathToWar)` はデプロイするアプリケーションのパスを文字列で受け取ります。以下に例を示します。

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicro.getInstance().addDeployment("/home/user/example.war").bootStrap();
    }
}
```

もうひとつの方法の `addDeploymentFile(File file)` は、基本的には `addDeployment(String pathToWar)` メソッドと同じですが
、アプリケーションへのパスを文字列ではなく File オブジェクトで指定する点が異なります。

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;
import java.io.File;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        File file = new File("/home/user/example.war");
        PayaraMicro.getInstance().addDeploymentFile(file).bootStrap();
    }
}
```

Payara Micro をコマンドラインから操作する場合と異なり、プログラム上からの操作にはインスタンスの初期化と構成を複数行に分けて行うことが出来ます。例えば、アプリケーションのデプロイに 1 行ずつ使用し、その後インスタンスを起動するようなことが可能です。

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicro micro = PayaraMicro.getInstance();
        micro.addDeployment("/home/user/example.war");
        micro.bootStrap();
    }
}
```

ただし、インスタンスを (`bootstrap()` メソッドを用いて) 起動した後に構成することは**できません**。

### 4.2.1 複数のアプリケーションをプログラムからデプロイする
コマンドラインから複数のアプリケーションをデプロイするのと同様に、`addDeployment` または `addDeploymentFile` メソッドを呼び出すことで複数のアプリケーションを期待通りにデプロイすることが可能です。

以下に、3 つのアプリケーションをデプロイする例を示します:

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicro micro = PayaraMicro.getInstance();
        
        micro.addDeployment("/home/user/example.war");
        micro.addDeployment("/home/user/test.war");
        micro.addDeployment("/home/user/three.war");
        
        micro.bootStrap();
    }
}
```

もう一つの方法として、コマンドラインオプション `--deploymentDir` ([セクション 4.1.1](#411-複数のアプリケーションをコマンドラインからデプロイする) で説明します) をプログラムから指定することも可能です。 `setDeploymentDir(File deploymentRoot)` となります。

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;
import java.io.File;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        File deployments = new File("/home/user/deployments/");
        PayaraMicro micro = PayaraMicro.getInstance();
        micro.setDeploymentDir(deployments);
        micro.bootStrap();
    }
}
```

# 5. インスタンスの構成
このセクションでは、Payara Micro インスタンスの構成方法の詳細を説明します。

## 5.1 インスタンスをコマンドラインから構成する
[セクション 4.1](#41-アプリケーションをコマンドラインからデプロイする) で説明したように、インスタンスを開始・構成するにはコマンドライン 1 行で済みます。

使用可能なオプションは、JAR ファイル実行時に `--help` オプションを付けることで表示させることができます。また、詳細については [補足事項](#9-補足事項) の [Payara Micro のコマンドライン・オプション](#91-payara-micro-command-line-options) セクションを参照してください。

インスタンスの起動、構成、アプリケーションのデプロイの全体的な流れは、以下の通りとなります。

```Shell
java -jar payara-micro.jar _--option1_ _--option2_ ...
```

例えば、標準 (8080) でない HTTP ポート番号を使用する場合には次のようにします。

```Shell
java -jar payara-micro.jar --port 2468
```

## 5.2 インスタンスをプログラムから構成する
Payara Micro をプログラムから構成する方法については様々な方法があります。

利用可能な構成メソッドは使用している IDE が検出できるようになっており、主要な IDE に共通で備わっているオートコンプリート機能を用いて参照することが可能です。代わりの方法として、[補足事項](#9-補足事項) の [構成メソッド](#921-構成メソッド) セクションで調べることもできます。

加えて [アプリケーションをプログラムからデプロイする](#42-アプリケーションをプログラムからデプロイする) セクションにもあるように、構成コマンドをインスタンス初期化の 1 行の中で呼び出すことも、あるいは `Payara Micro` 変数を作成した後に別の行で呼び出すこともできます。

上記についてさらに補足すると、一度起動 (bootstrap) してしまったらインスタンスの構成を変更することは**できない**ということです。

ここでは、異なる HTTP とクラスタ開始ポートを設定した場合の構成例について取り上げます。以下の例をご覧ください:

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicro.getInstance().setHttpPort(2468).setClusterStartPort(5902).bootStrap();
    }
}
```

結果は同じですが、複数行で設定した例を示します:

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicro micro = PayaraMicro.getInstance();
        micro.setHttpPort(2468);
        micro.setClusterStartPort(5902);
        micro.bootStrap();
    }
}
```

# 6. インスタンスの停止
このセクションでは、Payara Micro のインスタンスをシャットダウンする方法について説明します。

## 6.1 インスタンスをコマンドラインから停止する
Payara Micro インスタンスを停止するには特別な操作は必要ありません。
コマンドラインからインスタンスを停止する唯一の方法は、Payara Micro インスタンスのプロセス ID を特定し、kill シグナルを送信することです。

## 6.2 インスタンスをプログラムから停止する
Payara Micro インスタンスをプログラムから停止するには、`PayaraMicro` クラスの `shutdown()` メソッドを使用する必要があります。

Payara Micro のインスタンスに対しては、上記のメソッドを呼び出す必要があります。つまり、実質的には 'PayaraMicro' のインスタンスを保持しなければなりません。

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicro micro = PayaraMicro.getInstance();
        micro.bootStrap();
        
        micro.shutdown();
    }
}
```

# 7. Payara Micro の自動クラスタリング
このセクションでは、Payara Micro の自動クラスタリング機能について説明します。

Payara Micro のインスタンスには Hazelcast が統合されており、自動的かつ動的に互いにクラスタを構成します。2 つのインスタンスが同一のマルチキャストアドレスとポートを指し示しているのであれば、クラスタは自動的に構成されます。

2 インスタンス (異なる HTTP ポートで構成) で開始した簡単な自動クラスタリングの様子を確認する方法は簡単です。以下のようなログ出力を確認してください。

```
Members [2] {
        Member [192.168.174.130]:5900 this
        Member [192.168.174.130]:5901
```

`--startPort` オプションは、Payara Micro インスタンスが**最初に**バインドを試みるポートを決定するために使用されます。もし、ポートが既にバインドされている (すなわち、他の Payara Micro インスタンスにバインドされている) 場合は、Payara Micro インスタンスは _startPort_ の値をインクリメントして、バインド可能なポートが見つかるまで再試行を繰り返します。

例えば、もし既に 2 つの Payara Micro インスタンスが動作していて、それらがポート 5900 と 5901 にバインドされている場合、3 番目のインスタンスが _startPort_ の値を 5900 として起動すると、最初に 5900、続いて 5901 のバインドを試み、そして最終的には5902 に固定されます。

もし、複数のクラスタを構成したい場合には、`--mcAddress` および `--mcPort` オプションを使用して、クラスタごとに異なるマルチキャスト・アドレスとポートを定義します。異なるマルチキャスト・アドレスとポートを分離したクラスタとして扱いたいインスタンスごとに設定すると、新しいマルチキャスト・アドレスとポートに基づきそれぞれのクラスタが自動的に構成されます。

# 8. Payara Micro と Maven
Payara Micro は Maven Central にアップロードされており、各プロジェクトの POM に依存関係として追加することが可能になっています。これは、Payara Micro をプログラムから制御する場合に、必要となる Payara Micro のクラスを追加し容易に使用できるようにできます。

プロジェクトの POM (訳注: pom.xml) に、以下の依存関係を追加してください。

```MAVEN_POM
<dependency>
    <groupId>fish.payara.extras</groupId>
    <artifactId>payara-micro</artifactId>
    <version>4.1.152.1</version>
</dependency>
```

# 9. 補足事項

## <a name="91-payara-micro-command-line-options"> 9.1 Payara Micro のコマンドライン・オプション
構成オプション | 説明 | 既定値
--- | --- | ---
`--noCluster` | このインスタンスでクラスタを無効化する。 | _false_
`--port` | インスタンスでバインドしたい HTTP ポートを設定する。 | 8080
`--sslPort` | インスタンスでバインドしたい HTTPS ポートを設定する。 | 未設定の場合 HTTPS は無効
`--mcAddress` | インスタンスのクラスタのマルチキャスト・グループを設定する。 | 224.2.2.4
`--mcPort` | クラスタのマルチキャスト・ポートを設定する。 | 2904
`--startPort` | クラスタの開始ポート番号を設定する。 | 5900
`--name` | インスタンス名を設定する。 | 生成された UUID (Universally Unique Identifier)
`--rootDir` | 構成ディレクトリのルートを設定し再起動時も構成を維持できるようにする。 | 未設定の場合は一時ディレクトリを使用する
`--deploymentDir` | オートデプロイ時にスキャンする WAR ファイルの配置ディレクトリを設定する。 | 未設定の場合は使用されない
`--deploy` | Specifies a WAR file to deploy. | 未設定の場合は使用されない
`--domainConfig` | サーバ構成を代替の domain.xml ファイルで上書きする。 | 未設定の場合は Payara Micro の JAR に含まれる domain.xml を使用
`--minHttpThreads` | HTTP スレッドプールの最小スレッド数を設定する。 | 10
`--maxHttpThreads` | HTTP スレッドプールの最大スレッド数を設定する。 | 10
`--help` | 構成オプションを表示して終了する。 | 未設定の場合は使用されない

## 9.2 Payara Micro API
このセクションでは、ドキュメントに含まれる Payara Micro API についてご紹介します。

### 9.2.1 構成メソッド
このセクションでは、Payara Micro API のインスタンス構成メソッドの詳細についてご紹介します。

構成項目 | 説明 | Get メソッド | Set メソッド | 既定値 | 対応するコマンドライン
--- | --- | --- | --- | --- | ---
Alternate Domain XML | 既定のサーバ構成を上書きする domain.xml を取得または設定する。 | `File getAlternateDomainXML()` | ` PayaraMicro setAlternateDomainXML(File alternateDomainXML)` | `null` | `--domainConfig`
Cluster Multicast Group | インスタンスのクラスタのマルチキャスト・グループを取得または設定する。 | `String getClusterMulticastGroup()` | `PayaraMicro setClusterMulticastGroup(String hzMulticastGroup)` | `null` (既定の domain.xml に設定された既定値 224.2.2.4 はインスタンス変数に読み込まれない) | `--mcAddress`
Cluster Port | クラスタのマルチキャスト・ポートを取得または設定する。 | `int getClusterPort()` | `PayaraMicro setClusterPort(int hzPort)` | -2147483648 (MIN_VALUE) (既定の domain.xml に設定された既定値 2904 はインスタンス変数として読み込まれない) | `--mcPort`
Cluster Start Port | Payara Micro インスタンスがクラスタの通信をリスンする開始ポート番号を取得または設定する。 | `int getClusterStartPort()` | `PayaraMicro setClusterStartPort(int hzStartPort)` | -2147483648 (MIN_VALUE) (既定の構成ファイルに設定された既定値 5900 はインスタンス変数として読み込まれない) | `--startPort`
Deployment Directory | デプロイするアーカイブをスキャンするディレクトリを取得または設定する。 | `File getDeploymentDir()` | `PayaraMicro setDeploymentDir(File deploymentRoot)` | `null` | `--deploymentDir`
HTTP Port | インスタンスがバインドする HTTP ポートを取得または設定する。 | `int getHttpPort()` | `PayaraMicro setHttpPort(int httpPort)` | -2147483648 (MIN_VALUE) (既定の domain.xml に設定された既定値 8080 はインスタンス変数として読み込まれない) | `--port`
Instance Name | インスタンス名を取得または設定する。 | `String getInstanceName()` | `PayaraMicro setInstanceName(String instanceName)` | 生成された UUID (Universally Unique Identifier) | `--name`
Maximum HTTP Threads | HTTP スレッドプールの最大スレッド数を取得または設定する。 | `int getMaxHttpThreads()` | `PayaraMicro setMaxHttpThreads(int maxHttpThreads)` | -2147483648 (MIN_VALUE) (既定の domain.xml に設定された既定値 10 はインスタンス変数として読み込まれない) | `--maxHttpThreads`
Minimum HTTP Threads | HTTP スレッドプールの最小スレッド数を取得または設定する。 | `int getMinHttpThreads()` | `PayaraMicro setMinHttpThreads(int minHttpThreads)` | -2147483648 (MIN_VALUE) (既定の domain.xml に設定された既定値 10 はインスタンス変数として読み込まれない) | `--minHttpThreads`
Root Directory | 構成ディレクトリのルートを取得または設定する。 | `File getRootDir()` | `PayaraMicro setRootDir(File rootDir)` | `null` | `--rootDir`
HTTPS Port | インスタンスがバインドする HTTPS ポートを取得または設定する。この値を明示的に設定しない場合 HTTPS はバインドされない。 | `int getSslPort()` | `PayaraMicro setSslPort(int sslPort)` | -2147483648 (MIN_VALUE) (既定の domain.xml に設定された既定値 8443 はインスタンス変数として読み込まれない) | `--sslPort`
No Clustering | インスタンスでクラスタが有効または無効かを取得または設定する。(訳注: _false_ の場合クラスタは有効) | `boolean isNoCluster()` | `PayaraMicro setNoCluster(boolean noCluster)` | _false_ | 

### 9.2.2 操作メソッド
このセクションでは、Payara Micro API が提供するその他の操作メソッドについてご紹介します。

#### 9.2.2.1 デプロイメソッド
このセクションでは、Payara Micro のインスタンスにアプリケーションをデプロイするためのメソッドの詳細について紹介します。

メソッド | 説明 | 既定値 | コマンドライン・オプション
--- | --- | --- | ---
`PayaraMicro addDeployment(String pathToWar)` | `pathToWar` パラメータが指し示す場所にあるファイルの一覧またはファイルを起動中のインスタンスにデプロイする。 | N/A | `--deploy`
`PayaraMicro addDeploymentFile(File file)` |`file` パラメータが指し示すファイルのリストを起動中のインスタンスにデプロイする。 | N/A | `--deploy`

#### <a name="9222-setup-and-shutdown-methods"> 9.2.2.2 開始・終了メソッド
このセクションでは、Payara Micro の設定に必要なメソッドをまとめます。

メソッド | 説明
--- | ---
`void bootStrap() throws BootstrapException` | 指定された構成パラメータをチェックして、Payara Micro のインスタンスを起動する。
`PayaraMicro getInstance()` | Payara Micro のシングルトン・インスタンスを取得する。取得できなす場合は、新しく作成した上でそれを返す。
`PayaraMicro getInstance(boolean create)` | PayaraMicro のシングルトン・インスタンスを取得する。 もし、Payara Micro のシングルトン・インスタンスが存在せず、`create` に true を設定した場合には、新しいインスタンスを作成して返す。それ以外は _null_ を返す。
`void shutdown() throws BootstrapException` | Payara Micro インスタンスを停止・シャットダウンする。