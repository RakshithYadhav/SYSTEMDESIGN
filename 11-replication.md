# Database Replication

Database replication is like having multiple copies of an important document stored in different places. When one copy gets damaged or lost, you can still access the information from another copy. In distributed systems, replication ensures data availability, improves read performance, and provides fault tolerance.

## What is Database Replication?

Database replication is the process of copying and maintaining database objects (tables, schemas, etc.) in multiple database instances across different locations. It ensures that the same data is available on multiple servers, providing redundancy and improved access speed.

### Key Benefits

1. **High Availability**: If one database fails, others can continue serving requests
2. **Improved Performance**: Read operations can be distributed across multiple replicas
3. **Disaster Recovery**: Geographic replicas protect against regional failures
4. **Load Distribution**: Spread database load across multiple servers
5. **Data Locality**: Place data closer to users for reduced latency

## Types of Replication

### 1. Master-Slave (Primary-Secondary) Replication

One primary database handles all writes, while one or more secondary databases receive copies of the data.

```python
import time
import threading
import uuid
from enum import Enum
from dataclasses import dataclass, field
from typing import Dict, List, Optional
import json

class ReplicationRole(Enum):
    MASTER = "master"
    SLAVE = "slave"

class TransactionStatus(Enum):
    PENDING = "pending"
    COMMITTED = "committed"
    FAILED = "failed"

@dataclass
class Transaction:
    id: str
    sql: str
    timestamp: float
    status: TransactionStatus = TransactionStatus.PENDING
    data: dict = field(default_factory=dict)

class DatabaseNode:
    def __init__(self, node_id: str, role: ReplicationRole):
        self.node_id = node_id
        self.role = role
        self.data = {}  # Simulated database storage
        self.transaction_log = []  # Write-ahead log
        self.last_replicated_transaction = None
        self.replication_lag = 0.0
        self.is_healthy = True
        self.connections = 0
    
    def execute_transaction(self, sql: str, data: dict = None) -> Transaction:
        """Execute a database transaction"""
        
        if not self.is_healthy:
            raise Exception(f"Node {self.node_id} is not healthy")
        
        if self.role == ReplicationRole.SLAVE and self._is_write_operation(sql):
            raise Exception(f"Write operations not allowed on slave node {self.node_id}")
        
        transaction = Transaction(
            id=str(uuid.uuid4()),
            sql=sql,
            timestamp=time.time(),
            data=data or {}
        )
        
        try:
            # Simulate transaction execution
            if self._is_write_operation(sql):
                self._execute_write(transaction)
            else:
                self._execute_read(transaction)
            
            transaction.status = TransactionStatus.COMMITTED
            
            # Add to transaction log for replication
            if self.role == ReplicationRole.MASTER:
                self.transaction_log.append(transaction)
            
            return transaction
            
        except Exception as e:
            transaction.status = TransactionStatus.FAILED
            raise e
    
    def _is_write_operation(self, sql: str) -> bool:
        """Check if SQL operation is a write operation"""
        write_keywords = ['INSERT', 'UPDATE', 'DELETE', 'CREATE', 'DROP', 'ALTER']
        return any(keyword in sql.upper() for keyword in write_keywords)
    
    def _execute_write(self, transaction: Transaction):
        """Execute write operation"""
        
        # Simulate write operation based on SQL
        if 'INSERT' in transaction.sql.upper():
            table_name = self._extract_table_name(transaction.sql)
            if table_name not in self.data:
                self.data[table_name] = []
            self.data[table_name].append(transaction.data)
        
        elif 'UPDATE' in transaction.sql.upper():
            table_name = self._extract_table_name(transaction.sql)
            if table_name in self.data:
                # Simplified update logic
                for record in self.data[table_name]:
                    if record.get('id') == transaction.data.get('id'):
                        record.update(transaction.data)
        
        elif 'DELETE' in transaction.sql.upper():
            table_name = self._extract_table_name(transaction.sql)
            if table_name in self.data:
                self.data[table_name] = [
                    record for record in self.data[table_name]
                    if record.get('id') != transaction.data.get('id')
                ]
        
        time.sleep(0.01)  # Simulate write latency
    
    def _execute_read(self, transaction: Transaction):
        """Execute read operation"""
        table_name = self._extract_table_name(transaction.sql)
        
        if table_name in self.data:
            # Simulate read latency
            time.sleep(0.005)
            return self.data[table_name]
        return []
    
    def _extract_table_name(self, sql: str) -> str:
        """Extract table name from SQL (simplified)"""
        # Very basic SQL parsing - in reality you'd use a proper SQL parser
        words = sql.upper().split()
        
        if 'FROM' in words:
            from_index = words.index('FROM')
            if from_index + 1 < len(words):
                return words[from_index + 1].lower()
        
        if 'INTO' in words:
            into_index = words.index('INTO')
            if into_index + 1 < len(words):
                return words[into_index + 1].lower()
        
        if 'UPDATE' in words:
            update_index = words.index('UPDATE')
            if update_index + 1 < len(words):
                return words[update_index + 1].lower()
        
        return 'default_table'
    
    def get_replication_status(self) -> dict:
        """Get replication status information"""
        return {
            'node_id': self.node_id,
            'role': self.role.value,
            'is_healthy': self.is_healthy,
            'transaction_log_size': len(self.transaction_log),
            'last_replicated': self.last_replicated_transaction,
            'replication_lag': self.replication_lag,
            'data_size': sum(len(table) for table in self.data.values())
        }

class MasterSlaveReplication:
    def __init__(self, master: DatabaseNode, slaves: List[DatabaseNode]):
        self.master = master
        self.slaves = {slave.node_id: slave for slave in slaves}
        self.replication_threads = {}
        self.is_replicating = True
        
        # Ensure correct roles
        self.master.role = ReplicationRole.MASTER
        for slave in slaves:
            slave.role = ReplicationRole.SLAVE
        
        # Start replication for each slave
        self.start_replication()
    
    def start_replication(self):
        """Start replication threads for all slaves"""
        
        for slave_id, slave in self.slaves.items():
            thread = threading.Thread(
                target=self._replicate_to_slave,
                args=(slave,)
            )
            thread.daemon = True
            thread.start()
            self.replication_threads[slave_id] = thread
            
            print(f"Started replication to slave {slave_id}")
    
    def _replicate_to_slave(self, slave: DatabaseNode):
        """Continuously replicate transactions to a slave"""
        
        last_processed_index = 0
        
        while self.is_replicating:
            try:
                # Check for new transactions to replicate
                if last_processed_index < len(self.master.transaction_log):
                    
                    # Get transactions to replicate
                    transactions_to_replicate = self.master.transaction_log[last_processed_index:]
                    
                    for transaction in transactions_to_replicate:
                        if slave.is_healthy:
                            self._apply_transaction_to_slave(slave, transaction)
                            slave.last_replicated_transaction = transaction.id
                            last_processed_index += 1
                        else:
                            print(f"Slave {slave.node_id} is unhealthy, skipping replication")
                            break
                    
                    # Update replication lag
                    if transactions_to_replicate:
                        latest_transaction = transactions_to_replicate[-1]
                        slave.replication_lag = time.time() - latest_transaction.timestamp
                
                time.sleep(0.1)  # Replication interval
                
            except Exception as e:
                print(f"Replication error to slave {slave.node_id}: {e}")
                time.sleep(1)  # Wait before retry
    
    def _apply_transaction_to_slave(self, slave: DatabaseNode, transaction: Transaction):
        """Apply a transaction to a slave node"""
        
        try:
            # Simulate replication latency
            time.sleep(0.02)
            
            # Apply the transaction to slave
            if transaction.sql and transaction.data:
                slave._execute_write(transaction)
            
            print(f"Replicated transaction {transaction.id[:8]} to {slave.node_id}")
            
        except Exception as e:
            print(f"Failed to apply transaction {transaction.id} to {slave.node_id}: {e}")
            raise
    
    def execute_write(self, sql: str, data: dict = None) -> Transaction:
        """Execute write operation on master (will be replicated to slaves)"""
        
        if not self.master.is_healthy:
            raise Exception("Master database is not healthy")
        
        return self.master.execute_transaction(sql, data)
    
    def execute_read(self, sql: str, prefer_slave: bool = True) -> dict:
        """Execute read operation (can use slaves for load distribution)"""
        
        if prefer_slave:
            # Try to use a healthy slave first
            healthy_slaves = [slave for slave in self.slaves.values() if slave.is_healthy]
            
            if healthy_slaves:
                # Choose slave with lowest lag
                best_slave = min(healthy_slaves, key=lambda s: s.replication_lag)
                best_slave.connections += 1
                
                try:
                    result = best_slave.execute_transaction(sql)
                    return {
                        'data': result,
                        'served_by': best_slave.node_id,
                        'replication_lag': best_slave.replication_lag
                    }
                finally:
                    best_slave.connections -= 1
        
        # Fallback to master
        self.master.connections += 1
        try:
            result = self.master.execute_transaction(sql)
            return {
                'data': result,
                'served_by': self.master.node_id,
                'replication_lag': 0
            }
        finally:
            self.master.connections -= 1
    
    def get_cluster_status(self) -> dict:
        """Get overall cluster replication status"""
        
        slaves_status = {}
        for slave_id, slave in self.slaves.items():
            slaves_status[slave_id] = slave.get_replication_status()
        
        return {
            'master': self.master.get_replication_status(),
            'slaves': slaves_status,
            'total_slaves': len(self.slaves),
            'healthy_slaves': len([s for s in self.slaves.values() if s.is_healthy]),
            'avg_replication_lag': sum(s.replication_lag for s in self.slaves.values()) / len(self.slaves) if self.slaves else 0
        }
    
    def stop_replication(self):
        """Stop all replication threads"""
        self.is_replicating = False
        for thread in self.replication_threads.values():
            thread.join(timeout=1)

# Example usage
master_node = DatabaseNode("master-01", ReplicationRole.MASTER)
slave_nodes = [
    DatabaseNode("slave-01", ReplicationRole.SLAVE),
    DatabaseNode("slave-02", ReplicationRole.SLAVE)
]

replication = MasterSlaveReplication(master_node, slave_nodes)

print("Master-Slave Replication Demo")
print("=" * 40)

# Execute some write operations on master
print("\nExecuting write operations on master...")
for i in range(5):
    transaction = replication.execute_write(
        f"INSERT INTO users VALUES (...)",
        {'id': i, 'name': f'User {i}', 'email': f'user{i}@example.com'}
    )
    print(f"Transaction {transaction.id[:8]}: {transaction.status.value}")
    time.sleep(0.5)

# Execute read operations (should use slaves)
print("\nExecuting read operations...")
for i in range(3):
    result = replication.execute_read("SELECT * FROM users")
    print(f"Read {i}: served by {result['served_by']}, lag: {result['replication_lag']:.3f}s")
    time.sleep(1)

# Check cluster status
print("\nCluster Status:")
status = replication.get_cluster_status()
print(f"Master: {status['master']['node_id']} - {status['master']['transaction_log_size']} transactions")
for slave_id, slave_status in status['slaves'].items():
    print(f"Slave {slave_id}: lag {slave_status['replication_lag']:.3f}s, "
          f"data size: {slave_status['data_size']}")

replication.stop_replication()
```

