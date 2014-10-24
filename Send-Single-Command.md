Let's try sending command to the Redis Server.

You can use ```Send-RedusCommand``` Cmdlet to send single command.

```
NAME
    Send-RedisCommand
    
SYNTAX
    Send-RedisCommand [-Command] <string>  [<CommonParameters>]
    
    
PARAMETERS
    -Command <string>
        
        Required?                    true
        Position?                    0
        Accept pipeline input?       true (ByValue, ByPropertyName)
        Parameter set name           Command
        Aliases                      None
        Dynamic?                     false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
    
INPUTS
    System.String
    
    
OUTPUTS
    System.Object
    
ALIASES
    None
    

REMARKS
    None
```

# Usable Commands

Check out Redis official page for the commands!

> [Command reference - Redis](http://redis.io/commands)

Here's few sample for your reference.

### Ping

> [PING](http://redis.io/commands/ping)

Ping to the Redis Server for heart beat!

```PowerShell
Send-RedisCommand -Command ping
```

result would be **PONG**.

### Set

> [SET](http://redis.io/commands/set)

Set some value is also easy.

```PowerShell
Send-RedisCommand "set a 1"
```

### Get

> [GET](http://redis.io/commands/get)

Get value set by ```SET```.

```PowerShell
Send-RedisCommand "get a"
```

### HSET

Hash key to set value.

> [HSET](http://redis.io/commands/hset)

```PowerShell
Send-RedisCommand "hset /test hello HelloWorld"
````

if you want to add space inside, use single quote ```'```.

```PowerShell
Send-RedisCommand "hset /test hello 'Hello World'"
```

### HGET

Get value set by Hash.

```PowerShell
Send-RedisCommand "hget /test hello"
```