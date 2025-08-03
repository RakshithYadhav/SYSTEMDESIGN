# Failovers

Failover is the backup plan for your systems. When a primary component fails, failover automatically switches operations to a backup component to maintain service availability. Think of it like having a spare tire in your car - when the main tire fails, you switch to the spare to keep moving.

## What is Failover?

Failover is an operational procedure where a secondary system, server, or network component takes over the functions of a primary one when it becomes unavailable due to failure or planned maintenance.

### Key Components

```
Normal Operation:
Client → Primary Server (Active)
         Backup Server (Standby)

During Failover:
Client → Primary Server (Failed) ❌
         Backup Server (Now Active) ✅
```

### Types of Failures

1. **Hardware Failures**: Server crashes, disk failures, network card issues
2. **Software Failures**: Application crashes, operating system hangs, memory leaks
3. **Network Failures**: Connectivity issues, router failures, DNS problems
4. **Human Errors**: Misconfigurations, accidental deletions, deployment mistakes
5. **Natural Disasters**: Power outages, floods, earthquakes

## Failover Models

### 1. Active-Passive (Hot Standby)
Primary system handles all traffic, backup system remains on standby.

```python
import time
import threading
from enum import Enum
from dataclasses import dataclass
from typing import Optional, Callable

class ServerState(Enum):
    ACTIVE = "active"
    STANDBY = "standby"
    FAILED = "failed"
    MAINTENANCE = "maintenance"

@dataclass
class Server:
    id: str
    host: str
    port: int
    state: ServerState
    last_heartbeat: float
    health_score: float = 100.0

class ActivePassiveFailover:
    def __init__(self, primary_server: Server, backup_server: Server):
        self.primary = primary_server
        self.backup = backup_server
        self.active_server = primary_server
        self.failover_threshold = 30  # seconds without heartbeat
        self.health_check_interval = 5  # seconds
        self.is_monitoring = False
        
        # Initialize states
        self.primary.state = ServerState.ACTIVE
        self.backup.state = ServerState.STANDBY
        
        # Start health monitoring
        self.start_monitoring()
    
    def start_monitoring(self):
        """Start health monitoring in background"""
        if not self.is_monitoring:
            self.is_monitoring = True
            monitor_thread = threading.Thread(target=self._monitor_health)
            monitor_thread.daemon = True
            monitor_thread.start()
    
    def _monitor_health(self):
        """Continuously monitor server health"""
        while self.is_monitoring:
            try:
                current_time = time.time()
                
                # Check primary server health
                if self.active_server == self.primary:
                    if not self._is_server_healthy(self.primary, current_time):
                        print(f"Primary server {self.primary.id} failed! Initiating failover...")
                        self._failover_to_backup()
                
                # Check if failed primary has recovered
                elif self.active_server == self.backup:
                    if self._is_server_healthy(self.primary, current_time):
                        print(f"Primary server {self.primary.id} recovered! Considering failback...")
                        # Optionally implement automatic failback
                        # self._failback_to_primary()
                
                time.sleep(self.health_check_interval)
                
            except Exception as e:
                print(f"Error in health monitoring: {e}")
                time.sleep(self.health_check_interval)
    
    def _is_server_healthy(self, server: Server, current_time: float) -> bool:
        """Check if server is healthy based on heartbeat and health score"""
        time_since_heartbeat = current_time - server.last_heartbeat
        
        return (
            server.state not in [ServerState.FAILED, ServerState.MAINTENANCE] and
            time_since_heartbeat < self.failover_threshold and
            server.health_score > 20  # Minimum health threshold
        )
    
    def _failover_to_backup(self):
        """Execute failover to backup server"""
        
        print("Starting failover process...")
        
        # 1. Mark primary as failed
        self.primary.state = ServerState.FAILED
        
        # 2. Promote backup to active
        self.backup.state = ServerState.ACTIVE
        self.active_server = self.backup
        
        # 3. Update load balancer / DNS
        self._update_traffic_routing()
        
        # 4. Sync any remaining data if needed
        self._sync_critical_data()
        
        print(f"Failover completed! Now serving from {self.backup.id}")
        
        # 5. Send alerts
        self._send_failover_alert("FAILOVER", f"Switched to backup server {self.backup.id}")
    
    def _failback_to_primary(self):
        """Execute failback to primary server"""
        
        print("Starting failback process...")
        
        # 1. Ensure primary is fully healthy
        if not self._verify_primary_readiness():
            print("Primary server not ready for failback")
            return False
        
        # 2. Sync data from backup to primary
        self._sync_data_for_failback()
        
        # 3. Switch traffic back to primary
        self.backup.state = ServerState.STANDBY
        self.primary.state = ServerState.ACTIVE
        self.active_server = self.primary
        
        # 4. Update routing
        self._update_traffic_routing()
        
        print(f"Failback completed! Primary server {self.primary.id} is active again")
        
        # 5. Send notification
        self._send_failover_alert("FAILBACK", f"Switched back to primary server {self.primary.id}")
        
        return True
    
    def _update_traffic_routing(self):
        """Update load balancer or DNS to point to active server"""
        active_endpoint = f"{self.active_server.host}:{self.active_server.port}"
        print(f"Updating traffic routing to: {active_endpoint}")
        
        # In real implementation:
        # - Update load balancer configuration
        # - Update DNS records
        # - Update service discovery
        # - Notify clients of endpoint change
    
    def _sync_critical_data(self):
        """Sync critical data during failover"""
        print("Syncing critical data...")
        
        # In real implementation:
        # - Sync database transactions
        # - Transfer in-memory state
        # - Sync file systems
        # - Transfer active sessions
        
        time.sleep(2)  # Simulate sync time
        print("Critical data sync completed")
    
    def _sync_data_for_failback(self):
        """Sync data from backup to primary for failback"""
        print("Syncing data for failback...")
        
        # Ensure primary has all changes made during failover period
        time.sleep(3)  # Simulate sync time
        print("Failback data sync completed")
    
    def _verify_primary_readiness(self) -> bool:
        """Verify primary server is ready for failback"""
        # Check if primary server is fully operational
        return (
            self.primary.state != ServerState.FAILED and
            self.primary.health_score > 80 and
            time.time() - self.primary.last_heartbeat < 10
        )
    
    def _send_failover_alert(self, event_type: str, message: str):
        """Send alert notifications"""
        print(f"ALERT [{event_type}]: {message}")
        
        # In real implementation:
        # - Send email notifications
        # - Send Slack/Teams messages
        # - Update monitoring dashboards
        # - Log to centralized logging system
    
    def update_server_heartbeat(self, server_id: str, health_score: float = None):
        """Update server heartbeat (called by health checks)"""
        current_time = time.time()
        
        if server_id == self.primary.id:
            self.primary.last_heartbeat = current_time
            if health_score is not None:
                self.primary.health_score = health_score
        elif server_id == self.backup.id:
            self.backup.last_heartbeat = current_time
            if health_score is not None:
                self.backup.health_score = health_score
    
    def manual_failover(self) -> bool:
        """Manually trigger failover (for maintenance)"""
        if self.active_server == self.primary:
            self.primary.state = ServerState.MAINTENANCE
            self._failover_to_backup()
            return True
        return False
    
    def manual_failback(self) -> bool:
        """Manually trigger failback"""
        if self.active_server == self.backup:
            return self._failback_to_primary()
        return False
    
    def get_cluster_status(self) -> dict:
        """Get current cluster status"""
        return {
            'active_server': {
                'id': self.active_server.id,
                'host': self.active_server.host,
                'state': self.active_server.state.value,
                'health_score': self.active_server.health_score
            },
            'primary_server': {
                'id': self.primary.id,
                'state': self.primary.state.value,
                'health_score': self.primary.health_score,
                'last_heartbeat_ago': time.time() - self.primary.last_heartbeat
            },
            'backup_server': {
                'id': self.backup.id,
                'state': self.backup.state.value,
                'health_score': self.backup.health_score,
                'last_heartbeat_ago': time.time() - self.backup.last_heartbeat
            }
        }

# Example usage
primary = Server("web-01", "192.168.1.10", 8080, ServerState.ACTIVE, time.time())
backup = Server("web-02", "192.168.1.11", 8080, ServerState.STANDBY, time.time())

failover_manager = ActivePassiveFailover(primary, backup)

# Simulate normal operation
for i in range(5):
    failover_manager.update_server_heartbeat("web-01", health_score=95)
    failover_manager.update_server_heartbeat("web-02", health_score=98)
    time.sleep(1)

print("Cluster Status:", failover_manager.get_cluster_status())

# Simulate primary server failure
print("\n--- Simulating primary server failure ---")
# Primary stops sending heartbeats (simulates crash)
time.sleep(35)  # Wait for failover threshold

# Check status after failover
print("Cluster Status after failover:", failover_manager.get_cluster_status())
```

