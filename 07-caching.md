# Caching

Caching is one of the most powerful techniques for improving system performance. It stores frequently accessed data in fast storage so future requests can be served more quickly. Think of it like keeping your most-used tools on your desk instead of walking to the toolbox every time you need them.

## What is Caching?

Caching temporarily stores copies of data in locations that are faster to access than the original source. The goal is to reduce latency, decrease load on backend systems, and improve user experience.

### The Cache Hit vs Cache Miss

```
Cache Hit (Fast):
User Request → Cache → Data Found → Return Data (1ms)

Cache Miss (Slow):
User Request → Cache → Data Not Found → Database → Store in Cache → Return Data (100ms)
```

### Key Benefits

1. **Reduced Latency**: Data served from fast storage
2. **Lower Load**: Fewer requests to backend systems
3. **Cost Savings**: Reduced database queries and API calls
4. **Better Scalability**: Handle more users with same infrastructure
5. **Improved Availability**: Serve cached data even if backend is down

## Cache Levels

### 1. Browser Cache
Stores data locally in the user's browser.

```html
<!-- HTML meta tags for cache control -->
<meta http-equiv="Cache-Control" content="max-age=3600"> <!-- 1 hour -->
<meta http-equiv="Expires" content="Wed, 01 Jan 2025 00:00:00 GMT">

<!-- HTTP headers -->
Cache-Control: public, max-age=3600
Last-Modified: Wed, 15 Jan 2024 10:30:00 GMT
ETag: "123456789"
```

```python
from flask import Flask, make_response
import datetime

app = Flask(__name__)

@app.route('/api/static-data')
def get_static_data():
    data = {"message": "This data doesn't change often"}
    response = make_response(data)
    
    # Cache for 1 hour
    response.headers['Cache-Control'] = 'public, max-age=3600'
    
    # Set expiration date
    expires = datetime.datetime.now() + datetime.timedelta(hours=1)
    response.headers['Expires'] = expires.strftime('%a, %d %b %Y %H:%M:%S GMT')
    
    # ETag for conditional requests
    response.headers['ETag'] = '"v1.0"'
    
    return response

@app.route('/api/dynamic-data')
def get_dynamic_data():
    data = {"timestamp": datetime.datetime.now().isoformat()}
    response = make_response(data)
    
    # Don't cache dynamic data
    response.headers['Cache-Control'] = 'no-cache, no-store, must-revalidate'
    response.headers['Pragma'] = 'no-cache'
    response.headers['Expires'] = '0'
    
    return response
```

### 2. CDN (Content Delivery Network)
Geographically distributed caches that serve static content.

```python
# Example: Using AWS CloudFront with Python
import boto3

class CDNManager:
    def __init__(self):
        self.cloudfront = boto3.client('cloudfront')
    
    def create_distribution(self, origin_domain, cache_behaviors):
        distribution_config = {
            'CallerReference': str(uuid.uuid4()),
            'Comment': 'CDN for static assets',
            'DefaultRootObject': 'index.html',
            'Origins': {
                'Quantity': 1,
                'Items': [{
                    'Id': 'origin1',
                    'DomainName': origin_domain,
                    'CustomOriginConfig': {
                        'HTTPPort': 80,
                        'HTTPSPort': 443,
                        'OriginProtocolPolicy': 'https-only'
                    }
                }]
            },
            'DefaultCacheBehavior': {
                'TargetOriginId': 'origin1',
                'ViewerProtocolPolicy': 'redirect-to-https',
                'MinTTL': 0,
                'DefaultTTL': 3600,  # 1 hour
                'MaxTTL': 86400,     # 24 hours
                'Compress': True
            },
            'Enabled': True
        }
        
        return self.cloudfront.create_distribution(
            DistributionConfig=distribution_config
        )
    
    def invalidate_cache(self, distribution_id, paths):
        return self.cloudfront.create_invalidation(
            DistributionId=distribution_id,
            InvalidationBatch={
                'Paths': {
                    'Quantity': len(paths),
                    'Items': paths
                },
                'CallerReference': str(uuid.uuid4())
            }
        )

# Usage
cdn = CDNManager()

# Create distribution for static assets
distribution = cdn.create_distribution(
    origin_domain='mywebsite.com',
    cache_behaviors={
        '/images/*': {'ttl': 86400},    # Cache images for 24 hours
        '/css/*': {'ttl': 3600},        # Cache CSS for 1 hour
        '/api/*': {'ttl': 0}            # Don't cache API responses
    }
)

# Invalidate cache when content changes
cdn.invalidate_cache(
    distribution_id='E1234567890123',
    paths=['/images/logo.png', '/css/styles.css']
)
```

### 3. Reverse Proxy Cache
Caches responses between clients and servers.

```nginx
# NGINX reverse proxy with caching
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=my_cache:10m max_size=10g 
                 inactive=60m use_temp_path=off;

server {
    listen 80;
    server_name example.com;
    
    location / {
        proxy_cache my_cache;
        proxy_pass http://backend;
        
        # Cache settings
        proxy_cache_valid 200 1h;      # Cache 200 responses for 1 hour
        proxy_cache_valid 404 1m;      # Cache 404 responses for 1 minute
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
        
        # Cache headers
        add_header X-Cache-Status $upstream_cache_status;
        
        # Cache bypass for certain conditions
        proxy_cache_bypass $http_cache_control;
        proxy_no_cache $http_pragma $http_authorization;
    }
    
    location /api/ {
        proxy_pass http://api_backend;
        
        # Don't cache API responses by default
        proxy_cache off;
        
        # Only cache specific API endpoints
        location /api/static/ {
            proxy_cache my_cache;
            proxy_cache_valid 200 10m;
        }
    }
}
```

