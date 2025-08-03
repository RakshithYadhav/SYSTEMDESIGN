# Message Queues

Message queues are the postal service of distributed systems. They enable asynchronous communication between different parts of your application, allowing services to send messages without waiting for immediate responses. Think of them as a reliable intermediary that holds messages until the recipient is ready to process them.

## What are Message Queues?

A message queue is a form of asynchronous service-to-service communication. Messages are stored in a queue until they are processed and deleted. Each message is processed only once, by a single consumer.

### Key Components

```
Producer → Message Queue → Consumer
    ↓           ↓            ↓
  Creates    Stores &     Processes
 Messages   Delivers     Messages
```

**Producer**: Creates and sends messages to the queue
**Queue**: Stores messages temporarily until they can be processed
**Consumer**: Receives and processes messages from the queue

### Benefits of Message Queues

1. **Decoupling**: Services don't need to know about each other directly
2. **Reliability**: Messages persist even if consumers are temporarily unavailable
3. **Scalability**: Add more consumers to handle increased load
4. **Fault Tolerance**: System continues working even if some components fail
5. **Load Leveling**: Smooth out traffic spikes by queuing excess requests

## Message Queue Patterns

### 1. Point-to-Point (Queue)
One message is consumed by exactly one consumer.

```python
import uuid
import time
import threading
from collections import deque
from dataclasses import dataclass
from typing import Optional, Callable

@dataclass
class Message:
    id: str
    body: dict
    timestamp: float
    attempts: int = 0
    max_attempts: int = 3

class SimpleQueue:
    def __init__(self, name):
        self.name = name
        self.messages = deque()
        self.lock = threading.Lock()
        self.consumers = []
    
    def send(self, body: dict) -> str:
        message = Message(
            id=str(uuid.uuid4()),
            body=body,
            timestamp=time.time()
        )
        
        with self.lock:
            self.messages.append(message)
            print(f"Message {message.id} sent to queue {self.name}")
        
        return message.id
    
    def receive(self, timeout: float = 1.0) -> Optional[Message]:
        start_time = time.time()
        
        while time.time() - start_time < timeout:
            with self.lock:
                if self.messages:
                    message = self.messages.popleft()
                    message.attempts += 1
                    return message
            
            time.sleep(0.1)  # Brief pause before retry
        
        return None
    
    def acknowledge(self, message_id: str):
        # In real implementation, remove from processing queue
        print(f"Message {message_id} acknowledged")
    
    def nack(self, message: Message):
        # Return message to queue if not exceeded max attempts
        if message.attempts < message.max_attempts:
            with self.lock:
                self.messages.appendleft(message)
                print(f"Message {message.id} returned to queue (attempt {message.attempts})")
        else:
            print(f"Message {message.id} exceeded max attempts, sending to DLQ")

# Usage example
order_queue = SimpleQueue("orders")

# Producer
def process_order(user_id, items):
    order_data = {
        'user_id': user_id,
        'items': items,
        'total': sum(item['price'] for item in items),
        'timestamp': time.time()
    }
    
    message_id = order_queue.send(order_data)
    print(f"Order submitted: {message_id}")

# Consumer
def order_processor():
    while True:
        message = order_queue.receive(timeout=5.0)
        
        if message:
            try:
                # Process the order
                print(f"Processing order: {message.body}")
                
                # Simulate processing time
                time.sleep(2)
                
                # Simulate occasional failure
                if message.body['total'] > 1000:
                    raise Exception("High value order requires manual approval")
                
                print(f"Order {message.id} processed successfully")
                order_queue.acknowledge(message.id)
                
            except Exception as e:
                print(f"Error processing order {message.id}: {e}")
                order_queue.nack(message)
        else:
            print("No messages to process")

# Test the system
process_order(123, [{'name': 'laptop', 'price': 800}])
process_order(456, [{'name': 'phone', 'price': 1200}])  # Will fail and retry

# Start consumer in background
consumer_thread = threading.Thread(target=order_processor)
consumer_thread.daemon = True
consumer_thread.start()
```

### 2. Publish-Subscribe (Topic)
One message is delivered to multiple subscribers.

```python
import threading
from collections import defaultdict
from typing import List, Callable

class PubSubSystem:
    def __init__(self):
        self.topics = defaultdict(list)  # topic -> [subscribers]
        self.lock = threading.Lock()
    
    def subscribe(self, topic: str, callback: Callable):
        with self.lock:
            self.topics[topic].append(callback)
            print(f"Subscribed to topic: {topic}")
    
    def unsubscribe(self, topic: str, callback: Callable):
        with self.lock:
            if callback in self.topics[topic]:
                self.topics[topic].remove(callback)
                print(f"Unsubscribed from topic: {topic}")
    
    def publish(self, topic: str, message: dict):
        subscribers = []
        with self.lock:
            subscribers = self.topics[topic].copy()
        
        print(f"Publishing to topic {topic}: {message}")
        
        # Notify all subscribers
        for callback in subscribers:
            try:
                # Run in separate thread to avoid blocking
                thread = threading.Thread(target=callback, args=(message,))
                thread.start()
            except Exception as e:
                print(f"Error notifying subscriber: {e}")

# Usage example
pubsub = PubSubSystem()

# Subscribers
def email_service(user_event):
    if user_event['type'] == 'user_registered':
        print(f"📧 Sending welcome email to {user_event['email']}")
    elif user_event['type'] == 'order_completed':
        print(f"📧 Sending order confirmation to {user_event['email']}")

def analytics_service(user_event):
    print(f"📊 Recording analytics event: {user_event}")

def notification_service(user_event):
    if user_event['type'] == 'order_completed':
        print(f"🔔 Sending push notification about order {user_event['order_id']}")

# Subscribe services to user events
pubsub.subscribe('user_events', email_service)
pubsub.subscribe('user_events', analytics_service)
pubsub.subscribe('user_events', notification_service)

# Publisher - when events happen in the system
def user_registered(user_id, email):
    event = {
        'type': 'user_registered',
        'user_id': user_id,
        'email': email,
        'timestamp': time.time()
    }
    pubsub.publish('user_events', event)

def order_completed(user_id, email, order_id):
    event = {
        'type': 'order_completed',
        'user_id': user_id,
        'email': email,
        'order_id': order_id,
        'timestamp': time.time()
    }
    pubsub.publish('user_events', event)

# Test the pub-sub system
user_registered(123, 'john@example.com')
order_completed(123, 'john@example.com', 'order_456')
```

