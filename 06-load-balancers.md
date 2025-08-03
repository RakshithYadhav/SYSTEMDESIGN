# Load Balancers

Load balancers are the traffic controllers of distributed systems. They distribute incoming requests across multiple servers to ensure no single server becomes overwhelmed, improving both performance and reliability. Think of them as the dispatcher at a busy restaurant, directing customers to available tables to optimize the dining experience.

## What is Load Balancing?

Load balancing is the process of distributing network traffic across multiple servers to ensure optimal resource utilization, minimize response time, and avoid overloading any single server.

### The Problem Load Balancers Solve

```
Without Load Balancer:
Client → Server 1 (Overloaded: 1000 requests/sec)
         Server 2 (Idle: 0 requests/sec)
         Server 3 (Idle: 0 requests/sec)

With Load Balancer:
Client → Load Balancer → Server 1 (333 requests/sec)
                      → Server 2 (333 requests/sec)
                      → Server 3 (334 requests/sec)
```

### Key Benefits

1. **High Availability**: If one server fails, traffic routes to healthy servers
2. **Scalability**: Add more servers to handle increased load
3. **Performance**: Distribute load for optimal response times
4. **Flexibility**: Route traffic based on various criteria
5. **Maintenance**: Take servers offline without downtime

## Types of Load Balancers

### Layer 4 (Transport Layer) Load Balancers

Operate at the TCP/UDP level, making routing decisions based on IP addresses and ports.

```
Client Request:
TCP Packet: [Source IP: 192.168.1.100:8080] → [Dest IP: 10.0.0.5:80]

Load Balancer Decision:
- Examines: Source IP, Destination IP, Source Port, Destination Port
- Routes to: Server based on these 4-tuple values
- Doesn't inspect: HTTP headers, content, cookies
```

#### Example Layer 4 Implementation
```python
import socket
import threading
import random

class Layer4LoadBalancer:
    def __init__(self, listen_port, backend_servers):
        self.listen_port = listen_port
        self.backend_servers = backend_servers  # [('ip', port), ...]
        self.current_server = 0
    
    def start(self):
        server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        server_socket.bind(('0.0.0.0', self.listen_port))
        server_socket.listen(5)
        
        print(f"Load balancer listening on port {self.listen_port}")
        
        while True:
            client_socket, addr = server_socket.accept()
            thread = threading.Thread(
                target=self.handle_client,
                args=(client_socket,)
            )
            thread.start()
    
    def handle_client(self, client_socket):
        # Select backend server (round-robin)
        backend_ip, backend_port = self.get_next_server()
        
        try:
            # Connect to backend server
            backend_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            backend_socket.connect((backend_ip, backend_port))
            
            # Relay data between client and backend
            self.relay_data(client_socket, backend_socket)
            
        except Exception as e:
            print(f"Error connecting to backend: {e}")
        finally:
            client_socket.close()
    
    def get_next_server(self):
        # Round-robin server selection
        server = self.backend_servers[self.current_server]
        self.current_server = (self.current_server + 1) % len(self.backend_servers)
        return server
    
    def relay_data(self, client_socket, backend_socket):
        # Simple bidirectional data relay
        # In production, use select() or async I/O
        pass

# Usage
backends = [
    ('192.168.1.10', 8080),
    ('192.168.1.11', 8080),
    ('192.168.1.12', 8080)
]

lb = Layer4LoadBalancer(listen_port=80, backend_servers=backends)
# lb.start()
```

**Advantages:**
- Fast (minimal processing)
- Protocol agnostic (works with any TCP/UDP traffic)
- Low latency
- Handles high throughput

**Disadvantages:**
- Limited routing intelligence
- Cannot make application-aware decisions
- Sticky sessions are more complex

### Layer 7 (Application Layer) Load Balancers

Operate at the HTTP level, making intelligent routing decisions based on application content.

