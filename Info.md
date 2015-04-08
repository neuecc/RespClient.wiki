Redis reports us various info of Redis Server itself, Slave and Clients.

We think it is too much annoying to obtain required information from Redis info. This is because Redis returns all info into string, then we need to parse it to see required information.

RespClient gives you ability to get info as you want as KV object.

# Obtain Redis information

RespClinet offers you simple Cmdlet ```Get-RedisInfo```.

```
NAME
    Get-RedisInfo
    
SYNTAX
    Get-RedisInfo [[-Key] <RedisInfoKeyType[]> {redis_version | redis_git_sha1 | redis_git_dirty | redis_build_id | redis_mode | os | arch_bits | multiplexing_api | 
    gcc_version | process_id | run_id | tcp_port | uptime_in_seconds | uptime_in_days | hz | lru_clock | connected_clients | client_longest_output_list | 
    client_biggest_input_buf | blocked_clients | used_memory | used_memory_human | used_memory_rss | used_memory_peak | used_memory_peak_human | used_memory_lua | 
    mem_fragmentation_ratio | mem_allocator | loading | rdb_changes_since_last_save | rdb_bgsave_in_progress | rdb_last_save_time | rdb_last_bgsave_status | 
    rdb_last_bgsave_time_sec | rdb_current_bgsave_time_sec | aof_enabled | aof_rewrite_in_progress | aof_rewrite_scheduled | aof_last_rewrite_time_sec | 
    aof_current_rewrite_time_sec | aof_last_bgrewrite_status | aof_last_write_status | total_connections_received | total_commands_processed | 
    instantaneous_ops_per_sec | total_net_input_bytes | total_net_output_bytes | instantaneous_input_kbps | instantaneous_output_kbps | rejected_connections | 
    sync_full | sync_partial_ok | sync_partial_err | expired_keys | evicted_keys | keyspace_hits | keyspace_misses | pubsub_channels | pubsub_patterns | 
    latest_fork_usec | role | connected_slaves | master_repl_offset | repl_backlog_active | repl_backlog_size | repl_backlog_first_byte_offset | repl_backlog_histlen 
    | used_cpu_sys | used_cpu_user | used_cpu_sys_children | used_cpu_user_children | cmdstat_set | cmdstat_info | db0 | db1 | db2 | db3 | db4 | db5 | db6 | db7 | db8 
    | db9 | db10 | db11 | db12 | db13 | db14 | db15}] [[-SubKey] <RedisInfoSubkeyType[]> {calls | usec | usec_per_call | keys | expires | avg_ttl}] [[-InfoType] 
    <RedisInfoInfoType> {Default | Server | Clients | Memory | Persistence | Stats | Replication | CPU | KeySpace | CommandStats | All}]  [<CommonParameters>]
    
    
PARAMETERS
    -InfoType <RedisInfoInfoType>
        
        Required?                    false
        Position?                    2
        Accept pipeline input?       true (ByPropertyName)
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Key <RedisInfoKeyType[]>
        
        Required?                    false
        Position?                    0
        Accept pipeline input?       true (ByValue, ByPropertyName)
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -SubKey <RedisInfoSubkeyType[]>
        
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
    Redis.Protocol.RedisInfoKeyType[]
    Redis.Protocol.RedisInfoSubkeyType[]
    Redis.Protocol.RedisInfoInfoType
    
    
OUTPUTS
    Redis.Protocol.RedisInfo[]
    
    
ALIASES
    None
    

REMARKS
    None
```

Usage
----

```PowerShell
Get-RedisInfo
```

From 1.1.12, Get-RedisInfo <Redis.Protocol.RedisInfo[]>.

