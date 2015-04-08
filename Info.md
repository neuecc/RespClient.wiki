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


This returns each information as ```Dictionary<<string>, <string>>```.

```
Key                            Value                                   
---                            -----                                   
redis_version                  2.8.17                                  
redis_git_sha1                 00000000                                
redis_git_dirty                0                                       
redis_build_id                 e1f61e287dff4649                        
redis_mode                     standalone                              
os                             Windows                                 
arch_bits                      64                                      
multiplexing_api               winsock_IOCP                            
gcc_version                    0.0.0                                   
process_id                     1796                                    
run_id                         5bfe64df531e95eebd765384602f1bf228e23b33
tcp_port                       6379                                    
uptime_in_seconds              2576                                    
uptime_in_days                 0                                       
hz                             10                                      
lru_clock                      5945986                                 
config_file                                                            
connected_clients              2                                       
client_longest_output_list     0                                       
client_biggest_input_buf       0                                       
blocked_clients                0                                       
used_memory                    4378152                                 
used_memory_human              4.18M                                   
used_memory_rss                4344528                                 
used_memory_peak               4378152                                 
used_memory_peak_human         4.18M                                   
used_memory_lua                33792                                   
mem_fragmentation_ratio        0.99                                    
mem_allocator                  dlmalloc-2.8                            
loading                        0                                       
rdb_changes_since_last_save    0                                       
rdb_bgsave_in_progress         0                                       
rdb_last_save_time             1415229554                              
rdb_last_bgsave_status         ok                                      
rdb_last_bgsave_time_sec       -1                                      
rdb_current_bgsave_time_sec    -1                                      
aof_enabled                    0                                       
aof_rewrite_in_progress        0                                       
aof_rewrite_scheduled          0                                       
aof_last_rewrite_time_sec      -1                                      
aof_current_rewrite_time_sec   -1                                      
aof_last_bgrewrite_status      ok                                      
aof_last_write_status          ok                                      
total_connections_received     3                                       
total_commands_processed       10                                      
instantaneous_ops_per_sec      0                                       
rejected_connections           0                                       
sync_full                      0                                       
sync_partial_ok                0                                       
sync_partial_err               0                                       
expired_keys                   0                                       
evicted_keys                   0                                       
keyspace_hits                  0                                       
keyspace_misses                0                                       
pubsub_channels                0                                       
pubsub_patterns                0                                       
latest_fork_usec               0                                       
role                           master                                  
connected_slaves               0                                       
master_repl_offset             0                                       
repl_backlog_active            0                                       
repl_backlog_size              1048576                                 
repl_backlog_first_byte_offset 0                                       
repl_backlog_histlen           0                                       
used_cpu_sys                   0.00                                    
used_cpu_user                  0.02                                    
used_cpu_sys_children          0.00                                    
used_cpu_user_children         0.00                                    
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
Key                        Value
---                        -----
connected_clients          2    
client_longest_output_list 0    
client_biggest_input_buf   0    
blocked_clients            0    
```

Filter selected Key as you want
----

Remember ```Where-Object``` is the basic of filtering in PowerShell. You can easily filter key as you like.

If you want to get key for ```connected_clients``` try this.

```PowerShell
Get-RedisInfo -InfoType Clients | where Key -eq connected_clients
```

You'll got it:)

```
Key               Value
---               -----
connected_clients 2    
```

Want to get only for the value? here you are.

```PowerShell
(Get-RedisInfo -InfoType Clients | where Key -eq connected_clients).value
```

only a value returns for you.
 
```
2

```
Wish you like this cmdlet.