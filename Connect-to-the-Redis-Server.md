Before connecting to the Redis Server by PowerShell, you must import module into your PowerShell Session.If you were not yet imported, then check below first.

> [[Import as PowerShell Module]]

Connect to the Redis Server
----

As RespClient using RESP, Socket protocol, you only need to think about networking layer.

Use ```Connect-RedisServer``` Cmdlet to establish connection to the Redis Server.

**Usage**

```
NAME
    Connect-RedisServer
    
SYNTAX
    Connect-RedisServer [[-Host] <string>] [[-Port] <int>] [[-IoTimeout] <int>]  [<CommonParameters>]
    
    
PARAMETERS
    -Host <string>
        
        Required?                    false
        Position?                    0
        Accept pipeline input?       true (ByValue, ByPropertyName)
        Parameter set name           (All)
        Aliases                      IPAddress, ComputerName
        Dynamic?                     false
        
    -IoTimeout <int>
        
        Required?                    false
        Position?                    2
        Accept pipeline input?       true (ByPropertyName)
        Parameter set name           (All)
        Aliases                      Timeout
        Dynamic?                     false
        
    -Port <int>
        
        Required?                    false
        Position?                    1
        Accept pipeline input?       true (ByPropertyName)
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
    
INPUTS
    System.String
    System.Nullable`1[[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
    
    
OUTPUTS
    System.Object
    
ALIASES
    None
    

REMARKS
    None
```

### Host

if your Redis Server is running on localhost by [MSOpenTech/Redis](https://github.com/MSOpenTech/Redis), you can connect like this.

```PowerShell
Connect-RedisServer
```

This is because default value of -Host is localhost, so you can omit any parameters in default Redis Server configuration.

You can explicitly pass host to connect by ```-Host``` paraemter.

```
Connect-RedisServer -Host 127.0.0.1
```

As there are Positional parameters, you can omit ```-Host``` like following.

```
Connect-RedisServer 127.0.0.1
```

If you want to connect with Redis Server on Remote, then pass host address.

```
Connect-RedisServer redis.contoso.com
```

### Port

Default port of Redis is 6379, but you can change port to connect by adding ```-Port``` parameter.

```PowerShell
Connect-RedisServer -Host 127.0.0.1 -Port 6370
```

### IoTimeout

You can change IO Timeout by adding ```-IoTimeout``` parameter.

```PowerShell
Connect-RedisServer -Host 127.0.0.1 -
```

Connection Management
----

Once you connect to the Redis Server connection will be keep in context, thus you don't need to think about how to keep connection.

To Disconnect Connection, check below wiki

[[Disconnect connection]]

Check current connection
----

You can check current connection through ```Get-RedisCurrentInfo```.

```
Host         Port       IoTimeout
----         ----       ---------
10.0.0.10    6379       -1
```