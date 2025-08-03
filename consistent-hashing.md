# Consistent Hashing

Consistent hashing is a distributed hashing technique that solves a fundamental problem in distributed systems: how to distribute data across multiple servers while minimizing data movement when servers are added or removed.

## The Problem with Traditional Hashing

In a typical distributed system, you might use simple modular hashing to decide which server stores which data:

```
server = hash(key) % number_of_servers
```

This works fine until you need to add or remove servers. When the number of servers changes, almost all keys get redistributed to different servers, requiring massive data migration.

## How Consistent Hashing Works

Consistent hashing places both servers and data keys on a virtual circular ring (hash ring) using the same hash function.

## What is a Data Key?

A **data key** is a unique identifier for any piece of data you want to store or retrieve in your distributed system. Examples include:
- **Database records**: `user_id:12345`, `product:laptop_001`
- **Cache entries**: `session:abc123`, `api_response:weather_nyc`
- **File storage**: `image:profile_pic_789.jpg`, `document:report_2024.pdf`
- **Web requests**: URLs, user sessions, or request IDs

The key is simply a string that uniquely identifies your data. The hash function converts this string into a number that determines which server should handle it.

### The Hash Ring

1. **Virtual Ring**: Imagine a circle with positions 0 to 2^32-1
2. **Server Placement**: Each server is hashed to a position on this ring
3. **Data Placement**: Each data key is also hashed to a position on the ring
4. **Lookup Rule**: To find which server stores a key, move clockwise from the key's position until you hit the first server

### Example

```
Ring positions: 0 -------- 90 -------- 180 -------- 270 -------- 360 (0)
Servers:           ServerA(50)    ServerB(150)    ServerC(250)
Keys:         Key1(30)  Key2(120)     Key3(200)
```

- Key1 (position 30) → ServerA (first server clockwise at position 50)
- Key2 (position 120) → ServerB (first server clockwise at position 150)
- Key3 (position 200) → ServerC (first server clockwise at position 250)

## Key Benefits

### 1. Minimal Redistribution
When you add/remove a server, only keys between that server and its predecessor need to move. In traditional hashing, almost all keys would move.

### 2. Load Distribution
With enough keys, the load is distributed roughly evenly across servers.

### 3. Fault Tolerance
If a server fails, its keys automatically go to the next server clockwise.

## Virtual Nodes (Replicas)

Real implementations use "virtual nodes" - each physical server appears multiple times on the ring at different positions. This:
- Improves load distribution
- Reduces the impact of hotspots
- Provides better fault tolerance

## Common Applications

1. **Distributed Caches**: Redis Cluster, Memcached
2. **Distributed Databases**: Amazon DynamoDB, Cassandra
3. **Content Delivery Networks**: Distributing content across edge servers
4. **Load Balancers**: Distributing requests across backend servers

## Simple Implementation Concept

```python
class ConsistentHash:
    def __init__(self):
        self.ring = {}  # position -> server
        self.sorted_keys = []  # sorted positions
    
    def add_server(self, server):
        position = hash(server) % (2**32)
        self.ring[position] = server
        self.sorted_keys.append(position)
        self.sorted_keys.sort()
    
    def get_server(self, key):
        position = hash(key) % (2**32)
        # Find first server clockwise
        for server_pos in self.sorted_keys:
            if server_pos >= position:
                return self.ring[server_pos]
        # Wrap around to first server
        return self.ring[self.sorted_keys[0]]
```

## Conclusion

Consistent hashing elegantly solves the scalability problem in distributed systems by ensuring that adding or removing nodes only affects a small portion of the data, making it a cornerstone technique in modern distributed architecture.