### 3. Request-Response Pattern
Asynchronous request-response using message queues.

```python
import uuid
import time
import threading
from typing import Dict, Optional

class RequestResponseQueue:
    def __init__(self):
        self.pending_requests = {}  # correlation_id -> response_future
        self.request_queue = SimpleQueue("requests")
        self.response_queue = SimpleQueue("responses")
        
        # Start response handler
        self.response_handler_thread = threading.Thread(target=self._handle_responses)
        self.response_handler_thread.daemon = True
        self.response_handler_thread.start()
    
    def send_request(self, request_data: dict, timeout: float = 30.0) -> Optional[dict]:
        correlation_id = str(uuid.uuid4())
        
        # Prepare request message
        request_message = {
            'correlation_id': correlation_id,
            'data': request_data,
            'reply_to': 'responses',
            'timestamp': time.time()
        }
        
        # Create future for response
        response_event = threading.Event()
        response_data = {'result': None}
        
        self.pending_requests[correlation_id] = (response_event, response_data)
        
        # Send request
        self.request_queue.send(request_message)
        
        # Wait for response
        if response_event.wait(timeout):
            result = response_data['result']
            del self.pending_requests[correlation_id]
            return result
        else:
            # Timeout
            del self.pending_requests[correlation_id]
            return None
    
    def handle_requests(self, processor_func: Callable):
        """Process incoming requests"""
        while True:
            request_message = self.request_queue.receive(timeout=5.0)
            
            if request_message:
                try:
                    # Process the request
                    result = processor_func(request_message.body['data'])
                    
                    # Send response
                    response_message = {
                        'correlation_id': request_message.body['correlation_id'],
                        'result': result,
                        'success': True,
                        'timestamp': time.time()
                    }
                    
                    self.response_queue.send(response_message)
                    self.request_queue.acknowledge(request_message.id)
                    
                except Exception as e:
                    # Send error response
                    error_response = {
                        'correlation_id': request_message.body['correlation_id'],
                        'error': str(e),
                        'success': False,
                        'timestamp': time.time()
                    }
                    
                    self.response_queue.send(error_response)
                    self.request_queue.acknowledge(request_message.id)
    
    def _handle_responses(self):
        """Handle incoming responses"""
        while True:
            response_message = self.response_queue.receive(timeout=5.0)
            
            if response_message:
                correlation_id = response_message.body['correlation_id']
                
                if correlation_id in self.pending_requests:
                    response_event, response_data = self.pending_requests[correlation_id]
                    response_data['result'] = response_message.body
                    response_event.set()
                
                self.response_queue.acknowledge(response_message.id)

# Usage example
rpc_queue = RequestResponseQueue()

# Server side - request processor
def calculate_order_total(request_data):
    items = request_data['items']
    tax_rate = request_data.get('tax_rate', 0.08)
    
    subtotal = sum(item['price'] * item['quantity'] for item in items)
    tax = subtotal * tax_rate
    total = subtotal + tax
    
    return {
        'subtotal': subtotal,
        'tax': tax,
        'total': total
    }

# Start request handler in background
request_handler_thread = threading.Thread(
    target=rpc_queue.handle_requests,
    args=(calculate_order_total,)
)
request_handler_thread.daemon = True
request_handler_thread.start()

# Client side - make requests
def get_order_total(items, tax_rate=0.08):
    request = {
        'items': items,
        'tax_rate': tax_rate
    }
    
    response = rpc_queue.send_request(request, timeout=10.0)
    
    if response and response['success']:
        return response['result']
    else:
        print(f"Request failed: {response}")
        return None

# Test the RPC system
items = [
    {'name': 'laptop', 'price': 1000, 'quantity': 1},
    {'name': 'mouse', 'price': 25, 'quantity': 2}
]

total_info = get_order_total(items, tax_rate=0.10)
print(f"Order total: {total_info}")
```

## Popular Message Queue Technologies

### 1. Redis as a Message Queue

```python
import redis
import json
import time
import threading

class RedisMessageQueue:
    def __init__(self, host='localhost', port=6379, db=0):
        self.redis = redis.Redis(host=host, port=port, db=db)
        self.queues = set()
    
    def send(self, queue_name: str, message: dict, priority: int = 0):
        """Send message to queue with optional priority"""
        message_data = {
            'id': str(uuid.uuid4()),
            'body': message,
            'timestamp': time.time(),
            'priority': priority
        }
        
        # Use sorted set for priority queue, or list for FIFO
        if priority > 0:
            self.redis.zadd(f"queue:{queue_name}:priority", {json.dumps(message_data): priority})
        else:
            self.redis.lpush(f"queue:{queue_name}", json.dumps(message_data))
        
        self.queues.add(queue_name)
    
    def receive(self, queue_name: str, timeout: int = 0) -> Optional[dict]:
        """Receive message from queue (blocking or non-blocking)"""
        
        # Try priority queue first
        priority_key = f"queue:{queue_name}:priority"
        result = self.redis.zpopmax(priority_key)
        
        if result:
            message_json, score = result[0]
            return json.loads(message_json)
        
        # Try regular queue
        queue_key = f"queue:{queue_name}"
        
        if timeout > 0:
            # Blocking receive
            result = self.redis.brpop(queue_key, timeout=timeout)
            if result:
                _, message_json = result
                return json.loads(message_json)
        else:
            # Non-blocking receive
            message_json = self.redis.rpop(queue_key)
            if message_json:
                return json.loads(message_json)
        
        return None
    
    def get_queue_length(self, queue_name: str) -> int:
        """Get number of messages in queue"""
        regular_length = self.redis.llen(f"queue:{queue_name}")
        priority_length = self.redis.zcard(f"queue:{queue_name}:priority")
        return regular_length + priority_length
    
    def purge_queue(self, queue_name: str):
        """Remove all messages from queue"""
        self.redis.delete(f"queue:{queue_name}")
        self.redis.delete(f"queue:{queue_name}:priority")

# Redis Pub/Sub
class RedisPubSub:
    def __init__(self, host='localhost', port=6379, db=0):
        self.redis = redis.Redis(host=host, port=port, db=db)
        self.pubsub = self.redis.pubsub()
        self.subscribers = {}
    
    def publish(self, channel: str, message: dict):
        """Publish message to channel"""
        message_json = json.dumps({
            'data': message,
            'timestamp': time.time()
        })
        
        return self.redis.publish(channel, message_json)
    
    def subscribe(self, channel: str, callback: Callable):
        """Subscribe to channel with callback"""
        self.pubsub.subscribe(channel)
        self.subscribers[channel] = callback
        
        # Start listener thread if not already running
        if not hasattr(self, 'listener_thread'):
            self.listener_thread = threading.Thread(target=self._listen_for_messages)
            self.listener_thread.daemon = True
            self.listener_thread.start()
    
    def _listen_for_messages(self):
        """Listen for published messages"""
        for message in self.pubsub.listen():
            if message['type'] == 'message':
                channel = message['channel'].decode('utf-8')
                data = json.loads(message['data'].decode('utf-8'))
                
                if channel in self.subscribers:
                    try:
                        self.subscribers[channel](data['data'])
                    except Exception as e:
                        print(f"Error in subscriber callback: {e}")

# Usage examples
redis_queue = RedisMessageQueue()
redis_pubsub = RedisPubSub()

# Queue example
redis_queue.send('email_queue', {'to': 'user@example.com', 'subject': 'Welcome'})
redis_queue.send('email_queue', {'to': 'admin@example.com', 'subject': 'Alert'}, priority=10)

message = redis_queue.receive('email_queue')
print(f"Received: {message}")

# Pub/Sub example
def handle_user_event(event_data):
    print(f"User event received: {event_data}")

redis_pubsub.subscribe('user_events', handle_user_event)
redis_pubsub.publish('user_events', {'type': 'login', 'user_id': 123})
```