### 4. Application Cache
In-memory caching within the application.

```python
import time
import threading
from functools import wraps

class SimpleCache:
    def __init__(self, default_ttl=300):
        self.cache = {}  # key -> (value, expiry_time)
        self.default_ttl = default_ttl
        self.lock = threading.RLock()
    
    def get(self, key):
        with self.lock:
            if key in self.cache:
                value, expiry = self.cache[key]
                if time.time() < expiry:
                    return value
                else:
                    del self.cache[key]
            return None
    
    def set(self, key, value, ttl=None):
        if ttl is None:
            ttl = self.default_ttl
        
        expiry_time = time.time() + ttl
        with self.lock:
            self.cache[key] = (value, expiry_time)
    
    def delete(self, key):
        with self.lock:
            if key in self.cache:
                del self.cache[key]
    
    def clear(self):
        with self.lock:
            self.cache.clear()
    
    def cleanup_expired(self):
        current_time = time.time()
        with self.lock:
            expired_keys = [
                key for key, (_, expiry) in self.cache.items()
                if current_time >= expiry
            ]
            for key in expired_keys:
                del self.cache[key]

# Decorator for caching function results
def cached(ttl=300, cache_instance=None):
    if cache_instance is None:
        cache_instance = SimpleCache()
    
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            # Create cache key from function name and arguments
            cache_key = f"{func.__name__}:{hash(str(args) + str(sorted(kwargs.items())))}"
            
            # Try to get from cache
            result = cache_instance.get(cache_key)
            if result is not None:
                return result
            
            # Not in cache, compute result
            result = func(*args, **kwargs)
            
            # Store in cache
            cache_instance.set(cache_key, result, ttl)
            
            return result
        return wrapper
    return decorator

# Usage examples
app_cache = SimpleCache(default_ttl=600)  # 10 minutes

@cached(ttl=3600, cache_instance=app_cache)  # Cache for 1 hour
def get_user_profile(user_id):
    print(f"Fetching user profile for {user_id} from database...")
    # Simulate expensive database query
    time.sleep(0.5)
    return {
        'id': user_id,
        'name': f'User {user_id}',
        'email': f'user{user_id}@example.com'
    }

@cached(ttl=1800)  # Cache for 30 minutes
def get_product_recommendations(user_id, category):
    print(f"Computing recommendations for user {user_id}, category {category}")
    # Simulate expensive ML computation
    time.sleep(1)
    return [f'product_{i}' for i in range(1, 6)]

# Test caching
print(get_user_profile(123))  # Fetches from database
print(get_user_profile(123))  # Returns from cache
print(get_product_recommendations(123, 'electronics'))  # Computes recommendations
print(get_product_recommendations(123, 'electronics'))  # Returns from cache
```

### 5. Database Cache
Caching at the database level.

```python
import sqlite3
import redis
import json
import hashlib

class DatabaseWithCache:
    def __init__(self, db_path, redis_host='localhost', redis_port=6379):
        self.db = sqlite3.connect(db_path, check_same_thread=False)
        self.redis = redis.Redis(host=redis_host, port=redis_port, decode_responses=True)
        self.default_ttl = 3600  # 1 hour
    
    def _generate_cache_key(self, query, params):
        # Create unique cache key from query and parameters
        key_string = f"{query}:{str(params)}"
        return f"db_cache:{hashlib.md5(key_string.encode()).hexdigest()}"
    
    def query_with_cache(self, query, params=None, ttl=None):
        if params is None:
            params = []
        if ttl is None:
            ttl = self.default_ttl
        
        # Generate cache key
        cache_key = self._generate_cache_key(query, params)
        
        # Try to get from cache first
        cached_result = self.redis.get(cache_key)
        if cached_result:
            return json.loads(cached_result)
        
        # Not in cache, query database
        cursor = self.db.cursor()
        cursor.execute(query, params)
        
        # Fetch results and convert to list of dictionaries
        columns = [description[0] for description in cursor.description]
        rows = cursor.fetchall()
        result = [dict(zip(columns, row)) for row in rows]
        
        # Store in cache
        self.redis.setex(cache_key, ttl, json.dumps(result))
        
        return result
    
    def invalidate_cache_pattern(self, pattern):
        # Remove all cache keys matching pattern
        keys = self.redis.keys(f"db_cache:*{pattern}*")
        if keys:
            self.redis.delete(*keys)
    
    def execute_with_cache_invalidation(self, query, params=None, invalidate_patterns=None):
        # Execute write query and invalidate related cache entries
        cursor = self.db.cursor()
        cursor.execute(query, params or [])
        self.db.commit()
        
        # Invalidate cache patterns
        if invalidate_patterns:
            for pattern in invalidate_patterns:
                self.invalidate_cache_pattern(pattern)

# Usage
db_cache = DatabaseWithCache('app.db')

# Read query with caching
users = db_cache.query_with_cache(
    "SELECT * FROM users WHERE active = ?", 
    [True], 
    ttl=1800  # Cache for 30 minutes
)

# Write query with cache invalidation
db_cache.execute_with_cache_invalidation(
    "UPDATE users SET last_login = ? WHERE id = ?",
    [datetime.now(), user_id],
    invalidate_patterns=['users']  # Invalidate all user-related cache
)
```