### 2. Master-Master (Multi-Master) Replication

Multiple databases can accept writes and replicate to each other.

```python
import threading
import time
from typing import Set
from dataclasses import dataclass

@dataclass
class ConflictResolution:
    strategy: str  # 'timestamp', 'node_priority', 'manual'
    winner_node: str = None
    resolution_time: float = None

class MasterMasterNode(DatabaseNode):
    def __init__(self, node_id: str, priority: int = 1):
        super().__init__(node_id, ReplicationRole.MASTER)
        self.priority = priority  # Higher number = higher priority
        self.peer_nodes = {}  # node_id -> node reference
        self.conflict_log = []
        self.vector_clock = {}  # node_id -> last_seen_transaction_count
    
    def add_peer(self, peer_node: 'MasterMasterNode'):
        """Add a peer node for replication"""
        self.peer_nodes[peer_node.node_id] = peer_node
        self.vector_clock[peer_node.node_id] = 0
        self.vector_clock[self.node_id] = 0
    
    def execute_transaction(self, sql: str, data: dict = None) -> Transaction:
        """Execute transaction and replicate to peers"""
        
        transaction = super().execute_transaction(sql, data)
        
        if transaction.status == TransactionStatus.COMMITTED:
            # Update vector clock
            self.vector_clock[self.node_id] += 1
            transaction.vector_clock = self.vector_clock.copy()
            
            # Replicate to all peers
            self._replicate_to_peers(transaction)
        
        return transaction
    
    def _replicate_to_peers(self, transaction: Transaction):
        """Replicate transaction to all peer nodes"""
        
        for peer_id, peer_node in self.peer_nodes.items():
            if peer_node.is_healthy:
                try:
                    peer_node._receive_replicated_transaction(transaction, self.node_id)
                except Exception as e:
                    print(f"Failed to replicate to {peer_id}: {e}")
    
    def _receive_replicated_transaction(self, transaction: Transaction, source_node_id: str):
        """Receive and apply replicated transaction from peer"""
        
        # Check for conflicts
        conflict = self._detect_conflict(transaction)
        
        if conflict:
            resolution = self._resolve_conflict(transaction, conflict)
            self.conflict_log.append({
                'transaction': transaction,
                'conflict': conflict,
                'resolution': resolution,
                'timestamp': time.time()
            })
            
            if resolution.winner_node == self.node_id:
                # Our transaction wins, ignore incoming
                print(f"Conflict resolved: {self.node_id} wins over {source_node_id}")
                return
            else:
                # Incoming transaction wins, apply it
                print(f"Conflict resolved: {source_node_id} wins over {self.node_id}")
        
        # Apply the transaction
        try:
            if self._is_write_operation(transaction.sql):
                self._execute_write(transaction)
            
            # Update vector clock
            if hasattr(transaction, 'vector_clock'):
                for node_id, count in transaction.vector_clock.items():
                    self.vector_clock[node_id] = max(
                        self.vector_clock.get(node_id, 0), count
                    )
            
            print(f"Applied replicated transaction from {source_node_id} to {self.node_id}")
            
        except Exception as e:
            print(f"Failed to apply replicated transaction: {e}")
    
    def _detect_conflict(self, incoming_transaction: Transaction) -> dict:
        """Detect if incoming transaction conflicts with local data"""
        
        # Check if transaction affects same data
        table_name = self._extract_table_name(incoming_transaction.sql)
        
        if table_name in self.data and incoming_transaction.data:
            target_id = incoming_transaction.data.get('id')
            
            if target_id:
                # Check for concurrent modifications
                for local_transaction in reversed(self.transaction_log[-10:]):  # Check last 10
                    if (local_transaction.data.get('id') == target_id and
                        abs(local_transaction.timestamp - incoming_transaction.timestamp) < 5):  # Within 5 seconds
                        
                        return {
                            'type': 'concurrent_modification',
                            'local_transaction': local_transaction,
                            'incoming_transaction': incoming_transaction,
                            'affected_record_id': target_id
                        }
        
        return None
    
    def _resolve_conflict(self, incoming_transaction: Transaction, conflict: dict) -> ConflictResolution:
        """Resolve conflict between transactions"""
        
        local_transaction = conflict['local_transaction']
        
        # Strategy 1: Timestamp-based (Last Write Wins)
        if incoming_transaction.timestamp > local_transaction.timestamp:
            return ConflictResolution(
                strategy='timestamp',
                winner_node=self._get_transaction_source(incoming_transaction),
                resolution_time=time.time()
            )
        
        # Strategy 2: Node priority-based
        source_priority = self._get_node_priority(self._get_transaction_source(incoming_transaction))
        local_priority = self.priority
        
        if source_priority > local_priority:
            return ConflictResolution(
                strategy='node_priority',
                winner_node=self._get_transaction_source(incoming_transaction),
                resolution_time=time.time()
            )
        
        # Default: Local wins
        return ConflictResolution(
            strategy='local_wins',
            winner_node=self.node_id,
            resolution_time=time.time()
        )
    
    def _get_transaction_source(self, transaction: Transaction) -> str:
        """Get the source node of a transaction"""
        # In real implementation, this would be stored in transaction metadata
        return "unknown"
    
    def _get_node_priority(self, node_id: str) -> int:
        """Get priority of a node"""
        if node_id in self.peer_nodes:
            return self.peer_nodes[node_id].priority
        return 0

class MasterMasterReplication:
    def __init__(self, nodes: List[MasterMasterNode]):
        self.nodes = {node.node_id: node for node in nodes}
        
        # Set up peer relationships
        for node in nodes:
            for peer in nodes:
                if node.node_id != peer.node_id:
                    node.add_peer(peer)
        
        print(f"Set up master-master replication with {len(nodes)} nodes")
    
    def execute_write(self, node_id: str, sql: str, data: dict = None) -> Transaction:
        """Execute write on specific master node"""
        
        if node_id not in self.nodes:
            raise Exception(f"Node {node_id} not found")
        
        node = self.nodes[node_id]
        if not node.is_healthy:
            raise Exception(f"Node {node_id} is not healthy")
        
        return node.execute_transaction(sql, data)
    
    def execute_read(self, node_id: str = None, sql: str = "") -> dict:
        """Execute read on any available master node"""
        
        available_nodes = [node for node in self.nodes.values() if node.is_healthy]
        
        if not available_nodes:
            raise Exception("No healthy nodes available")
        
        if node_id and node_id in self.nodes and self.nodes[node_id].is_healthy:
            selected_node = self.nodes[node_id]
        else:
            # Choose node with least connections
            selected_node = min(available_nodes, key=lambda n: n.connections)
        
        selected_node.connections += 1
        try:
            result = selected_node.execute_transaction(sql)
            return {
                'data': result,
                'served_by': selected_node.node_id
            }
        finally:
            selected_node.connections -= 1
    
    def get_cluster_status(self) -> dict:
        """Get cluster-wide status"""
        
        nodes_status = {}
        total_conflicts = 0
        
        for node_id, node in self.nodes.items():
            node_conflicts = len(node.conflict_log)
            total_conflicts += node_conflicts
            
            nodes_status[node_id] = {
                'node_id': node_id,
                'priority': node.priority,
                'is_healthy': node.is_healthy,
                'transaction_count': len(node.transaction_log),
                'conflicts': node_conflicts,
                'data_size': sum(len(table) for table in node.data.values()),
                'vector_clock': node.vector_clock.copy()
            }
        
        return {
            'total_nodes': len(self.nodes),
            'healthy_nodes': len([n for n in self.nodes.values() if n.is_healthy]),
            'total_conflicts': total_conflicts,
            'nodes': nodes_status
        }

# Example usage
master_nodes = [
    MasterMasterNode("master-us-east", priority=3),
    MasterMasterNode("master-us-west", priority=2),
    MasterMasterNode("master-eu", priority=1)
]

mm_replication = MasterMasterReplication(master_nodes)

print("Master-Master Replication Demo")
print("=" * 40)

# Execute writes on different masters
print("\nExecuting writes on different masters...")

# Write to US East
transaction1 = mm_replication.execute_write(
    "master-us-east",
    "INSERT INTO users VALUES (...)",
    {'id': 1, 'name': 'User from US East', 'email': 'user1@east.com'}
)

time.sleep(0.1)

# Write to US West
transaction2 = mm_replication.execute_write(
    "master-us-west", 
    "INSERT INTO users VALUES (...)",
    {'id': 2, 'name': 'User from US West', 'email': 'user2@west.com'}
)

time.sleep(0.1)

# Create a conflict - both masters modify same record
print("\nCreating conflict - both masters modify same record...")

mm_replication.execute_write(
    "master-us-east",
    "UPDATE users SET name = 'Updated from East'",
    {'id': 1, 'name': 'Updated from East'}
)

mm_replication.execute_write(
    "master-us-west",
    "UPDATE users SET name = 'Updated from West'", 
    {'id': 1, 'name': 'Updated from West'}
)

time.sleep(0.5)  # Allow replication to process

# Check cluster status
print("\nCluster Status:")
status = mm_replication.get_cluster_status()
print(f"Total conflicts detected: {status['total_conflicts']}")

for node_id, node_status in status['nodes'].items():
    print(f"{node_id}: priority={node_status['priority']}, "
          f"transactions={node_status['transaction_count']}, "
          f"conflicts={node_status['conflicts']}")
```