### 2. RabbitMQ Integration

```python
import pika
import json
import threading
from typing import Callable

class RabbitMQManager:
    def __init__(self, host='localhost', port=5672, username='guest', password='guest'):
        credentials = pika.PlainCredentials(username, password)
        self.connection_params = pika.ConnectionParameters(
            host=host,
            port=port,
            credentials=credentials
        )
        self.connection = None
        self.channel = None
        self.connect()
    
    def connect(self):
        """Establish connection to RabbitMQ"""
        self.connection = pika.BlockingConnection(self.connection_params)
        self.channel = self.connection.channel()
    
    def declare_queue(self, queue_name: str, durable: bool = True):
        """Declare a queue"""
        self.channel.queue_declare(queue=queue_name, durable=durable)
    
    def declare_exchange(self, exchange_name: str, exchange_type: str = 'direct'):
        """Declare an exchange"""
        self.channel.exchange_declare(
            exchange=exchange_name,
            exchange_type=exchange_type,
            durable=True
        )
    
    def send_message(self, queue_name: str, message: dict, persistent: bool = True):
        """Send message to queue"""
        self.declare_queue(queue_name)
        
        properties = pika.BasicProperties(
            delivery_mode=2 if persistent else 1  # Make message persistent
        )
        
        self.channel.basic_publish(
            exchange='',
            routing_key=queue_name,
            body=json.dumps(message),
            properties=properties
        )
        
        print(f"Sent message to {queue_name}: {message}")
    
    def publish_to_exchange(self, exchange_name: str, routing_key: str, 
                          message: dict, exchange_type: str = 'direct'):
        """Publish message to exchange"""
        self.declare_exchange(exchange_name, exchange_type)
        
        self.channel.basic_publish(
            exchange=exchange_name,
            routing_key=routing_key,
            body=json.dumps(message),
            properties=pika.BasicProperties(delivery_mode=2)
        )
        
        print(f"Published to {exchange_name}/{routing_key}: {message}")
    
    def consume_messages(self, queue_name: str, callback: Callable, auto_ack: bool = False):
        """Consume messages from queue"""
        self.declare_queue(queue_name)
        
        def wrapper(ch, method, properties, body):
            try:
                message = json.loads(body)
                result = callback(message)
                
                if not auto_ack:
                    ch.basic_ack(delivery_tag=method.delivery_tag)
                    
            except Exception as e:
                print(f"Error processing message: {e}")
                if not auto_ack:
                    ch.basic_nack(delivery_tag=method.delivery_tag, requeue=True)
        
        self.channel.basic_consume(
            queue=queue_name,
            on_message_callback=wrapper,
            auto_ack=auto_ack
        )
        
        print(f"Started consuming from {queue_name}")
        self.channel.start_consuming()
    
    def setup_work_queue(self, queue_name: str):
        """Setup work queue with fair dispatch"""
        self.declare_queue(queue_name)
        self.channel.basic_qos(prefetch_count=1)  # Fair dispatch
    
    def setup_fanout(self, exchange_name: str, queue_name: str):
        """Setup fanout exchange (broadcast)"""
        self.declare_exchange(exchange_name, 'fanout')
        self.declare_queue(queue_name)
        self.channel.queue_bind(exchange=exchange_name, queue=queue_name)
    
    def setup_topic(self, exchange_name: str, queue_name: str, routing_patterns: list):
        """Setup topic exchange with routing patterns"""
        self.declare_exchange(exchange_name, 'topic')
        self.declare_queue(queue_name)
        
        for pattern in routing_patterns:
            self.channel.queue_bind(
                exchange=exchange_name,
                queue=queue_name,
                routing_key=pattern
            )
    
    def close(self):
        """Close connection"""
        if self.connection and not self.connection.is_closed:
            self.connection.close()

# Usage examples
rabbitmq = RabbitMQManager()

# Work Queue Pattern
def process_task(message):
    task_type = message.get('type')
    print(f"Processing {task_type} task: {message}")
    time.sleep(2)  # Simulate work
    print(f"Completed {task_type} task")

# Setup work queue
rabbitmq.setup_work_queue('task_queue')

# Send tasks
for i in range(5):
    task = {'type': 'image_resize', 'image_id': i, 'size': '800x600'}
    rabbitmq.send_message('task_queue', task)

# Consume tasks (run in separate process/thread)
# rabbitmq.consume_messages('task_queue', process_task)

# Pub/Sub Pattern with Fanout Exchange
rabbitmq.setup_fanout('notifications', 'email_notifications')
rabbitmq.setup_fanout('notifications', 'sms_notifications')
rabbitmq.setup_fanout('notifications', 'push_notifications')

# Publish notification (goes to all queues)
notification = {
    'type': 'order_shipped',
    'user_id': 123,
    'message': 'Your order has been shipped!'
}
rabbitmq.publish_to_exchange('notifications', '', notification, 'fanout')

# Topic Pattern for Routing
rabbitmq.setup_topic('logs', 'error_logs', ['*.error', 'critical.*'])
rabbitmq.setup_topic('logs', 'user_logs', ['user.*'])
rabbitmq.setup_topic('logs', 'all_logs', ['*'])

# Publish different types of logs
rabbitmq.publish_to_exchange('logs', 'user.login', {'user_id': 123, 'action': 'login'}, 'topic')
rabbitmq.publish_to_exchange('logs', 'system.error', {'error': 'Database connection failed'}, 'topic')
rabbitmq.publish_to_exchange('logs', 'critical.security', {'alert': 'Multiple failed login attempts'}, 'topic')
```

