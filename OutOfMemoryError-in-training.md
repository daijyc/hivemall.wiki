# OOM in mappers

In a certain setting, the default input split size is often too large for Hivemall. Due to that, OutOfMemoryError cloud happen on mappers in the middle of training.

Then, revise your a Hadoop setting (**mapred.child.java.opts**/**mapred.map.child.java.opts**) first to use a larger value as possible.

If an OOM error still caused after that, set smaller **mapred.max.split.size** value before training.
```
SET mapred.max.split.size=67108864;
```
Then, the number of training examples used for each trainer is reduced (as the number of mappers increases) and the prediction model would fit in the memory.

# OOM in reducers

If OOM caused in the reducer side, try setting a larger **mapred.reduce.tasks** value before training.
```
SET mapred.reduce.tasks=64;
```

# OOM in shuffle

Try revising [shuffle/reduce parameters](http://hadoop.apache.org/docs/r1.0.4/mapred_tutorial.html#Shuffle%2FReduce+Parameters).

If your OOM happened on using amplify(), try using rand_amplify() instead.