## Cache Patterns

### 1. Cache-Aside (Lazy Loading)
Application manages the cache manually.

```python
class CacheAsidePattern:
    def __init__(self, cache, database):
        self.cache = cache
        self.database = database
    
    def get_user(self, user_id):
        # Try cache first
        cache_key = f"user:{user_id}"
        user = self.cache.get(cache_key)
        
        if user is not None:
            return user  # Cache hit
        
        # Cache miss - fetch from database
        user = self.database.get_user(user_id)
        
        if user is not None:
            # Store in cache for future requests
            self.cache.set(cache_key, user, ttl=3600)
        
        return user
    
    def update_user(self, user_id, user_data):
        # Update database
        updated_user = self.database.update_user(user_id, user_data)
        
        # Invalidate cache
        cache_key = f"user:{user_id}"
        self.cache.delete(cache_key)
        
        return updated_user

# Alternative: Update cache instead of invalidating
class CacheAsideWithUpdate:
    def update_user(self, user_id, user_data):
        # Update database
        updated_user = self.database.update_user(user_id, user_data)
        
        # Update cache with new data
        cache_key = f"user:{user_id}"
        self.cache.set(cache_key, updated_user, ttl=3600)
        
        return updated_user
```

### 2. Write-Through Cache
Writes go to cache and database simultaneously.

```python
class WriteThroughCache:
    def __init__(self, cache, database):
        self.cache = cache
        self.database = database
    
    def get_user(self, user_id):
        cache_key = f"user:{user_id}"
        
        # Try cache first
        user = self.cache.get(cache_key)
        if user is not None:
            return user
        
        # Cache miss - fetch from database and cache it
        user = self.database.get_user(user_id)
        if user is not None:
            self.cache.set(cache_key, user, ttl=3600)
        
        return user
    
    def create_user(self, user_data):
        # Write to database first
        user = self.database.create_user(user_data)
        
        # Write to cache
        cache_key = f"user:{user['id']}"
        self.cache.set(cache_key, user, ttl=3600)
        
        return user
    
    def update_user(self, user_id, user_data):
        # Update database
        updated_user = self.database.update_user(user_id, user_data)
        
        # Update cache
        cache_key = f"user:{user_id}"
        self.cache.set(cache_key, updated_user, ttl=3600)
        
        return updated_user
```

### 3. Write-Behind (Write-Back) Cache
Writes go to cache immediately, database updated asynchronously.

```python
import threading
import queue
import time

class WriteBehindCache:
    def __init__(self, cache, database, batch_size=10, flush_interval=30):
        self.cache = cache
        self.database = database
        self.write_queue = queue.Queue()
        self.batch_size = batch_size
        self.flush_interval = flush_interval
        
        # Start background writer thread
        self.writer_thread = threading.Thread(target=self._background_writer)
        self.writer_thread.daemon = True
        self.writer_thread.start()
    
    def get_user(self, user_id):
        cache_key = f"user:{user_id}"
        
        # Always try cache first
        user = self.cache.get(cache_key)
        if user is not None:
            return user
        
        # Cache miss - fetch from database
        user = self.database.get_user(user_id)
        if user is not None:
            self.cache.set(cache_key, user, ttl=3600)
        
        return user
    
    def update_user(self, user_id, user_data):
        # Update cache immediately
        cache_key = f"user:{user_id}"
        updated_user = {**user_data, 'id': user_id}
        self.cache.set(cache_key, updated_user, ttl=3600)
        
        # Queue database write for later
        self.write_queue.put(('update_user', user_id, user_data))
        
        return updated_user
    
    def _background_writer(self):
        batch = []
        last_flush = time.time()
        
        while True:
            try:
                # Get write operations from queue
                operation = self.write_queue.get(timeout=1)
                batch.append(operation)
                
                # Flush batch if it's full or time interval reached
                current_time = time.time()
                if (len(batch) >= self.batch_size or 
                    current_time - last_flush >= self.flush_interval):
                    
                    self._flush_batch(batch)
                    batch = []
                    last_flush = current_time
                
            except queue.Empty:
                # Flush any remaining operations
                if batch:
                    self._flush_batch(batch)
                    batch = []
                    last_flush = time.time()
    
    def _flush_batch(self, batch):
        try:
            # Group operations by type
            updates = [op for op in batch if op[0] == 'update_user']
            
            # Batch update database
            if updates:
                for operation, user_id, user_data in updates:
                    self.database.update_user(user_id, user_data)
            
            print(f"Flushed {len(batch)} operations to database")
            
        except Exception as e:
            print(f"Error flushing batch to database: {e}")
            # Could implement retry logic here
```

### 4. Refresh-Ahead Cache
Proactively refreshes cache before expiration.