```python
from http.server import HTTPServer, BaseHTTPRequestHandler
import requests
import urllib.parse

class Layer7LoadBalancer(BaseHTTPRequestHandler):
    # Backend server configuration
    backend_servers = [
        'http://192.168.1.10:8080',
        'http://192.168.1.11:8080',
        'http://192.168.1.12:8080'
    ]
    
    def do_GET(self):
        self.route_request('GET')
    
    def do_POST(self):
        self.route_request('POST')
    
    def route_request(self, method):
        # Choose backend based on URL path, headers, etc.
        backend_url = self.select_backend()
        
        # Construct full URL
        full_url = backend_url + self.path
        
        # Get request headers
        headers = dict(self.headers)
        
        # Get request body for POST/PUT
        content_length = int(headers.get('Content-Length', 0))
        body = self.rfile.read(content_length) if content_length > 0 else None
        
        try:
            # Forward request to backend
            if method == 'GET':
                response = requests.get(full_url, headers=headers, timeout=30)
            elif method == 'POST':
                response = requests.post(full_url, headers=headers, data=body, timeout=30)
            
            # Send response back to client
            self.send_response(response.status_code)
            
            # Copy response headers
            for header, value in response.headers.items():
                if header.lower() not in ['content-length', 'transfer-encoding']:
                    self.send_header(header, value)
            
            self.end_headers()
            self.wfile.write(response.content)
            
        except requests.exceptions.RequestException as e:
            # Handle backend server error
            self.send_error(502, "Bad Gateway")
    
    def select_backend(self):
        # Intelligent routing based on request content
        
        # Route based on URL path
        if self.path.startswith('/api/'):
            return 'http://api-server:8080'
        elif self.path.startswith('/static/'):
            return 'http://static-server:8080'
        
        # Route based on user agent (mobile vs desktop)
        user_agent = self.headers.get('User-Agent', '').lower()
        if 'mobile' in user_agent:
            return 'http://mobile-server:8080'
        
        # Route based on geographic location (from header)
        country = self.headers.get('X-Country', '')
        if country == 'US':
            return 'http://us-server:8080'
        elif country == 'EU':
            return 'http://eu-server:8080'
        
        # Default: round-robin
        return self.backend_servers[hash(self.client_address[0]) % len(self.backend_servers)]

# Start the load balancer
# server = HTTPServer(('0.0.0.0', 80), Layer7LoadBalancer)
# server.serve_forever()
```

**Advantages:**
- Application-aware routing
- Content-based decisions
- SSL termination
- Caching capabilities
- Request modification

**Disadvantages:**
- Higher latency (content inspection)
- More CPU intensive
- Protocol specific

## Load Balancing Algorithms

### 1. Round Robin

Distributes requests sequentially across servers.

```python
class RoundRobinBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.current = 0
    
    def get_server(self):
        server = self.servers[self.current]
        self.current = (self.current + 1) % len(self.servers)
        return server

# Example
servers = ['server1', 'server2', 'server3']
balancer = RoundRobinBalancer(servers)

# Requests will go to: server1, server2, server3, server1, server2, server3...
for i in range(6):
    print(f"Request {i+1}: {balancer.get_server()}")
```

**Pros:** Simple, ensures equal distribution
**Cons:** Doesn't consider server capacity or current load

### 2. Weighted Round Robin

Assigns different weights to servers based on their capacity.

```python
class WeightedRoundRobinBalancer:
    def __init__(self, servers_with_weights):
        # servers_with_weights = [('server1', 3), ('server2', 2), ('server3', 1)]
        self.servers = []
        
        # Create list with repeated servers based on weight
        for server, weight in servers_with_weights:
            self.servers.extend([server] * weight)
        
        self.current = 0
    
    def get_server(self):
        server = self.servers[self.current]
        self.current = (self.current + 1) % len(self.servers)
        return server

# Example: server1 gets 3x traffic, server2 gets 2x, server3 gets 1x
servers_weights = [('server1', 3), ('server2', 2), ('server3', 1)]
balancer = WeightedRoundRobinBalancer(servers_weights)

# Will distribute: server1, server1, server1, server2, server2, server3
for i in range(12):
    print(f"Request {i+1}: {balancer.get_server()}")
```

### 3. Least Connections

Routes to the server with the fewest active connections.