## Synchronous vs Asynchronous Replication

### Synchronous Replication
Data is replicated to replicas before confirming the transaction to the client.

```python
import threading
import time
from typing import List

class SynchronousReplication:
    def __init__(self, master: DatabaseNode, replicas: List[DatabaseNode], 
                 required_confirmations: int = None):
        self.master = master
        self.replicas = {replica.node_id: replica for replica in replicas}
        self.required_confirmations = required_confirmations or len(replicas)
        self.timeout = 5.0  # seconds
    
    def execute_write(self, sql: str, data: dict = None) -> dict:
        """Execute write with synchronous replication"""
        
        start_time = time.time()
        
        # 1. Execute on master first
        master_transaction = self.master.execute_transaction(sql, data)
        
        if master_transaction.status != TransactionStatus.COMMITTED:
            raise Exception("Master transaction failed")
        
        # 2. Replicate synchronously to replicas
        confirmations = self._replicate_synchronously(master_transaction)
        
        execution_time = time.time() - start_time
        
        if confirmations >= self.required_confirmations:
            return {
                'status': 'success',
                'transaction_id': master_transaction.id,
                'confirmations': confirmations,
                'execution_time': execution_time,
                'consistency': 'strong'
            }
        else:
            # Rollback if not enough confirmations
            self._rollback_transaction(master_transaction)
            raise Exception(f"Insufficient confirmations: {confirmations}/{self.required_confirmations}")
    
    def _replicate_synchronously(self, transaction: Transaction) -> int:
        """Replicate transaction synchronously to all replicas"""
        
        confirmations = 0
        threads = []
        results = {}
        
        def replicate_to_replica(replica_id: str, replica: DatabaseNode):
            try:
                # Apply transaction to replica
                replica._execute_write(transaction)
                results[replica_id] = True
            except Exception as e:
                print(f"Replication to {replica_id} failed: {e}")
                results[replica_id] = False
        
        # Start replication threads
        for replica_id, replica in self.replicas.items():
            if replica.is_healthy:
                thread = threading.Thread(
                    target=replicate_to_replica,
                    args=(replica_id, replica)
                )
                thread.start()
                threads.append(thread)
        
        # Wait for all replications to complete (with timeout)
        for thread in threads:
            thread.join(timeout=self.timeout)
        
        # Count successful confirmations
        confirmations = sum(1 for success in results.values() if success)
        
        return confirmations
    
    def _rollback_transaction(self, transaction: Transaction):
        """Rollback transaction on master (simplified)"""
        print(f"Rolling back transaction {transaction.id} due to insufficient confirmations")
        # In real implementation, this would undo the changes
    
    def execute_read(self, sql: str) -> dict:
        """Execute read (can use any replica for strong consistency)"""
        
        # With synchronous replication, all replicas have same data
        available_nodes = [self.master] + [r for r in self.replicas.values() if r.is_healthy]
        
        if not available_nodes:
            raise Exception("No healthy nodes available")
        
        # Choose node with least connections
        selected_node = min(available_nodes, key=lambda n: n.connections)
        selected_node.connections += 1
        
        try:
            result = selected_node.execute_transaction(sql)
            return {
                'data': result,
                'served_by': selected_node.node_id,
                'consistency': 'strong'
            }
        finally:
            selected_node.connections -= 1

class AsynchronousReplication:
    def __init__(self, master: DatabaseNode, replicas: List[DatabaseNode]):
        self.master = master
        self.replicas = {replica.node_id: replica for replica in replicas}
        self.replication_queue = []
        self.is_replicating = True
        self.replication_threads = {}
        
        self.start_async_replication()
    
    def execute_write(self, sql: str, data: dict = None) -> dict:
        """Execute write with asynchronous replication"""
        
        start_time = time.time()
        
        # Execute on master only
        master_transaction = self.master.execute_transaction(sql, data)
        
        if master_transaction.status != TransactionStatus.COMMITTED:
            raise Exception("Master transaction failed")
        
        # Queue for asynchronous replication
        self.replication_queue.append(master_transaction)
        
        execution_time = time.time() - start_time
        
        return {
            'status': 'success',
            'transaction_id': master_transaction.id,
            'execution_time': execution_time,
            'consistency': 'eventual',
            'queued_for_replication': True
        }
    
    def start_async_replication(self):
        """Start asynchronous replication threads"""
        
        for replica_id, replica in self.replicas.items():
            thread = threading.Thread(
                target=self._async_replication_worker,
                args=(replica,)
            )
            thread.daemon = True
            thread.start()
            self.replication_threads[replica_id] = thread
    
    def _async_replication_worker(self, replica: DatabaseNode):
        """Worker thread for asynchronous replication"""
        
        processed_transactions = 0
        
        while self.is_replicating:
            try:
                # Process transactions from queue
                if processed_transactions < len(self.replication_queue):
                    transaction = self.replication_queue[processed_transactions]
                    
                    if replica.is_healthy:
                        replica._execute_write(transaction)
                        replica.last_replicated_transaction = transaction.id
                        replica.replication_lag = time.time() - transaction.timestamp
                        
                        print(f"Async replicated {transaction.id[:8]} to {replica.node_id}")
                        processed_transactions += 1
                    else:
                        print(f"Replica {replica.node_id} unhealthy, skipping replication")
                
                time.sleep(0.1)  # Replication interval
                
            except Exception as e:
                print(f"Async replication error for {replica.node_id}: {e}")
                time.sleep(1)
    
    def execute_read(self, sql: str, allow_stale: bool = True) -> dict:
        """Execute read (may return stale data from replicas)"""
        
        if not allow_stale:
            # Read from master for fresh data
            result = self.master.execute_transaction(sql)
            return {
                'data': result,
                'served_by': self.master.node_id,
                'consistency': 'strong'
            }
        
        # Read from replica (potentially stale)
        healthy_replicas = [r for r in self.replicas.values() if r.is_healthy]
        
        if healthy_replicas:
            # Choose replica with lowest lag
            best_replica = min(healthy_replicas, key=lambda r: r.replication_lag)
            best_replica.connections += 1
            
            try:
                result = best_replica.execute_transaction(sql)
                return {
                    'data': result,
                    'served_by': best_replica.node_id,
                    'consistency': 'eventual',
                    'replication_lag': best_replica.replication_lag
                }
            finally:
                best_replica.connections -= 1
        
        # Fallback to master
        result = self.master.execute_transaction(sql)
        return {
            'data': result,
            'served_by': self.master.node_id,
            'consistency': 'strong'
        }

# Example comparing synchronous vs asynchronous
print("Synchronous vs Asynchronous Replication Comparison")
print("=" * 50)

# Setup nodes
master = DatabaseNode("master", ReplicationRole.MASTER)
replicas = [
    DatabaseNode("replica-1", ReplicationRole.SLAVE),
    DatabaseNode("replica-2", ReplicationRole.SLAVE)
]

# Test synchronous replication
print("\nTesting Synchronous Replication:")
sync_repl = SynchronousReplication(master, replicas, required_confirmations=2)

start_time = time.time()
sync_result = sync_repl.execute_write(
    "INSERT INTO users VALUES (...)",
    {'id': 1, 'name': 'Sync User'}
)
sync_time = time.time() - start_time

print(f"Sync write result: {sync_result['status']}")
print(f"Confirmations: {sync_result['confirmations']}")
print(f"Execution time: {sync_time:.3f}s")

# Test asynchronous replication
print("\nTesting Asynchronous Replication:")
async_repl = AsynchronousReplication(master, replicas)

start_time = time.time()
async_result = async_repl.execute_write(
    "INSERT INTO users VALUES (...)",
    {'id': 2, 'name': 'Async User'}
)
async_time = time.time() - start_time

print(f"Async write result: {async_result['status']}")
print(f"Consistency: {async_result['consistency']}")
print(f"Execution time: {async_time:.3f}s")

print(f"\nPerformance comparison:")
print(f"Synchronous: {sync_time:.3f}s (strong consistency)")
print(f"Asynchronous: {async_time:.3f}s (eventual consistency)")
print(f"Speedup: {sync_time/async_time:.1f}x faster")
```

