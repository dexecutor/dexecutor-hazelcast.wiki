To distribute the execution of tasks using [Hazelcast](https://hazelcast.com/), you have to use `HazelcastExecutionEngine`, and follow this steps : 

### Step 1: Add dexecutor-hazelcast dependency

```xml
    <dependency>
     <groupId>com.github.dexecutor</groupId>
     <artifactId>dexecutor-hazelcast</artifactId>
     <version>LATEST_RELEASE</version>
   </dependency>
```

### Step 2 : Start Hazelcast

```java
   Config cfg = new Config();
   HazelcastInstance instance = Hazelcast.newHazelcastInstance(cfg);
   IExecutorService executorService = instance.getExecutorService("test");

``` 
### Step 3 : Create Dexecutor using Hazelcast

```java

if (isMaster) {
	DefaultDependentTasksExecutor<Integer, Integer> dexecutor = newTaskExecutor(executorService);

	buildGraph(dexecutor);
	dexecutor.execute(ExecutionConfig.TERMINATING);
}

private DefaultDependentTasksExecutor<Integer, Integer> newTaskExecutor(IExecutorService executorService) {
		DependentTasksExecutorConfig<Integer, Integer> config = new DependentTasksExecutorConfig<Integer, Integer>(
				new HazelcastExecutionEngine<Integer, Integer>(executorService), new SleepyTaskProvider());
		return new DefaultDependentTasksExecutor<Integer, Integer>(config);
}
``` 
### Step 4: Execution
Open three terminals and execute the following :
#### Terminal #1
```bash
 mvn test-compile exec:java -Djava.net.preferIPv4Stack=true -Dexec.mainClass="com.github.dexecutor.hazelcast.Node" -Dexec.classpathScope="test" -Dexec.args="s node-A"
```
#### Terminal #2
```bash
 mvn test-compile exec:java -Djava.net.preferIPv4Stack=true -Dexec.mainClass="com.github.dexecutor.hazelcast.Node" -Dexec.classpathScope="test" -Dexec.args="s node-B"
```
##### Terminal #3
```bash
  mvn test-compile exec:java -Djava.net.preferIPv4Stack=true -Dexec.mainClass="com.github.dexecutor.hazelcast.Node"  -Dexec.classpathScope="test" -Dexec.args="m node-C"
```

![](https://s6.postimg.org/w6lz6mdjl/dexecutor_hazelcast_execution.png)
Refer [this example](https://github.com/dexecutor/dexecutor-hazelcast/blob/master/src/test/java/com/github/dexecutor/hazelcast/Node.java) for more detail.

Refer [this blog post](https://reachmnadeem.wordpress.com/2016/10/11/multi-node-distributed-execution-using-hazelcast-and-dexecutor/) for more detail