```python
import threading
from collections import defaultdict

class LeastConnectionsBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.connections = defaultdict(int)  # server -> connection count
        self.lock = threading.Lock()
    
    def get_server(self):
        with self.lock:
            # Find server with minimum connections
            min_connections = min(self.connections[s] for s in self.servers)
            
            # Get all servers with minimum connections
            candidates = [s for s in self.servers 
                         if self.connections[s] == min_connections]
            
            # Choose first candidate (or random)
            selected_server = candidates[0]
            
            # Increment connection count
            self.connections[selected_server] += 1
            
            return selected_server
    
    def release_connection(self, server):
        with self.lock:
            if self.connections[server] > 0:
                self.connections[server] -= 1

# Example usage
servers = ['server1', 'server2', 'server3']
balancer = LeastConnectionsBalancer(servers)

# Simulate request handling
def handle_request():
    server = balancer.get_server()
    print(f"Handling request on {server}")
    
    # Simulate request processing
    import time
    time.sleep(1)
    
    # Release connection when done
    balancer.release_connection(server)
```

### 4. Weighted Least Connections

Combines least connections with server weights.

```python
class WeightedLeastConnectionsBalancer:
    def __init__(self, servers_with_weights):
        self.server_weights = dict(servers_with_weights)
        self.connections = defaultdict(int)
        self.lock = threading.Lock()
    
    def get_server(self):
        with self.lock:
            # Calculate ratio: connections / weight for each server
            best_ratio = float('inf')
            best_server = None
            
            for server, weight in self.server_weights.items():
                ratio = self.connections[server] / weight
                if ratio < best_ratio:
                    best_ratio = ratio
                    best_server = server
            
            # Increment connection count
            self.connections[best_server] += 1
            return best_server
    
    def release_connection(self, server):
        with self.lock:
            if self.connections[server] > 0:
                self.connections[server] -= 1
```

### 5. IP Hash

Uses client IP to determine server (ensures session affinity).

```python
import hashlib

class IPHashBalancer:
    def __init__(self, servers):
        self.servers = servers
    
    def get_server(self, client_ip):
        # Hash the client IP
        hash_value = int(hashlib.md5(client_ip.encode()).hexdigest(), 16)
        
        # Use modulo to select server
        server_index = hash_value % len(self.servers)
        return self.servers[server_index]

# Example
servers = ['server1', 'server2', 'server3']
balancer = IPHashBalancer(servers)

# Same IP always goes to same server
client_ips = ['192.168.1.100', '192.168.1.101', '192.168.1.100']
for ip in client_ips:
    server = balancer.get_server(ip)
    print(f"Client {ip} → {server}")

# Output:
# Client 192.168.1.100 → server2
# Client 192.168.1.101 → server1  
# Client 192.168.1.100 → server2 (same as first request)
```

### 6. Least Response Time

Routes to server with fastest response time.

```python
import time
from collections import defaultdict

class LeastResponseTimeBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.response_times = defaultdict(list)  # server -> [response_times]
        self.connections = defaultdict(int)
        self.lock = threading.Lock()
    
    def get_server(self):
        with self.lock:
            best_score = float('inf')
            best_server = None
            
            for server in self.servers:
                # Calculate average response time
                times = self.response_times[server]
                avg_response_time = sum(times[-10:]) / len(times[-10:]) if times else 0
                
                # Calculate current load
                current_connections = self.connections[server]
                
                # Score = response_time * (1 + connections)
                score = avg_response_time * (1 + current_connections)
                
                if score < best_score:
                    best_score = score
                    best_server = server
            
            self.connections[best_server] += 1
            return best_server
    
    def record_response_time(self, server, response_time):
        with self.lock:
            self.response_times[server].append(response_time)
            # Keep only last 50 response times
            if len(self.response_times[server]) > 50:
                self.response_times[server] = self.response_times[server][-50:]
    
    def release_connection(self, server):
        with self.lock:
            if self.connections[server] > 0:
                self.connections[server] -= 1
```

## Health Checks

Load balancers must monitor server health to avoid routing traffic to failed servers.

### Types of Health Checks