## Data Consistency Models

### Eventually Consistent Systems

```python
import time
import random
from typing import Dict, List

class EventualConsistencyManager:
    def __init__(self, nodes: List[DatabaseNode]):
        self.nodes = {node.node_id: node for node in nodes}
        self.convergence_time = 10.0  # Time for system to converge
        self.anti_entropy_interval = 5.0  # How often to run anti-entropy
        self.is_running = True
        
        self.start_anti_entropy()
    
    def start_anti_entropy(self):
        """Start anti-entropy process to ensure eventual consistency"""
        
        def anti_entropy_worker():
            while self.is_running:
                try:
                    self._run_anti_entropy_round()
                    time.sleep(self.anti_entropy_interval)
                except Exception as e:
                    print(f"Anti-entropy error: {e}")
                    time.sleep(1)
        
        thread = threading.Thread(target=anti_entropy_worker)
        thread.daemon = True
        thread.start()
    
    def _run_anti_entropy_round(self):
        """Run one round of anti-entropy to sync nodes"""
        
        healthy_nodes = [node for node in self.nodes.values() if node.is_healthy]
        
        if len(healthy_nodes) < 2:
            return
        
        # Choose two random nodes to sync
        node1, node2 = random.sample(healthy_nodes, 2)
        
        # Exchange and merge transaction logs
        self._exchange_updates(node1, node2)
    
    def _exchange_updates(self, node1: DatabaseNode, node2: DatabaseNode):
        """Exchange updates between two nodes"""
        
        # Find transactions that node2 doesn't have
        node1_transactions = set(t.id for t in node1.transaction_log)
        node2_transactions = set(t.id for t in node2.transaction_log)
        
        # Sync missing transactions from node1 to node2
        missing_in_node2 = node1_transactions - node2_transactions
        for transaction in node1.transaction_log:
            if transaction.id in missing_in_node2:
                try:
                    node2._execute_write(transaction)
                    print(f"Anti-entropy: Applied {transaction.id[:8]} to {node2.node_id}")
                except Exception as e:
                    print(f"Anti-entropy error applying to {node2.node_id}: {e}")
        
        # Sync missing transactions from node2 to node1
        missing_in_node1 = node2_transactions - node1_transactions
        for transaction in node2.transaction_log:
            if transaction.id in missing_in_node1:
                try:
                    node1._execute_write(transaction)
                    print(f"Anti-entropy: Applied {transaction.id[:8]} to {node1.node_id}")
                except Exception as e:
                    print(f"Anti-entropy error applying to {node1.node_id}: {e}")
    
    def check_consistency(self) -> Dict:
        """Check current consistency state across nodes"""
        
        consistency_report = {
            'timestamp': time.time(),
            'nodes_checked': len(self.nodes),
            'inconsistencies': [],
            'is_consistent': True
        }
        
        # Compare data across all healthy nodes
        healthy_nodes = [node for node in self.nodes.values() if node.is_healthy]
        
        if len(healthy_nodes) < 2:
            return consistency_report
        
        # Check each table for consistency
        all_tables = set()
        for node in healthy_nodes:
            all_tables.update(node.data.keys())
        
        for table_name in all_tables:
            table_consistency = self._check_table_consistency(healthy_nodes, table_name)
            
            if not table_consistency['is_consistent']:
                consistency_report['inconsistencies'].append(table_consistency)
                consistency_report['is_consistent'] = False
        
        return consistency_report
    
    def _check_table_consistency(self, nodes: List[DatabaseNode], table_name: str) -> Dict:
        """Check consistency of a specific table across nodes"""
        
        table_data = {}
        for node in nodes:
            if table_name in node.data:
                # Create a comparable representation of the table
                table_data[node.node_id] = sorted(
                    node.data[table_name],
                    key=lambda x: str(x)  # Simple sorting for comparison
                )
            else:
                table_data[node.node_id] = []
        
        # Check if all nodes have the same data
        data_values = list(table_data.values())
        is_consistent = all(data == data_values[0] for data in data_values)
        
        return {
            'table': table_name,
            'is_consistent': is_consistent,
            'node_data_sizes': {node_id: len(data) for node_id, data in table_data.items()},
            'differences': self._find_data_differences(table_data) if not is_consistent else []
        }
    
    def _find_data_differences(self, table_data: Dict) -> List:
        """Find specific differences in table data across nodes"""
        
        differences = []
        
        # Compare each pair of nodes
        node_ids = list(table_data.keys())
        for i, node1_id in enumerate(node_ids):
            for node2_id in node_ids[i+1:]:
                node1_data = set(str(item) for item in table_data[node1_id])
                node2_data = set(str(item) for item in table_data[node2_id])
                
                only_in_node1 = node1_data - node2_data
                only_in_node2 = node2_data - node1_data
                
                if only_in_node1 or only_in_node2:
                    differences.append({
                        'nodes': [node1_id, node2_id],
                        'only_in_first': list(only_in_node1),
                        'only_in_second': list(only_in_node2)
                    })
        
        return differences

# Example usage
print("Eventual Consistency Demo")
print("=" * 30)

# Create nodes with some initial inconsistency
nodes = [
    DatabaseNode("node-1", ReplicationRole.MASTER),
    DatabaseNode("node-2", ReplicationRole.MASTER),
    DatabaseNode("node-3", ReplicationRole.MASTER)
]

# Add some inconsistent data
nodes[0].data['users'] = [{'id': 1, 'name': 'Alice'}, {'id': 2, 'name': 'Bob'}]
nodes[1].data['users'] = [{'id': 1, 'name': 'Alice'}]  # Missing Bob
nodes[2].data['users'] = [{'id': 1, 'name': 'Alice'}, {'id': 3, 'name': 'Charlie'}]  # Different user

consistency_manager = EventualConsistencyManager(nodes)

# Check initial consistency
print("Initial consistency check:")
report = consistency_manager.check_consistency()
print(f"Is consistent: {report['is_consistent']}")
if report['inconsistencies']:
    for inconsistency in report['inconsistencies']:
        print(f"Table '{inconsistency['table']}' inconsistent:")
        for node_id, size in inconsistency['node_data_sizes'].items():
            print(f"  {node_id}: {size} records")

# Wait for anti-entropy to run
print("\nWaiting for anti-entropy to converge...")
time.sleep(12)

# Check final consistency
print("\nFinal consistency check:")
final_report = consistency_manager.check_consistency()
print(f"Is consistent: {final_report['is_consistent']}")

consistency_manager.is_running = False
```