### 3. Apache Kafka Integration

```python
from kafka import KafkaProducer, KafkaConsumer, TopicPartition
import json
import threading
import time

class KafkaManager:
    def __init__(self, bootstrap_servers=['localhost:9092']):
        self.bootstrap_servers = bootstrap_servers
        self.producer = None
        self.consumers = {}
    
    def get_producer(self):
        """Get Kafka producer instance"""
        if not self.producer:
            self.producer = KafkaProducer(
                bootstrap_servers=self.bootstrap_servers,
                value_serializer=lambda v: json.dumps(v).encode('utf-8'),
                key_serializer=lambda k: k.encode('utf-8') if k else None,
                acks='all',  # Wait for all replicas to acknowledge
                retries=3,
                batch_size=16384,
                linger_ms=10,
                compression_type='gzip'
            )
        return self.producer
    
    def send_message(self, topic: str, message: dict, key: str = None, partition: int = None):
        """Send message to Kafka topic"""
        producer = self.get_producer()
        
        future = producer.send(
            topic=topic,
            value=message,
            key=key,
            partition=partition
        )
        
        # Add callback for success/error handling
        future.add_callback(self._on_send_success)
        future.add_errback(self._on_send_error)
        
        return future
    
    def send_batch(self, topic: str, messages: list):
        """Send multiple messages efficiently"""
        producer = self.get_producer()
        
        futures = []
        for message in messages:
            if isinstance(message, dict):
                future = producer.send(topic, value=message)
            else:
                # Assume message is (key, value) tuple
                key, value = message
                future = producer.send(topic, key=key, value=value)
            
            futures.append(future)
        
        # Flush to ensure all messages are sent
        producer.flush()
        return futures
    
    def consume_messages(self, topics: list, group_id: str, callback: Callable,
                        auto_offset_reset: str = 'earliest'):
        """Consume messages from topics"""
        
        consumer = KafkaConsumer(
            *topics,
            bootstrap_servers=self.bootstrap_servers,
            group_id=group_id,
            value_deserializer=lambda m: json.loads(m.decode('utf-8')),
            key_deserializer=lambda k: k.decode('utf-8') if k else None,
            auto_offset_reset=auto_offset_reset,
            enable_auto_commit=False,  # Manual commit for reliability
            max_poll_records=500
        )
        
        self.consumers[group_id] = consumer
        
        try:
            for message in consumer:
                try:
                    # Process message
                    callback(message.value, message.key, message)
                    
                    # Commit offset after successful processing
                    consumer.commit()
                    
                except Exception as e:
                    print(f"Error processing message: {e}")
                    # Could implement retry logic or send to DLQ
                    
        except Exception as e:
            print(f"Consumer error: {e}")
        finally:
            consumer.close()
    
    def create_consumer_group(self, topics: list, group_id: str, 
                            num_consumers: int = 1):
        """Create multiple consumers in the same group for parallel processing"""
        
        def consumer_worker(worker_id):
            def message_handler(message, key, raw_message):
                print(f"Worker {worker_id} processing: {message}")
                # Add your processing logic here
                time.sleep(1)  # Simulate processing
            
            self.consume_messages(topics, group_id, message_handler)
        
        # Start multiple consumer threads
        threads = []
        for i in range(num_consumers):
            thread = threading.Thread(target=consumer_worker, args=(i,))
            thread.daemon = True
            thread.start()
            threads.append(thread)
        
        return threads
    
    def _on_send_success(self, record_metadata):
        print(f"Message sent to {record_metadata.topic}:{record_metadata.partition}:{record_metadata.offset}")
    
    def _on_send_error(self, exception):
        print(f"Failed to send message: {exception}")
    
    def get_topic_partitions(self, topic: str):
        """Get partition information for topic"""
        consumer = KafkaConsumer(bootstrap_servers=self.bootstrap_servers)
        partitions = consumer.partitions_for_topic(topic)
        consumer.close()
        return partitions
    
    def close(self):
        """Close all connections"""
        if self.producer:
            self.producer.close()
        
        for consumer in self.consumers.values():
            consumer.close()

# Usage examples
kafka = KafkaManager(['localhost:9092'])

# Event Sourcing Pattern
def publish_user_event(user_id: int, event_type: str, event_data: dict):
    event = {
        'user_id': user_id,
        'event_type': event_type,
        'event_data': event_data,
        'timestamp': time.time(),
        'version': 1
    }
    
    # Use user_id as partition key to ensure ordering per user
    kafka.send_message('user_events', event, key=str(user_id))

# Publish events
publish_user_event(123, 'user_registered', {'email': 'john@example.com'})
publish_user_event(123, 'profile_updated', {'name': 'John Doe'})
publish_user_event(456, 'user_registered', {'email': 'jane@example.com'})

# Log Aggregation Pattern
def publish_log(service: str, level: str, message: str):
    log_entry = {
        'service': service,
        'level': level,
        'message': message,
        'timestamp': time.time(),
        'host': 'web-server-01'
    }
    
    # Partition by service for parallel processing
    kafka.send_message('application_logs', log_entry, key=service)

# Publish logs
publish_log('user_service', 'INFO', 'User logged in')
publish_log('order_service', 'ERROR', 'Payment processing failed')
publish_log('user_service', 'DEBUG', 'Password validation completed')

# Stream Processing Consumer
def process_user_events(event, key, raw_message):
    user_id = event['user_id']
    event_type = event['event_type']
    
    print(f"Processing event for user {user_id}: {event_type}")
    
    # Update user profile cache
    if event_type == 'profile_updated':
        update_user_cache(user_id, event['event_data'])
    
    # Send welcome email for new users
    elif event_type == 'user_registered':
        send_welcome_email(event['event_data']['email'])

def update_user_cache(user_id, profile_data):
    print(f"Updating cache for user {user_id}: {profile_data}")

def send_welcome_email(email):
    print(f"Sending welcome email to {email}")

# Start consumer for user events
# kafka.consume_messages(['user_events'], 'user_event_processor', process_user_events)

# Real-time Analytics Consumer
def process_analytics_events(event, key, raw_message):
    # Aggregate metrics in real-time
    metrics = {
        'user_registrations': 0,
        'profile_updates': 0,
        'active_users': set()
    }
    
    if event['event_type'] == 'user_registered':
        metrics['user_registrations'] += 1
    elif event['event_type'] == 'profile_updated':
        metrics['profile_updates'] += 1
    
    metrics['active_users'].add(event['user_id'])
    
    print(f"Analytics: {metrics}")

# Multiple consumers for parallel processing
# kafka.create_consumer_group(['user_events'], 'analytics_group', num_consumers=3)
```