```python
import threading
import time
from datetime import datetime, timedelta

class RefreshAheadCache:
    def __init__(self, cache, database, refresh_threshold=0.8):
        self.cache = cache
        self.database = database
        self.refresh_threshold = refresh_threshold  # Refresh when 80% of TTL elapsed
        self.refresh_queue = queue.Queue()
        
        # Start background refresh thread
        self.refresh_thread = threading.Thread(target=self._background_refresher)
        self.refresh_thread.daemon = True
        self.refresh_thread.start()
    
    def get_user(self, user_id):
        cache_key = f"user:{user_id}"
        
        # Get from cache with metadata
        cached_data = self.cache.get_with_metadata(cache_key)
        
        if cached_data:
            user, cached_time, ttl = cached_data
            
            # Check if we should refresh proactively
            age = time.time() - cached_time
            if age > (ttl * self.refresh_threshold):
                # Queue for background refresh
                self.refresh_queue.put(('user', user_id))
            
            return user
        
        # Cache miss - fetch from database
        user = self.database.get_user(user_id)
        if user is not None:
            self.cache.set(cache_key, user, ttl=3600)
        
        return user
    
    def _background_refresher(self):
        while True:
            try:
                data_type, key = self.refresh_queue.get(timeout=5)
                
                if data_type == 'user':
                    # Refresh user data
                    fresh_user = self.database.get_user(key)
                    if fresh_user:
                        cache_key = f"user:{key}"
                        self.cache.set(cache_key, fresh_user, ttl=3600)
                        print(f"Refreshed cache for user {key}")
                
            except queue.Empty:
                continue
            except Exception as e:
                print(f"Error refreshing cache: {e}")

# Enhanced cache with metadata support
class MetadataCache:
    def __init__(self):
        self.cache = {}  # key -> (value, timestamp, ttl)
        self.lock = threading.RLock()
    
    def set(self, key, value, ttl):
        with self.lock:
            self.cache[key] = (value, time.time(), ttl)
    
    def get(self, key):
        with self.lock:
            if key in self.cache:
                value, timestamp, ttl = self.cache[key]
                if time.time() - timestamp < ttl:
                    return value
                else:
                    del self.cache[key]
        return None
    
    def get_with_metadata(self, key):
        with self.lock:
            if key in self.cache:
                value, timestamp, ttl = self.cache[key]
                if time.time() - timestamp < ttl:
                    return value, timestamp, ttl
                else:
                    del self.cache[key]
        return None
```

## Cache Eviction Policies

### 1. Least Recently Used (LRU)
Removes the least recently accessed items first.

```python
from collections import OrderedDict
import threading

class LRUCache:
    def __init__(self, max_size):
        self.max_size = max_size
        self.cache = OrderedDict()
        self.lock = threading.RLock()
    
    def get(self, key):
        with self.lock:
            if key in self.cache:
                # Move to end (most recently used)
                self.cache.move_to_end(key)
                return self.cache[key]
        return None
    
    def set(self, key, value):
        with self.lock:
            if key in self.cache:
                # Update existing key
                self.cache[key] = value
                self.cache.move_to_end(key)
            else:
                # Add new key
                if len(self.cache) >= self.max_size:
                    # Remove least recently used item
                    oldest_key = next(iter(self.cache))
                    del self.cache[oldest_key]
                    print(f"Evicted {oldest_key} (LRU)")
                
                self.cache[key] = value
    
    def delete(self, key):
        with self.lock:
            if key in self.cache:
                del self.cache[key]

# Example usage
lru_cache = LRUCache(max_size=3)

lru_cache.set('a', 1)
lru_cache.set('b', 2)
lru_cache.set('c', 3)

print(lru_cache.get('a'))  # Access 'a', making it most recent

lru_cache.set('d', 4)  # This will evict 'b' (least recently used)
print(lru_cache.get('b'))  # Returns None (evicted)
```

### 2. Least Frequently Used (LFU)
Removes items with the lowest access frequency.

```python
from collections import defaultdict
import heapq

class LFUCache:
    def __init__(self, max_size):
        self.max_size = max_size
        self.cache = {}  # key -> value
        self.frequencies = defaultdict(int)  # key -> frequency
        self.freq_groups = defaultdict(set)  # frequency -> set of keys
        self.min_frequency = 0
        self.lock = threading.RLock()
    
    def get(self, key):
        with self.lock:
            if key not in self.cache:
                return None
            
            # Update frequency
            self._update_frequency(key)
            return self.cache[key]
    
    def set(self, key, value):
        with self.lock:
            if self.max_size <= 0:
                return
            
            if key in self.cache:
                # Update existing key
                self.cache[key] = value
                self._update_frequency(key)
                return
            
            # Add new key
            if len(self.cache) >= self.max_size:
                self._evict_lfu()
            
            self.cache[key] = value
            self.frequencies[key] = 1
            self.freq_groups[1].add(key)
            self.min_frequency = 1
    
    def _update_frequency(self, key):
        old_freq = self.frequencies[key]
        new_freq = old_freq + 1
        
        # Update frequency
        self.frequencies[key] = new_freq
        
        # Move key to new frequency group
        self.freq_groups[old_freq].remove(key)
        self.freq_groups[new_freq].add(key)
        
        # Update min_frequency if needed
        if not self.freq_groups[self.min_frequency]:
            self.min_frequency += 1
    
    def _evict_lfu(self):
        # Remove one item from the minimum frequency group
        key_to_evict = self.freq_groups[self.min_frequency].pop()
        
        del self.cache[key_to_evict]
        del self.frequencies[key_to_evict]
        
        print(f"Evicted {key_to_evict} (LFU, frequency: {self.min_frequency})")

# Example usage
lfu_cache = LFUCache(max_size=3)

lfu_cache.set('a', 1)
lfu_cache.set('b', 2)
lfu_cache.set('c', 3)

# Access 'a' multiple times to increase its frequency
lfu_cache.get('a')
lfu_cache.get('a')
lfu_cache.get('b')  # 'b' accessed once, 'c' never accessed again

lfu_cache.set('d', 4)  # This will evict 'c' (least frequently used)
```