## Geographic Replication

### Cross-Region Replication

```python
from dataclasses import dataclass
from typing import Dict, List
import time

@dataclass
class Region:
    name: str
    location: str
    latency_to_regions: Dict[str, float]  # region_name -> latency_ms

class GeographicReplication:
    def __init__(self, regions: List[Region], nodes_per_region: int = 2):
        self.regions = {region.name: region for region in regions}
        self.nodes = {}  # region_name -> [nodes]
        self.cross_region_lag = {}  # (source_region, target_region) -> lag
        
        # Create nodes for each region
        for region in regions:
            region_nodes = []
            for i in range(nodes_per_region):
                node = DatabaseNode(f"{region.name}-node-{i}", ReplicationRole.MASTER)
                region_nodes.append(node)
            self.nodes[region.name] = region_nodes
        
        self.setup_cross_region_replication()
    
    def setup_cross_region_replication(self):
        """Setup replication between regions"""
        
        for source_region_name, source_region in self.regions.items():
            for target_region_name, target_region in self.regions.items():
                if source_region_name != target_region_name:
                    # Initialize cross-region lag
                    lag_key = (source_region_name, target_region_name)
                    base_lag = source_region.latency_to_regions.get(target_region_name, 100)
                    self.cross_region_lag[lag_key] = base_lag / 1000  # Convert to seconds
    
    def execute_write(self, region_name: str, sql: str, data: dict = None) -> dict:
        """Execute write in specific region and replicate globally"""
        
        if region_name not in self.nodes:
            raise Exception(f"Region {region_name} not found")
        
        # Execute on local region first
        primary_node = self.nodes[region_name][0]  # Use first node as primary
        start_time = time.time()
        
        transaction = primary_node.execute_transaction(sql, data)
        
        if transaction.status != TransactionStatus.COMMITTED:
            raise Exception("Local transaction failed")
        
        # Replicate to other regions asynchronously
        self._replicate_across_regions(transaction, source_region=region_name)
        
        execution_time = time.time() - start_time
        
        return {
            'status': 'success',
            'transaction_id': transaction.id,
            'source_region': region_name,
            'execution_time': execution_time,
            'consistency': 'regional_strong_global_eventual'
        }
    
    def _replicate_across_regions(self, transaction: Transaction, source_region: str):
        """Replicate transaction to all other regions"""
        
        def replicate_to_region(target_region_name: str):
            try:
                # Simulate cross-region network latency
                lag_key = (source_region, target_region_name)
                network_delay = self.cross_region_lag.get(lag_key, 0.1)
                time.sleep(network_delay)
                
                # Apply to target region
                target_nodes = self.nodes[target_region_name]
                for node in target_nodes:
                    if node.is_healthy:
                        node._execute_write(transaction)
                
                print(f"Cross-region replication: {source_region} → {target_region_name} "
                      f"(delay: {network_delay:.3f}s)")
                
            except Exception as e:
                print(f"Cross-region replication failed {source_region} → {target_region_name}: {e}")
        
        # Start replication threads for all other regions
        for target_region in self.regions.keys():
            if target_region != source_region:
                thread = threading.Thread(target=replicate_to_region, args=(target_region,))
                thread.daemon = True
                thread.start()
    
    def execute_read(self, region_name: str = None, sql: str = "", prefer_local: bool = True) -> dict:
        """Execute read with geographic optimization"""
        
        if region_name and region_name in self.nodes:
            # Read from specific region
            selected_region = region_name
        elif prefer_local:
            # Choose closest region (simplified - would use user's location)
            selected_region = list(self.regions.keys())[0]
        else:
            # Choose region with least load
            selected_region = self._find_least_loaded_region()
        
        # Execute read on selected region
        region_nodes = self.nodes[selected_region]
        healthy_nodes = [node for node in region_nodes if node.is_healthy]
        
        if not healthy_nodes:
            raise Exception(f"No healthy nodes in region {selected_region}")
        
        selected_node = min(healthy_nodes, key=lambda n: n.connections)
        selected_node.connections += 1
        
        try:
            result = selected_node.execute_transaction(sql)
            return {
                'data': result,
                'served_by': selected_node.node_id,
                'region': selected_region,
                'consistency': 'regional_strong'
            }
        finally:
            selected_node.connections -= 1
    
    def _find_least_loaded_region(self) -> str:
        """Find region with least total load"""
        
        region_loads = {}
        for region_name, nodes in self.nodes.items():
            total_connections = sum(node.connections for node in nodes if node.is_healthy)
            region_loads[region_name] = total_connections
        
        return min(region_loads.keys(), key=lambda r: region_loads[r])
    
    def get_global_status(self) -> dict:
        """Get status across all regions"""
        
        regional_status = {}
        total_nodes = 0
        healthy_nodes = 0
        
        for region_name, nodes in self.nodes.items():
            region_healthy = len([node for node in nodes if node.is_healthy])
            regional_status[region_name] = {
                'total_nodes': len(nodes),
                'healthy_nodes': region_healthy,
                'total_connections': sum(node.connections for node in nodes),
                'avg_transaction_count': sum(len(node.transaction_log) for node in nodes) / len(nodes)
            }
            
            total_nodes += len(nodes)
            healthy_nodes += region_healthy
        
        # Calculate cross-region lag statistics
        avg_cross_region_lag = sum(self.cross_region_lag.values()) / len(self.cross_region_lag)
        
        return {
            'total_regions': len(self.regions),
            'total_nodes': total_nodes,
            'healthy_nodes': healthy_nodes,
            'avg_cross_region_lag': avg_cross_region_lag,
            'regional_status': regional_status
        }

# Example usage
regions = [
    Region("us-east-1", "Virginia", {"us-west-2": 70, "eu-west-1": 150, "ap-southeast-1": 250}),
    Region("us-west-2", "Oregon", {"us-east-1": 70, "eu-west-1": 200, "ap-southeast-1": 180}),
    Region("eu-west-1", "Ireland", {"us-east-1": 150, "us-west-2": 200, "ap-southeast-1": 300}),
    Region("ap-southeast-1", "Singapore", {"us-east-1": 250, "us-west-2": 180, "eu-west-1": 300})
]

geo_replication = GeographicReplication(regions, nodes_per_region=2)

print("Geographic Replication Demo")
print("=" * 35)

# Execute writes in different regions
print("\nExecuting writes in different regions...")

# Write from US East
result1 = geo_replication.execute_write(
    "us-east-1",
    "INSERT INTO users VALUES (...)",
    {'id': 1, 'name': 'East Coast User'}
)
print(f"US East write: {result1['status']} in {result1['execution_time']:.3f}s")

time.sleep(0.2)  # Allow cross-region replication

# Write from Europe
result2 = geo_replication.execute_write(
    "eu-west-1",
    "INSERT INTO users VALUES (...)",
    {'id': 2, 'name': 'European User'}
)
print(f"EU write: {result2['status']} in {result2['execution_time']:.3f}s")

time.sleep(0.5)  # Allow cross-region replication

# Execute reads from different regions
print("\nExecuting reads from different regions...")

read1 = geo_replication.execute_read("us-west-2", "SELECT * FROM users")
print(f"US West read: served by {read1['served_by']} in region {read1['region']}")

read2 = geo_replication.execute_read("ap-southeast-1", "SELECT * FROM users")
print(f"Asia read: served by {read2['served_by']} in region {read2['region']}")

# Global status
print("\nGlobal Status:")
status = geo_replication.get_global_status()
print(f"Total regions: {status['total_regions']}")
print(f"Healthy nodes: {status['healthy_nodes']}/{status['total_nodes']}")
print(f"Average cross-region lag: {status['avg_cross_region_lag']:.3f}s")

for region_name, region_status in status['regional_status'].items():
    print(f"{region_name}: {region_status['healthy_nodes']}/{region_status['total_nodes']} healthy, "
          f"{region_status['total_connections']} connections")
```

