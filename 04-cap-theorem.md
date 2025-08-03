# CAP Theorem

The CAP Theorem is one of the most fundamental concepts in distributed systems. It states that in any distributed system, you can only guarantee two out of three properties: **Consistency**, **Availability**, and **Partition tolerance**.

## Understanding the CAP Theorem

Think of CAP like choosing a restaurant during a busy evening:
- **Consistency**: Every customer gets the same menu and prices
- **Availability**: The restaurant is always open and serving customers
- **Partition tolerance**: The restaurant can operate even if phone lines are down or delivery trucks can't reach certain locations

You can optimize for any two, but not all three simultaneously.

## The Three Properties

### Consistency (C)

**Definition**: All nodes in the system see the same data at the same time. Every read receives the most recent write.

#### Strong Consistency Example

```
Timeline: User updates their profile picture

Time 1: User uploads new photo to Server A
Time 2: Server A replicates to Server B and C
Time 3: All servers now have the new photo
Time 4: Any user request to any server returns the new photo

Result: All users see the same photo simultaneously
```

#### Implementation Example
```python
class StronglyConsistentDatabase:
    def __init__(self):
        self.nodes = [Node1(), Node2(), Node3()]
    
    def write(self, key, value):
        # Write to all nodes before confirming success
        for node in self.nodes:
            node.write(key, value)
        
        # Only return success after ALL nodes confirm
        return "Write successful"
    
    def read(self, key):
        # Read from majority of nodes
        values = []
        for node in self.nodes:
            values.append(node.read(key))
        
        # Return the most recent value
        return max(values, key=lambda x: x.timestamp)
```

#### Real-world Examples
- **Banking systems**: Account balances must be consistent across all ATMs
- **Inventory management**: Stock levels must be accurate across all systems
- **SQL databases**: ACID transactions ensure consistency

### Availability (A)

**Definition**: The system remains operational and responsive at all times. Every request receives a response (success or failure).

#### High Availability Example

```
Timeline: One server goes down

Time 1: User requests data from Load Balancer
Time 2: Load Balancer routes to Server A
Time 3: Server A is down, Load Balancer immediately routes to Server B
Time 4: Server B responds with data (may be slightly outdated)
Time 5: User gets response within acceptable time

Result: System always responds, even with outdated data
```

#### Implementation Example
```python
class HighlyAvailableService:
    def __init__(self):
        self.primary_nodes = [Node1(), Node2(), Node3()]
        self.backup_nodes = [BackupNode1(), BackupNode2()]
    
    def read(self, key):
        # Try primary nodes first
        for node in self.primary_nodes:
            try:
                return node.read(key)
            except NodeDownException:
                continue  # Try next node
        
        # If all primary nodes fail, use backup
        for node in self.backup_nodes:
            try:
                return node.read(key)  # May return stale data
            except NodeDownException:
                continue
        
        # Return cached data as last resort
        return self.get_from_cache(key)
```

#### Real-world Examples
- **Social media feeds**: Show cached content rather than no content
- **E-commerce websites**: Display product pages even if inventory data is stale
- **CDNs**: Serve cached content when origin servers are unreachable

### Partition Tolerance (P)

**Definition**: The system continues to operate despite network failures that prevent communication between nodes.

#### Network Partition Example

```
Normal Operation:
Node A ←→ Node B ←→ Node C
  ↕         ↕         ↕
Node D ←→ Node E ←→ Node F

Network Partition:
Node A     Node B ←→ Node C
  ↕           ↕         ↕
Node D     Node E ←→ Node F

Partition A-D isolated from B-C-E-F cluster
Both sides must continue operating independently
```

#### Implementation Example
```python
class PartitionTolerantSystem:
    def __init__(self):
        self.local_nodes = [Node1(), Node2()]
        self.remote_nodes = [Node3(), Node4()]
        self.network_available = True
    
    def write(self, key, value):
        # Always write to local nodes
        for node in self.local_nodes:
            node.write(key, value)
        
        # Try to write to remote nodes
        if self.network_available:
            try:
                for node in self.remote_nodes:
                    node.write(key, value)
            except NetworkException:
                self.network_available = False
                # Queue writes for later synchronization
                self.queue_for_sync(key, value)
        
        return "Write successful"
    
    def read(self, key):
        # Read from available nodes
        try:
            return self.local_nodes[0].read(key)
        except:
            # If local nodes fail, try remote if network is up
            if self.network_available:
                return self.remote_nodes[0].read(key)
            else:
                raise ServiceUnavailableException()
```

#### Real-world Examples
- **Global applications**: Regional data centers must work independently
- **Mobile applications**: Must work with intermittent connectivity
- **Distributed databases**: Cassandra, DynamoDB handle network partitions