```
InfoType    Key                            SubKey  Value                                   
--------    ---                            ------  -----                                   
Server      redis_version                          2.8.19                                  
Server      redis_git_sha1                         00000000                                
Server      redis_git_dirty                        0                                       
Server      redis_build_id                         9968db13395be4aa                        
Server      redis_mode                             standalone                              
Server      os                                     Windows                                 
Server      arch_bits                              64                                      
Server      multiplexing_api                       winsock_IOCP                            
Server      gcc_version                            0.0.0                                   
Server      process_id                             18192                                   
Server      run_id                                 4866000e60dab4de3d5ba66ac395b91a3b6f3320
Server      tcp_port                               6379                                    
Server      uptime_in_seconds                      1284                                    
Server      uptime_in_days                         0                                       
Server      hz                                     10                                      
Server      lru_clock                              2469850                                 
Clients     connected_clients                      1                                       
Clients     client_longest_output_list             0                                       
Clients     client_biggest_input_buf               0                                       
Clients     blocked_clients                        0                                       
Memory      used_memory                            4361528                                 
Memory      used_memory_human                      4.16M                                   
Memory      used_memory_rss                        4327904                                 
Memory      used_memory_peak                       4361528                                 
Memory      used_memory_peak_human                 4.16M                                   
Memory      used_memory_lua                        35840                                   
Memory      mem_fragmentation_ratio                0.99                                    
Memory      mem_allocator                          dlmalloc-2.8                            
Persistence loading                                0                                       
Persistence rdb_changes_since_last_save            0                                       
Persistence rdb_bgsave_in_progress                 0                                       
Persistence rdb_last_save_time                     1428531926                              
Persistence rdb_last_bgsave_status                 ok                                      
Persistence rdb_last_bgsave_time_sec               -1                                      
Persistence rdb_current_bgsave_time_sec            -1                                      
Persistence aof_enabled                            0                                       
Persistence aof_rewrite_in_progress                0                                       
Persistence aof_rewrite_scheduled                  0                                       
Persistence aof_last_rewrite_time_sec              -1                                      
Persistence aof_current_rewrite_time_sec           -1                                      
Persistence aof_last_bgrewrite_status              ok                                      
Persistence aof_last_write_status                  ok                                      
Stats       total_connections_received             4                                       
Stats       total_commands_processed               5                                       
Stats       instantaneous_ops_per_sec              0                                       
Stats       total_net_input_bytes                  84                                      
Stats       total_net_output_bytes                 0                                       
Stats       instantaneous_input_kbps               0.00                                    
Stats       instantaneous_output_kbps              0.00                                    
Stats       rejected_connections                   0                                       
Stats       sync_full                              0                                       
Stats       sync_partial_ok                        0                                       
Stats       sync_partial_err                       0                                       
Stats       expired_keys                           0                                       
Stats       evicted_keys                           0                                       
Stats       keyspace_hits                          0                                       
Stats       keyspace_misses                        0                                       
Stats       pubsub_channels                        0                                       
Stats       pubsub_patterns                        0                                       
Stats       latest_fork_usec                       0                                       
Replication role                                   master                                  
Replication connected_slaves                       0                                       
Replication master_repl_offset                     0                                       
Replication repl_backlog_active                    0                                       
Replication repl_backlog_size                      1048576                                 
Replication repl_backlog_first_byte_offset         0                                       
Replication repl_backlog_histlen                   0                                       
CPU         used_cpu_sys                           0.02                                    
CPU         used_cpu_user                          0.02                                    
CPU         used_cpu_sys_children                  0.00                                    
CPU         used_cpu_user_children                 0.00                                    
Keyspace    db0                            keys    2                                       
Keyspace    db0                            expires 0                                       
Keyspace    db0                            avg_ttl 0                                       
Keyspace    db1                            keys    1                                       
Keyspace    db1                            expires 0                                       
Keyspace    db1                            avg_ttl 0                                       
```

Select Information
----

You can select information you want to check by ```-InfoType```.

Here's sample to get about ```Clients```.

```PowerShell
Get-RedisInfo -InfoType Clients
```

Now cmdlet filter info for you and it returns only Clients section.

```
InfoType Key                        SubKey Value
-------- ---                        ------ -----
Clients  connected_clients                 1    
Clients  client_longest_output_list        0    
Clients  client_biggest_input_buf          0    
Clients  blocked_clients                   0    
```

Filter selected Key as you want
----

From RespClient 1.1.12, ```-Key``` and ```-Subkey``` are supported. You can filter keys or Subkeys with intellisense support.

![](Image/PowerShell/Info/Intellisense.png)

```powershell
Get-RedisInfo -InfoType Clients -Key connected_clients
```

Only filtered key will returns for you.

```
InfoType Key               SubKey Value
-------- ---               ------ -----
Clients  connected_clients        1    
```

**Other options**

```Where-Object``` is the basic of filtering in PowerShell. You can easily filter key as you like.

If you want to get key for ```connected_clients``` try this.

```PowerShell
Get-RedisInfo -InfoType Clients | where Key -eq connected_clients
```

You'll got it:)

```
InfoType Key               SubKey Value
-------- ---               ------ -----
Clients  connected_clients        1    
```

Want to get only for the value? here you are.

```PowerShell
(Get-RedisInfo -InfoType Clients | where Key -eq connected_clients).value
```

only a value returns for you.
 
```
1
```

Subkey
----

Subkey is newly supported from 1.1.12. This is for arrayed kv inside db0 or other keys.

Previously there are difficulties to retrieve keys inside each dbs. But with subkey you can easily obtain all information at once.

```powershell
Get-RedisInfo -SubKey keys
```

![](Image/PowerShell/Info/Subkeys.png)

```
InfoType Key SubKey Value
-------- --- ------ -----
Keyspace db0 keys   2    
Keyspace db1 keys   1    
```

Wish you like this cmdlet.