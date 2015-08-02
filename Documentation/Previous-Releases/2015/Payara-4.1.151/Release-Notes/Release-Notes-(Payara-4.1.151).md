# リリース・ハイライト
JBatch がバージョン 1.0.1-b04 にアップデートされ、MySQL、PostgreSQL、Oracle および DB2 を永続化マネージャーとして使用できるようになりました。また、Hazelcast 3.4 が実装され、Web セッションのクラスターと JSR 107 の機能を提供可能になりました。  

また、多言語版 (ml) ディストリビューションを提供し、これらには GlassFish からの L10N パッケージが含まれています。  

_Note – 管理コンソールの Hazelcast 構成ページのように独自で追加したものにはこれらの翻訳は含まれていません。インターネット翻訳を用いることによる誤訳を避けたいと考えているからです。_

# アップデートされたモジュール
このセクションでは前回のリリース (4.1.144) からアップデートされたモジュールについて示します。
* Jersey 2.15
* Tyrus 1.9
* JSTL-Impl 1.2.4
* Mojarra 2.2.9
* Weld 2.2.7
* Javax Batch API 1.0.1-b01
* JBatch Container 1.0.1-b04
* JBatch SPI 1.0.1-b04
* Grizzly 2.3.18
* HK2 2.4.0-b08
* HK2 Plugin 2.4.0-b08
* Jackson 2.5.0
* Jettison 1.3.7
* Shoal 1.6.22
* Metro – 2.3.2-b608
* JAXB-API – 2.2.13-b141020.1521
* JAXB – 2.2.12-b141219.1637

# 新規に追加されたモジュール
* Hazelcast 3.4

# 機能強化
このセクションでは、GitHub Issues で機能強化 (enhancements) とマークされたもののうち今回のリリースで実装されたものを示します。リンクを辿ることで該当する Issues を参照することができます。
* 25 – Disable SSLv3 in default domain template
* 28 – Integrate Hazelcast as JSR107 provider
* 29 – Integrate Hazelcast as a clustered web session store
* 80 – Integrate MySQL persistence manager into JBatch
* 81 – Integrate Oracle persistence manager into JBatch
* 82 – Integrate PostgreSQL persistence manager into JBatch
* 83 – Integrate DB2 persistence manager into JBatch
* 86 – Integrate different persistence managers into GF-batch-connector
* 111 – Allow Blank Schema for JBatch
* 149 – Update underlying specification implementations

# 修正された課題
このセクションでは、GitHub Issues でバグ (bugs) とマークされたもののうち今回のリリースで実装されたものを示します。リンクを辿ることで該当する Issues を参照することができます。
* 45 – Glassfish 21148 - fixed bug in SSO clustered session management
* 46 – Glassfish 21219
* 47 – GLASSFISH-21146 Fixed NPE in log
* 53 – Merge Patched Grizzly jar into build
* 68 – Merge Fix for GLASSFISH-21251
* 70 – Merge Fix for GLASSFISH-21007
* 76 – Upgrade Weld to 2.2.4.Final or newer
* 79 – Merge fix for GLASSFISH-21261
* 84 – Fix XForwarded-Proto GLASSFISH-20842
* 85 - Create Fix for https://java.net/jira/browse/GLASSFISH-21249
* 101 – Force early creation of static transaction manager to fix GLASSFISH-21175
* 114 – Fix GLASSFISH-21265
* 120 – Fix GLASSFISH-20994
* 122 – JDBC Monitoring MBeans not working in JConsole
* 127 – Further MBeans are broken GLASSFISH-21276
* 131 – Java EE 7 Sample Chunk CSV Database Test Fails
* 141 – Fix GLASSFISH-21017
* 180 – Fix GLASSFISH-21125