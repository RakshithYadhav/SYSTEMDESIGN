# Scaling

Scaling is the ability of a system to handle increased load by adding resources. As your application grows from serving hundreds to millions of users, you need strategies to maintain performance, reliability, and cost-effectiveness.

## Understanding Load and Bottlenecks

### What is Load?

Load represents the demand placed on your system:
- **User requests per second** (e.g., 1,000 HTTP requests/sec)
- **Data volume** (e.g., 100GB of data processed daily)
- **Concurrent users** (e.g., 10,000 simultaneous users)
- **Database queries per minute** (e.g., 50,000 queries/min)

### Identifying Bottlenecks

A bottleneck is the slowest component that limits overall system performance:

```
User Request → Load Balancer → Web Server → Database
     ↓              ↓             ↓           ↓
  1000 req/s    1000 req/s    500 req/s   200 req/s
                                           ↑
                                    BOTTLENECK
```

Common bottlenecks:
- **CPU**: Complex calculations, encryption
- **Memory**: Large datasets, caching
- **Storage**: Database queries, file I/O
- **Network**: Data transfer, API calls

## Vertical Scaling (Scale Up)

Vertical scaling means adding more power to existing machines - like upgrading your computer with more RAM or a faster CPU.

### How Vertical Scaling Works

```
Before:                    After:
┌─────────────────┐       ┌─────────────────┐
│ Web Server      │       │ Web Server      │
│ 2 CPU cores     │  →    │ 8 CPU cores     │
│ 4GB RAM         │       │ 32GB RAM        │
│ 100GB SSD       │       │ 1TB SSD         │
└─────────────────┘       └─────────────────┘
```

### Examples of Vertical Scaling

#### Database Scaling
```
Small Database Server:
- 2 CPU cores
- 8GB RAM
- Handles 100 queries/second

Large Database Server:
- 32 CPU cores  
- 256GB RAM
- Handles 2,000 queries/second
```

#### Web Server Scaling
```python
# Same application code, more powerful hardware
@app.route('/process-data')
def process_large_dataset():
    # With more CPU cores, this processes faster
    # With more RAM, can handle larger datasets
    return complex_computation(large_dataset)
```

### Advantages of Vertical Scaling

1. **Simplicity**: No code changes required
2. **No Complexity**: Same architecture, just more powerful
3. **Consistent Performance**: Single machine means no network latency
4. **Easy Management**: One server to monitor and maintain

### Disadvantages of Vertical Scaling

1. **Hardware Limits**: Physical limits to how powerful one machine can be
2. **Cost**: High-end hardware gets exponentially expensive
3. **Single Point of Failure**: If the server fails, entire system goes down
4. **Downtime**: Upgrading usually requires system shutdown

### When to Use Vertical Scaling

- **Small to medium applications** (up to 10,000 concurrent users)
- **Legacy applications** that can't easily be distributed
- **Applications requiring strong consistency** (single database)
- **Quick fixes** when you need immediate performance improvement

## Horizontal Scaling (Scale Out)

Horizontal scaling means adding more machines to your resource pool - like hiring more workers instead of making one worker work faster.

### How Horizontal Scaling Works

```
Before:                           After:
┌─────────────────┐              ┌─────────────────┐
│ Web Server      │              │ Web Server 1    │
│ Handles all     │              │ Handles 1/3     │
│ requests        │     →        │ of requests     │
└─────────────────┘              └─────────────────┘
                                 ┌─────────────────┐
                                 │ Web Server 2    │
                                 │ Handles 1/3     │
                                 │ of requests     │
                                 └─────────────────┘
                                 ┌─────────────────┐
                                 │ Web Server 3    │
                                 │ Handles 1/3     │
                                 │ of requests     │
                                 └─────────────────┘
```

### Load Distribution

```
           Load Balancer
                │
        ┌───────┼───────┐
        ▼       ▼       ▼
    Server 1  Server 2  Server 3
    (33%)     (33%)     (34%)
```

### Examples of Horizontal Scaling