### 3. Time-To-Live (TTL)
Items expire after a certain time period.

```python
import time
import threading

class TTLCache:
    def __init__(self, default_ttl=300):
        self.cache = {}  # key -> (value, expiry_time)
        self.default_ttl = default_ttl
        self.lock = threading.RLock()
        
        # Start cleanup thread
        self.cleanup_thread = threading.Thread(target=self._cleanup_expired)
        self.cleanup_thread.daemon = True
        self.cleanup_thread.start()
    
    def get(self, key):
        with self.lock:
            if key in self.cache:
                value, expiry_time = self.cache[key]
                if time.time() < expiry_time:
                    return value
                else:
                    # Item expired
                    del self.cache[key]
        return None
    
    def set(self, key, value, ttl=None):
        if ttl is None:
            ttl = self.default_ttl
        
        expiry_time = time.time() + ttl
        with self.lock:
            self.cache[key] = (value, expiry_time)
    
    def delete(self, key):
        with self.lock:
            if key in self.cache:
                del self.cache[key]
    
    def _cleanup_expired(self):
        while True:
            current_time = time.time()
            with self.lock:
                expired_keys = [
                    key for key, (_, expiry) in self.cache.items()
                    if current_time >= expiry
                ]
                
                for key in expired_keys:
                    del self.cache[key]
                    print(f"Expired and removed {key}")
            
            # Run cleanup every 60 seconds
            time.sleep(60)

# Example with different TTL values
ttl_cache = TTLCache(default_ttl=300)  # 5 minutes default

ttl_cache.set('short_lived', 'expires soon', ttl=10)    # 10 seconds
ttl_cache.set('medium_lived', 'expires later', ttl=60)  # 1 minute
ttl_cache.set('long_lived', 'expires much later')       # 5 minutes (default)

time.sleep(5)
print(ttl_cache.get('short_lived'))  # Still available

time.sleep(10)
print(ttl_cache.get('short_lived'))  # None (expired)
print(ttl_cache.get('medium_lived')) # Still available
```

## Popular Caching Technologies

### 1. Redis
In-memory data structure store with persistence.

```python
import redis
import json
import pickle

class RedisCache:
    def __init__(self, host='localhost', port=6379, db=0):
        self.redis = redis.Redis(
            host=host, 
            port=port, 
            db=db, 
            decode_responses=False  # Handle binary data
        )
    
    def get(self, key):
        try:
            data = self.redis.get(key)
            if data:
                return pickle.loads(data)
        except Exception as e:
            print(f"Error getting from Redis: {e}")
        return None
    
    def set(self, key, value, ttl=3600):
        try:
            serialized_data = pickle.dumps(value)
            return self.redis.setex(key, ttl, serialized_data)
        except Exception as e:
            print(f"Error setting to Redis: {e}")
            return False
    
    def delete(self, key):
        return self.redis.delete(key)
    
    def exists(self, key):
        return self.redis.exists(key)
    
    def increment(self, key, amount=1):
        return self.redis.incr(key, amount)
    
    def get_many(self, keys):
        try:
            data_list = self.redis.mget(keys)
            result = {}
            for i, data in enumerate(data_list):
                if data:
                    result[keys[i]] = pickle.loads(data)
                else:
                    result[keys[i]] = None
            return result
        except Exception as e:
            print(f"Error getting multiple keys from Redis: {e}")
            return {}
    
    def set_many(self, mapping, ttl=3600):
        try:
            pipe = self.redis.pipeline()
            for key, value in mapping.items():
                serialized_data = pickle.dumps(value)
                pipe.setex(key, ttl, serialized_data)
            return pipe.execute()
        except Exception as e:
            print(f"Error setting multiple keys to Redis: {e}")
            return False

# Advanced Redis usage
class AdvancedRedisCache:
    def __init__(self, host='localhost', port=6379):
        self.redis = redis.Redis(host=host, port=port, decode_responses=True)
    
    def cache_with_tags(self, key, value, tags, ttl=3600):
        # Store the actual data
        self.redis.setex(key, ttl, json.dumps(value))
        
        # Store tags for invalidation
        for tag in tags:
            tag_key = f"tag:{tag}"
            self.redis.sadd(tag_key, key)
            self.redis.expire(tag_key, ttl + 60)  # Tags live slightly longer
    
    def invalidate_by_tag(self, tag):
        tag_key = f"tag:{tag}"
        keys_to_delete = self.redis.smembers(tag_key)
        
        if keys_to_delete:
            # Delete all keys with this tag
            self.redis.delete(*keys_to_delete)
            # Delete the tag itself
            self.redis.delete(tag_key)
        
        return len(keys_to_delete)
    
    def cache_list_pagination(self, list_key, items, page_size=20):
        # Store list items in Redis list
        pipe = self.redis.pipeline()
        pipe.delete(list_key)  # Clear existing list
        for item in items:
            pipe.rpush(list_key, json.dumps(item))
        pipe.expire(list_key, 3600)  # 1 hour TTL
        pipe.execute()
    
    def get_page(self, list_key, page_number, page_size=20):
        start = (page_number - 1) * page_size
        end = start + page_size - 1
        
        items = self.redis.lrange(list_key, start, end)
        return [json.loads(item) for item in items]

# Usage examples
redis_cache = RedisCache()

# Basic caching
user_data = {'id': 123, 'name': 'John', 'email': 'john@example.com'}
redis_cache.set('user:123', user_data, ttl=1800)

cached_user = redis_cache.get('user:123')
print(cached_user)

# Advanced caching with tags
advanced_cache = AdvancedRedisCache()

# Cache with tags for easy invalidation
advanced_cache.cache_with_tags(
    'product:123', 
    {'name': 'Laptop', 'price': 999}, 
    tags=['products', 'electronics', 'user:456'],
    ttl=3600
)

# Invalidate all cached data for a user
invalidated = advanced_cache.invalidate_by_tag('user:456')
print(f"Invalidated {invalidated} cache entries")
```