### 2. Active-Active (Load Balanced)
Multiple systems handle traffic simultaneously, providing redundancy and load distribution.

```python
import random
from collections import defaultdict

class LoadBalancedCluster:
    def __init__(self, servers: list):
        self.servers = {server.id: server for server in servers}
        self.active_servers = set(server.id for server in servers)
        self.request_counts = defaultdict(int)
        self.response_times = defaultdict(list)
        self.health_check_interval = 5
        
        # Initialize all servers as active
        for server in servers:
            server.state = ServerState.ACTIVE
            server.last_heartbeat = time.time()
        
        self.start_monitoring()
    
    def route_request(self, request_data: dict) -> dict:
        """Route request to healthy server using load balancing"""
        
        available_servers = [
            server_id for server_id in self.active_servers
            if self.servers[server_id].state == ServerState.ACTIVE
        ]
        
        if not available_servers:
            raise Exception("No healthy servers available!")
        
        # Choose server using weighted round-robin based on health
        selected_server_id = self._select_server(available_servers)
        
        # Process request
        start_time = time.time()
        try:
            response = self._process_request(selected_server_id, request_data)
            
            # Record metrics
            processing_time = time.time() - start_time
            self.request_counts[selected_server_id] += 1
            self.response_times[selected_server_id].append(processing_time)
            
            return {
                'status': 'success',
                'data': response,
                'server_id': selected_server_id,
                'processing_time': processing_time
            }
            
        except Exception as e:
            # Mark server as potentially unhealthy
            self._handle_request_failure(selected_server_id, str(e))
            
            # Retry with different server
            return self._retry_request(request_data, exclude_server=selected_server_id)
    
    def _select_server(self, available_servers: list) -> str:
        """Select server using health-weighted selection"""
        
        # Calculate weights based on health scores and current load
        weights = []
        for server_id in available_servers:
            server = self.servers[server_id]
            current_load = self.request_counts[server_id]
            
            # Weight = health_score / (1 + current_load)
            weight = server.health_score / (1 + current_load * 0.1)
            weights.append(weight)
        
        # Weighted random selection
        total_weight = sum(weights)
        if total_weight == 0:
            return random.choice(available_servers)
        
        rand_val = random.uniform(0, total_weight)
        current_weight = 0
        
        for i, weight in enumerate(weights):
            current_weight += weight
            if rand_val <= current_weight:
                return available_servers[i]
        
        return available_servers[-1]  # Fallback
    
    def _process_request(self, server_id: str, request_data: dict) -> dict:
        """Simulate processing request on specific server"""
        server = self.servers[server_id]
        
        # Simulate processing time based on server health
        base_time = 0.1
        health_factor = (100 - server.health_score) / 100
        processing_time = base_time * (1 + health_factor)
        time.sleep(processing_time)
        
        # Simulate occasional failures based on health
        failure_probability = (100 - server.health_score) / 1000
        if random.random() < failure_probability:
            raise Exception(f"Server {server_id} processing error")
        
        return {
            'message': f'Processed by server {server_id}',
            'timestamp': time.time()
        }
    
    def _handle_request_failure(self, server_id: str, error: str):
        """Handle request failure by reducing server health"""
        server = self.servers[server_id]
        server.health_score = max(0, server.health_score - 10)
        
        print(f"Request failed on {server_id}: {error}. Health: {server.health_score}")
        
        # Remove from active pool if health is too low
        if server.health_score < 20:
            self._remove_server_from_pool(server_id)
    
    def _retry_request(self, request_data: dict, exclude_server: str = None) -> dict:
        """Retry request on different server"""
        available_servers = [
            server_id for server_id in self.active_servers
            if (server_id != exclude_server and 
                self.servers[server_id].state == ServerState.ACTIVE)
        ]
        
        if not available_servers:
            raise Exception("No healthy servers available for retry!")
        
        retry_server = self._select_server(available_servers)
        
        try:
            response = self._process_request(retry_server, request_data)
            return {
                'status': 'success_retry',
                'data': response,
                'server_id': retry_server,
                'retried_from': exclude_server
            }
        except Exception as e:
            raise Exception(f"Retry also failed: {e}")
    
    def _remove_server_from_pool(self, server_id: str):
        """Remove unhealthy server from active pool"""
        if server_id in self.active_servers:
            self.active_servers.remove(server_id)
            self.servers[server_id].state = ServerState.FAILED
            print(f"Removed server {server_id} from active pool")
            
            self._send_alert(f"Server {server_id} removed from pool due to health issues")
    
    def _add_server_to_pool(self, server_id: str):
        """Add recovered server back to active pool"""
        if server_id not in self.active_servers:
            self.active_servers.add(server_id)
            self.servers[server_id].state = ServerState.ACTIVE
            print(f"Added server {server_id} back to active pool")
            
            self._send_alert(f"Server {server_id} recovered and added back to pool")
    
    def start_monitoring(self):
        """Start health monitoring for all servers"""
        def monitor():
            while True:
                self._health_check_cycle()
                time.sleep(self.health_check_interval)
        
        monitor_thread = threading.Thread(target=monitor)
        monitor_thread.daemon = True
        monitor_thread.start()
    
    def _health_check_cycle(self):
        """Perform health checks on all servers"""
        for server_id, server in self.servers.items():
            
            # Simulate health check
            if self._perform_health_check(server_id):
                # Server is healthy
                if server.health_score < 100:
                    server.health_score = min(100, server.health_score + 5)
                
                # Add back to pool if it was removed
                if server_id not in self.active_servers and server.health_score > 50:
                    self._add_server_to_pool(server_id)
            
            else:
                # Health check failed
                server.health_score = max(0, server.health_score - 20)
                
                if server.health_score < 20:
                    self._remove_server_from_pool(server_id)
    
    def _perform_health_check(self, server_id: str) -> bool:
        """Perform health check on specific server"""
        try:
            # Simulate health check (HTTP GET /health, ping, etc.)
            server = self.servers[server_id]
            
            # Simulate occasional health check failures
            failure_rate = (100 - server.health_score) / 500
            if random.random() < failure_rate:
                return False
            
            # Update heartbeat
            server.last_heartbeat = time.time()
            return True
            
        except Exception as e:
            print(f"Health check failed for {server_id}: {e}")
            return False
    
    def _send_alert(self, message: str):
        """Send cluster alert"""
        print(f"CLUSTER ALERT: {message}")
    
    def get_cluster_status(self) -> dict:
        """Get comprehensive cluster status"""
        total_requests = sum(self.request_counts.values())
        
        servers_status = {}
        for server_id, server in self.servers.items():
            avg_response_time = 0
            if self.response_times[server_id]:
                avg_response_time = sum(self.response_times[server_id]) / len(self.response_times[server_id])
            
            servers_status[server_id] = {
                'state': server.state.value,
                'health_score': server.health_score,
                'requests_handled': self.request_counts[server_id],
                'load_percentage': (self.request_counts[server_id] / total_requests * 100) if total_requests > 0 else 0,
                'avg_response_time': avg_response_time,
                'in_active_pool': server_id in self.active_servers
            }
        
        return {
            'total_requests': total_requests,
            'active_servers': len(self.active_servers),
            'total_servers': len(self.servers),
            'servers': servers_status
        }

# Example usage
servers = [
    Server("web-01", "192.168.1.10", 8080, ServerState.ACTIVE, time.time()),
    Server("web-02", "192.168.1.11", 8080, ServerState.ACTIVE, time.time()),
    Server("web-03", "192.168.1.12", 8080, ServerState.ACTIVE, time.time())
]

cluster = LoadBalancedCluster(servers)

# Simulate requests
print("Processing requests...")
for i in range(20):
    try:
        request = {'id': i, 'data': f'request_{i}'}
        response = cluster.route_request(request)
        print(f"Request {i}: {response['status']} from {response['server_id']}")
    except Exception as e:
        print(f"Request {i} failed: {e}")
    
    time.sleep(0.5)

print("\nCluster Status:")
status = cluster.get_cluster_status()
for server_id, server_status in status['servers'].items():
    print(f"{server_id}: {server_status['state']}, Health: {server_status['health_score']}, "
          f"Requests: {server_status['requests_handled']}, Load: {server_status['load_percentage']:.1f}%")
```