## Conclusion

Database replication is essential for building scalable, available, and fault-tolerant distributed systems. Key takeaways:

1. **Choose the right replication model**: Master-slave for read scaling, master-master for write scaling
2. **Understand consistency trade-offs**: Synchronous for strong consistency, asynchronous for performance
3. **Plan for conflicts**: Implement proper conflict resolution strategies
4. **Monitor replication lag**: Track and alert on replication delays
5. **Geographic distribution**: Place replicas close to users for better performance
6. **Test failure scenarios**: Regularly test failover and recovery procedures

**Replication Strategy Selection:**
- **Read-heavy workloads**: Master-slave with read replicas
- **Global applications**: Geographic replication with regional masters
- **High write loads**: Master-master with conflict resolution
- **Strong consistency needs**: Synchronous replication
- **High performance needs**: Asynchronous replication

**Best Practices:**
- Monitor replication lag and alert on delays
- Implement proper conflict resolution strategies
- Use consistent hashing for data partitioning
- Plan for network partitions and failures
- Implement circuit breakers for cross-region calls
- Test disaster recovery procedures regularly
- Document failover and recovery procedures

**Common Challenges:**
- **Replication lag**: Balance performance vs consistency
- **Conflict resolution**: Handle concurrent updates gracefully
- **Network partitions**: Design for split-brain scenarios
- **Data consistency**: Choose appropriate consistency models
- **Monitoring complexity**: Track health across multiple replicas

Remember: Replication is not just about copying data—it's about building a resilient distributed system that can handle failures, scale with demand, and provide consistent performance to users worldwide. The key is understanding your specific requirements for consistency, availability, and performance, and choosing the appropriate replication strategy accordingly.