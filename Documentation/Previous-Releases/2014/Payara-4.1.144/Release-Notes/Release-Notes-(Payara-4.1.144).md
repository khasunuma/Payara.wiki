# 機能の強化

Payara 4.1.144 は JBatch の Derby スキーマ のサポート (GlassFish-21041) を含む形で出荷しています。これは管理コンソールの サーバー(管理サーバー) > バッチ > 構成 にあります。

また、Tyrus がバージョン 1.8.3 にアップデートされています。

# Bug Fixes

Payara 4.1.144 は GlassFish 4.1 からビルドしています。すべてのバグフィックスと機能強化はこちらです。GlassFish 4.1 のリリースノートは[こちら](https://glassfish.java.net/docs/4.1/release-notes.pdf)になります。

In addition to the fixes incorporated into GlassFish 4.1, Payara 4.1.144 also has the following additional bug fixes:
GlassFish 4.1 に含まれるバグフィックスに加えて、Payara 4.1.144 ではさらに以下のバグフィックスを行っています。

* GlassFish-21242 - Glassfish throws NPE with System.out.println(null)
* GlassFish-21018 - set-batch-runtime-configuration change not reflected in admin gui
* GlassFish-21138 - After editing Availability service in configurations domain.xml corrupted
* GlassFish-20610 - Fix spurious log messages on boot of AMX
* GlassFish-21239 - Monitoring is not displayed in the console if the administrator password is not blank
* GlassFish-20718 - Write to System Log option do not send log on localhost udp port 514
* GlassFish-21175 - Glassfish Hang when Timer application configured with XA Datasource
* GlassFish-21098 - GlassFish 4.x can't be built using jdk8
* GlassFish-21159 - X-PoweredBy sent even when disabled in the console
* GlassFish-20895 - @ForeignKey creates wrong ALTER TABLE statement