#### 1. TCP Health Check
```python
import socket
import threading
import time

class TCPHealthChecker:
    def __init__(self, servers, check_interval=30):
        self.servers = servers  # [('ip', port), ...]
        self.healthy_servers = set(servers)
        self.check_interval = check_interval
        self.lock = threading.Lock()
        self.running = False
    
    def start_health_checks(self):
        self.running = True
        thread = threading.Thread(target=self._health_check_loop)
        thread.daemon = True
        thread.start()
    
    def _health_check_loop(self):
        while self.running:
            for server in self.servers:
                is_healthy = self._check_tcp_connection(server)
                
                with self.lock:
                    if is_healthy:
                        self.healthy_servers.add(server)
                    else:
                        self.healthy_servers.discard(server)
                        print(f"Server {server} marked as unhealthy")
            
            time.sleep(self.check_interval)
    
    def _check_tcp_connection(self, server):
        ip, port = server
        try:
            sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            sock.settimeout(5)  # 5 second timeout
            result = sock.connect_ex((ip, port))
            sock.close()
            return result == 0  # 0 means successful connection
        except:
            return False
    
    def get_healthy_servers(self):
        with self.lock:
            return list(self.healthy_servers)

# Usage
servers = [('192.168.1.10', 8080), ('192.168.1.11', 8080)]
health_checker = TCPHealthChecker(servers)
health_checker.start_health_checks()
```

#### 2. HTTP Health Check
```python
import requests
import threading
import time
from urllib.parse import urljoin

class HTTPHealthChecker:
    def __init__(self, servers, health_path='/health', check_interval=30):
        self.servers = servers  # ['http://server1:8080', ...]
        self.health_path = health_path
        self.healthy_servers = set(servers)
        self.check_interval = check_interval
        self.lock = threading.Lock()
        self.running = False
    
    def start_health_checks(self):
        self.running = True
        thread = threading.Thread(target=self._health_check_loop)
        thread.daemon = True
        thread.start()
    
    def _health_check_loop(self):
        while self.running:
            for server in self.servers:
                is_healthy = self._check_http_health(server)
                
                with self.lock:
                    if is_healthy:
                        self.healthy_servers.add(server)
                        print(f"Server {server} is healthy")
                    else:
                        self.healthy_servers.discard(server)
                        print(f"Server {server} failed health check")
            
            time.sleep(self.check_interval)
    
    def _check_http_health(self, server):
        try:
            health_url = urljoin(server, self.health_path)
            response = requests.get(health_url, timeout=5)
            
            # Consider server healthy if:
            # 1. Response status is 200
            # 2. Response contains expected content
            if response.status_code == 200:
                # Optional: check response content
                health_data = response.json()
                return health_data.get('status') == 'healthy'
            
            return False
        except:
            return False
    
    def get_healthy_servers(self):
        with self.lock:
            return list(self.healthy_servers)

# Example health endpoint response:
# GET /health
# {
#   "status": "healthy",
#   "timestamp": "2024-01-15T10:30:00Z",
#   "version": "1.2.3",
#   "database": "connected",
#   "memory_usage": "45%"
# }
```

#### 3. Custom Application Health Check
```python
class ApplicationHealthChecker(HTTPHealthChecker):
    def _check_http_health(self, server):
        try:
            # Basic connectivity check
            health_url = urljoin(server, self.health_path)
            response = requests.get(health_url, timeout=5)
            
            if response.status_code != 200:
                return False
            
            health_data = response.json()
            
            # Custom health criteria
            checks = [
                health_data.get('status') == 'healthy',
                health_data.get('database') == 'connected',
                float(health_data.get('memory_usage', '100%').rstrip('%')) < 90,
                health_data.get('error_rate', 100) < 5  # Less than 5% error rate
            ]
            
            return all(checks)
        except:
            return False
```

## Session Affinity (Sticky Sessions)

Ensures that requests from the same client always go to the same server.

### Implementation Approaches