## Database Failover Strategies

### 1. Master-Slave Replication with Failover

```python
import threading
import time
from enum import Enum

class DatabaseRole(Enum):
    MASTER = "master"
    SLAVE = "slave"
    FAILED = "failed"

class DatabaseServer:
    def __init__(self, server_id: str, host: str, role: DatabaseRole):
        self.server_id = server_id
        self.host = host
        self.role = role
        self.is_healthy = True
        self.last_heartbeat = time.time()
        self.replication_lag = 0  # seconds behind master
        self.data_version = 0
        self.connections = 0
        
    def execute_query(self, query: str, is_write: bool = False) -> dict:
        """Execute database query"""
        if not self.is_healthy:
            raise Exception(f"Database {self.server_id} is not healthy")
        
        if is_write and self.role != DatabaseRole.MASTER:
            raise Exception(f"Write operations not allowed on {self.role.value} database")
        
        # Simulate query execution
        execution_time = 0.05 + (self.replication_lag * 0.01)
        time.sleep(execution_time)
        
        if is_write:
            self.data_version += 1
        
        return {
            'status': 'success',
            'execution_time': execution_time,
            'server': self.server_id,
            'data_version': self.data_version
        }

class DatabaseFailoverManager:
    def __init__(self, master: DatabaseServer, slaves: list):
        self.master = master
        self.slaves = {slave.server_id: slave for slave in slaves}
        self.all_servers = {master.server_id: master, **self.slaves}
        
        self.failover_in_progress = False
        self.monitoring_active = True
        
        # Set initial roles
        self.master.role = DatabaseRole.MASTER
        for slave in slaves:
            slave.role = DatabaseRole.SLAVE
        
        self.start_monitoring()
    
    def route_query(self, query: str, is_write: bool = False) -> dict:
        """Route query to appropriate database server"""
        
        if is_write:
            # All writes go to master
            if not self.master.is_healthy:
                if not self.failover_in_progress:
                    self._initiate_failover()
                raise Exception("Master database unavailable and failover in progress")
            
            return self.master.execute_query(query, is_write=True)
        
        else:
            # Reads can go to master or slaves
            available_servers = [
                server for server in self.all_servers.values()
                if server.is_healthy and server.role in [DatabaseRole.MASTER, DatabaseRole.SLAVE]
            ]
            
            if not available_servers:
                raise Exception("No healthy database servers available")
            
            # Choose server with least connections
            selected_server = min(available_servers, key=lambda s: s.connections)
            selected_server.connections += 1
            
            try:
                result = selected_server.execute_query(query, is_write=False)
                return result
            finally:
                selected_server.connections -= 1
    
    def _initiate_failover(self):
        """Initiate database failover process"""
        
        if self.failover_in_progress:
            return
        
        self.failover_in_progress = True
        print(f"CRITICAL: Master database {self.master.server_id} failed! Initiating failover...")
        
        try:
            # 1. Select best slave for promotion
            new_master = self._select_promotion_candidate()
            
            if not new_master:
                raise Exception("No suitable slave available for promotion")
            
            # 2. Promote slave to master
            self._promote_slave_to_master(new_master)
            
            # 3. Reconfigure remaining slaves
            self._reconfigure_slaves(new_master)
            
            # 4. Update application connections
            self._update_connections(new_master)
            
            print(f"Failover completed! {new_master.server_id} is now the master")
            
        except Exception as e:
            print(f"Failover failed: {e}")
            raise
        finally:
            self.failover_in_progress = False
    
    def _select_promotion_candidate(self) -> DatabaseServer:
        """Select the best slave to promote to master"""
        
        healthy_slaves = [
            slave for slave in self.slaves.values()
            if slave.is_healthy and slave.role == DatabaseRole.SLAVE
        ]
        
        if not healthy_slaves:
            return None
        
        # Choose slave with least replication lag and highest data version
        best_slave = min(
            healthy_slaves,
            key=lambda s: (s.replication_lag, -s.data_version)
        )
        
        print(f"Selected {best_slave.server_id} for promotion (lag: {best_slave.replication_lag}s)")
        return best_slave
    
    def _promote_slave_to_master(self, slave: DatabaseServer):
        """Promote a slave to master"""
        
        print(f"Promoting {slave.server_id} to master...")
        
        # 1. Stop replication on the promoted slave
        print("  - Stopping replication")
        
        # 2. Enable write operations
        slave.role = DatabaseRole.MASTER
        print("  - Enabled write operations")
        
        # 3. Update master reference
        old_master = self.master
        self.master = slave
        old_master.role = DatabaseRole.FAILED
        
        # 4. Remove from slaves list
        if slave.server_id in self.slaves:
            del self.slaves[slave.server_id]
        
        print(f"  - {slave.server_id} is now the master")
    
    def _reconfigure_slaves(self, new_master: DatabaseServer):
        """Reconfigure remaining slaves to replicate from new master"""
        
        for slave in self.slaves.values():
            if slave.is_healthy:
                print(f"  - Reconfiguring {slave.server_id} to replicate from {new_master.server_id}")
                # In real implementation: change replication source
                slave.replication_lag = 0  # Reset lag after reconfiguration
    
    def _update_connections(self, new_master: DatabaseServer):
        """Update application connections to point to new master"""
        
        print(f"  - Updating application connections to {new_master.server_id}")
        # In real implementation:
        # - Update connection strings
        # - Update DNS records
        # - Notify application instances
        # - Update load balancer configuration
    
    def start_monitoring(self):
        """Start database health monitoring"""
        
        def monitor():
            while self.monitoring_active:
                self._health_check_cycle()
                time.sleep(5)  # Check every 5 seconds
        
        monitor_thread = threading.Thread(target=monitor)
        monitor_thread.daemon = True
        monitor_thread.start()
    
    def _health_check_cycle(self):
        """Perform health checks on all database servers"""
        
        for server in self.all_servers.values():
            try:
                # Simulate health check
                self._perform_database_health_check(server)
                
                if not server.is_healthy:
                    server.is_healthy = True
                    print(f"Database {server.server_id} recovered")
                
            except Exception as e:
                if server.is_healthy:
                    server.is_healthy = False
                    print(f"Database {server.server_id} health check failed: {e}")
                    
                    # If master failed, initiate failover
                    if server == self.master and not self.failover_in_progress:
                        threading.Thread(target=self._initiate_failover).start()
    
    def _perform_database_health_check(self, server: DatabaseServer):
        """Perform health check on database server"""
        
        # Simulate health check query
        if server.role == DatabaseRole.FAILED:
            raise Exception("Server marked as failed")
        
        # Simulate occasional failures
        import random
        if random.random() < 0.02:  # 2% failure rate
            raise Exception("Health check timeout")
        
        server.last_heartbeat = time.time()
        
        # Update replication lag for slaves
        if server.role == DatabaseRole.SLAVE and self.master.is_healthy:
            # Simulate replication lag
            server.replication_lag = random.uniform(0, 2)  # 0-2 seconds lag
            server.data_version = max(0, self.master.data_version - random.randint(0, 5))
    
    def get_cluster_status(self) -> dict:
        """Get database cluster status"""
        
        servers_status = {}
        for server_id, server in self.all_servers.items():
            servers_status[server_id] = {
                'role': server.role.value,
                'healthy': server.is_healthy,
                'replication_lag': server.replication_lag,
                'data_version': server.data_version,
                'connections': server.connections,
                'last_heartbeat_ago': time.time() - server.last_heartbeat
            }
        
        return {
            'master_server': self.master.server_id,
            'total_slaves': len(self.slaves),
            'healthy_slaves': len([s for s in self.slaves.values() if s.is_healthy]),
            'failover_in_progress': self.failover_in_progress,
            'servers': servers_status
        }

# Example usage
master_db = DatabaseServer("db-master-01", "192.168.1.20", DatabaseRole.MASTER)
slave_dbs = [
    DatabaseServer("db-slave-01", "192.168.1.21", DatabaseRole.SLAVE),
    DatabaseServer("db-slave-02", "192.168.1.22", DatabaseRole.SLAVE)
]

db_failover = DatabaseFailoverManager(master_db, slave_dbs)

# Simulate database operations
print("Processing database operations...")

try:
    # Write operations
    result = db_failover.route_query("INSERT INTO users VALUES (...)", is_write=True)
    print(f"Write operation: {result}")
    
    # Read operations
    for i in range(5):
        result = db_failover.route_query("SELECT * FROM users", is_write=False)
        print(f"Read operation {i}: served by {result['server']}")
        time.sleep(1)
    
    print("\nDatabase Cluster Status:")
    status = db_failover.get_cluster_status()
    print(f"Master: {status['master_server']}")
    print(f"Healthy slaves: {status['healthy_slaves']}/{status['total_slaves']}")
    
    for server_id, server_status in status['servers'].items():
        print(f"{server_id}: {server_status['role']}, healthy: {server_status['healthy']}, "
              f"lag: {server_status['replication_lag']:.2f}s")

except Exception as e:
    print(f"Database operation failed: {e}")
```

