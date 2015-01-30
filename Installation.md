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

You can avoid issuing the installation command for each session by specifing the above commands in _$HOME/.hiverc_ as follows:
```
[myui@dm01 ~]$ cat ~/.hiverc
add jar /home/myui/tmp/hivemall-with-dependencies.jar;
source /home/myui/tmp/define-all.hive;
```

Hive CLI automatically load Hivemall's temporary UDFs for each session. Find details in [Hive's manual](https://cwiki.apache.org/confluence/display/Hive/LanguageManual+Cli#LanguageManualCli-ThehivercFile).