## Advanced Message Queue Patterns

### 1. Dead Letter Queue (DLQ)
Handle messages that cannot be processed successfully.

```python
import time
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class FailedMessage:
    original_message: dict
    error_reason: str
    attempts: int
    first_failed: float
    last_failed: float

class DeadLetterQueue:
    def __init__(self, main_queue, max_attempts: int = 3, retry_delay: int = 60):
        self.main_queue = main_queue
        self.dlq = SimpleQueue("dlq")
        self.retry_queue = SimpleQueue("retry")
        self.max_attempts = max_attempts
        self.retry_delay = retry_delay
        self.failed_messages = {}  # message_id -> FailedMessage
    
    def process_with_dlq(self, processor_func: Callable):
        """Process messages with DLQ handling"""
        
        while True:
            # First, check retry queue for messages ready to retry
            self._process_retry_queue()
            
            # Process main queue
            message = self.main_queue.receive(timeout=5.0)
            
            if message:
                try:
                    # Process message
                    result = processor_func(message.body)
                    self.main_queue.acknowledge(message.id)
                    print(f"Successfully processed message {message.id}")
                    
                except Exception as e:
                    self._handle_failed_message(message, str(e))
    
    def _handle_failed_message(self, message, error_reason):
        """Handle a failed message"""
        
        if message.id not in self.failed_messages:
            # First failure
            failed_msg = FailedMessage(
                original_message=message.body,
                error_reason=error_reason,
                attempts=1,
                first_failed=time.time(),
                last_failed=time.time()
            )
            self.failed_messages[message.id] = failed_msg
        else:
            # Subsequent failure
            failed_msg = self.failed_messages[message.id]
            failed_msg.attempts += 1
            failed_msg.error_reason = error_reason
            failed_msg.last_failed = time.time()
        
        if failed_msg.attempts < self.max_attempts:
            # Schedule for retry
            retry_message = {
                'original_message_id': message.id,
                'retry_at': time.time() + self.retry_delay,
                'attempt': failed_msg.attempts
            }
            self.retry_queue.send(retry_message)
            print(f"Scheduled message {message.id} for retry (attempt {failed_msg.attempts})")
        else:
            # Send to DLQ
            dlq_message = {
                'original_message': message.body,
                'message_id': message.id,
                'error_reason': error_reason,
                'attempts': failed_msg.attempts,
                'first_failed': failed_msg.first_failed,
                'last_failed': failed_msg.last_failed
            }
            self.dlq.send(dlq_message)
            print(f"Sent message {message.id} to DLQ after {failed_msg.attempts} attempts")
        
        self.main_queue.acknowledge(message.id)
    
    def _process_retry_queue(self):
        """Check retry queue for messages ready to retry"""
        retry_message = self.retry_queue.receive(timeout=0.1)
        
        if retry_message:
            retry_at = retry_message.body['retry_at']
            
            if time.time() >= retry_at:
                # Time to retry
                original_id = retry_message.body['original_message_id']
                
                if original_id in self.failed_messages:
                    failed_msg = self.failed_messages[original_id]
                    
                    # Put back in main queue for retry
                    self.main_queue.send(failed_msg.original_message)
                    self.retry_queue.acknowledge(retry_message.id)
                    
                    print(f"Retrying message {original_id} (attempt {failed_msg.attempts + 1})")
            else:
                # Not ready yet, put back in retry queue
                self.retry_queue.nack(retry_message)
    
    def get_dlq_messages(self):
        """Get messages from DLQ for manual inspection"""
        messages = []
        while True:
            message = self.dlq.receive(timeout=0.1)
            if not message:
                break
            messages.append(message.body)
            # Don't acknowledge - keep in DLQ for manual processing
        
        return messages
    
    def reprocess_dlq_message(self, message_id: str):
        """Move a message from DLQ back to main queue"""
        # Implementation would depend on your DLQ storage mechanism
        pass

# Usage example
def unreliable_processor(message_data):
    """Simulates an unreliable message processor"""
    
    if 'fail' in message_data.get('action', ''):
        raise Exception("Simulated processing failure")
    
    if message_data.get('value', 0) > 100:
        raise Exception("Value too high")
    
    print(f"Successfully processed: {message_data}")
    return {"status": "success"}

# Setup DLQ system
order_queue = SimpleQueue("orders")
dlq_system = DeadLetterQueue(order_queue, max_attempts=3, retry_delay=30)

# Send test messages
order_queue.send({"action": "process_order", "value": 50})      # Will succeed
order_queue.send({"action": "fail_order", "value": 25})        # Will fail and retry
order_queue.send({"action": "process_order", "value": 150})    # Will fail and go to DLQ

# Start processing (run in background)
# dlq_system.process_with_dlq(unreliable_processor)
```

### 2. Priority Queue
Process high-priority messages first.