## Network and Infrastructure Failover

### 1. Multi-Region Failover

```python
from dataclasses import dataclass
from typing import Dict, List
import json

@dataclass
class Region:
    name: str
    location: str
    is_primary: bool
    latency_to_users: float  # Average latency in ms
    capacity: int  # Max requests per second
    current_load: int = 0
    is_healthy: bool = True

class MultiRegionFailover:
    def __init__(self, regions: List[Region]):
        self.regions = {region.name: region for region in regions}
        self.primary_region = next(r for r in regions if r.is_primary)
        self.traffic_distribution = {}
        self.failover_policies = {
            'auto_failover_threshold': 0.8,  # Failover when primary is 80% unhealthy
            'failback_threshold': 0.9,        # Failback when primary is 90% healthy
            'max_latency_increase': 2.0       # Max 2x latency increase acceptable
        }
        
    def route_traffic(self, user_location: str, request_load: int = 1) -> Dict:
        """Route traffic based on region health and proximity"""
        
        # Get healthy regions
        healthy_regions = [r for r in self.regions.values() if r.is_healthy]
        
        if not healthy_regions:
            raise Exception("No healthy regions available!")
        
        # Calculate best region
        best_region = self._select_best_region(healthy_regions, user_location, request_load)
        
        # Update load
        best_region.current_load += request_load
        
        # Record traffic distribution
        if best_region.name not in self.traffic_distribution:
            self.traffic_distribution[best_region.name] = 0
        self.traffic_distribution[best_region.name] += request_load
        
        return {
            'region': best_region.name,
            'location': best_region.location,
            'latency': best_region.latency_to_users,
            'is_primary': best_region.is_primary,
            'load_after_request': best_region.current_load
        }
    
    def _select_best_region(self, healthy_regions: List[Region], 
                           user_location: str, request_load: int) -> Region:
        """Select the best region for routing traffic"""
        
        # If primary region is healthy and has capacity, prefer it
        if (self.primary_region in healthy_regions and 
            self.primary_region.current_load + request_load <= self.primary_region.capacity):
            return self.primary_region
        
        # Otherwise, find best secondary region
        best_region = None
        best_score = float('inf')
        
        for region in healthy_regions:
            # Skip if region is at capacity
            if region.current_load + request_load > region.capacity:
                continue
            
            # Calculate score based on latency and load
            load_factor = region.current_load / region.capacity
            latency_penalty = region.latency_to_users
            
            # Prefer regions with lower latency and load
            score = latency_penalty * (1 + load_factor)
            
            if score < best_score:
                best_score = score
                best_region = region
        
        if not best_region:
            # All regions at capacity, use least loaded
            best_region = min(healthy_regions, key=lambda r: r.current_load / r.capacity)
        
        return best_region
    
    def handle_region_failure(self, region_name: str):
        """Handle region failure"""
        
        if region_name not in self.regions:
            return
        
        failed_region = self.regions[region_name]
        failed_region.is_healthy = False
        
        print(f"REGION FAILURE: {region_name} ({failed_region.location}) is now unhealthy")
        
        # If primary region failed, initiate failover
        if failed_region.is_primary:
            self._initiate_region_failover()
        
        # Redistribute traffic from failed region
        self._redistribute_traffic(failed_region)
    
    def _initiate_region_failover(self):
        """Initiate failover from primary region"""
        
        print("Initiating multi-region failover...")
        
        # Find best backup region
        healthy_regions = [r for r in self.regions.values() if r.is_healthy and not r.is_primary]
        
        if not healthy_regions:
            print("CRITICAL: No healthy backup regions available!")
            return
        
        # Select new primary (best capacity and lowest latency)
        new_primary = max(healthy_regions, 
                         key=lambda r: r.capacity / (1 + r.latency_to_users))
        
        print(f"Promoting {new_primary.name} ({new_primary.location}) to primary region")
        
        # Update DNS and load balancer configurations
        self._update_global_routing(new_primary)
        
        # Send alerts
        self._send_regional_alert(
            "REGION_FAILOVER", 
            f"Failed over from {self.primary_region.name} to {new_primary.name}"
        )
    
    def _redistribute_traffic(self, failed_region: Region):
        """Redistribute traffic from failed region"""
        
        if failed_region.current_load == 0:
            return
        
        print(f"Redistributing {failed_region.current_load} units of traffic from {failed_region.name}")
        
        healthy_regions = [r for r in self.regions.values() if r.is_healthy]
        
        if not healthy_regions:
            print("No healthy regions for traffic redistribution!")
            return
        
        # Distribute load based on available capacity
        total_available_capacity = sum(
            max(0, r.capacity - r.current_load) for r in healthy_regions
        )
        
        if total_available_capacity == 0:
            print("All regions at capacity - traffic will be dropped!")
            return
        
        # Redistribute proportionally
        traffic_to_redistribute = failed_region.current_load
        
        for region in healthy_regions:
            available_capacity = max(0, region.capacity - region.current_load)
            proportion = available_capacity / total_available_capacity
            additional_load = int(traffic_to_redistribute * proportion)
            
            region.current_load += additional_load
            print(f"  Redirected {additional_load} units to {region.name}")
        
        failed_region.current_load = 0
    
    def handle_region_recovery(self, region_name: str):
        """Handle region recovery"""
        
        if region_name not in self.regions:
            return
        
        recovered_region = self.regions[region_name]
        recovered_region.is_healthy = True
        recovered_region.current_load = 0  # Start fresh
        
        print(f"REGION RECOVERY: {region_name} ({recovered_region.location}) is now healthy")
        
        # If this was the original primary, consider failback
        if recovered_region.is_primary:
            self._consider_failback(recovered_region)
        
        self._send_regional_alert(
            "REGION_RECOVERY", 
            f"Region {region_name} has recovered and is available"
        )
    
    def _consider_failback(self, original_primary: Region):
        """Consider failing back to original primary region"""
        
        print(f"Considering failback to original primary: {original_primary.name}")
        
        # Check if conditions are met for failback
        current_primary = self._get_current_primary()
        
        # Failback if original primary has better capacity or latency
        should_failback = (
            original_primary.capacity > current_primary.capacity or
            original_primary.latency_to_users < current_primary.latency_to_users
        )
        
        if should_failback:
            print(f"Initiating failback to {original_primary.name}")
            self._update_global_routing(original_primary)
            
            self._send_regional_alert(
                "REGION_FAILBACK", 
                f"Failed back to original primary region {original_primary.name}"
            )
        else:
            print(f"Staying with current primary: {current_primary.name}")
    
    def _get_current_primary(self) -> Region:
        """Get the currently active primary region"""
        # In real implementation, this would check actual routing configuration
        healthy_regions = [r for r in self.regions.values() if r.is_healthy]
        return max(healthy_regions, key=lambda r: r.current_load) if healthy_regions else None
    
    def _update_global_routing(self, new_primary: Region):
        """Update global routing to new primary region"""
        
        print(f"Updating global routing to {new_primary.name}")
        
        # In real implementation:
        # - Update DNS records (e.g., Route 53 health checks)
        # - Update CDN configuration
        # - Update API gateway routing
        # - Update load balancer configuration
        # - Notify monitoring systems
    
    def _send_regional_alert(self, alert_type: str, message: str):
        """Send regional failover alerts"""
        
        print(f"REGIONAL ALERT [{alert_type}]: {message}")
        
        # In real implementation:
        # - Send to incident management system
        # - Notify on-call engineers
        # - Update status page
        # - Log to centralized monitoring
    
    def get_global_status(self) -> Dict:
        """Get global infrastructure status"""
        
        healthy_regions = [r for r in self.regions.values() if r.is_healthy]
        total_capacity = sum(r.capacity for r in healthy_regions)
        total_load = sum(r.current_load for r in healthy_regions)
        
        regions_status = {}
        for region_name, region in self.regions.items():
            regions_status[region_name] = {
                'location': region.location,
                'is_primary': region.is_primary,
                'is_healthy': region.is_healthy,
                'current_load': region.current_load,
                'capacity': region.capacity,
                'utilization': (region.current_load / region.capacity * 100) if region.capacity > 0 else 0,
                'latency': region.latency_to_users
            }
        
        return {
            'total_regions': len(self.regions),
            'healthy_regions': len(healthy_regions),
            'global_capacity': total_capacity,
            'global_load': total_load,
            'global_utilization': (total_load / total_capacity * 100) if total_capacity > 0 else 0,
            'traffic_distribution': self.traffic_distribution,
            'regions': regions_status
        }

# Example usage
regions = [
    Region("us-east-1", "Virginia, USA", is_primary=True, latency_to_users=50, capacity=1000),
    Region("us-west-2", "Oregon, USA", is_primary=False, latency_to_users=80, capacity=800),
    Region("eu-west-1", "Ireland", is_primary=False, latency_to_users=120, capacity=600),
    Region("ap-southeast-1", "Singapore", is_primary=False, latency_to_users=200, capacity=400)
]

multi_region = MultiRegionFailover(regions)

# Simulate traffic routing
print("Routing traffic across regions...")
for i in range(20):
    result = multi_region.route_traffic("east-coast-user", request_load=10)
    print(f"Request {i}: routed to {result['region']} (latency: {result['latency']}ms)")

print("\nGlobal Status Before Failure:")
status = multi_region.get_global_status()
for region_name, region_status in status['regions'].items():
    print(f"{region_name}: {region_status['utilization']:.1f}% utilized, "
          f"{'healthy' if region_status['is_healthy'] else 'unhealthy'}")

# Simulate primary region failure
print("\n--- Simulating primary region failure ---")
multi_region.handle_region_failure("us-east-1")

# Continue routing traffic after failure
print("\nRouting traffic after failover...")
for i in range(10):
    result = multi_region.route_traffic("east-coast-user", request_load=10)
    print(f"Request {i}: routed to {result['region']} (latency: {result['latency']}ms)")

print("\nGlobal Status After Failover:")
status = multi_region.get_global_status()
for region_name, region_status in status['regions'].items():
    print(f"{region_name}: {region_status['utilization']:.1f}% utilized, "
          f"{'healthy' if region_status['is_healthy'] else 'unhealthy'}")
```

