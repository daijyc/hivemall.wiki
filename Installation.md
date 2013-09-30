Prerequisite
============

* Hive 0.9 or later (Using Hivemall on Hive 0.8.1 requires re-building the jar package)

* [hivemall.jar](https://github.com/myui/hivemall/tree/master/target/hivemall.jar)
* [define-all.hive](https://github.com/myui/hivemall/tree/master/scripts/ddl/define-all.hive)

Installation
============

```
$ hive

add jar /tmp/hivemall.jar;
source /tmp/define-all.hive;
```

That's all :-)