```python
import heapq
import threading
from dataclasses import dataclass, field
from typing import Any

@dataclass
class PriorityMessage:
    priority: int
    timestamp: float
    message_id: str
    body: dict
    
    def __lt__(self, other):
        # Higher priority numbers = higher priority
        # If priorities are equal, earlier timestamp wins
        if self.priority != other.priority:
            return self.priority > other.priority
        return self.timestamp < other.timestamp

class PriorityQueue:
    def __init__(self, name: str):
        self.name = name
        self.queue = []  # Min heap
        self.lock = threading.Lock()
        self.condition = threading.Condition(self.lock)
    
    def send(self, message: dict, priority: int = 0) -> str:
        """Send message with priority"""
        
        priority_msg = PriorityMessage(
            priority=priority,
            timestamp=time.time(),
            message_id=str(uuid.uuid4()),
            body=message
        )
        
        with self.condition:
            heapq.heappush(self.queue, priority_msg)
            self.condition.notify()  # Wake up waiting consumers
        
        print(f"Sent message with priority {priority}: {message}")
        return priority_msg.message_id
    
    def receive(self, timeout: float = None) -> Optional[PriorityMessage]:
        """Receive highest priority message"""
        
        with self.condition:
            # Wait for messages if queue is empty
            if not self.queue:
                if timeout is None:
                    self.condition.wait()
                else:
                    if not self.condition.wait(timeout):
                        return None
            
            if self.queue:
                return heapq.heappop(self.queue)
        
        return None
    
    def peek(self) -> Optional[PriorityMessage]:
        """Look at highest priority message without removing it"""
        with self.lock:
            return self.queue[0] if self.queue else None
    
    def size(self) -> int:
        with self.lock:
            return len(self.queue)

# Usage example
priority_queue = PriorityQueue("alerts")

# Send messages with different priorities
priority_queue.send({"type": "info", "message": "User logged in"}, priority=1)
priority_queue.send({"type": "warning", "message": "High CPU usage"}, priority=5)
priority_queue.send({"type": "critical", "message": "Database down"}, priority=10)
priority_queue.send({"type": "info", "message": "User logged out"}, priority=1)

# Process messages in priority order
def process_alerts():
    while True:
        alert = priority_queue.receive(timeout=5.0)
        
        if alert:
            print(f"Processing priority {alert.priority}: {alert.body}")
            
            # Handle based on priority
            if alert.priority >= 10:
                handle_critical_alert(alert.body)
            elif alert.priority >= 5:
                handle_warning_alert(alert.body)
            else:
                handle_info_alert(alert.body)
        else:
            print("No alerts to process")

def handle_critical_alert(alert):
    print(f"🚨 CRITICAL: {alert['message']}")
    # Send to on-call engineer, page team, etc.

def handle_warning_alert(alert):
    print(f"⚠️ WARNING: {alert['message']}")
    # Log to monitoring system, send email

def handle_info_alert(alert):
    print(f"ℹ️ INFO: {alert['message']}")
    # Log for debugging

# Start alert processor
alert_processor = threading.Thread(target=process_alerts)
alert_processor.daemon = True
alert_processor.start()
```

### 3. Rate-Limited Queue
Control the rate of message processing.

```python
import time
import threading
from collections import deque

class RateLimitedQueue:
    def __init__(self, name: str, max_rate: float, time_window: float = 1.0):
        """
        max_rate: Maximum messages per time_window
        time_window: Time window in seconds (default 1 second)
        """
        self.name = name
        self.max_rate = max_rate
        self.time_window = time_window
        self.queue = deque()
        self.lock = threading.Lock()
        self.condition = threading.Condition(self.lock)
        self.processed_times = deque()  # Track processing times
    
    def send(self, message: dict) -> str:
        """Send message to rate-limited queue"""
        message_id = str(uuid.uuid4())
        
        with self.condition:
            self.queue.append({
                'id': message_id,
                'body': message,
                'timestamp': time.time()
            })
            self.condition.notify()
        
        return message_id
    
    def receive(self, timeout: float = None) -> Optional[dict]:
        """Receive message with rate limiting"""
        
        with self.condition:
            while True:
                # Check if we can process more messages
                if self._can_process():
                    if self.queue:
                        message = self.queue.popleft()
                        self._record_processing_time()
                        return message
                    else:
                        # No messages to process
                        if timeout is None:
                            self.condition.wait()
                        else:
                            if not self.condition.wait(timeout):
                                return None
                else:
                    # Rate limited - wait until we can process
                    wait_time = self._time_until_next_slot()
                    if wait_time > 0:
                        if timeout is None or wait_time < timeout:
                            self.condition.wait(wait_time)
                            timeout = timeout - wait_time if timeout else None
                        else:
                            return None
    
    def _can_process(self) -> bool:
        """Check if we can process another message within rate limit"""
        current_time = time.time()
        
        # Remove old processing times outside the window
        while (self.processed_times and 
               current_time - self.processed_times[0] > self.time_window):
            self.processed_times.popleft()
        
        # Check if we're under the rate limit
        return len(self.processed_times) < self.max_rate
    
    def _record_processing_time(self):
        """Record that we processed a message"""
        self.processed_times.append(time.time())
    
    def _time_until_next_slot(self) -> float:
        """Calculate time until we can process next message"""
        if not self.processed_times:
            return 0
        
        oldest_time = self.processed_times[0]
        time_since_oldest = time.time() - oldest_time
        
        if time_since_oldest >= self.time_window:
            return 0
        else:
            return self.time_window - time_since_oldest
    
    def get_current_rate(self) -> float:
        """Get current processing rate"""
        current_time = time.time()
        
        # Count messages processed in current window
        count = 0
        for process_time in reversed(self.processed_times):
            if current_time - process_time <= self.time_window:
                count += 1
            else:
                break
        
        return count / self.time_window

# Usage example - API rate limiting
api_queue = RateLimitedQueue("api_calls", max_rate=10, time_window=1.0)  # 10 requests per second

def make_api_call(endpoint, data):
    """Simulate API call"""
    print(f"Making API call to {endpoint}: {data}")
    time.sleep(0.1)  # Simulate API latency
    return {"status": "success", "data": f"response from {endpoint}"}

def api_worker():
    """Worker that processes API calls with rate limiting"""
    while True:
        message = api_queue.receive(timeout=5.0)
        
        if message:
            try:
                endpoint = message['body']['endpoint']
                data = message['body']['data']
                
                result = make_api_call(endpoint, data)
                
                current_rate = api_queue.get_current_rate()
                print(f"Processed API call. Current rate: {current_rate:.2f} req/sec")
                
            except Exception as e:
                print(f"Error processing API call: {e}")
        else:
            print("No API calls to process")

# Start API worker
api_worker_thread = threading.Thread(target=api_worker)
api_worker_thread.daemon = True
api_worker_thread.start()

# Send API calls (these will be rate limited)
for i in range(20):
    api_call = {
        'endpoint': f'/api/users/{i}',
        'data': {'action': 'get_profile'}
    }
    api_queue.send(api_call)
    time.sleep(0.05)  # Send faster than rate limit
```

## Message Queue Best Practices

### 1. Idempotency
Ensure message processing is idempotent.

