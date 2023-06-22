# cloudflared metrics

|     |     |     |     |
| --- | --- | --- | --- |
| Name | Help | Type | Labels |
| `build_info` | Build and version information | GAUGE | `goversion` `revision` `type` `version`  |
| `cloudflared_config_local_config_pushes` | Number of local configuration pushes to the edge | COUNTER |  |
| `cloudflared_config_local_config_pushes_errors` | Number of errors occurred during local configuration pushes | COUNTER |  |
| `cloudflared_orchestration_config_version` | Configuration Version | GAUGE |  |
| `cloudflared_tcp_active_sessions` | Concurrent count of TCP sessions that are being proxied to any origin | GAUGE |  |
| `cloudflared_tcp_total_sessions` | Total count of TCP sessions that have been proxied to any origin | COUNTER |  |
| `cloudflared_tunnel_active_streams` | Number of active streams created by all muxers. | GAUGE |  |
| `cloudflared_tunnel_concurrent_requests_per_tunnel` | Concurrent requests proxied through each tunnel | GAUGE |  |
| `cloudflared_tunnel_ha_connections` | Number of active ha connections | GAUGE |  |
| `cloudflared_tunnel_request_errors` | Count of error proxying to origin | COUNTER |  |
| `cloudflared_tunnel_server_locations` | Where each tunnel is connected to. 1 means current location, 0 means previous locations. | GAUGE | `connection_id` `edge_location`  |
| `cloudflared_tunnel_timer_retries` | Unacknowledged heart beats count | GAUGE |  |
| `cloudflared_tunnel_total_requests` | Amount of requests proxied through all the tunnels | COUNTER |  |
| `cloudflared_tunnel_tunnel_authenticate_success` | Count of successful tunnel authenticate | COUNTER |  |
| `cloudflared_tunnel_tunnel_register_success` | Count of successful tunnel registrations | COUNTER | `rpcName`  |
| `cloudflared_udp_active_sessions` | Concurrent count of UDP sessions that are being proxied to any origin | GAUGE |  |
| `cloudflared_udp_total_sessions` | Total count of UDP sessions that have been proxied to any origin | GAUGE |  |
| `coredns_panics_total` | A metrics that counts the number of panics. | COUNTER |  |
| `quic_client_closed_connections` | Number of connections that has been closed | COUNTER |  |
| `quic_client_latest_rtt` | Latest RTT measured on a connection | GAUGE | `conn_index`  |
| `quic_client_lost_packets` | Number of packets that have been lost from a connection | COUNTER | `conn_index` `reason`  |
| `quic_client_min_rtt` | Lowest RTT measured on a connection in millisec | GAUGE | `conn_index`  |
| `quic_client_packet_too_big_dropped` | Count of packets received from origin that are too big to send to the edge and are dropped as a result | COUNTER |  |
| `quic_client_smoothed_rtt` | Calculated smoothed RTT measured on a connection in millisec | GAUGE | `conn_index`  |
| `quic_client_total_connections` | Number of connections initiated. For all quic metrics, client means the side initiating the connection | COUNTER |  |

# Prometheus metrics

|     |     |     |     |
| --- | --- | --- | --- |
| Name | Help | Type | Labels |
| `promhttp_metric_handler_requests_in_flight` | Current number of scrapes being served. | GAUGE |  |
| `promhttp_metric_handler_requests_total` | Total number of scrapes by HTTP status code. | COUNTER | `code`  |

# Process metrics

|     |     |     |     |
| --- | --- | --- | --- |
| Name | Help | Type | Labels |
| `process_cpu_seconds_total` | Total user and system CPU time spent in seconds. | COUNTER |  |
| `process_max_fds` | Maximum number of open file descriptors. | GAUGE |  |
| `process_open_fds` | Number of open file descriptors. | GAUGE |  |
| `process_resident_memory_bytes` | Resident memory size in bytes. | GAUGE |  |
| `process_start_time_seconds` | Start time of the process since unix epoch in seconds. | GAUGE |  |
| `process_virtual_memory_bytes` | Virtual memory size in bytes. | GAUGE |  |
| `process_virtual_memory_max_bytes` | Maximum amount of virtual memory available in bytes. | GAUGE |  |

# Go runtime metrics

|     |     |     |     |
| --- | --- | --- | --- |
| Name | Help | Type | Labels |
| `go_gc_duration_seconds` | A summary of the pause duration of garbage collection cycles. | SUMMARY |  |
| `go_goroutines` | Number of goroutines that currently exist. | GAUGE |  |
| `go_info` | Information about the Go environment. | GAUGE | `version`  |
| `go_memstats_alloc_bytes` | Number of bytes allocated and still in use. | GAUGE |  |
| `go_memstats_alloc_bytes_total` | Total number of bytes allocated, even if freed. | COUNTER |  |
| `go_memstats_buck_hash_sys_bytes` | Number of bytes used by the profiling bucket hash table. | GAUGE |  |
| `go_memstats_frees_total` | Total number of frees. | COUNTER |  |
| `go_memstats_gc_sys_bytes` | Number of bytes used for garbage collection system metadata. | GAUGE |  |
| `go_memstats_heap_alloc_bytes` | Number of heap bytes allocated and still in use. | GAUGE |  |
| `go_memstats_heap_idle_bytes` | Number of heap bytes waiting to be used. | GAUGE |  |
| `go_memstats_heap_inuse_bytes` | Number of heap bytes that are in use. | GAUGE |  |
| `go_memstats_heap_objects` | Number of allocated objects. | GAUGE |  |
| `go_memstats_heap_released_bytes` | Number of heap bytes released to OS. | GAUGE |  |
| `go_memstats_heap_sys_bytes` | Number of heap bytes obtained from system. | GAUGE |  |
| `go_memstats_last_gc_time_seconds` | Number of seconds since 1970 of last garbage collection. | GAUGE |  |
| `go_memstats_lookups_total` | Total number of pointer lookups. | COUNTER |  |
| `go_memstats_mallocs_total` | Total number of mallocs. | COUNTER |  |
| `go_memstats_mcache_inuse_bytes` | Number of bytes in use by mcache structures. | GAUGE |  |
| `go_memstats_mcache_sys_bytes` | Number of bytes used for mcache structures obtained from system. | GAUGE |  |
| `go_memstats_mspan_inuse_bytes` | Number of bytes in use by mspan structures. | GAUGE |  |
| `go_memstats_mspan_sys_bytes` | Number of bytes used for mspan structures obtained from system. | GAUGE |  |
| `go_memstats_next_gc_bytes` | Number of heap bytes when next garbage collection will take place. | GAUGE |  |
| `go_memstats_other_sys_bytes` | Number of bytes used for other system allocations. | GAUGE |  |
| `go_memstats_stack_inuse_bytes` | Number of bytes in use by the stack allocator. | GAUGE |  |
| `go_memstats_stack_sys_bytes` | Number of bytes obtained from system for stack allocator. | GAUGE |  |
| `go_memstats_sys_bytes` | Number of bytes obtained from system. | GAUGE |  |
| `go_threads` | Number of OS threads created. | GAUGE |  |