## Conclusion

Failover is essential for building resilient systems that can withstand various types of failures. Key takeaways:

1. **Plan for failure**: Design systems with failover in mind from the beginning
2. **Monitor continuously**: Implement comprehensive health checking and monitoring
3. **Automate failover**: Manual processes are too slow for critical systems
4. **Test regularly**: Regularly test failover procedures to ensure they work
5. **Consider data consistency**: Plan how to handle data during failover scenarios
6. **Have rollback plans**: Be prepared to fail back to primary systems when they recover

**Failover Design Principles:**
- **Minimize Recovery Time Objective (RTO)**: How quickly you can recover
- **Minimize Recovery Point Objective (RPO)**: How much data you can afford to lose
- **Design for different failure scenarios**: Hardware, software, network, and regional failures
- **Implement proper monitoring**: Health checks, heartbeats, and alerting
- **Plan for cascading failures**: One failure shouldn't trigger others

**Common Failover Strategies:**
- **Active-Passive**: Simple but wastes resources
- **Active-Active**: Complex but provides better resource utilization
- **Database replication**: Master-slave with automated promotion
- **Multi-region**: Geographic redundancy for disaster recovery
- **Circuit breakers**: Prevent cascading failures in microservices

**Testing and Validation:**
- Regular failover drills
- Chaos engineering practices
- Automated testing of failover scenarios
- Documentation of procedures
- Post-incident reviews and improvements

Remember: Failover is not just about technology—it requires operational procedures, monitoring, alerting, and regular testing to be effective. The goal is to minimize downtime and data loss while maintaining service quality during failures.