#### 1. Cookie-based Sticky Sessions
```python
import uuid
from http.cookies import SimpleCookie

class StickySessionBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.session_to_server = {}  # session_id -> server
        self.server_sessions = defaultdict(set)  # server -> {session_ids}
    
    def get_server(self, request_headers, response_headers):
        # Parse cookies from request
        cookie_header = request_headers.get('Cookie', '')
        cookies = SimpleCookie(cookie_header)
        
        session_id = None
        if 'session_id' in cookies:
            session_id = cookies['session_id'].value
        
        # Check if we have a server for this session
        if session_id and session_id in self.session_to_server:
            server = self.session_to_server[session_id]
            
            # Verify server is still healthy
            if server in self.servers:
                return server
        
        # New session or server no longer available
        # Create new session and assign to server
        if not session_id:
            session_id = str(uuid.uuid4())
        
        # Select server (round-robin, least connections, etc.)
        server = self._select_server()
        
        # Update mappings
        self.session_to_server[session_id] = server
        self.server_sessions[server].add(session_id)
        
        # Set session cookie in response
        cookie = SimpleCookie()
        cookie['session_id'] = session_id
        cookie['session_id']['path'] = '/'
        cookie['session_id']['httponly'] = True
        cookie['session_id']['secure'] = True
        response_headers['Set-Cookie'] = cookie.output(header='').strip()
        
        return server
    
    def _select_server(self):
        # Choose server with least sessions
        return min(self.servers, key=lambda s: len(self.server_sessions[s]))
    
    def remove_server(self, server):
        # Handle server removal - reassign sessions
        if server in self.server_sessions:
            orphaned_sessions = self.server_sessions[server]
            del self.server_sessions[server]
            
            # Reassign orphaned sessions
            for session_id in orphaned_sessions:
                new_server = self._select_server()
                self.session_to_server[session_id] = new_server
                self.server_sessions[new_server].add(session_id)
```

#### 2. IP-based Sticky Sessions
```python
class IPStickyBalancer:
    def __init__(self, servers):
        self.servers = servers
    
    def get_server(self, client_ip):
        # Use consistent hashing to ensure same IP always goes to same server
        import hashlib
        hash_value = int(hashlib.md5(client_ip.encode()).hexdigest(), 16)
        server_index = hash_value % len(self.servers)
        return self.servers[server_index]
    
    def add_server(self, server):
        # Adding servers with IP hashing can cause session migration
        # Consider using consistent hashing for better distribution
        self.servers.append(server)
    
    def remove_server(self, server):
        # Removing servers will redistribute some clients
        self.servers.remove(server)
```

## Load Balancer Deployment Patterns

### 1. Single Load Balancer
```
Internet → Load Balancer → [Server1, Server2, Server3]
```
**Pros:** Simple, cost-effective
**Cons:** Single point of failure

### 2. Active-Passive Load Balancers
```
Internet → Primary LB → [Server1, Server2, Server3]
           ↓ (failover)
           Backup LB → [Server1, Server2, Server3]
```

```python
class ActivePassiveLoadBalancer:
    def __init__(self, primary_lb, backup_lb, servers):
        self.primary_lb = primary_lb
        self.backup_lb = backup_lb
        self.servers = servers
        self.current_lb = primary_lb
        self.health_checker = TCPHealthChecker([(primary_lb, 80)])
    
    def get_server(self, request):
        # Check if primary LB is healthy
        if not self._is_primary_healthy():
            print("Primary LB failed, switching to backup")
            self.current_lb = self.backup_lb
        
        # Use current active load balancer
        return self.current_lb.get_server(request)
    
    def _is_primary_healthy(self):
        # Check primary LB health
        return self.health_checker._check_tcp_connection((self.primary_lb, 80))
```

### 3. Active-Active Load Balancers
```
                    DNS Round Robin
                    ↙              ↘
Internet → Load Balancer 1    Load Balancer 2
                ↓                     ↓
           [Server1, Server2]    [Server3, Server4]
```

### 4. Hierarchical Load Balancing
```
                Internet
                    ↓
              Global Load Balancer
              ↙        ↓        ↘
        US Region  EU Region  Asia Region
            ↓          ↓          ↓
        Regional    Regional   Regional
           LB         LB         LB
            ↓          ↓          ↓
      [US Servers][EU Servers][Asia Servers]
```

## Popular Load Balancer Solutions

### 1. Software Load Balancers

#### NGINX
```nginx
upstream backend {
    least_conn;  # Load balancing algorithm
    server 192.168.1.10:8080 weight=3;
    server 192.168.1.11:8080 weight=2;
    server 192.168.1.12:8080 weight=1;
    server 192.168.1.13:8080 backup;  # Only used if others fail
}

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Health check
        proxy_connect_timeout 5s;
        proxy_send_timeout 5s;
        proxy_read_timeout 5s;
    }
}
```

