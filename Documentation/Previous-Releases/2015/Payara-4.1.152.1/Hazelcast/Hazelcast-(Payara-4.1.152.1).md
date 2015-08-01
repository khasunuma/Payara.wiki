# 目次
* [1. 概要](#1-overview)
* [2. ドキュメント規約](#2-documentation-conventions)
* [3. Hazelcast の有効化](#3-enabling-hazelcast)
  * [3.1 Hazelcast を管理コンソールから有効にする](#31-enabling-hazelcast-through-the-admin-console)
  * [3.2 Hazelcast を asadmin から有効にする](#32-enabling-hazelcast-using-asadmin)
  * [3.3 Hazelcast の有効化設定を domain.xml に記述する](#33-enabling-hazelcast-in-the-domainxml-file)
* [4. Hazelcast の構成](#4-configuring-hazelcast)
  * [4.1 Hazelcast を管理コンソールで構成する](#41-configuring-hazelcast-with-the-admin-console)
  * [4.2 Hazelcast を asadmin で構成する](#42-configuring-hazelcast-using-asadmin)
  * [4.3 Hazelcast の構成を domain.xml に記述する](#43-configuring-hazelcast-in-the-domainxml-file)
* [5. Hazelcast アプリケーションから使用する](#5-using-hazelcast-in-your-applications)
  * [5.1 Accessing the JNDI registered Hazelcast Instance](#51-accessing-the-jndi-registered-hazelcast-instance)
  * [5.2 Accessing the JSR107 Caching Provider and Cache Manager](#52-accessing-the-jsr107-caching-provider-and-cache-manager)
    * [5.2.1 アノテーションを使用する場合](#521-using-annotations)
* [6. Hazelcast を Web または EJB コンテナの永続化に使用する](#6-using-hazelcast-for-the-web-and-ejb-container-persistence)
  * [6.1 管理コンソールを用いて Hazelcast を永続化プロバイダとして設定する](#61-setting-hazelcast-as-the-persistence-provider-through-the-admin-console)
    * [6.1.1 Web コンテナの場合](#611-for-the-web-container)
    * [6.1.2 EJB コンテナの場合](#612-for-the-ejb-container)
  * [6.2 asadmin を用いて Hazelcast を永続化プロバイダとして設定する](#62-setting-hazelcast-as-the-persistence-provider-using-asadmin)
    * [6.2.1 Web コンテナの場合](#621-for-the-web-container)
    * [6.2.2 EJB コンテナの場合](#622-for-the-ejb-container)
  * [6.3 Hazelcast の構成を domain.xml に記述して永続化プロバイダとして設定する](#63-setting-hazelcast-as-the-persistence-provider-in-the-domainxml-file)
    * [6.3.1 Web コンテナの場合](#631-for-the-web-container)
    * [6.3.2 EJB コンテナの場合](#632-for-the-ejb-container)
* [7. asadmin コマンド](#7-asadmin-commands)
  * [7.1 set-hazelcast-configuration](#71-set-hazelcast-configuration)
  * [7.2 get-hazelcast-configuration](#72-get-hazelcast-configuration)
  * [7.3 list-hazelcast-members](#73-list-hazelcast-members)
  * [7.4 restart-hazelcast](#74-restart-hazelcast)

# <a name="1-overview"> 1. 概要
このページでは、Payara 4.1.152.1 で Hazelcast の機能を利用するための方法を説明します。
Hazelcast はインメモリ・データ・グリッド製品で、Payara Server の Web および EJB のセッション永続化と、JSR107 (JCache) の実装を提供します。

# <a name="2-documentation-conventions"> 2. ドキュメント規約
_${Product-Root}_ - Payara Server ディレクトリのルートで、Payara をインストールした場所への参照となります。<br>
_${Domain}_ - Payara domain 名への参照です。<br>
_${Target}_ - インスタンス名またはクラスタ名への参照です。<br>
`...` - 実際のファイルまたはプログラムで説明に関係のない部分を省略していることを意味します。<br>
_${Cluster-Config}_ - クラスタ構成名への参照です。

# <a name="3-enabling-hazelcast"> 3. Hazelcast の有効化
Payara の既定のドメイン構成では、Hazelcast は有効化されていません。これを有効化するためには、管理コンソール、_asadmin_ コマンド、あるいは _domain.xml_ ファイルの編集を用います。

## <a name="31-enabling-hazelcast-through-the-admin-console"> 3.1 Hazelcast を管理コンソールから有効にする
管理コンソールからの手順は以下の通りです:
* クラスタ、スタンドアロン・インスタンスまたは管理サーバ (_server_) をクリックして、クラスタまたはインスタンスの _General Information_ ページを開きます。
* _Hazelcast_ タブをクリックし、_Hazelcast 構成_ ページを開きます。
* _有効_ ボックスをチェックし、変更を保存します。

## <a name="32-enabling-hazelcast-using-asadmin"> 3.2 Hazelcast を asadmin から有効にする
Hazelcast を有効化あるいは無効化するためには、asadmin の _set-hazelcast-configuration_ コマンドを使用する必要があります。このコマンドは Hazelcast を構成するためにも使用します。詳細については [こちら](#42-configuring-hazelcast-using-asadmin) を参照してください。
このコマンドを実行するには、管理サーバが動作しており、ポート 4848 をリスンしている必要があります (asadmin のユーティリティ・オプション _--port_ で異なるポートを指定している場合を除く)。

`asadmin set-hazelcast-configuration --enabled=true`

特にターゲットを指定しない場合、このコマンドは管理サーバインスタンス上で Hazelcast を有効にします。Hazelcast を他のインスタンスまたはクラスタで有効化するためには、以下のように _--target_ オプションを使用します:

`asadmin set-hazelcast-configuration --enabled=true --target=${Target}`

asadmin コマンドの _dynamic_ オプションは既定では false となっています。そのため、Hazelcast をターゲットとなるインスタンスまたはクラスタを再起動させることなく有効にするためには、_--dynamic=true_ オプションを使用します:

`asadmin set-hazelcast-configuration --enabled=true --dynamic=true` 

## <a name="33-enabling-hazelcast-in-the-domain.xml-file"> Hazelcast の有効化設定を domain.xml に記述する
* まず _domain.xml_ ファイルを任意のテキストエディタで開きます。_domain.xml_ は _${Product\_Root}/glassfish/domains/${Domain}/config/_ 以下にあります。 
* _\<config\>_ タグ (e.g. 管理サーバでは _\<config name="server-config"\>_) 以下から _\<hazelcast-runtime-configuration\>_ タグを探します。その後、以下のように属性 _enabled="true"_ を追加します。  
`<hazelcast-runtime-configuration enabled="true"/>`
  * 注 - もし、一度も起動したことがないドメインの _domain.xml_ を編集する時には、このタグはまだ存在せず、個別に追加しなければならないでしょう。

# <a name="4-configuring-hazelcast"> 4. Hazelcast の構成
Payara Server supports configuring Hazelcast through the Admin Console or _domain.xml_ file, or by using a Hazelcast configuration file. Using a Hazelcast configuration file will cause the settings in the Admin Console and _domain.xml_ file to be ignored, with any parameters not specified in the configuration file reverting to the Hazelcast defaults, even if they are specified in the Admin Console or _domain.xml_ (Note - the Hazelcast defaults are not necessarily the same as the Payara Hazelcast defaults).

## <a name="41-configuring-hazelcast-with-the-admin-console"> 4.1 Hazelcast を管理コンソールで構成する
Navigate to the Hazelcast configuration page as detailed in [Enabling Hazelcast through the Admin Console](#31-enabling-hazelcast-through-the-admin-console):  
* Click on the cluster, standalone instance, or Admin Server instance (_server_) to load the _General Information_ page of the cluster or instance.
* Click on the _Hazelcast_ tab to see the _Hazelcast Configuration_ page.  
From here, the following configuration options are available to you (excluding the _Enabled_ property detailed above):  

| Property                    | Description                                                                                                                          |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Dynamic                     | Determines if the Hazelcast member embedded in Payara will be restarted to apply any changes made                               |
| Override Configuration File | Specifies the Hazelcast configuration file to use. The path specified is relative to the domain config directory.               |
| Start Port                  | Determines the port to start Hazelcast on. If this port is in use, Hazelcast will increment this port until it finds one it can use. |
| Multicast Port              | The multicast port for communications in the Hazelcast cluster.                                                                     |
| Multicast Group             | The multicast group for communications in the Hazelcast cluster.                                                                     |
| JNDI Name                   | The JNDI name to bind the Hazelcast instance to.                                                                                     |

Enter your required values, and click _Save_. Restarting the domain or instance/cluster is not necessary for any changes made to take effect.

## <a name="42-configuring-hazelcast-using-asadmin"> 4.2 Hazelcast を asadmin で構成する
As noted in the [Enabling Hazelcast using Asadmin](#32-enabling-hazelcast-using-asadmin) section, the _set-hazelcast_configuration_ asadmin command is used to both enable/disable Hazelcast, and to configure it. You can pass the _--help_ option to the command to see usage instructions in your terminal. The available configuration options can be found [here](#71-set-hazelcast-configuration).

The following example demonstrates setting all of the options on a cluster called _cluster1_:
  
`asadmin set-hazelcast-configuration --enabled=true --target=cluster1 --dynamic=true -f hazelcast-config.xml --startport=5902 -g 224.2.2.3 --multicastport=6666 -j payara/Hazelcast`  

## <a name="43-configuring-hazelcast-in-the-_domain.xml_-file"> 4.3 Hazelcast の構成を _domain.xml_ に記述する
* _domain.xml_ ファイルを任意のエディタで開き、_${Product\_Root}/glassfish/domains/${Domain}/config/_ 以下を探します。  
* _\<config\>_ (e.g. _\<config name="server-config"\>_ for the Admin Server) タグ以下から _\<hazelcast-runtime-configuration\>_ タグを探し、下記のプロパティのうち必要なものを 1 つまたは複数追加します。

| プロパティ                    | 管理コンソールの表記         | 説明                                                                                                                          |
|------------------------------|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| hazelcast-configuration-file | Override Configuration File | 使用する Hazelcast 構成ファイルを指定します。パスはドメイン構成ディレクトリからの相対パスである必要があります。               |
| start-port                   | Start Port                  | Hazelcast の開始ポートを指定します。もしポートが使用中の場合は、利用可能なポートが見つかるまでポート番号をインクリメントします。 |
| multicast-group              | Multicast Group             | Hazelcast クラスタ内の通信で使用するマルチキャスト・グループ (アドレス) です。                                                                    |
| multicast-port               | Multicast Port              | Hazelcast クラスタ内の通信で使用するマルチキャスト・ポートです。                                                                |
| jndi-name                    | JNDI Name                   | Hazelcast のインスタンスをバインドする JNDI 名です。                                                                                     |

各プロパティの構成例についてはこちらの例をご覧ください。

```XML
<config name="server-config">
    ...  
    <hazelcast-runtime-configuration enabled="true" hazelcast-configuration-file="hazelcast-configuration.xml" start-port="5666" multicast-group"224.2.2.4" jndi-name="payara/Hazelcast1 multicast-port="54328"></hazelcast-runtime-configuration>
    ...  
</config>
```

# <a name="5-using-hazelcast-in-your-applications"> 5. Hazelcast アプリケーションから使用する
以下のセクションでは、Payara に埋め込まれた Hazelcast をアプリケーション内で使用する方法の詳細について説明します。

## <a name="51-accessing-the-JNDI-registered-Hazelcast-instance"> JNDI に登録された Hazelcast インスタンスにアクセスする
既定では、Hazelcast インスタンスの JNDI 名は _payara/Hazelcast_ になっています。ただし、この値は [section 4](#4-configuring-hazelcast) で示した方法により変更することも可能です。

まず、(Hazelcast を使用する) Java クラスで以下のパッケージをインポートします:

```Java
import com.hazelcast.core.HazelcastInstance;
import javax.naming.Context;
import javax.naming.InitialContext;
```

Hazelcast のパッケージをインポートするためには、プロジェクトの _pom.xml_ ファイル (Maven プロジェクトの場合) に Payara の Hazelcast パッケージの依存関係を追加するか、あるいは環境に合わせて Hazelcast の JAR をプロジェクトの依存関係に設定する必要があります (Maven 以外のプロジェクトの場合)。Payara の Hazelcast パッケージを POM の依存関係に追加するには、POM　に以下の依存関係を追加してください。

```Maven_POM
<dependency>
    <groupId>fish.payara.appserver</groupId>
    <artifactId>payara-jsr107</artifactId>
    <version>4.1</version>
    <type>jar</type>
    <scope>provided</scope>
</dependency>
```

The Hazelcast JAR (for non-Maven projects), can either be downloaded from the [Hazelcast website](http://hazelcast.org/download/), or you can make use of the JAR packaged with Payara. The JAR packaged with Payara can be found at _${Product-Root}/glassfish/modules/hazelcast.jar_.  

The following will initialise a _HazelcastInstance_ variable with the instance embedded in Payara:

```Java
Context ctx = new InitialContext();  
HazelcastInstance instance = (HazelcastInstace) ctx.lookup("payara/Hazelcast");  
```

You will have to wrap this in a try-catch clause, or throw the _Naming Exception_ that this could generate.  

## <a name="52-accessing-the-jsr107-caching-provider-and-cache-manager"> JSR107 Caching Provider and Cache Manager にアクセスする
To create a Cache, you will need a _CachingProvider_ and _CacheManager_. The embedded Hazelcast member in Payara has a _CachingProvider_ and _CacheManager_ registered to JNDI, so you do not have to create your own. To access them, import the following classes and initialise two variables like so:

```Java
import javax.cache.spi.CachingProvider;
import javax.cache.CacheManager;
...
Context ctx = new InitialContext();
CachingProvider provider = (CachingProvider) ctx.lookup("payara/CachingProvider");
CacheManager manager = (CacheManager) ctx.lookup("payara/CacheManager");
```

### <a name="521-using-annotations"> 5.2.1 アノテーションを使用する
You can also use Java annotations to access and use the _CachingProvider_ and _CacheManager_ embedded in Payara. Inject them into your application with CDI (note, your war or jar must be an implicit or explicit bean archive i.e. contains a CDI Bean with a bean defining annotation, an EJB Session Bean or a beans.xml file):

```Java
import javax.cache.CacheManager;
import javax.cache.spi.CachingProvider;
import javax.inject.Inject;
...
@Inject 
CacheManager manager;
@Inject
CachingProvider provider;
```

# <a name="6-using-hazelcast-for-the-web-and-ejb-container-persistence"> 6. Hazelcast を Web または EJB コンテナの永続化に使用する
You can use Hazelcast as the persistence provider for the Web and EJB Container in a cluster. Hazelcast must be enabled for this to work, which is detailed in [section 3](#3-enabling-hazelcast) (Note, even if Hazelcast is not enabled, you will still be able to select Hazelcast as the persistence provider; the persistence will fail in these circumstances).  

## <a name="61-setting-hazelcast-as-the-persistence-provider-through-the-admin-console"> 6.1 管理コンソールを用いて Hazelcast を永続化プロバイダとして設定する
Hazelcast を永続化プロバイダとして使用したい場合は、左側のパネルの構成以下でクラスタ構成を展開し、さらに _Availability Service_ をクリックします。

### <a name="611-for-the-web-container"> 6.1.1 Web コンテナの場合
Hazelcast を Web コンテナの永続化プロバイダとして設定するには、以下の手順を実行します:
* _Web Container Availability_ タブに移動します。
* _永続化形式_ ドロップダウン・メニューを展開し、_hazelcast_ を選択します。
* 変更を保存します。

### <a name="612-for-the-ejb-container"> 6.1.2 EJB コンテナの場合
Hazelcast を EJB コンテナの永続化プロバイダとして設定するには、以下の手順を実行します:
* _EJB Container Availability_ タブに移動します。
* _HA 永続化形式_ ドロップダウン・メニューを展開し、_hazelcast_ を選択します。
* 変更を保存します。

## <a name="62-setting-hazelcast-as-the-persistence-provider-using-asadmin"> 6.2 asadmin を用いて Hazelcast を永続化プロバイダとして設定する
_asadmin_ を用いて永続化プロバイダを構成するには、_set_ コマンドを使用する必要があります。

### <a name="621-for-the-web-container"> 6.2.1 Web コンテナの場合
Hazelcast に Web コンテナの永続化プロバイダを構成するには、以下のコマンドを実行します。
`asadmin set ${Cluster-Config}.availability-service.web-container-availability.persistence-type=hazelcast`

### <a name="622-for-the-ejb-container"> 6.2.2 EJB コンテナの場合
Hazelcast に EJB コンテナの永続化プロバイダを構成するには、以下のコマンドを実行します。
`asadmin set ${Cluster-Config}.availability-service.ejb-container-availability.sfsb-ha-persistence-type=hazelcast`

## <a name="63-setting-hazelcast-as-the-persistence-provider-in-the-domain.xml-file"> 6.3 Hazelcast の構成を domain.xml に記述して永続化プロバイダとして設定する
_domain.xml_ ファイル経由で永続化プロバイダを構成するには、クラスタ構成の _availability-service_ 設定を編集する必要があります。

### <a name="631-for-the-web-container"> 6.3.1 Web コンテナの場合
Hazelcast を Web コンテナの永続化プロバイダとして設定します。_domain.xml_ は下記のように編集します。

```XML
<config name="${Cluster-Config}">
    ...
    <availability-service>
        ...
        <web-container-availability persistence-type="hazelcast"></web-container-availability>
        ...
    </availability-service>
    ...
</config>
```

### <a name="632-for-the-ejb-container"> 6.3.2 EJB コンテナの場合
Hazelcast を EJB コンテナの永続化プロバイダとして設定します。_domain.xml_ は下記のように編集します。

```XML
<config name="${Cluster-Config}">
    ...
    <availability-service>
        ...
        <ejb-container-availability sfsb-ha-persistence-type="hazelcast"></ejb-container-availability>
        ...
    </availability-service>
    ...
</config>
```

# 7. <a name="7-asadmin-commands"> 7. asadmin コマンド

## <a name="71-set-hazelcast-configuration"> 7.1 set-hazelcast-configuration
埋め込み Hazelcast メンバーの有効化または無効化を行います。このコマンドを実行するには管理サーバーが動作している必要があります。

| オプション | ショートカット | 説明 | 既定値 | 必須 |
|------------------------------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------|-----------|
| --enabled |  | 埋め込み Hazelcast メンバーの有効または無効のいずれかを設定する (false: 無効)。 | false | Yes |
| --target |  | 構成対象のインスタンスまたはクラスタ | server | No |
| --dynamic |  | 埋め込み Hazelcast メンバーの動的な停止および起動の有効化または無効化 | false | No |
| --hazelcastconfigurationfile | -f | 使用する Hazelcast 構成ファイル。パスはドメイン構成ディレクトリからの相対パス (_${Product\-Root}/glassfish/domains/${Domain}/config/_) で指定する。このオプションが有効な Hazelcast 構成ファイルを指し示す場合は、他のすべての設定項目の値は無視される。Hazelcast 構成ファイルにて指定されないオプションが存在する場合には Hazelcast の既定値が使用される。 | hazelcast-config.xml | No |
| --startport |  | Hazelcast 起動時のポート。このポートが使用中の場合、有効なポートが見つかるまでポート番号をインクリメントする。 | 5900 | No |
| --multicastgroup | -g | Hazelcast インスタンス内の通信で使用されるマルチキャスト・グループ (アドレス)。 | 224.2.2.3 | No |
| --multicastport |  | Hazelcast インスタンス内の通信で使用されるマルチキャスト・ポート。 | 54327 | No |
| --jndiname | -j | Hazelcast インスタンスがバインドされる JNDI 名。 | payara/Hazelcast | No |

例:  
`asadmin set-hazelcast-configuration --enabled=true --target=cluster1 --dynamic=true -f hazelcast-config.xml --startport=5902 -g 224.2.2.3 --multicastport=6666 -j payara/Hazelcast`

## <a name="72-get-hazelcast-configuration"> 7.2 get-hazelcast-configuration
埋め込み Hazelcast メンバーの構成を取得します。このコマンドを実行するには管理サーバーが動作している必要があります。

| オプション | ショートカット | 説明 | 既定値 | 必須 |
|----------|----------|----------------------------------------------------------------|---------|-----------|
| --target |  | Hazelcast 構成を取得するインスタンスまたはクラスタ。 | server | No |

Example:  
`asadmin get-hazelcast-configuration --target=server`

## 7.3 <a name="73-list-hazelcast-members"> list-hazelcast-members
アクティブな Hazelcast インスタンスとクラスタを一覧表示します。このコマンドを実行するには管理サーバーが動作している必要があります。

| オプション | ショートカット | 説明 | 既定値 | 必須 |
|----------|----------|----------------------------------------------------------------|---------|-----------|
| --target |  | Hazelcast 構成を取得するインスタンスまたはクラスタ。 | server | No |

例:  
`asadmin list-hazelcast-members --target=server`

## <a name="74-restart-hazelcast"> 7.4 restart-hazelcast
サーバーまたはクラスタに設定された Hazelcast インスタンスを再起動します。このコマンドを実行するには管理サーバーが動作している必要があります。

| オプション | ショートカット | 説明 | 既定値 | 必須 |
|----------|----------|----------------------------------------------------------------|---------|-----------|
| --target |  | Hazelcast 構成を取得するインスタンスまたはクラスタ。 | server | No |

例:  
`asadmin restart-hazelcast --target=server`