#### Web Server Scaling
```python
# Same application deployed on multiple servers
# Load balancer distributes requests

# Server 1, 2, 3 all run:
@app.route('/api/users')
def get_users():
    return database.query("SELECT * FROM users")

# Load balancer routes:
# /api/users?id=1 → Server 1
# /api/users?id=2 → Server 2  
# /api/users?id=3 → Server 3
```

#### Microservices Architecture
```
                    API Gateway
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
   User Service    Order Service    Payment Service
   (3 instances)   (5 instances)    (2 instances)
```

### Advantages of Horizontal Scaling

1. **No Theoretical Limit**: Can add as many servers as needed
2. **Cost Effective**: Use commodity hardware instead of expensive high-end servers
3. **Fault Tolerance**: If one server fails, others continue working
4. **Gradual Scaling**: Add servers incrementally as load increases
5. **Geographic Distribution**: Place servers closer to users

### Disadvantages of Horizontal Scaling

1. **Complexity**: Application must be designed for distribution
2. **State Management**: Sharing state between servers is challenging
3. **Network Overhead**: Communication between servers adds latency
4. **Consistency Issues**: Keeping data synchronized across servers
5. **More Moving Parts**: More servers mean more potential points of failure

### When to Use Horizontal Scaling

- **Large applications** (millions of users)
- **Global applications** requiring geographic distribution
- **High availability requirements** (cannot afford downtime)
- **Unpredictable load patterns** (need to scale dynamically)

## Database Scaling

Databases often become the bottleneck as applications grow. Special strategies are needed for database scaling.

### Read Replicas

Create read-only copies of your database to handle read requests:

```
                Write Requests
                      │
                      ▼
              ┌───────────────┐
              │ Master        │
              │ Database      │
              │ (Read/Write)  │
              └───────┬───────┘
                      │ Replication
              ┌───────┼───────┐
              ▼       ▼       ▼
        ┌─────────┐ ┌─────────┐ ┌─────────┐
        │ Replica │ │ Replica │ │ Replica │
        │ 1       │ │ 2       │ │ 3       │
        │(Read    │ │(Read    │ │(Read    │
        │ Only)   │ │ Only)   │ │ Only)   │
        └─────────┘ └─────────┘ └─────────┘
              ▲       ▲       ▲
              │       │       │
              Read Requests
```

#### Implementation Example
```python
class DatabaseRouter:
    def __init__(self):
        self.master = connect_to_master_db()
        self.replicas = [
            connect_to_replica_1(),
            connect_to_replica_2(),
            connect_to_replica_3()
        ]
    
    def write(self, query):
        # All writes go to master
        return self.master.execute(query)
    
    def read(self, query):
        # Reads go to random replica
        replica = random.choice(self.replicas)
        return replica.execute(query)

# Usage
db = DatabaseRouter()
db.write("INSERT INTO users (name) VALUES ('Alice')")  # → Master
db.read("SELECT * FROM users")  # → Random replica
```

### Database Sharding

Split your database into smaller, independent pieces (shards):

```
Users Database Sharding by User ID:

Shard 1: Users 1-10000
┌─────────────────┐
│ users_shard_1   │
│ id: 1-10000     │
└─────────────────┘

Shard 2: Users 10001-20000  
┌─────────────────┐
│ users_shard_2   │
│ id: 10001-20000 │
└─────────────────┘

Shard 3: Users 20001-30000
┌─────────────────┐
│ users_shard_3   │  
│ id: 20001-30000 │
└─────────────────┘
```

#### Sharding Strategies

**1. Range-based Sharding**
```python
def get_shard(user_id):
    if user_id <= 10000:
        return shard_1
    elif user_id <= 20000:
        return shard_2
    else:
        return shard_3

# Usage
user_id = 15000
shard = get_shard(user_id)  # Returns shard_2
user = shard.query(f"SELECT * FROM users WHERE id = {user_id}")
```

