Redis can set password by ```requirepass``` in config.

If there are Authentication with Redis Server, then send AUTH command to the Redis Server before execute any command.

> [Redis / AUTH password](http://redis.io/commands/AUTH)

If your authentication password is ```hoge``` then like this.

````PowerShell
Send-RedisCommand -Command "auth hoge"
```

Now redis accept command from the client.

### Sample

Here's sample.

Let's connect Redis Server and try get config.

```PowerShell
Connect-RedisServer 127.0.0.1
Get-RedisConfig -Key save
```

As this redis server requires password, server refuse your command.

```
Key                             Value
---                             -----
NOAUTH Authentication required.
```

Now pass AUTH command to the server with password ```hoge```

```PowerShell
Send-RedisCommand -Command "auth hoge"
```

Retry command to get config.

```PowerShell
Get-RedisConfig -Key save
```

Bravo!! 

```
Key   Value
---   -----
save
```

Make sure AUTH command requires just one time for the session. You don't need to send it as many as you want to send new command.