#### HAProxy
```
global
    daemon
    maxconn 4096

defaults
    mode http
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms

frontend web_frontend
    bind *:80
    default_backend web_servers

backend web_servers
    balance roundrobin
    option httpchk GET /health
    server web1 192.168.1.10:8080 check
    server web2 192.168.1.11:8080 check
    server web3 192.168.1.12:8080 check weight 2
```

### 2. Cloud Load Balancers

#### AWS Application Load Balancer (ALB)
```python
import boto3

# Create ALB using AWS SDK
client = boto3.client('elbv2', region_name='us-west-2')

# Create target group
target_group = client.create_target_group(
    Name='my-targets',
    Protocol='HTTP',
    Port=80,
    VpcId='vpc-12345678',
    HealthCheckPath='/health',
    HealthCheckProtocol='HTTP',
    HealthCheckIntervalSeconds=30,
    HealthyThresholdCount=2,
    UnhealthyThresholdCount=5
)

# Create load balancer
load_balancer = client.create_load_balancer(
    Name='my-load-balancer',
    Subnets=['subnet-12345678', 'subnet-87654321'],
    SecurityGroups=['sg-12345678'],
    Scheme='internet-facing',
    Type='application'
)

# Register targets
client.register_targets(
    TargetGroupArn=target_group['TargetGroups'][0]['TargetGroupArn'],
    Targets=[
        {'Id': 'i-1234567890abcdef0'},
        {'Id': 'i-0987654321fedcba0'},
    ]
)
```

#### Google Cloud Load Balancer
```yaml
# gcp-load-balancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: web-service
  annotations:
    cloud.google.com/backend-config: '{"default": "web-backend-config"}'
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
  selector:
    app: web-app
---
apiVersion: cloud.google.com/v1
kind: BackendConfig
metadata:
  name: web-backend-config
spec:
  healthCheck:
    checkIntervalSec: 10
    port: 8080
    type: HTTP
    requestPath: /health
  sessionAffinity:
    affinityType: "CLIENT_IP"
```

## Monitoring and Metrics

### Key Load Balancer Metrics

```python
import time
from collections import defaultdict

class LoadBalancerMetrics:
    def __init__(self):
        self.request_count = defaultdict(int)     # server -> request count
        self.response_times = defaultdict(list)   # server -> [response times]
        self.error_count = defaultdict(int)       # server -> error count
        self.connection_count = defaultdict(int)  # server -> active connections
        
    def record_request(self, server, response_time, status_code):
        self.request_count[server] += 1
        self.response_times[server].append(response_time)
        
        if status_code >= 400:
            self.error_count[server] += 1
        
        # Keep only last 100 response times
        if len(self.response_times[server]) > 100:
            self.response_times[server] = self.response_times[server][-100:]
    
    def get_server_stats(self, server):
        total_requests = self.request_count[server]
        errors = self.error_count[server]
        
        if total_requests == 0:
            return {
                'requests': 0,
                'error_rate': 0,
                'avg_response_time': 0,
                'active_connections': 0
            }
        
        error_rate = (errors / total_requests) * 100
        
        response_times = self.response_times[server]
        avg_response_time = sum(response_times) / len(response_times) if response_times else 0
        
        return {
            'requests': total_requests,
            'error_rate': error_rate,
            'avg_response_time': avg_response_time,
            'active_connections': self.connection_count[server]
        }
    
    def get_load_distribution(self):
        total_requests = sum(self.request_count.values())
        
        if total_requests == 0:
            return {}
        
        return {
            server: (count / total_requests) * 100
            for server, count in self.request_count.items()
        }

# Usage
metrics = LoadBalancerMetrics()

# Record metrics during request handling
def handle_request_with_metrics(server, request):
    start_time = time.time()
    
    try:
        response = forward_to_server(server, request)
        response_time = time.time() - start_time
        metrics.record_request(server, response_time, response.status_code)
        return response
    except Exception as e:
        response_time = time.time() - start_time
        metrics.record_request(server, response_time, 500)
        raise

# Monitor performance
def print_server_stats():
    for server in ['server1', 'server2', 'server3']:
        stats = metrics.get_server_stats(server)
        print(f"{server}: {stats}")
    
    print("Load distribution:", metrics.get_load_distribution())
```