### 2. Memcached
High-performance distributed memory caching system.

```python
import memcache
import json
import hashlib

class MemcachedCache:
    def __init__(self, servers=['127.0.0.1:11211']):
        self.mc = memcache.Client(servers, debug=0)
    
    def _make_key(self, key):
        # Memcached keys have restrictions, so we hash long keys
        if len(key) > 200 or ' ' in key:
            return hashlib.md5(key.encode()).hexdigest()
        return key
    
    def get(self, key):
        safe_key = self._make_key(key)
        try:
            data = self.mc.get(safe_key)
            if data:
                return json.loads(data)
        except Exception as e:
            print(f"Error getting from Memcached: {e}")
        return None
    
    def set(self, key, value, ttl=3600):
        safe_key = self._make_key(key)
        try:
            serialized_data = json.dumps(value)
            return self.mc.set(safe_key, serialized_data, time=ttl)
        except Exception as e:
            print(f"Error setting to Memcached: {e}")
            return False
    
    def delete(self, key):
        safe_key = self._make_key(key)
        return self.mc.delete(safe_key)
    
    def increment(self, key, delta=1):
        safe_key = self._make_key(key)
        return self.mc.incr(safe_key, delta)
    
    def get_many(self, keys):
        safe_keys = [self._make_key(k) for k in keys]
        try:
            data_dict = self.mc.get_multi(safe_keys)
            result = {}
            for i, safe_key in enumerate(safe_keys):
                original_key = keys[i]
                if safe_key in data_dict:
                    result[original_key] = json.loads(data_dict[safe_key])
                else:
                    result[original_key] = None
            return result
        except Exception as e:
            print(f"Error getting multiple from Memcached: {e}")
            return {}
    
    def flush_all(self):
        return self.mc.flush_all()

# Usage
memcached_cache = MemcachedCache(['127.0.0.1:11211', '127.0.0.1:11212'])

# Store user session
session_data = {
    'user_id': 123,
    'username': 'john_doe',
    'permissions': ['read', 'write'],
    'login_time': time.time()
}

memcached_cache.set('session:abc123', session_data, ttl=1800)
retrieved_session = memcached_cache.get('session:abc123')
```

### 3. Application-Level Caching Libraries

```python
# Using functools.lru_cache for function memoization
from functools import lru_cache
import requests

@lru_cache(maxsize=128)
def fetch_user_data(user_id):
    print(f"Fetching user {user_id} from API...")
    response = requests.get(f"https://api.example.com/users/{user_id}")
    return response.json()

# Using cachetools library
from cachetools import TTLCache, cached
import threading

# Thread-safe TTL cache
cache = TTLCache(maxsize=1000, ttl=300)  # 1000 items, 5 minute TTL
cache_lock = threading.RLock()

@cached(cache, lock=cache_lock)
def expensive_computation(n):
    print(f"Computing for {n}...")
    # Simulate expensive operation
    result = sum(i**2 for i in range(n))
    return result

# Test the cached function
print(expensive_computation(1000))  # Computes
print(expensive_computation(1000))  # Returns cached result
```

## Cache Strategies and Best Practices

### 1. Cache Warming
Pre-populate cache with data before it's needed.

```python
class CacheWarmer:
    def __init__(self, cache, database):
        self.cache = cache
        self.database = database
    
    def warm_user_cache(self, user_ids):
        print(f"Warming cache for {len(user_ids)} users...")
        
        # Fetch users in batches to avoid overwhelming database
        batch_size = 100
        for i in range(0, len(user_ids), batch_size):
            batch = user_ids[i:i + batch_size]
            users = self.database.get_users_batch(batch)
            
            # Store in cache
            for user in users:
                cache_key = f"user:{user['id']}"
                self.cache.set(cache_key, user, ttl=3600)
        
        print("Cache warming completed")
    
    def warm_popular_content(self):
        # Cache most popular content
        popular_items = self.database.get_popular_content(limit=1000)
        
        for item in popular_items:
            cache_key = f"content:{item['id']}"
            self.cache.set(cache_key, item, ttl=7200)  # 2 hours
    
    def schedule_cache_warming(self):
        # Run cache warming periodically
        import threading
        import time
        
        def warming_task():
            while True:
                try:
                    self.warm_popular_content()
                    time.sleep(3600)  # Every hour
                except Exception as e:
                    print(f"Cache warming error: {e}")
                    time.sleep(300)  # Retry in 5 minutes
        
        thread = threading.Thread(target=warming_task)
        thread.daemon = True
        thread.start()

# Usage
cache_warmer = CacheWarmer(redis_cache, database)

# Warm cache for active users
active_user_ids = database.get_active_user_ids()
cache_warmer.warm_user_cache(active_user_ids)

# Start scheduled warming
cache_warmer.schedule_cache_warming()
```

