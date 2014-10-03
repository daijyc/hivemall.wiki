Prerequisite
============

* Hive v0.11 or later
* [hivemall-with-dependencies.jar](https://github.com/myui/hivemall/raw/master/target/hivemall-with-dependencies.jar)
* ~~[hivemall.jar](https://github.com/myui/hivemall/blob/branch-0.2/target/hivemall.jar)~~
* [define-all.hive](https://github.com/myui/hivemall/tree/master/scripts/ddl/define-all.hive)

Installation
============

```sql
$ hive

-- add jar /tmp/hivemall.jar; -- hivemall v0.2 or before
add jar /tmp/hivemall-with-dependencies.jar; -- hivemall v0.3 or later
source /tmp/define-all.hive;
```

That's all :-)

_You can find a brief introduction to Hivemall in [this slide](http://www.slideshare.net/myui/hivemall-hadoop-summit-2014-san-jose)._

Automatic UDF setup
===================

Specify the above setup commands in _$HOME/.hiverc_.

Hive CLI automatically load UDFs for the session. Get details in [Hive's manual](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Cli#LanguageManualCli-ThehivercFile).
[Hiveserver2](https://cwiki.apache.org/confluence/display/Hive/Setting+Up+HiveServer2) also loads the global _$HIVE_CONF_DIR/.hiverc_ file since [Hive v1.4](https://issues.apache.org/jira/browse/HIVE-5160).