```python
import hashlib
import json

class IdempotentProcessor:
    def __init__(self, cache):
        self.cache = cache
        self.processed_messages = set()
    
    def process_message(self, message: dict, processor_func: Callable):
        """Process message idempotently"""
        
        # Generate idempotency key
        idempotency_key = self._generate_idempotency_key(message)
        
        # Check if already processed
        if self._is_already_processed(idempotency_key):
            print(f"Message {idempotency_key} already processed, skipping")
            return self._get_cached_result(idempotency_key)
        
        try:
            # Process the message
            result = processor_func(message)
            
            # Cache the result
            self._cache_result(idempotency_key, result)
            
            return result
            
        except Exception as e:
            # Don't cache errors - allow retry
            print(f"Error processing message {idempotency_key}: {e}")
            raise
    
    def _generate_idempotency_key(self, message: dict) -> str:
        """Generate unique key for message"""
        
        # Use message ID if available
        if 'message_id' in message:
            return f"msg_{message['message_id']}"
        
        # Use content hash for deduplication
        content = json.dumps(message, sort_keys=True)
        hash_value = hashlib.sha256(content.encode()).hexdigest()
        return f"hash_{hash_value[:16]}"
    
    def _is_already_processed(self, key: str) -> bool:
        return self.cache.exists(f"processed_{key}")
    
    def _cache_result(self, key: str, result):
        # Cache for 24 hours
        self.cache.set(f"processed_{key}", result, ttl=86400)
    
    def _get_cached_result(self, key: str):
        return self.cache.get(f"processed_{key}")

# Example usage
def process_payment(message):
    """Process payment - should be idempotent"""
    
    user_id = message['user_id']
    amount = message['amount']
    payment_id = message.get('payment_id')
    
    print(f"Processing payment of ${amount} for user {user_id}")
    
    # Simulate payment processing
    if payment_id:
        # Check if payment already exists
        if payment_already_processed(payment_id):
            return {"status": "already_processed", "payment_id": payment_id}
    
    # Process payment
    result = charge_credit_card(user_id, amount)
    
    return {
        "status": "success",
        "payment_id": result['payment_id'],
        "amount": amount,
        "timestamp": time.time()
    }

def payment_already_processed(payment_id):
    # Check database for existing payment
    return False  # Simplified

def charge_credit_card(user_id, amount):
    # Simulate credit card processing
    return {"payment_id": str(uuid.uuid4()), "status": "charged"}

# Setup idempotent processing
cache = SimpleCache()
idempotent_processor = IdempotentProcessor(cache)

# Process messages idempotently
payment_message = {
    "user_id": 123,
    "amount": 99.99,
    "payment_id": "pay_123456",
    "timestamp": time.time()
}

# First processing
result1 = idempotent_processor.process_message(payment_message, process_payment)
print(f"First result: {result1}")

# Duplicate processing (should return cached result)
result2 = idempotent_processor.process_message(payment_message, process_payment)
print(f"Duplicate result: {result2}")
```

### 2. Message Ordering
Ensure messages are processed in the correct order when needed.

```python
import threading
from collections import defaultdict, deque

class OrderedMessageProcessor:
    def __init__(self):
        self.partition_queues = defaultdict(deque)  # partition_key -> queue
        self.partition_locks = defaultdict(threading.Lock)
        self.workers = {}  # partition_key -> worker_thread
    
    def send_ordered_message(self, partition_key: str, message: dict, sequence_number: int = None):
        """Send message to specific partition to maintain order"""
        
        ordered_message = {
            'partition_key': partition_key,
            'sequence_number': sequence_number or int(time.time() * 1000),
            'body': message,
            'timestamp': time.time()
        }
        
        with self.partition_locks[partition_key]:
            self.partition_queues[partition_key].append(ordered_message)
        
        # Start worker for this partition if not already running
        if partition_key not in self.workers:
            self._start_partition_worker(partition_key)
    
    def _start_partition_worker(self, partition_key: str):
        """Start dedicated worker for a partition"""
        
        def worker():
            print(f"Started worker for partition {partition_key}")
            
            while True:
                message = None
                
                with self.partition_locks[partition_key]:
                    if self.partition_queues[partition_key]:
                        message = self.partition_queues[partition_key].popleft()
                
                if message:
                    try:
                        self._process_ordered_message(message)
                    except Exception as e:
                        print(f"Error processing message in partition {partition_key}: {e}")
                        # Could implement retry logic here
                else:
                    time.sleep(0.1)  # No messages, brief pause
        
        worker_thread = threading.Thread(target=worker)
        worker_thread.daemon = True
        worker_thread.start()
        
        self.workers[partition_key] = worker_thread
    
    def _process_ordered_message(self, message):
        """Process message (override this method)"""
        partition_key = message['partition_key']
        sequence = message['sequence_number']
        body = message['body']
        
        print(f"Processing message {sequence} in partition {partition_key}: {body}")
        time.sleep(0.5)  # Simulate processing

# Example: User state management
class UserStateManager(OrderedMessageProcessor):
    def __init__(self):
        super().__init__()
        self.user_states = {}  # user_id -> current_state
    
    def _process_ordered_message(self, message):
        """Process user state changes in order"""
        
        user_id = message['partition_key']
        action = message['body']['action']
        sequence = message['sequence_number']
        
        print(f"Processing action '{action}' for user {user_id} (seq: {sequence})")
        
        # Update user state based on action
        if action == 'login':
            self.user_states[user_id] = 'logged_in'
            print(f"User {user_id} logged in")
            
        elif action == 'update_profile':
            if self.user_states.get(user_id) == 'logged_in':
                profile_data = message['body']['profile_data']
                print(f"Updated profile for user {user_id}: {profile_data}")
            else:
                print(f"User {user_id} not logged in, cannot update profile")
                
        elif action == 'logout':
            self.user_states[user_id] = 'logged_out'
            print(f"User {user_id} logged out")
        
        print(f"User {user_id} state: {self.user_states.get(user_id)}")

# Usage
user_manager = UserStateManager()

# Send ordered messages for user actions
user_id = "user_123"

user_manager.send_ordered_message(user_id, {'action': 'login'}, sequence_number=1)
user_manager.send_ordered_message(user_id, {'action': 'update_profile', 'profile_data': {'name': 'John'}}, sequence_number=2)
user_manager.send_ordered_message(user_id, {'action': 'logout'}, sequence_number=3)

# Messages will be processed in order per user
time.sleep(3)  # Wait for processing
```

## Monitoring and Observability

### 1. Queue Metrics and Monitoring

