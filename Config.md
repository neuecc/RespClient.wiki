Redis supports dynamic configuration change through ```config``` command. RespClient helps you to obtain current config through Cmdlet.


Obtain Redis Config
----

You can use ```Get-RedisConfig``` to get current redis configuration.

```
NAME
    Get-RedisConfig
    
SYNTAX
    Get-RedisConfig [-Key] <string[]>  [<CommonParameters>]
    
    
PARAMETERS
    -Key <string[]>
        
        Required?                    true
        Position?                    0
        Accept pipeline input?       true (ByValue, ByPropertyName)
        Parameter set name           Key
        Aliases                      None
        Dynamic?                     false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
    
INPUTS
    System.String[]
    
    
OUTPUTS
    System.Object
    
ALIASES
    None
    

REMARKS
    None
```

Here's sample to retrieve config for ```databases````.

```PowerShell
Get-RedisConfig -Key databases
```

Redis will returns 16 in default.

```
Key                                                         Value                                                      
---                                                         -----                                                      
databases                                                   16                                                         
```

You can pass multiple key.

```Powershell
Get-RedisConfig -Key databases, save
```

Both ```databases``` and ```save``` will returns kv.

```
Key                                                         Value                                                      
---                                                         -----                                                      
databases                                                   16                                                         
save                                                        jd 3600 jd 300 jd 60                                       
```

Wildcard
----

There are wildcard support for ```*```, this is default behavior of Redis.

You can shorten ```databases``` like

```PowerShell
Get-RedisConfig -Key dat*
```

Redis will returns value for key ```databases```.

```
Key       Value
---       -----
databases 16   
```
