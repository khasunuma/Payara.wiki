# Contents
* [1. 概要](#1-overview)
* [2. ドキュメント規約](#2-documentation-conventions)
* [3. インスタンスの起動](#3-starting-an-instance)
  * [3.1 コマンドラインからのインスタンスの起動](#31-starting-an-instance-from-the-command-line)
  * [3.2 プログラムからのインスタンスの起動](#32-starting-an-instance-programmatically)
* [4. アプリケーションのデプロイ](#4-deploying-applications)
  * [4.1 コマンドラインからのアプリケーションのデプロイ](#41-deploying-an-application-from-the-command-line)
    * [4.1.1 コマンドラインからの複数アプリケーションのデプロイ](#411-deploying-multiple-applications-from-the-command-line)
  * [4.2 プログラムからのアプリケーションのデプロイ](#42-deploying-applications-programmatically)
    * [4.2.1 ブート時のアプリケーションのデプロイ](#421-deploying-an-application-programmatically-during-bootstrap)
      * [4.2.1.1 ブート時の複数アプリケーションのデプロイ](#4211-deploying-multiple-applications-programmatically-during-bootstrap)
    * [4.2.2 ブート済インスタンスへのアプリケーションのデプロイ](#422-deploying-an-application-programmatically-to-a-bootstrapped-instance)
      * [4.2.2.1 ブート済インスタンスへのアプリケーションのデプロイ](#4221-deploying-an-application-to-multiple-bootstrapped-instances-programmatically)
* [5. インスタンスの構成](#5-configuring-an-instance)
  * [5.1 コマンドラインからのインスタンスの構成](#51-configuring-an-instance-from-the-command-line)
  * [5.2 プログラムからのインスタンスの構成](#52-configuring-an-instance-programmatically)
* [6. インスタンスの停止](#6-stopping-an-instance)
  * [6.1 コマンドラインからのインスタンスの停止](#61-stopping-an-instance-from-the-command-line)
  * [6.2 プログラムからのインスタンスの停止](#62-stopping-an-instance-programmatically)
* [7. Payara Micro の自動クラスタリング](#7-payara-micro-automatic-clustering)
* [8. Payara Micro と Maven](#8-payara-micro-and-maven)
* [9. Payara Micro の HTTP/HTTPS 自動バインド](#9-payara-micro-http-and-https-auto-binding)
* [10. ブート済インスタンス上での asadmin コマンドの実行](#10-running-asadmin-commands-on-bootstrapped-instances)
* [11. ブート済インスタンス上での Callable Objects の実行](#11-running-callable-objects-on-bootstrapped-instances)
* [12. CDI イベントの実行と待機](#12-firing-and-listening-for-cdi-events)
* [13. 付録](#13-appendices)
  * [13.1 Payara Micro のコマンドライン・オプション](#131-payara-micro-command-line-options)
  * [13.2 Payara Micro API](#132-payara-micro-api)
    * [13.2.1 構成メソッド](#1321-configuration-methods)
    * [13.2.2 操作メソッド](#1322-operation-methods)
      * [13.2.2.1 デプロイメソッド](#13221-deployment-methods)
        * [13.2.2.1.1 PayaraMicro クラスのメソッド](#132211-payaramicroclass-methods)
        * [13.2.2.1.2 PayaraMicroRuntime クラスのメソッド](#132212-payaramicroruntimeclass-methods)
      * [13.2.2.2 起動・停止メソッド](#13222-setup-and-shutdown-methods)
        * [13.2.2.2.1 PayaraMicro クラスのメソッド](#132221-payaramicroclass-methods)
        * [13.2.2.2.2 PayaraMicroRuntime クラスのメソッド](#132222-payaramicroruntimeclass-methods)
      * [13.2.2.3 CDI メソッド](#13223-cdi-methods)
      * [13.2.2.4 実行メソッド](#13224-run-methods)
      * [13.2.2.5 取得メソッド](#13225-get-methods)

# <a name="1-overview"></a>1. 概要
このページでは Payara Micro 4.1.153 の使い方について説明します。

Payara Micro は Payara Embedded Web リリースからビルドした新しい埋め込みリリースです。Payara Micro は WAR ファイルのデプロイと実行を単一のコマンドで実行し、Hazelcast による動的なクラスタ構成も自動的に提供します。

# <a name="2-documentation-conventions"></a>2. ドキュメント規約
例示する各コマンドは、Payara Micro の JAR ファイルが同一ディレクトリで動作することを前提とします。

例示する各コマンドはまた、環境変数に Java のシステムパスが設定されていることも前提とします。

このドキュメントで示すパスはすべて、Unix/Linux ファイル・パス構造 (スラッシュ前置) で表現します。

The owning class of an API method will not be explicitly stated unless it is not clear if an instance has been started or not; methods that operate on Payara Micro instances before they have been bootstrapped (instances that have not yet been started) are contained in the `PayaraMicro` class, whereas methods that operate on bootstrapped instances (running instances) are contained within the `PayaraMicroRuntime` class. 

# <a name="3-starting-an-instance"></a>3. インスタンスの起動
このセクションではインスタンスを起動する最も基本的な事柄について説明します。

## <a name="31-starting-an-instance-from-the-command-line"></a>3.1 コマンドラインからのインスタンスの起動
Payara Micro のインスタンスをコマンドラインから起動する場合には、単純に以下のように JAR を実行します:

```Shell
java -jar payara-micro.jar
```

この単一のコマンドは Payara Micro のインスタンスを起動するのに必ず必要です。その他の構成オプションはいずれもこのコマンドの一部に過ぎません。

## <a name="32-starting-an-instance-programmatically"></a>3.2 プログラムからのインスタンスの起動
コードには fish.payara.micro パッケージの 2 つのクラスをインポートする必要があります (これらは Payara Micro の JAR に含まれます。JAR を Maven からインポートする手順については [セクション 8](#8-payara-micro-and-maven) を参照してください):

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;
```

インスタンスを起動するには `getInstance()` および `bootstrap()` メソッドを PayaraMicro class から呼び出す必要があります。 
この初期化処理は _BootstrapException_ 例外をスローするため、try-catch 節で囲むか、呼び出し元に処理を委ねる必要があります。

簡単な例を以下に示します:

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{ 
    public static void main(String[] args) throws BootstrapException
    {   
        PayaraMicro.bootStrap();
    }    
}
```

To start an instance with non-default settings (configuration changes or deploying applications upon startup), you have to call the `getInstance()` method before using `bootstrap()`. More details on this can be found in the [Configuring an Instance](#52-configuring-an-instance-programmatically) section.
The use of the `getInstance()` method does not exclude you from using the default settings however; calling the `bootstrap()` method on its own (as shown in the example above) is functionally equivalent to calling the `bootstrap()` method directly after the `getInstance()` method, such as in the example below:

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

The `bootStrap()` method returns a `PayaraMicroRuntime` object instance, which is comes with various methods that afford you control over the instance and its cluster after you have bootstrapped it. To take advantage of this, you have to initialise a `PayaraMicroRuntime` object from the `bootStrap` method, like so:

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;
import fish.payara.micro.PayaraMicroRuntime;

public class EmbeddedPayara 
{ 
    public static void main(String[] args) throws BootstrapException
    {   
        PayaraMicroRuntime instance = PayaraMicro.bootStrap();
    }    
}
```

# <a name="4-deploying-applications"></a>4. アプリケーションのデプロイ
このセクションではアプリケーションをデプロイする方法について説明します。

## <a name="41-deploying-an-application-from-the-command-line"></a>4.1 コマンドラインからのアプリケーションのデプロイ
[セクション 3.1](#31-starting-an-instance-from-the-command-line) に記したように、すべてのコマンドに対する Payara Micro の動作は一回の Payara Micro JAR 呼び出しによって実行されます。例えば Payara Micro のインスタンスをコマンドで起動し、後からアプリケーションをデプロイするようなことはできないようになっています。

インスタンスにおける起動、構成、アプリケーションのデプロイに関する一般的な構成は以下の通りとなります:

```Shell
java -jar payara-micro.jar _--option1_ _--option2_ ...
```

WAR ファイルをインスタンスにデプロイする場合、`--deploy` オプションを使用する必要があります。このオプションの値にはデプロイするアプリケーションのパスを指定します。 
Payara Micro インスタンスの起動と WAR ファイルのデプロイの例を以下に示します:

```Shell
java -jar payara-micro.jar --deploy /home/user/example.war
```

### <a name="411-deploying-multiple-applications-from-the-command-line"></a>4.1.1 コマンドラインからの複数アプリケーションのデプロイ
もし複数のアプリケーションをデプロイする必要がある場合には、`--deploy` オプションをデプロイするアプリケーションごとに複数回使用します。`--deploy` オプションでは複数の WAR ファイルのパスを認識できませんので注意してください。

以下に 2 つのアプリケーションをデプロイする例を示します:

```Shell
java -jar payara-micro.jar --deploy /home/user/example.war --deploy /home/user/test.war
```

Alternatively, you can use the `--deploymentDir` option. This option specifies a directory to scan for deployable archives, allowing you to store all of the applications you wish to be deployed in a directory, and have them be deployed automatically upon instance startup.

```Shell
java -jar payara-micro.jar --deploymentDir /home/user/deployments
```

## <a name="42-deploying-applications-programmatically"></a>4.2 プログラムからのアプリケーションのデプロイ
This section details deploying applications from within your code.

### <a name="421-deploying-an-application-programmatically-during-bootstrap"></a>4.2.1 ブート時のアプリケーションのデプロイ
ブート時にコードからアプリケーションをデプロイするには 2 種類のメソッドがあります: `addDeployment(String pathToWar)`, and `addDeploymentFile(File file)`.

まず、 `addDeployment(String pathToWar)` ですが、デプロイ対象のファイルのパスを文字列で受け取ります。以下に例を示します:

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicro.getInstance().addDeployment(/home/user/example.war).bootStrap();
    }
}
```

2 つ目のメソッドである  `addDeploymentFile(File file)` は、機能的には `addDeployment(String pathToWar)` メソッドと同等です。ただし、引数として File オブジェクトを取る点が異なります:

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

Payara Micro をコマンドラインからコントロールする場合と異なり、初期化や構成を複数行のメソッドに分けて実行することが可能です。例えば、1 行目でアプリケーションをデプロイして、その後インスタンスを別の行で起動することができます。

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

#### <a name="4211-deploying-multiple-applications-programmatically-during-bootstrap"></a>4.2.1.1 ブート時の複数アプリケーションのデプロイ
コマンドライン上での操作とよく似ています。アプリケーションのデプロイには `addDeployment` または `addDeploymentFile` メソッドを使用する必要があります。

例として、3 つのアプリケーションをデプロイする例を挙げます:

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

代わりに `--deploymentDir` コマンドライン・オプション (詳細は [セクション 4.1.1](#411-deploying-multiple-applications-from-the-command-line)) に相当する `setDeploymentDir(File deploymentRoot)` メソッドが使用できます:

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

### <a name="422-deploying-an-application-programmatically-to-a-bootstrapped-instance"></a>4.2.2 ブート済インスタンスへのアプリケーションのデプロイ
There are two methods available for deploying an application to a bootstrapped instance: `deploy(File war)` and `deploy(String name, InputStream is)`.

The first works in the same way as the `addDeploymentFile` method described in [section 4.2.1](#421-deploying-an-application-programmatically-during-bootstrap).

```Java
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicro;
import fish.payara.micro.PayaraMicroRuntime;
import java.io.File;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        File war = new File("/home/user/deployments/");
        PayaraMicroRuntime instance = PayaraMicro.bootstrap();
        instance.deploy(war);
    }
}
```

The second method allows you to deplor WARs from an InputStream:

```Java
import fish.payara.micro.PayaraMicro;
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicroRuntime;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.InputStream;
import java.util.logging.Level;
import java.util.logging.Logger;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicroRuntime instance = PayaraMicro.bootstrap();
        
        try (InputStream is = new FileInputStream("/home/user/test.war"))
        {        
            instance.deploy("test", is);
        }
        
        catch (IOException ex)
        {
            Logger.getLogger(EmbeddedPayara.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
}
```

As an alternative to using the two methods above, you can use the `run(Collection<InstanceDescriptor> members, String command, String... args )` method to run the `deploy` asadmin command. To deploy to a single instance, you must create a _members_ Collection only containing a single instance.

As an example of deploying an application to only the local instance with the run command:

```Java
import fish.payara.micro.PayaraMicro;
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicroRuntime;
import fish.payara.micro.services.data.InstanceDescriptor;
import java.util.ArrayList;
import java.util.Collection;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicroRuntime runtime = PayaraMicro.getInstance().setHttpAutoBind(true).bootstrap();
        
        // Get a Collection with all running instances in the local runtime's cluster
        Collection<InstanceDescriptor> allInstances = runtime.getClusteredPayaras();       
        
        // Create a Collection to use as a subset
        Collection<InstanceDescriptor> subset = new ArrayList<>();
        
        // Loop through all instances
        for (InstanceDescriptor instance : allInstances)
        {
            // Only add the local instance
            if (instance == runtime.getLocalDescriptor())
            {
                subset.add(instance);
                break;
            }
        }

        // Run the deploy asadmin command on the subset Collection
        runtime.run(subset, "deploy", "/home/user/test.war");
    }
}
```

### <a name="4221-deploying-an-application-to-multiple-bootstrapped-instances-programmatically"></a>4.2.2.1 ブート済インスタンスへのアプリケーションのデプロイ
As noted to in the [previous section](#422-deploying-an-application-programmatically-to-a-bootstrapped-instance), you can use the `run` method to run the `deploy` asadmin command on one or more clustered instances.
There are two _run_ methods available for running asadmin commands: one which runs an asadmin command on a subset of instances in a cluster, and another than runs an asadmin command on all instances in a cluster. More detail on these can be found in the [Running Asadmin Commands on Bootstrapped Instances](#10-running-asadmin-commands-on-bootstrapped-instances) section.

As an example of deploying an application to all instances in a cluster:

```Java
import fish.payara.micro.PayaraMicro;
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicroRuntime;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicroRuntime runtime = PayaraMicro.getInstance().setHttpAutoBind(true).bootstrap();

        // Run the deploy asadmin command on all instances in the runtime's cluster
        runtime.run("deploy", "/home/user/test.war");
    }
}
```

See the [previous section](#422-deploying-an-application-programmatically-to-a-bootstrapped-instance) for an example on using the `run` method on a subset of instances in a cluster.

# <a name="5-configuring-an-instance"></a>5. インスタンスの構成
このセクションでは Payara Micro インスタンスの構成方法に付いてみてゆきます。

## <a name="51-configuring-an-instance-from-the-command-line"></a>5.1 コマンドラインからのインスタンスの構成
[セクション 4.1](#41-deploying-an-application-from-the-command-line) で示したように、インスタンスの構成と起動は１行で完結しなければなりません。

利用可能なオプションについては、JAR を `--help` オプション付きで実行するか、あるいは [付録](#9-appendices) の [Payara Micro Command Line Options](#91-payara-micro-command-line-options) セクションで調べることができます。

インスタンスに対する一般的な起動、構成、アプリケーションのデプロイについては以下のようになります:

```Shell
java -jar payara-micro.jar _--option1_ _--option2_ ...
```

以下の例では、デフォルト以外の HTTP ポートでインスタンスを起動しています:

```Shell
java -jar payara-micro.jar --port 2468
```

## <a name="52-configuring-an-instance-programmatically"></a>5.2 プログラムからのインスタンスの構成
Payara Micro インスタンスをプログラムから構成する場合には様々なメソッドを利用することが可能です。

利用可能な構成メソッドは IDE によって見つけられるはずで、主な IDE が搭載しているオート・コンプリート機能を使用することでそれらを見ることができるでしょう。その他の方法としては [付録](#13-appendices) セクションの [構成メソッド](#1321-payara-micro-configuration-methods) で調べることが挙げられます。

既に [Deploying an Application Programmatically](#421-deploying-an-application-programmatically-during-bootstrap) セクションで注記したように、インスタンスの初期化中に必要な構成コマンドを 1 行で呼び出すか、あるいは `PayaraMicro` 変数の作成後に行を分割して呼び出すことができます。

ここで、異なる HTTP とクラスタ・ポートをワンライナーで指定した例を以下に示します:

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

同じ例ですが、複数行に分けたものを以下に示します:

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

# <a name="6-stopping-an-instance"></a>6. インスタンスの停止
このセクションでは、Payara Micro インスタンスをシャットダウンする方法について説明します。

## <a name="61-stopping-an-instance-from-the-command-line"></a>6.1 コマンドラインからのインスタンスの停止
Payara Micro のインスタンスをシャットダウンするには特別なオプションは不要です。
Payara Micro のインスタンスをシャットダウンする唯一の方法は、稼働中の Payara Micro の Process ID を調べて、それに対して kill シグナルを送信することです。

>訳注: Payara Micro はシャットダウン・フックを実装しており、そこで自身のシャットダウン処理を実行するようになっています。

## <a name="62-stopping-an-instance-programmatically"></a>6.2 プログラムからのインスタンスの停止
プログラムから Payara Micro のインスタンスをシャットダウンする場合、`PayaraMicro` クラスまたは `PayaraMicroRuntime` クラスの `shutdown()` メソッドを呼び出します。

Payara Micro インスタンスを明示的にシャットダウンするには `PayaraMicro` クラスの `shutdown()` メソッドを呼び出す必要があり、その場合は対象となる `PayaraMicro` のインスタンス変数上のものが使用されなければなりません。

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

The `shutdown()` method of the `PayaraMicroRuntime` class is tied to an instance variable, so is used in much the same way:

```Java
import fish.payara.micro.PayaraMicro;
import fish.payara.micro.BootstrapException;
import fish.payara.micro.PayaraMicroRuntime;

public class EmbeddedPayara 
{
    public static void main(String[] args) throws BootstrapException 
    {
        PayaraMicroRuntime instance = PayaraMicro.bootstrap();

        instance.shutdown();
    }
}
```

# <a name="7-payara-micro-automatic-clustering"></a>7. Payara Micro の自動クラスタリング
このセクションでは、Payara Micro の自動クラスタリングの働きについて説明します。

Payara Micro の Hazelcast 連携は自動的かつ動的に有効となっており、互いにクラスタを構成することができるようになっています。例えば、2 つのインスタンスが同じマルチキャストアドレスとポートを参照していた場合、これらは自動的にクラスタを構成します。

2 つのインスタンスが自動的にクラスタリングを行ったことを確かめるのは容易で (異なる HTTP ポートが構成されているものとします)、以下のログ出力を確認すれば良いのです。

```
Members [2] {
        Member [192.168.174.130]:5900 this
        Member [192.168.174.130]:5901
```

`--startPort` オプションは Payara Micro インスタンスがポートを決定する際**最初**にバインドを試みるポートで、もしこのポートが既に使用されていたら (他の Payara Micro インスタンスなどによって)、Payara Micro インスタンスはバインドに成功するまで単純に _startPort_ をインクリメントします。

例えば、2 つの Payara Micro インスタンスがポート 5900 および 5901 で動作しているとして、3 番目のインスタンスを起動する際には _startPort_ (5900) から開始して最初に 5900、次に 5901 へのバインドを試み (ともに失敗する)、最終的に 5902 にバインドされます。

もし、複数のクラスタを構築する場合には、`--mcAddress` および `mcPort` オプションに異なるマルチキャスト・アドレスとポートを定義する必要があります。異なるクラスタに属するインスタンスには異なるアドレスとポートを割り当てることになります。異なるクラスタについては新しいマルチキャスト・アドレスとポートをもとに新しいクラスタが自動的に構築されます。

# <a name="8-payara-micro-and-mave"></a>8. Payara Micro と Maven
Payara Micro は Maven central にアップロードされていますので、POM の依存関係に追加することで使用することが可能です。これは Payara Micro をプログラムから利用する際に必要なクラスとメソッドを簡単に追加できる手段です。

プロジェクトの POM に以下の依存関係を追加してください:

```MAVEN_POM
<dependency>
    <groupId>fish.payara.extras</groupId>
    <artifactId>payara-micro</artifactId>
    <version>4.1.153</version>
</dependency>
```

# <a name="9-payara-micro-http-and-https-auto-binding"></a>9. Payara Micro の HTTP/HTTPS 自動バインド
Payara Micro supports an auto-binding feature for its HTTP and HTTPS port, allowing Payara Micro to dynamically find a free HTTP or HTTPS port as required during startup.

This feature is controlled through these three options:  
* --autoBindHttp – Enables auto-bind functionality for the HTTP port  
* --autoBindSsl – Enables auto-bind functionality for the HTTPS port  
* --autoBindRange – Sets the range for the auto-bind feature  

When auto-binding is enabled, Payara Micro will attempt to connect to the port specified with the `--port` or `--sslPort` option (or, if these options are not specified, to port 8080 and 8181 respectively), and if that port is busy, it will instead try to bind on the next port up, repeating this process until it finds a free port, or the `--autoBindRange` limiter is reached.  

For example, if ports 8080, 8081, and 8181 were busy, and ports 8082 and 8182 were free, then starting Payara Micro with the following command would have the HTTP port bind to 8082 and the HTTPS port bind to 8182:

```Shell
java -jar payara-micro.jar --autoBindHttp --sslPort 8181 --autoBindSsl
```

Whereas the following would fail to start in the same situation because `--autoBindRange` is not large enough (no free port within the range of 8080-8081):

```Shell
java -jar payara-micro.jar --port 8080 --autoBindHttp --sslPort 8181 --autoBindSsl --autoBindRange 1
```

Be aware that the auto-bind feature does not currently read port values from domain.xml files; if the `--port` and `--sslPort` options are not used, then the `--autoBindHttp` and `--autoBindSsl` options will assume that the HTTP and HTTPS ports will be at the default values of 8080 and 8181 respectively.

# <a name="10-running-asadmin-commands-on-bootstrapped-instances"></a>10. ブート済インスタンス上での asadmin コマンドの実行
There are two methods available for running asadmin commands, both named `run`.

The first, `run(String command, String... args )`, runs the specified asadmin command on all instances in a runtime's cluster. It returns a `Map<InstanceDescriptor, Future<ClusterCommandResult>>`, as detailed in the [appendices](#13224-run-methods).

The second, `run(Collection<InstanceDescriptor> members, String command, String... args )`, runs the specified asadmin commond on all instances contained in the Collection supplied. It returns a Map of the same type as the other run method. You can use the 

Examples on using the first and second methods can be seen in sections [4.2.2](#422-deploying-an-application-programmatically-to-a-bootstrapped-instance) and [4.2.2.1](#4221-deploying-an-application-to multiple-bootstrapped-instances-programmatically) respectively. The first example shows one way in which you can construct a Collection containing a subset of the running instances in a cluster using the `getClusteredPayara()` method to get the _InstanceDescriptor_ identifiers.

# <a name="11-running-callable-objects-on-bootstrapped-instances"></a>11. ブート済インスタンス上での Callable Objects の実行
Like with running asadmin commands, there are two methods available for running Callable objects, both also named `run`.

The two methods also work in a similar way to the two asadmin run methods: the first, `run(Callable<T> callable)`, runs the specified Callable on all instances in a runtime's cluster, and the second, `run(Collection<InstanceDescriptor> members, Callable<T> callable)`, runs the Callable on a subset of the instances in a runtime's cluster.
Both return a Map with a key/value type of `<InstanceDescriptor, Future<T>>`, where the type variable _T_ is Serializable.

# 12. <a name="12-firing-and-listening-for-cdi-events"></a>CDI イベントの実行と待機
Payara Micro has the ability to listen for and fire CDI events across the cluster of a PayaraMicroRuntime instance.

You can view the methods associated with CDI Events in the [appendices](#13223-cdi-methods).

# <a name="13-appendices"></a>13. 付録

## <a name="131-payara-micro-command-line-options"></a>13.1 Payara Micro のコマンドライン・オプション

構成オプション | 説明 | 既定値
-- | --- | ---
`--noCluster` | このインスタンスでクラスタリングを無効にする。 | _false_
`--port` | このインスタンスがバインドする HTTP ポート を指定する。 | 8080
`--sslPort` | このインスタンスがバインドする HTTPS ポート を指定する。 | 設定されない場合、HTTPS は無効。
`--mcAddress` | このインスタンスが属する Hazelcast クラスタのマルチキャスト・グループを指定する | 224.2.2.4
`--mcPort` | クラスタのマルチキャスト・ポートを指定する。 | 2904
`--startPort` | クラスタのリスン開始ポート番号を指定する。 | 5900
`--name` | インスタンス名を指定する。 | 生成された UUID。
`--rootDir` | 構成ディレクトリのルートを指定する。再起動時に構成情報を保存する。 | 設定されない場合は値が設定されず、一時ディレクトリが使用される。
`--deploymentDir` | Sets a directory which will be scanned for WAR files for auto-deployment. | 設定されない場合は値が設定されず、使用されることもない。
`--deploy` | デプロイする WAR ファイル (パス文字列) を指定する。 | 設定されない場合は値が設定されず、使用されることもない。
`--domainConfig` | 代替の domain.xml ファイルでサーバー構成を上書きする。 | 設定されない場合は Payara Micro に含まれる domain.xml が使用される。
`--minHttpThreads` | HTTP スレッド・プールのスレッド最小値を設定する。 | 10
`--maxHttpThreads` | HTTP スレッド・プールのスレッド最大値を設定する。 | 10
`--hzConfigFile` | Sets the Hazelcast configuration file to use for overriding the in-built Hazelcast cluster configuration. | if not set, the in-built Hazelcast configuration file is used.
`--autoBindHttp` | Enables auto-binding for the HTTP port | _false_
`--autoBindSsl` | Enables auto-binding for the HTTPS port | _false_
`--autoBindRange` | Sets the range for HTTP and HTTPS port auto-binding. | 5
`--help` | 構成オプションを表示する。 | 設定されない場合はこのオプションは使用されない (訳注: ヘルプは表示されない)

## <a name="132-payara-micro-api"></a>13.2 Payara Micro API
このセクションには Payara Micro API に関するドキュメントが含まれます。

### <a name="1321-configuration-methods"></a>13.2.1 構成メソッド
このセクションでは Payara Micro API のインスタンス構成メソッドについて解説します。

構成オペランド | 説明 | 取得メソッド | 設定メソッド | 既定値 | 対応するコマンドライン
--- | --- | --- | --- | --- | ---
Alternate Domain XML | 既定のサーバー構成をオーバーライドする domain.xml を取得または設定する。 | `File getAlternateDomainXML()` | ` PayaraMicro setAlternateDomainXML(File alternateDomainXML)` | `null` | `--domainConfig`
Cluster Multicast Group | このインスタンスが属するクラスタのマルチキャスト・グループを取得または設定する。 | `String getClusterMulticastGroup()` | `Payara Micro setClusterMulticastGroup(String hzMulticastGroup)` | `null` (インスタンスから既定の domain.xml の値を読み出せない場合は既定値 224.2.2.4 が設定される) | `--mcAddress`
Cluster Port | クラスタのマルチキャスト・ポートを取得または設定する。 | `int getClusterPort()` | `Payara Micro setClusterPort(int hzPort)` | -2147483648 (MIN_VALUE) (インスタンスから既定の domain.xml の値を読み出せない場合は既定値 2904 が設定される) | `--mcPort`
Cluster Start Port | Payara Micro インスタンスがクラスタ接続を開始するときのポート番号を取得または設定する。 | `int getClusterStartPort()` | `Payara Micro setClusterStartPort(int hzStartPort)` | -2147483648 (MIN_VALUE) (インスタンスから読み出せない場合は既定値の 5900 が設定される) | `--startPort`
Deployment Directory | デプロイするアーカイブをスキャンするディレクトリを取得または設定する。 | `File getDeploymentDir()` | `Payara Micro setDeploymentDir(File deploymentRoot)` | `null` | `--deploymentDir`
HTTP Port | インスタンスがバインドする HTTP ポートを取得または設定する。 | `int getHttpPort()` | `Payara Micro setHttpPort(int httpPort)` | -2147483648 (MIN_VALUE) (インスタンスから既定の domain.xml の値を読み出せない場合は既定値 8080 が設定される) | `--port`
Instance Name | インスタンス名を取得または設定する。 | `String getInstanceName()` | `PayaraMicro setInstanceName(String instanceName)` | Generated Universally Unique Identifier. | `--name`
Maximum HTTP Threads | HTTP スレッド・プールのスレッド最大値を取得または設定する。 | `int getMaxHttpThreads()` | `Payara Micro setMaxHttpThreads(int maxHttpThreads)` | -2147483648 (MIN_VALUE) (インスタンスから既定の domain.xml の値を読み出せない場合は既定値 10 が設定される) | `--maxHttpThreads`
Minimum HTTP Threads | HTTP スレッド・プールのスレッド最小値を取得または設定する。 | `int getMinHttpThreads()` | `Payara Micro setMinHttpThreads(int minHttpThreads)` | -2147483648 (MIN_VALUE) (インスタンスから既定の domain.xml の値を読み出せない場合は既定値 10 が設定される) | `--minHttpThreads`
Root Directory | 構成ディレクトリのルートを取得または設定する。 | `File getRootDir()` | `Payara Micro setRootDir(File rootDir)` | `null` | `--rootDir`
HTTPS Port | インスタンスがバインドする HTTPS ポートを取得または設定する。手動で設定しない場合、HTTPS ポートはバインドされない。 | `int getSslPort()` | `PayaraMicro setSslPort(int sslPort)` | -2147483648 (MIN_VALUE) (インスタンスから既定の domain.xml の値を読み出せない場合は既定値 8443 が設定される) | `--sslPort`
No Clustering | インスタンスが属するクラスタが有効かどうかを取得または設定する。 | `boolean isNoCluster()` | `PayaraMicro setNoCluster(boolean noCluster)` | _false_ | 
HTTP Auto-Binding | Enables or Disables auto-binding of the HTTP port for an instance. | `boolean getHttpAutoBind()` | `PayaraMicro setHttpAutoBind(boolean httpAutoBind)` | _false_ | `--autoBindHttp`
HTTPS Auto-Binding | Enables or Disables auto-binding of the HTTPS port for an instance. | `boolean getSslAutoBind()` | `PayaraMicro setSslAutoBind(boolean sslAutoBind)` | _false_ | `--autoBindSsl`
Auto-Bind Range | Sets the range for HTTP and HTTPS port auto-binding. | `int getAutoBindRange()` | `PayaraMicro setAutoBindRange(int autoBindRange)` | 5 | `--autoBindRange`

### <a name="1322-operation-methods"></a>13.2.2 操作メソッド
このセクションでは Payara Micro インスタンスを操作するその他の Payara Micro API のメソッドについて解説します。

#### <a name="13221-deployment-methods"></a>13.2.2.1 デプロイメソッド
このセクションでは Payara Micro インスタンスにアプリケーションをデプロイするためのメソッドについて解説します。

##### <a name="132211-payaramicroclass-methods"></a>13.2.2.1.1 PayaraMicro クラスのメソッド
メソッド | 説明 | 既定値 | 対応するコマンドライン
--- | --- | --- | ---
`PayaraMicro addDeployment(String pathToWar)` | `pathToWar` パラメータで示されたファイルを見つけ、インスタンス起動時にデプロイするファイルの一覧に追加する。 | N/A | `--deploy`
`PayaraMicro addDeploymentFile(File file)` | `file` パラメータで示されたファイル (複数の場合あり) を見つけ、インスタンス起動時にデプロイするファイルとする。 | N/A | `--deploy`

##### <a name="132212-payaramicroruntimeclass-methods"></a>13.2.2.1.2 PayaraMicroRuntime クラスのメソッド
メソッド | 説明
--- | ---
`boolean deploy(String name, InputStream is)` | Deploys an application from an InputStream with the name specified.
`boolean deploy(File war)` | Deploys the application located at the _war_ parameter path.

#### <a name="13222-setup-and-shutdown-methods"></a>13.2.2.2 起動・停止メソッド
このセクションでは Payara Micro インスタンスの設定メソッドについて解説します。

##### <a name="132221-payaramicroclass-methods"></a>13.2.2.2.1 PayaraMicro クラスのメソッド
メソッド | 説明
--- | ---
`PayaraMicroRuntime bootStrap() throws BootstrapException` | 設定された構成パラメータをチェックし、Payara Micro インスタンスを起動する。
`PayaraMicro getInstance()` | Payara Micro サーバーのシングルトン・インスタンスを取得する。インスタンスが作成されていない場合には新規作成する。
`PayaraMicro getInstance(boolean create)` | Payara Micro サーバーのシングルトン・インスタンスを取得する。インスタンスが作成されておらず、かつ `create` が true に設定されていた場合には新規作成し、それ以外は _null_ を返す。
`void shutdown() throws BootstrapException` | Payara Micro インスタンスを停止・シャットダウンする。

##### <a name="132222-payaramicroruntimeclass-methods"></a>13.2.2.2.2 PayaraMicroRuntime クラスのメソッド
メソッド | 説明
--- | ---
`void shutdown() throws BootstrapException` | Payara Micro インスタンスを停止・シャットダウンする。

#### <a name="13223-cdi-methods"></a>13.2.2.3 CDI メソッド
このセクションではインスタンス実行中に CDI イベントを起動するメソッドについて解説します。

メソッド | 説明
--- | ---
`void addCDIEventListener(CDIEventListener listener)` | Adds a CDI Event Listener.
`void removeCDIEventListener(CDIEventListener listener)` | Removes a CDI Event Listener.
`void addClusterListener(PayaraClusterListener listener)` | Adds a Cluster Listener.
`void removeClusterListener(PayaraClusterListener listener)` | Removes a Cluster Listener.
`void publishCDIEvent(PayaraClusteredCDIEvent event)` | Publishes a CDI Event.

#### <a name="13224-run-methods"></a>13.2.2.4 実行メソッド
このセクションではブート済のインスタンスで使用できる _asadmin_ コマンドまたは _Callable_ オブジェクトの実行メソッドについて解説します。

メソッド | 説明
--- | ---
`Map<InstanceDescriptor, Future<ClusterCommandResult>> run (String command, String... args )` | Runs an asadmin command on all members of a Payara Micro Cluster.
`Map<InstanceDescriptor, Future<ClusterCommandResult>> run (Collection<InstanceDescriptor> members, String command, String... args )` | Runs an asadmin command on specified members of a Payara Micro Cluster.
`<T extends Serializable> Map<InstanceDescriptor, Future<T>> run (Callable<T> callable)` | Runs a Callable object on all members of a Payara Micro Cluster.
`<T extends Serializable> Map<InstanceDescriptor, Future<T>> run (Collection<InstanceDescriptor> members, Callable<T> callable)` | Runs a Callable object on specified members of a Payara Micro Cluster.

#### <a name="13225-get-methods"></a>13.2.2.5 取得メソッド
このセクションでは起動中の Payara Micro インスタンスの情報を取得するメソッドについて解説します。ブート前のインスタンスに対する _Get_ メソッドについては、[構成メソッドのセクション](#1321-configuration-methods) を参照してください。

メソッド | 説明
--- | ---
`Collection<InstanceDescriptor> getClusteredPayaras()` | Returns a collection of instance descriptors for all the Payara Micros instances in a cluster.
`Collection<String> getDeployedApplicationNames()` | Returns the names of the deployed applications.
`String getInstanceName()` | Returns the instance name.
`InstanceDescriptor getLocalDescriptor()` | Returns the instance descriptor of the instance the method is run on.