## CAP Theorem Trade-offs

### CP Systems: Consistency + Partition Tolerance
**Sacrifice**: Availability

When a network partition occurs, the system becomes unavailable rather than serving potentially inconsistent data.

```
Example: Traditional SQL Databases (PostgreSQL, MySQL)

During network partition:
- Master database in Region A
- Replica database in Region B loses connection
- Replica stops serving reads to avoid inconsistent data
- Users in Region B cannot access data until connection restored
```

#### Implementation Pattern
```python
class CPSystem:
    def read(self, key):
        if not self.can_reach_majority_nodes():
            raise ServiceUnavailableException("Cannot guarantee consistency")
        
        return self.read_from_majority(key)
    
    def write(self, key, value):
        if not self.can_reach_majority_nodes():
            raise ServiceUnavailableException("Cannot guarantee consistency")
        
        return self.write_to_majority(key, value)
```

**Use Cases:**
- Financial systems (banking, trading)
- Inventory management
- Any system where incorrect data is worse than no data

### AP Systems: Availability + Partition Tolerance
**Sacrifice**: Consistency

The system remains available during network partitions but may serve stale or inconsistent data.

```
Example: DNS System

During network partition:
- DNS servers in different regions may have different records
- Users get responses (availability) but may see different IP addresses
- Eventually, all servers sync up when partition heals
```

#### Implementation Pattern
```python
class APSystem:
    def read(self, key):
        # Always try to return data, even if potentially stale
        try:
            return self.read_from_any_available_node(key)
        except AllNodesDownException:
            return self.read_from_cache(key)
    
    def write(self, key, value):
        # Write to available nodes, sync later
        available_nodes = self.get_available_nodes()
        for node in available_nodes:
            node.write(key, value)
        
        # Queue for unavailable nodes
        self.queue_for_later_sync(key, value)
        return "Write accepted"
```

**Use Cases:**
- Social media platforms
- Content delivery systems
- Shopping carts
- Any system where some data is better than no data

### CA Systems: Consistency + Availability
**Sacrifice**: Partition Tolerance

Systems that assume reliable networks and sacrifice the ability to handle network partitions.

```
Example: Single-datacenter systems

Normal operation:
- All nodes can communicate reliably
- Strong consistency maintained
- High availability within the datacenter

Network partition scenario:
- If network fails, entire system becomes unavailable
- Cannot operate with split nodes
```

#### Implementation Pattern
```python
class CASystem:
    def __init__(self):
        self.nodes = [Node1(), Node2(), Node3()]
        # All nodes assumed to be in same reliable network
    
    def write(self, key, value):
        if not self.all_nodes_reachable():
            raise SystemFailureException("Network unreliable")
        
        # Write to all nodes synchronously
        for node in self.nodes:
            node.write(key, value)
        
        return "Write successful"
```

**Use Cases:**
- Traditional RDBMS in single datacenter
- LDAP directories
- Single-region applications
- Systems with reliable networks

## Real-World Examples

### CP Systems

#### MongoDB (with majority read/write concern)
```javascript
// MongoDB CP configuration
db.collection.insertOne(
    { name: "Alice", balance: 1000 },
    { writeConcern: { w: "majority" } }  // Wait for majority confirmation
)

db.collection.findOne(
    { name: "Alice" },
    { readConcern: { level: "majority" } }  // Read from majority
)

// During partition: Throws exception rather than return stale data
```

#### Google Spanner
- Globally consistent database
- Uses synchronized clocks and two-phase commit
- Prefers consistency over availability during partitions

### AP Systems

#### Amazon DynamoDB
```python
# DynamoDB AP behavior
import boto3

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('users')

# Write always succeeds to available nodes
table.put_item(Item={'id': '123', 'name': 'Alice'})

# Read may return stale data during partitions
response = table.get_item(Key={'id': '123'})
# Response might be slightly outdated but always available
```

#### Apache Cassandra
```sql
-- Cassandra AP configuration
CREATE KEYSPACE mykeyspace 
WITH REPLICATION = {
    'class': 'NetworkTopologyStrategy',
    'datacenter1': 3,
    'datacenter2': 3
};

-- Tunable consistency
SELECT * FROM users WHERE id = 123;  -- May return stale data
SELECT * FROM users WHERE id = 123 USING CONSISTENCY QUORUM;  -- More consistent
```

### CA Systems

#### PostgreSQL (Single Instance)
```sql
-- PostgreSQL CA behavior
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;  -- Either both succeed or both fail

-- During network partition to replica:
-- Replica becomes read-only or unavailable
-- Maintains consistency at cost of availability
```

