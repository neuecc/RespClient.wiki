RespClient offers Cmdlet to use.
You can Import these cmdlet through ```Import-Module``` cmdlet with RespClient.dll

### Import Module

use below command to import RespClient.dll as a Module.

```PowerShell
Import-Module Path\To\The\RespClient.dll
```

### Check Module version

Once you import Module, you can check result and version through ```Get-Module``` Cmdlet.

```PowerShell
Get-Module RespClient
```

```
ModuleType Version Name       ExportedCommands                                                                         
---------- ------- ----       ----------------                                                                         
Binary     1.1.9.0 RespClient {Connect-RedisServer, Get-RedisCurrentInfo, Disconnect-RedisServer, Send-RedisCommand...}
```

Congratulations!!! Now you are ready to use RespClient with PowerShell.