Redis supports Pipeline command execution. This is what Redis is super excellent KVS.

RespClient offers you to execute Command in Pipeline wonderfully easy!!

There are 2 way to use pipeline command.

1. Handling Pipeline
2. Without handling Pipeline

Handling Pipeline
====

You can explicitly handle pipeline by below.

- Use ```Begin-RedisPipeline``` to start Pipeline.
- Add Commands by ```Send-RedisCommand```
- Execute queued pipeline command by ```Execute-RedisPipeline```

Here's Sample.

```PowerShell
Begin-RedisPipeline
Send-RedisCommand "set a 1"
Send-RedisCommand "incr a"
Send-RedisCommand "incr a"
Send-RedisCommand "incr a"
Execute-RedisPipeline
```

This will execute by pipeline.

```
OK
2
3
4
```

Let's check each steps!

### start pipeline

You can start pipeline by ```Begin-RedisPipeline```.

### Queue Command

After this command is executed, all command execute with ```Send-RedisCommand``` will be queued.

This set key ```a``` as value ```1```.

```PowerShell
Send-RedisCommand "set a 1"
```

Least commands increment a.

```PowerShell
Send-RedisCommand "incr a"
Send-RedisCommand "incr a"
Send-RedisCommand "incr a"
```

### Execute Command in Pipeline

After you queue commands, invoke them by ```Execute-RedisPipeline```. This will send command as pipeline.

```PowerShell
Execute-RedisPipeline
```

Without handling Pipeline
====

There are another command to execute pipeline without using ```Begin-RedisPipeline``` and ```Execute-RedisPipeline```.

You can use ```Send-RedisPipelineCommand```, and pass command as string array.

```PowerShell
Send-RedisPipelineCommand "set a 1", "incr a", "incr a", "incr a"
```