**2. Hash-based Sharding**
```python
def get_shard(user_id):
    shard_number = hash(user_id) % number_of_shards
    return shards[shard_number]

# Usage  
user_id = 12345
shard = get_shard(user_id)  # Deterministic shard selection
user = shard.query(f"SELECT * FROM users WHERE id = {user_id}")
```

#### Challenges with Sharding

1. **Cross-shard Queries**: Joining data across shards is complex
2. **Rebalancing**: Moving data when adding/removing shards
3. **Hotspots**: Some shards may get more traffic than others

### Database Partitioning

Split tables within the same database:

**Horizontal Partitioning (by rows)**
```sql
-- Partition orders table by date
CREATE TABLE orders_2023 (
    id INT,
    user_id INT,
    created_at DATE,
    total DECIMAL(10,2)
) PARTITION BY RANGE (YEAR(created_at)) (
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025)
);
```

**Vertical Partitioning (by columns)**
```sql
-- Split user table into frequently and rarely accessed columns
CREATE TABLE users_basic (
    id INT PRIMARY KEY,
    username VARCHAR(50),
    email VARCHAR(100)
);

CREATE TABLE users_profile (
    user_id INT PRIMARY KEY,
    bio TEXT,
    avatar_url VARCHAR(255),
    last_login TIMESTAMP
);
```

## Compute Scaling

Scaling the processing power of your application servers.

### Stateless Applications

Design applications so any server can handle any request:

```python
# BAD: Stateful application
class OrderProcessor:
    def __init__(self):
        self.orders_in_memory = {}  # State stored in server memory
    
    def process_order(self, order_id):
        # This only works if request goes to same server
        return self.orders_in_memory.get(order_id)

# GOOD: Stateless application  
class OrderProcessor:
    def __init__(self):
        self.database = Database()  # State stored externally
    
    def process_order(self, order_id):
        # Any server can handle this request
        return self.database.get_order(order_id)
```

### Auto-scaling

Automatically add/remove servers based on demand:

```yaml
# Kubernetes Auto-scaling Configuration
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-app-autoscaler
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 3      # Minimum servers
  maxReplicas: 50     # Maximum servers
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70  # Scale up when CPU > 70%
```

### Load-based Scaling Triggers

```python
# Example auto-scaling logic
def check_scaling_needs():
    current_cpu = get_average_cpu_usage()
    current_memory = get_average_memory_usage()
    response_time = get_average_response_time()
    
    if current_cpu > 80 or response_time > 500:  # 500ms
        scale_up()
    elif current_cpu < 30 and response_time < 100:  # 100ms
        scale_down()

# Metrics that trigger scaling:
# - CPU usage > 80%
# - Memory usage > 85%  
# - Response time > 500ms
# - Queue length > 1000 requests
# - Error rate > 5%
```

## Scaling Strategies by Component

### Web Servers
```
Strategy: Horizontal scaling with load balancers
Implementation: 
- Deploy identical applications on multiple servers
- Use load balancer to distribute requests
- Store session data externally (Redis, database)
```

### Application Servers
```
Strategy: Microservices + Auto-scaling
Implementation:
- Break monolith into smaller services
- Scale each service independently
- Use container orchestration (Kubernetes)
```

### Databases
```
Strategy: Read replicas + Sharding
Implementation:
- Create read replicas for read-heavy workloads
- Shard data for write-heavy workloads
- Use caching to reduce database load
```

### File Storage
```
Strategy: Content Delivery Networks (CDN)
Implementation:
- Store static files on CDN
- Distribute files globally
- Use object storage (AWS S3, Google Cloud Storage)
```

## Scaling Patterns

### 1. Fan-out Pattern
Process one request by making multiple parallel sub-requests:

```python
async def get_user_dashboard(user_id):
    # Fan out to multiple services simultaneously
    tasks = [
        get_user_profile(user_id),      # Service 1
        get_user_orders(user_id),       # Service 2  
        get_user_recommendations(user_id), # Service 3
        get_user_notifications(user_id)    # Service 4
    ]
    
    # Wait for all to complete
    profile, orders, recommendations, notifications = await asyncio.gather(*tasks)
    
    return {
        'profile': profile,
        'orders': orders,
        'recommendations': recommendations,
        'notifications': notifications
    }
```

