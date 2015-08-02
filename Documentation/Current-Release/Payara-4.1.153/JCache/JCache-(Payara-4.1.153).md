# 目次
* [1. 概要](#1-overview)
* [2. ドキュメント規約](#2-documentation-conventions)
* [3. アプリケーションで JCache を使用するには](#3-using-jcache-in-your-applications)
  * [3.1 JSR 107 CachingProvider および CacheManager へのアクセス](#31-accessing-the-jsr107-caching-provider-and-cache-manager)
    * [3.1.1 インジェクションの利用](#311-using-injection)
  * [3.2 インジェクションを利用したキャッシュの作成](#32-creating-a-cache-using-injection)
    * [3.2.1 インジェクションを利用したカスタム・キャッシュの作成](#321-creating-a-custom-cache-using-injection)
  * [3.3 JCache アノテーションの使い方](#33-using-jcache-annotations)
* [4. 付録](#4-appendices)
  * [4.1 NamedCache アノテーション](#41-namedcache-annotation)


# <a name="1-overview"></a>1. 概要
このページでは Payara 4.1.153 の JCache 機能の使い方について説明します。
Payara の JSR 107 (JCache) 実装は Hazelcast です。 

# <a name="2-documentation-conventions"></a>2. ドキュメント規約
このドキュメント全体で、パスの表現はすべて Unix/Linux ファイル・パス構造 (スラッシュ前置) を使用します。 

# <a name="3-using-jcache-in-your-applications"></a>3. アプリケーションで JCache をしようするには
以下のセクションでは JCache へのアクセス方法と使用方法をコードを交えて説明します。

## <a name="31-accessing-the-jsr107-caching-provider-and-cache-manager"></a>3.1 JSR 107 CachingProvider および CacheManager へのアクセス
[Cache](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/Cache.html) を作成するには、[CachingProvider](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/spi/CachingProvider.html) と [CacheManager](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/CacheManager.html) が必要です。Payara の埋め込み Hazelcast には [CachingProvider](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/spi/CachingProvider.html) と [CacheManager](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/CacheManager.html) が JNDI で登録されており、これらを新たに作成する必要はありません。これらにアクセスするには、以下のようにいくつかのクラスをインポートし、2 つの変数を初期化します:

```Java
import javax.cache.spi.CachingProvider;
import javax.cache.CacheManager;
...
Context ctx = new InitialContext();
CachingProvider provider = (CachingProvider) ctx.lookup("payara/CachingProvider");
CacheManager manager = (CacheManager) ctx.lookup("payara/CacheManager");
```

### <a name="311-using-injection"></a>インジェクションの利用
Payara に埋め込まれた [CachingProvider](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/spi/CachingProvider.html) と [CacheManager](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/CacheManager.html) へアクセスするには、インジェクションを利用することも可能です。アプリケーションへのインジェクションは以下のように行います (注: war または jar は暗黙的または明示的に Bean Archive でなけければなりません。すなわち、Bean Definition アノテーションをふかした CDI Bean、EJB セッション Bean または beans.xml ファイルのいずれかが含まれている必要があります):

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

## <a name="32-creating-a-cache-using-injection"></a>3.2 インジェクションを利用したキャッシュの作成
キャッシュの作成には [CacheManager](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/CacheManager.html) の [`getCache`](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/CacheManager.html#getCache%28java.lang.String,%20java.lang.Class,%20java.lang.Class%29) メソッド呼び出しか、またはインジェクションを利用することができます。インジェクションを利用してキャッシュを作成するには前述の Caching Provider と Cache Manager を使用します。

インジェクションを利用したキャッシュの作成は以下のように行います:

```Java
import javax.inject.Inject;
import javax.cache.Cache;
...
@Inject
Cache cache;
```

このキャッシュの名前はクラスの別名となります。この方法によるキャッシュの作成は JMX の統計と管理が有効になります。

### <a name="321-creating-a-custom-cache-using-injection"></a>3.2.1 インジェクションを利用したカスタム・キャッシュの作成
インジェクションを利用したキャッシュの作成時に名前やその他の属性を設定することも可能で、その場合は `@NamedCache` アノテーションを使用します。

キャッシュの作成時にカスタム値としてカンマ区切りのリストを `NamedCache` アノテーションのパラメータとして設定することもできます。

例えば、キャッシュをカスタム名と JMX 管理を有効にしてインジェクトする場合には以下のようにします:

```Java
import fish.payara.cdi.jsr107.impl.NamedCache;
import javax.inject.Inject;
import javax.cache.Cache;
...
@NamedCache(cacheName = "custom", managementEnabled = true)
@Inject
Cache cache;
```

パラメータの完全な配列に関しては [付録](#4-appendices) セクションの [NamedCache](#41-namedcache-annotation) を参照してください。

## 3.3 <a name="33-using-jcache-annotations"></a>JCache アノテーションの使い方
Payara で JCache アノテーションのすべてを利用できるようにするためには、インターセプターを実装する必要があります。
該当する JCache アノテーションは以下の通りです:

* [@CachePut](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CachePut.html) - 特定のキーと値の組をキャッシュへ Put する。
* [@CacheRemove](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheRemove.html) - 特定のキーと値の組をキャッシュから削除する。
* [@CacheResult](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheResult.html) - 特定のキーを持つ値を取得する。
* [@CacheRemoveAll](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheRemoveAll.html) - すべてのキーと値の組をキャッシュから削除する。
* [@CacheDefaults](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheDefaults.html) - CacheResult、CachePut、CacheRemove、CacheRemoveAll のクラスレベルでのデフォルト構成を許可する。
* [@CacheKey](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheKey.html) - メソッド引数がキャッシュのキーであるとマークする。
* [@CacheValue](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheValue.html) - メソッド引数がキャッシュの値であるとマークする。

# <a name="4-appendices"></a>4. 付録

## <a name="41-namedcache-annotation"></a>4.1 NamedCache アノテーション

構成オプション | 説明 | 既定値
--- | --- | ---
`String cacheName` | キャッシュ名を設定する。 | インジェクトされるキャッシュから受け取るクラス別名
`Class keyClass` | クラスのキャッシュ・キーを設定する。 | _Object.class_
`Class valueClass` | クラスのキャッシュ値を設定する。 | _Object.class_
`boolean statisticsEnabled` | JMX 統計を有効化または無効化する。 | _false_
`boolean managementEnabled` | JMX 管理を有効化または無効化する。 | _false_
`boolean readThrough` | 読み取りキャッシュを有効化または無効化する。true が設定された場合は _CacheLoader_ ファクトリ・クラスを指定しなければならない。 | _false_
`boolean writeThrough` | 書き込みキャッシュを有効化または無効化する。true が設定された場合は _CacheWriter_ ファクトリ・クラスを指定しなければならない。 | _false_
`Class cacheLoaderFactoryClass` | [CacheLoader](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/integration/CacheLoader.html) ファクトリ・クラスにキャッシュを追加する。 | 指定されない場合にはこのオプションは使用されない。
`Class cacheWriterFactoryClass` | [CacheWriter](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/integration/CacheWriter.html) ファクトリ・クラスにキャッシュを追加する。 | 指定されない場合にはこのオプションは使用されない。
`Class expiryPolicyFactoryClass` | [ExpiryPolicy](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/expiry/ExpiryPolicy.html) ファクトリ・クラスにキャッシュを追加する。 | 指定されない場合にはこのオプションは使用されない。
