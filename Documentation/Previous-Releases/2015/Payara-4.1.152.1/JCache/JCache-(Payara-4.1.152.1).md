# 目次
* [1. 概要](#1-overview)
* [2. ドキュメント規約](#2-documentation-conventions)
* [3. アプリケーションで JCache をしようするには](#3-using-jcache-in-your-applications)
  * [3.1 JSR 107 CachingProvider および CacheManager へのアクセス](#31-accessing-the-jsr107-caching-provider-and-cache-manager)
    * [3.1.1 インジェクションの利用](#311-using-injection)
  * [3.2 JCache アノテーションの使い方](#32-using-jcache-annotations)


# <a name="1-overview"></a>1. 概要
このページでは Payara 4.1.152.1 の JCache 機能の使い方について説明します。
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

## 3.2 <a name="32-using-jcache-annotations"></a>JCache アノテーションの使い方
Payara で JCache アノテーションのすべてを利用できるようにするためには、インターセプターを実装する必要があります。
該当する JCache アノテーションは以下の通りです:

* [@CachePut](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CachePut.html) - 特定のキーと値の組をキャッシュへ Put する。
* [@CacheRemove](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheRemove.html) - 特定のキーと値の組をキャッシュから削除する。
* [@CacheResult](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheResult.html) - 特定のキーを持つ値を取得する。
* [@CacheRemoveAll](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheRemoveAll.html) - すべてのキーと値の組をキャッシュから削除する。
* [@CacheDefaults](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheDefaults.html) - CacheResult、CachePut、CacheRemove、CacheRemoveAll のクラスレベルでのデフォルト構成を許可する。
* [@CacheKey](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheKey.html) - メソッド引数がキャッシュのキーであるとマークする。
* [@CacheValue](https://ignite.incubator.apache.org/jcache/1.0.0/javadoc/javax/cache/annotation/CacheValue.html) - メソッド引数がキャッシュの値であるとマークする。