### 2. Cache Invalidation Strategies

```python
class SmartCacheInvalidation:
    def __init__(self, cache):
        self.cache = cache
        self.dependency_graph = {}  # key -> [dependent_keys]
    
    def add_dependency(self, key, depends_on):
        if depends_on not in self.dependency_graph:
            self.dependency_graph[depends_on] = []
        self.dependency_graph[depends_on].append(key)
    
    def invalidate_cascade(self, key):
        # Invalidate the key and all dependent keys
        keys_to_invalidate = [key]
        processed = set()
        
        while keys_to_invalidate:
            current_key = keys_to_invalidate.pop(0)
            
            if current_key in processed:
                continue
            
            processed.add(current_key)
            
            # Invalidate current key
            self.cache.delete(current_key)
            print(f"Invalidated {current_key}")
            
            # Add dependent keys to invalidation list
            if current_key in self.dependency_graph:
                keys_to_invalidate.extend(self.dependency_graph[current_key])
    
    def invalidate_by_pattern(self, pattern):
        # Invalidate all keys matching pattern
        import fnmatch
        
        # This would need to be implemented differently for each cache backend
        # For Redis, you could use SCAN or KEYS commands
        all_keys = self.cache.get_all_keys()  # Hypothetical method
        
        matching_keys = [key for key in all_keys if fnmatch.fnmatch(key, pattern)]
        
        for key in matching_keys:
            self.cache.delete(key)
        
        return len(matching_keys)

# Example usage
invalidator = SmartCacheInvalidation(redis_cache)

# Set up dependencies
invalidator.add_dependency('user_dashboard:123', 'user:123')
invalidator.add_dependency('user_preferences:123', 'user:123')
invalidator.add_dependency('user_posts:123', 'user:123')

# When user data changes, invalidate all related cache entries
invalidator.invalidate_cascade('user:123')

# Invalidate all user-related cache entries
invalidator.invalidate_by_pattern('user:*')
```

### 3. Cache Performance Monitoring

```python
import time
from collections import defaultdict

class CacheMonitor:
    def __init__(self):
        self.hit_count = 0
        self.miss_count = 0
        self.total_requests = 0
        self.response_times = []
        self.key_stats = defaultdict(lambda: {'hits': 0, 'misses': 0})
    
    def record_hit(self, key, response_time):
        self.hit_count += 1
        self.total_requests += 1
        self.response_times.append(response_time)
        self.key_stats[key]['hits'] += 1
    
    def record_miss(self, key, response_time):
        self.miss_count += 1
        self.total_requests += 1
        self.response_times.append(response_time)
        self.key_stats[key]['misses'] += 1
    
    def get_hit_rate(self):
        if self.total_requests == 0:
            return 0
        return (self.hit_count / self.total_requests) * 100
    
    def get_average_response_time(self):
        if not self.response_times:
            return 0
        return sum(self.response_times) / len(self.response_times)
    
    def get_stats(self):
        return {
            'hit_rate': self.get_hit_rate(),
            'total_requests': self.total_requests,
            'hits': self.hit_count,
            'misses': self.miss_count,
            'avg_response_time': self.get_average_response_time(),
            'top_keys': self.get_top_keys()
        }
    
    def get_top_keys(self, limit=10):
        # Sort keys by total access count
        key_totals = [
            (key, stats['hits'] + stats['misses'])
            for key, stats in self.key_stats.items()
        ]
        return sorted(key_totals, key=lambda x: x[1], reverse=True)[:limit]

class MonitoredCache:
    def __init__(self, cache_backend):
        self.cache = cache_backend
        self.monitor = CacheMonitor()
    
    def get(self, key):
        start_time = time.time()
        
        value = self.cache.get(key)
        
        response_time = time.time() - start_time
        
        if value is not None:
            self.monitor.record_hit(key, response_time)
        else:
            self.monitor.record_miss(key, response_time)
        
        return value
    
    def set(self, key, value, ttl=None):
        return self.cache.set(key, value, ttl)
    
    def get_stats(self):
        return self.monitor.get_stats()

# Usage
monitored_cache = MonitoredCache(redis_cache)

# Use cache normally
for i in range(100):
    user_id = i % 10  # Will create some cache hits
    user = monitored_cache.get(f"user:{user_id}")
    
    if user is None:
        # Simulate database fetch
        user = database.get_user(user_id)
        monitored_cache.set(f"user:{user_id}", user)

# Check performance stats
stats = monitored_cache.get_stats()
print(f"Cache hit rate: {stats['hit_rate']:.2f}%")
print(f"Average response time: {stats['avg_response_time']:.4f}s")
print(f"Top accessed keys: {stats['top_keys']}")
```

## Common Caching Pitfalls and Solutions

### 1. Cache Stampede
Multiple requests trying to generate the same cache entry simultaneously.