## Best Practices

### 1. Design for Failure
```python
class ResilientLoadBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.health_checker = HTTPHealthChecker(servers)
        self.circuit_breakers = {server: CircuitBreaker() for server in servers}
        self.retry_policy = RetryPolicy(max_retries=3, backoff_factor=2)
    
    def handle_request(self, request):
        healthy_servers = self.health_checker.get_healthy_servers()
        
        if not healthy_servers:
            raise ServiceUnavailableError("No healthy servers available")
        
        for attempt in range(self.retry_policy.max_retries):
            server = self.select_server(healthy_servers)
            circuit_breaker = self.circuit_breakers[server]
            
            if circuit_breaker.is_open():
                continue  # Try next server
            
            try:
                response = self.forward_request(server, request)
                circuit_breaker.record_success()
                return response
            except Exception as e:
                circuit_breaker.record_failure()
                if attempt == self.retry_policy.max_retries - 1:
                    raise e
                
                # Wait before retry
                time.sleep(self.retry_policy.get_delay(attempt))
        
        raise ServiceUnavailableError("All retry attempts failed")
```

### 2. Graceful Degradation
```python
class GracefulLoadBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.cache = {}  # Simple response cache
        self.rate_limiter = RateLimiter()
    
    def handle_request(self, request):
        # Rate limiting
        if not self.rate_limiter.is_allowed(request.client_ip):
            return self.create_rate_limit_response()
        
        try:
            # Try normal processing
            return self.forward_to_healthy_server(request)
        except NoHealthyServersError:
            # Fallback to cached response if available
            cached_response = self.cache.get(request.path)
            if cached_response:
                cached_response.headers['X-Served-From-Cache'] = 'true'
                return cached_response
            
            # Final fallback: maintenance page
            return self.create_maintenance_response()
    
    def create_maintenance_response(self):
        return Response(
            status=503,
            body="Service temporarily unavailable. Please try again later.",
            headers={'Retry-After': '300'}  # 5 minutes
        )
```

### 3. Security Considerations
```python
class SecureLoadBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.rate_limiter = RateLimiter()
        self.blocked_ips = set()
        self.ddos_detector = DDoSDetector()
    
    def handle_request(self, request):
        # Security checks
        if request.client_ip in self.blocked_ips:
            return Response(status=403, body="Forbidden")
        
        # DDoS detection
        if self.ddos_detector.is_attack(request):
            self.blocked_ips.add(request.client_ip)
            return Response(status=429, body="Too Many Requests")
        
        # Rate limiting per IP
        if not self.rate_limiter.is_allowed(request.client_ip):
            return Response(status=429, body="Rate limit exceeded")
        
        # Remove dangerous headers
        safe_headers = self.sanitize_headers(request.headers)
        request.headers = safe_headers
        
        return self.forward_request(request)
    
    def sanitize_headers(self, headers):
        # Remove potentially dangerous headers
        dangerous_headers = ['X-Forwarded-Host', 'X-Original-URL']
        return {k: v for k, v in headers.items() if k not in dangerous_headers}
```

## Conclusion

Load balancers are essential components in modern distributed systems, providing the foundation for scalability, reliability, and performance. Key takeaways:

1. **Choose the right type**: Layer 4 for performance, Layer 7 for intelligence
2. **Algorithm matters**: Select based on your specific use case and traffic patterns
3. **Health checks are critical**: Implement comprehensive monitoring
4. **Plan for failure**: Design with redundancy and graceful degradation
5. **Monitor everything**: Track performance, distribution, and errors
6. **Security first**: Implement rate limiting, DDoS protection, and input validation

**Load Balancer Selection Guide:**
- **Small applications**: Software load balancer (NGINX, HAProxy)
- **Cloud applications**: Managed load balancers (AWS ALB, Google Cloud LB)
- **High performance**: Hardware load balancers or Layer 4 software
- **Complex routing**: Layer 7 load balancers with advanced features
- **Global scale**: Multi-tier load balancing with geographic distribution

Remember: Load balancing is not just about distributing traffic—it's about creating a resilient, scalable architecture that can adapt to changing conditions and gracefully handle failures.