```python
import time
import threading
from collections import defaultdict
from dataclasses import dataclass
from typing import Dict, List

@dataclass
class QueueMetrics:
    total_messages_sent: int = 0
    total_messages_processed: int = 0
    total_messages_failed: int = 0
    current_queue_length: int = 0
    average_processing_time: float = 0.0
    error_rate: float = 0.0
    throughput_per_second: float = 0.0

class MessageQueueMonitor:
    def __init__(self):
        self.metrics = defaultdict(QueueMetrics)
        self.processing_times = defaultdict(list)  # queue_name -> [times]
        self.message_timestamps = defaultdict(list)  # queue_name -> [timestamps]
        self.lock = threading.Lock()
    
    def record_message_sent(self, queue_name: str):
        with self.lock:
            self.metrics[queue_name].total_messages_sent += 1
            self.message_timestamps[queue_name].append(time.time())
    
    def record_message_processed(self, queue_name: str, processing_time: float):
        with self.lock:
            self.metrics[queue_name].total_messages_processed += 1
            self.processing_times[queue_name].append(processing_time)
            
            # Keep only last 100 processing times
            if len(self.processing_times[queue_name]) > 100:
                self.processing_times[queue_name] = self.processing_times[queue_name][-100:]
    
    def record_message_failed(self, queue_name: str):
        with self.lock:
            self.metrics[queue_name].total_messages_failed += 1
    
    def update_queue_length(self, queue_name: str, length: int):
        with self.lock:
            self.metrics[queue_name].current_queue_length = length
    
    def get_metrics(self, queue_name: str) -> QueueMetrics:
        with self.lock:
            metrics = self.metrics[queue_name]
            
            # Calculate average processing time
            if self.processing_times[queue_name]:
                metrics.average_processing_time = sum(self.processing_times[queue_name]) / len(self.processing_times[queue_name])
            
            # Calculate error rate
            total_attempts = metrics.total_messages_processed + metrics.total_messages_failed
            if total_attempts > 0:
                metrics.error_rate = (metrics.total_messages_failed / total_attempts) * 100
            
            # Calculate throughput (messages per second in last minute)
            current_time = time.time()
            recent_timestamps = [t for t in self.message_timestamps[queue_name] if current_time - t <= 60]
            metrics.throughput_per_second = len(recent_timestamps) / 60
            
            return metrics
    
    def get_all_metrics(self) -> Dict[str, QueueMetrics]:
        return {queue_name: self.get_metrics(queue_name) for queue_name in self.metrics.keys()}

class MonitoredQueue(SimpleQueue):
    def __init__(self, name: str, monitor: MessageQueueMonitor):
        super().__init__(name)
        self.monitor = monitor
    
    def send(self, body: dict) -> str:
        message_id = super().send(body)
        self.monitor.record_message_sent(self.name)
        self.monitor.update_queue_length(self.name, len(self.messages))
        return message_id
    
    def process_with_monitoring(self, processor_func: Callable):
        """Process messages with monitoring"""
        
        while True:
            message = self.receive(timeout=5.0)
            
            if message:
                start_time = time.time()
                
                try:
                    # Process message
                    result = processor_func(message.body)
                    
                    # Record success
                    processing_time = time.time() - start_time
                    self.monitor.record_message_processed(self.name, processing_time)
                    self.acknowledge(message.id)
                    
                except Exception as e:
                    # Record failure
                    self.monitor.record_message_failed(self.name)
                    self.nack(message)
                    print(f"Failed to process message: {e}")
                
                # Update queue length
                self.monitor.update_queue_length(self.name, len(self.messages))

# Usage example
monitor = MessageQueueMonitor()
monitored_queue = MonitoredQueue("orders", monitor)

def process_order(order_data):
    print(f"Processing order: {order_data}")
    
    # Simulate variable processing time
    processing_time = 0.5 + (order_data.get('complexity', 1) * 0.3)
    time.sleep(processing_time)
    
    # Simulate occasional failures
    if order_data.get('amount', 0) > 1000:
        raise Exception("High value orders require manual approval")
    
    return {"status": "processed", "order_id": order_data.get('id')}

# Send test messages
for i in range(10):
    order = {
        'id': f'order_{i}',
        'amount': 100 + (i * 50),
        'complexity': 1 if i < 5 else 2
    }
    monitored_queue.send(order)

# Start processing with monitoring
processor_thread = threading.Thread(
    target=monitored_queue.process_with_monitoring,
    args=(process_order,)
)
processor_thread.daemon = True
processor_thread.start()

# Monitor metrics
def print_metrics():
    while True:
        time.sleep(10)  # Print metrics every 10 seconds
        
        metrics = monitor.get_metrics("orders")
        print(f"\n--- Queue Metrics for 'orders' ---")
        print(f"Messages sent: {metrics.total_messages_sent}")
        print(f"Messages processed: {metrics.total_messages_processed}")
        print(f"Messages failed: {metrics.total_messages_failed}")
        print(f"Current queue length: {metrics.current_queue_length}")
        print(f"Average processing time: {metrics.average_processing_time:.3f}s")
        print(f"Error rate: {metrics.error_rate:.2f}%")
        print(f"Throughput: {metrics.throughput_per_second:.2f} msg/sec")

# Start metrics monitoring
metrics_thread = threading.Thread(target=print_metrics)
metrics_thread.daemon = True
metrics_thread.start()
```

## Conclusion

Message queues are essential for building scalable, resilient distributed systems. Key takeaways:

1. **Choose the right pattern**: Point-to-point for task distribution, pub-sub for event broadcasting
2. **Design for reliability**: Implement acknowledgments, retries, and dead letter queues
3. **Consider ordering requirements**: Use partitioning when message order matters
4. **Plan for failure**: Handle message processing failures gracefully
5. **Monitor everything**: Track queue length, processing times, and error rates
6. **Make it idempotent**: Ensure message processing can be safely retried

**Technology Selection Guide:**
- **Simple use cases**: Redis lists/pub-sub or in-memory queues
- **Reliability critical**: RabbitMQ or Amazon SQS
- **High throughput/streaming**: Apache Kafka or Amazon Kinesis
- **Cloud native**: Managed services (SQS, Google Pub/Sub, Azure Service Bus)

**Best Practices:**
- Design message schemas carefully
- Keep messages small and focused
- Use exponential backoff for retries
- Implement circuit breakers for downstream failures
- Monitor queue depth and consumer lag
- Plan for message ordering when needed
- Use dead letter queues for failed messages

Remember: Message queues are powerful tools for decoupling and scaling systems, but they add complexity. Start with simple patterns and evolve your architecture as requirements grow.