```python
import threading
import time

class CacheStampedeProtection:
    def __init__(self, cache, database):
        self.cache = cache
        self.database = database
        self.locks = {}  # key -> lock
        self.locks_lock = threading.Lock()
    
    def get_or_compute(self, key, compute_func, ttl=3600):
        # Try cache first
        value = self.cache.get(key)
        if value is not None:
            return value
        
        # Get or create lock for this key
        with self.locks_lock:
            if key not in self.locks:
                self.locks[key] = threading.Lock()
            key_lock = self.locks[key]
        
        # Use lock to prevent multiple computations
        with key_lock:
            # Double-check cache after acquiring lock
            value = self.cache.get(key)
            if value is not None:
                return value
            
            # Compute value
            value = compute_func()
            
            # Store in cache
            self.cache.set(key, value, ttl)
            
            return value

# Usage
stampede_protection = CacheStampedeProtection(redis_cache, database)

def expensive_user_computation(user_id):
    print(f"Computing expensive data for user {user_id}")
    time.sleep(2)  # Simulate expensive operation
    return f"computed_data_for_user_{user_id}"

# This will only compute once, even with concurrent requests
result = stampede_protection.get_or_compute(
    'expensive_user_data:123',
    lambda: expensive_user_computation(123)
)
```

### 2. Hot Key Problem
Single cache key getting too much traffic.

```python
import random
import hashlib

class HotKeyMitigation:
    def __init__(self, cache, num_replicas=5):
        self.cache = cache
        self.num_replicas = num_replicas
    
    def get_replicated(self, key):
        # Try random replica first
        replica_key = self._get_replica_key(key, random.randint(0, self.num_replicas - 1))
        value = self.cache.get(replica_key)
        
        if value is not None:
            return value
        
        # Try all replicas if random one fails
        for i in range(self.num_replicas):
            replica_key = self._get_replica_key(key, i)
            value = self.cache.get(replica_key)
            if value is not None:
                return value
        
        return None
    
    def set_replicated(self, key, value, ttl=3600):
        # Set value in all replicas
        success_count = 0
        for i in range(self.num_replicas):
            replica_key = self._get_replica_key(key, i)
            if self.cache.set(replica_key, value, ttl):
                success_count += 1
        
        return success_count > 0
    
    def _get_replica_key(self, key, replica_index):
        return f"{key}:replica:{replica_index}"

# Usage for hot keys
hot_key_cache = HotKeyMitigation(redis_cache, num_replicas=3)

# Store popular data in multiple replicas
hot_key_cache.set_replicated('popular_config', config_data)

# Reads will be distributed across replicas
config = hot_key_cache.get_replicated('popular_config')
```

### 3. Cache Coherence in Distributed Systems

```python
class DistributedCacheCoherence:
    def __init__(self, local_cache, remote_cache, message_bus):
        self.local_cache = local_cache
        self.remote_cache = remote_cache
        self.message_bus = message_bus
        
        # Subscribe to invalidation messages
        self.message_bus.subscribe('cache_invalidation', self._handle_invalidation)
    
    def get(self, key):
        # Try local cache first (fastest)
        value = self.local_cache.get(key)
        if value is not None:
            return value
        
        # Try remote cache (slower but still faster than database)
        value = self.remote_cache.get(key)
        if value is not None:
            # Store in local cache for next time
            self.local_cache.set(key, value, ttl=300)  # Shorter TTL for local
            return value
        
        return None
    
    def set(self, key, value, ttl=3600):
        # Update both caches
        self.local_cache.set(key, value, min(ttl, 300))  # Local cache shorter TTL
        self.remote_cache.set(key, value, ttl)
        
        # Notify other nodes to invalidate their local cache
        self.message_bus.publish('cache_invalidation', {
            'key': key,
            'node_id': self.get_node_id()
        })
    
    def delete(self, key):
        # Delete from both caches
        self.local_cache.delete(key)
        self.remote_cache.delete(key)
        
        # Notify other nodes
        self.message_bus.publish('cache_invalidation', {
            'key': key,
            'node_id': self.get_node_id()
        })
    
    def _handle_invalidation(self, message):
        # Don't invalidate if the update came from this node
        if message.get('node_id') != self.get_node_id():
            key = message.get('key')
            if key:
                self.local_cache.delete(key)
                print(f"Invalidated local cache for key: {key}")
    
    def get_node_id(self):
        # Return unique identifier for this node
        import socket
        return socket.gethostname()

# Usage in distributed system
distributed_cache = DistributedCacheCoherence(
    local_cache=SimpleCache(),
    remote_cache=redis_cache,
    message_bus=redis_pubsub_client
)

# Updates will invalidate local caches on other nodes
distributed_cache.set('user:123', user_data)
```

## Conclusion

Caching is essential for building performant, scalable systems. Key takeaways:

1. **Layer your caches**: Use multiple cache levels for optimal performance
2. **Choose the right strategy**: Cache-aside, write-through, write-behind based on your needs
3. **Plan for invalidation**: Cache invalidation is hard - design it carefully
4. **Monitor performance**: Track hit rates, response times, and popular keys
5. **Handle failures gracefully**: Cache should improve performance, not break functionality
6. **Consider consistency**: Balance performance with data freshness requirements

**Cache Selection Guide:**
- **Simple applications**: In-memory cache with TTL
- **Distributed systems**: Redis or Memcached
- **Read-heavy workloads**: Multi-level caching with CDN
- **Real-time applications**: Cache-aside with short TTL
- **Analytics systems**: Write-behind with periodic bulk updates

**Performance Optimization:**
- Monitor cache hit rates (aim for >80%)
- Use appropriate TTL values
- Implement cache warming for predictable traffic
- Protect against cache stampede
- Distribute hot keys across multiple entries

Remember: Caching is about trade-offs between consistency, performance, and complexity. Start simple and add sophistication as your requirements grow.