## Consistency Models

### Strong Consistency
All nodes see the same data simultaneously.

```python
# Example: Banking transfer
def transfer_money(from_account, to_account, amount):
    # Must be atomic across all nodes
    with global_transaction():
        debit(from_account, amount)   # All nodes see this
        credit(to_account, amount)    # All nodes see this
    # All nodes now have consistent state
```

### Eventual Consistency
System will become consistent over time, but may be inconsistent temporarily.

```python
# Example: Social media post
def create_post(user_id, content):
    # Write to local node immediately
    local_node.write(post_id, content)
    
    # Asynchronously propagate to other nodes
    async_replicate_to_other_nodes(post_id, content)
    
    # Different users might see the post at different times
    return post_id
```

### Causal Consistency
Operations that are causally related are seen in the same order by all nodes.

```python
# Example: Comment thread
def reply_to_post(post_id, reply_content):
    # Ensure reply is only visible after original post
    if not post_exists(post_id):
        wait_for_post(post_id)
    
    create_reply(post_id, reply_content)
    # All nodes will see post before reply
```

## Practical Implications

### Choosing Your Trade-off

#### Questions to Ask:

1. **What happens if users see stale data?**
   - Banking: Catastrophic → Choose CP
   - Social feed: Acceptable → Choose AP

2. **What happens if the system is unavailable?**
   - Emergency services: Catastrophic → Choose AP
   - Financial reporting: Acceptable → Choose CP

3. **How reliable is your network?**
   - Single datacenter: CA might be acceptable
   - Global system: Must choose CP or AP

#### Decision Matrix:
```
Use Case               | Stale Data Impact | Downtime Impact | Choice
--------------------- |------------------|-----------------|--------
Banking Transactions  | HIGH             | MEDIUM          | CP
Social Media Feed     | LOW              | HIGH            | AP
Single-DC CRUD App    | MEDIUM           | MEDIUM          | CA
Emergency Response    | MEDIUM           | HIGH            | AP
Financial Reporting   | HIGH             | LOW             | CP
```

### Hybrid Approaches

Many real systems use different strategies for different data:

#### Example: E-commerce System
```python
class EcommerceSystem:
    def __init__(self):
        self.inventory_db = CPDatabase()      # Consistency critical
        self.user_profiles = APDatabase()     # Availability preferred
        self.session_cache = CACache()        # Local consistency
    
    def purchase_item(self, user_id, item_id):
        # Inventory must be consistent (CP)
        if not self.inventory_db.reserve_item(item_id):
            return "Out of stock"
        
        # User profile can be eventually consistent (AP)  
        user = self.user_profiles.get_user(user_id)  # May be stale
        
        # Process order...
        return "Order successful"
```

### Monitoring CAP Trade-offs

```python
# Metrics to monitor your CAP choices
class CAPMetrics:
    def __init__(self):
        self.consistency_lag = []      # How stale is data?
        self.availability_uptime = []  # Percentage uptime
        self.partition_events = []     # Network partition frequency
    
    def measure_consistency(self):
        # Measure data staleness across nodes
        timestamps = [node.get_last_update(key) for node in self.nodes]
        staleness = max(timestamps) - min(timestamps)
        self.consistency_lag.append(staleness)
    
    def measure_availability(self):
        # Measure successful request rate
        success_rate = successful_requests / total_requests
        self.availability_uptime.append(success_rate)
```

## Common Misconceptions

### "NoSQL databases are always AP"
**Reality**: Many NoSQL databases offer tunable consistency
- MongoDB can be CP with proper configuration
- Cassandra can be CP with QUORUM reads/writes

### "You must choose exactly two"
**Reality**: You can tune the balance
- Eventual consistency with bounded staleness
- High availability with brief unavailability during partitions

### "CAP applies to entire systems"
**Reality**: Different parts of your system can make different choices
- User profiles: AP
- Payment processing: CP
- Static content: CA (with CDN)

## Conclusion

The CAP Theorem is a fundamental constraint in distributed systems, not a limitation to overcome. Understanding it helps you make informed architectural decisions:

1. **Identify your priorities**: What matters most for each part of your system?
2. **Design accordingly**: Choose CP for critical data, AP for user experience
3. **Monitor the trade-offs**: Measure consistency lag and availability
4. **Be pragmatic**: Most systems use hybrid approaches

**Key Takeaway**: CAP Theorem doesn't limit your options—it clarifies them. By understanding the trade-offs, you can build systems that gracefully handle the realities of distributed computing.

Remember: In a perfect world with instantaneous, reliable networks, you could have all three. In the real world, the CAP Theorem guides you toward the best possible compromise for your specific needs.