### 2. Circuit Breaker Pattern
Prevent cascading failures when services are overloaded:

```python
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = 'CLOSED'  # CLOSED, OPEN, HALF_OPEN
    
    def call(self, func, *args, **kwargs):
        if self.state == 'OPEN':
            if time.time() - self.last_failure_time > self.timeout:
                self.state = 'HALF_OPEN'
            else:
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = func(*args, **kwargs)
            self.reset()
            return result
        except Exception as e:
            self.record_failure()
            raise e
    
    def record_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = 'OPEN'
    
    def reset(self):
        self.failure_count = 0
        self.state = 'CLOSED'
```

### 3. Bulkhead Pattern
Isolate critical resources to prevent total system failure:

```python
# Separate thread pools for different operations
critical_operations_pool = ThreadPoolExecutor(max_workers=10)
regular_operations_pool = ThreadPoolExecutor(max_workers=50)
background_operations_pool = ThreadPoolExecutor(max_workers=5)

def handle_critical_request(request):
    # Critical operations get dedicated resources
    return critical_operations_pool.submit(process_critical, request)

def handle_regular_request(request):
    # Regular operations use separate pool
    return regular_operations_pool.submit(process_regular, request)
```

## Monitoring and Metrics

### Key Metrics to Monitor

**Performance Metrics:**
- Response time (latency)
- Throughput (requests per second)
- Error rate (percentage of failed requests)
- CPU and memory usage

**Business Metrics:**
- Active users
- Conversion rates
- Revenue per request

**Infrastructure Metrics:**
- Server health
- Database performance
- Network bandwidth
- Storage capacity

### Example Monitoring Setup
```python
import time
from datadog import DogStatsdClient

statsd = DogStatsdClient(host='localhost', port=8125)

def monitor_endpoint(func):
    def wrapper(*args, **kwargs):
        start_time = time.time()
        try:
            result = func(*args, **kwargs)
            statsd.increment('api.request.success')
            return result
        except Exception as e:
            statsd.increment('api.request.error')
            raise e
        finally:
            duration = time.time() - start_time
            statsd.histogram('api.request.duration', duration)
    return wrapper

@monitor_endpoint
def api_endpoint():
    # Your API logic here
    pass
```

## Cost Considerations

### Vertical Scaling Costs
```
Small server:  $100/month  → 1,000 requests/sec
Medium server: $500/month  → 5,000 requests/sec  
Large server:  $2,000/month → 10,000 requests/sec

Cost per request decreases, but absolute cost increases exponentially
```

### Horizontal Scaling Costs
```
1 server:   $100/month  → 1,000 requests/sec
10 servers: $1,000/month → 10,000 requests/sec
100 servers: $10,000/month → 100,000 requests/sec

Linear cost scaling, but management complexity increases
```

### Cost Optimization Strategies

1. **Right-sizing**: Use appropriate server sizes for workload
2. **Auto-scaling**: Scale down during low-traffic periods
3. **Reserved Instances**: Pre-pay for predictable workloads
4. **Spot Instances**: Use cheaper, interruptible instances for batch work

## Conclusion

Scaling is about matching your system's capacity to demand while maintaining performance and controlling costs. 

**Key Takeaways:**
- **Start simple**: Vertical scaling for initial growth
- **Plan for horizontal**: Design applications to be stateless and distributed
- **Database is critical**: Often the first bottleneck you'll encounter
- **Monitor everything**: You can't optimize what you don't measure
- **Scale gradually**: Don't over-engineer for future problems

**Scaling Journey:**
1. **Single server** (0-1K users): Vertical scaling
2. **Load balanced** (1K-10K users): Horizontal web servers
3. **Database scaling** (10K-100K users): Read replicas, caching
4. **Microservices** (100K+ users): Service-oriented architecture
5. **Global scale** (1M+ users): CDNs, multiple regions, advanced patterns

Remember: premature optimization is the root of all evil. Scale when you need to, not before.