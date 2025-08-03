# APIs (Application Programming Interfaces)

APIs are the foundation of modern distributed systems, defining how different software components communicate with each other. They act as contracts that specify how services can request and exchange data.

## What is an API?

An API is like a restaurant menu - it tells you what you can order (available functions), what information you need to provide (parameters), and what you'll get back (response format). Just as you don't need to know how the kitchen prepares your food, you don't need to know the internal implementation of an API to use it.

## Types of APIs

### 1. REST (Representational State Transfer)

REST is an architectural style that treats data as resources that can be manipulated using standard HTTP methods.

#### Key Principles:
- **Stateless**: Each request contains all information needed to process it
- **Resource-based**: Everything is treated as a resource with a unique URL
- **HTTP Methods**: Uses standard verbs (GET, POST, PUT, DELETE)
- **Uniform Interface**: Consistent way to interact with resources

#### HTTP Methods:
```
GET /users/123        # Retrieve user with ID 123
POST /users           # Create a new user
PUT /users/123        # Update user 123 (full replacement)
PATCH /users/123      # Partially update user 123
DELETE /users/123     # Delete user 123
```

#### Example REST API:
```
GET /api/v1/books
Response: [
  {"id": 1, "title": "1984", "author": "George Orwell"},
  {"id": 2, "title": "Brave New World", "author": "Aldous Huxley"}
]

POST /api/v1/books
Body: {"title": "Animal Farm", "author": "George Orwell"}
Response: {"id": 3, "title": "Animal Farm", "author": "George Orwell"}
```

#### Advantages:
- Simple and intuitive
- Leverages existing HTTP infrastructure
- Cacheable responses
- Stateless and scalable
- Wide tooling support

#### Disadvantages:
- Over-fetching (getting more data than needed)
- Under-fetching (needing multiple requests)
- No built-in real-time capabilities
- Limited query capabilities

### 2. RPC (Remote Procedure Call)

RPC makes remote function calls appear like local function calls. You call a function on a remote server as if it were running on your local machine.

#### Types of RPC:

**Traditional RPC:**
```
// Client code looks like a local function call
result = calculateTax(income=50000, state="CA")
// But actually makes a network call to a remote server
```

**gRPC (Google's RPC):**
- Uses Protocol Buffers for serialization
- Supports multiple programming languages
- Built-in authentication, load balancing, and health checking
- Supports streaming (bidirectional communication)

#### Example gRPC Service Definition:
```protobuf
service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc CreateUser(CreateUserRequest) returns (User);
  rpc UpdateUser(UpdateUserRequest) returns (User);
  rpc DeleteUser(DeleteUserRequest) returns (Empty);
}

message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
}
```

#### Advantages:
- Function-like interface (familiar to developers)
- Type safety with schema definitions
- High performance (binary protocols)
- Built-in code generation
- Supports streaming

#### Disadvantages:
- More complex than REST
- Less human-readable
- Requires schema management
- Limited browser support (for gRPC)

### 3. GraphQL

GraphQL is a query language that allows clients to request exactly the data they need in a single request.

#### Key Concepts:

**Schema Definition:**
```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
}

type Query {
  user(id: ID!): User
  users: [User!]!
  post(id: ID!): Post
}
```

**Client Query:**
```graphql
query {
  user(id: "123") {
    name
    email
    posts {
      title
      content
    }
  }
}
```

**Response:**
```json
{
  "data": {
    "user": {
      "name": "John Doe",
      "email": "john@example.com",
      "posts": [
        {
          "title": "My First Post",
          "content": "Hello World!"
        }
      ]
    }
  }
}
```

#### Advantages:
- Single endpoint for all operations
- Clients specify exactly what data they need
- Strong type system
- Real-time subscriptions
- Introspection capabilities
- No over-fetching or under-fetching

#### Disadvantages:
- Learning curve
- Complex caching
- Potential for expensive queries
- File uploads are complex
- Less mature ecosystem than REST

## Communication Patterns

### 1. Synchronous Communication

The client waits for a response before continuing. Like a phone call - you speak, wait for a response, then continue the conversation.

```
Client → API Request → Server
Client ← API Response ← Server
```

**Examples:**
- HTTP requests (REST, GraphQL)
- RPC calls
- Database queries

**Use Cases:**
- Real-time user interactions
- Critical operations requiring immediate feedback
- Simple request-response workflows

### 2. Asynchronous Communication

The client doesn't wait for an immediate response. Like sending an email - you send it and continue with other work.

```
Client → Message → Message Queue → Server
Client ← Acknowledgment (optional)
Server → Result → Another Queue → Client (later)
```

**Examples:**
- Message queues (RabbitMQ, Apache Kafka)
- Event-driven architectures
- Background job processing

**Use Cases:**
- Long-running operations
- Batch processing
- Event notifications
- Decoupling services

### 3. Request-Response Pattern

Traditional synchronous pattern where each request gets exactly one response.

**Characteristics:**
- One-to-one communication
- Blocking (synchronous) or non-blocking (asynchronous)
- Stateless or stateful

### 4. Publish-Subscribe Pattern

Publishers send messages to topics without knowing who will receive them. Subscribers listen to topics they're interested in.

```
Publisher → Topic → Subscriber 1
            ↓
           Subscriber 2
            ↓
           Subscriber 3
```

**Use Cases:**
- Event notifications
- Real-time updates
- Microservices communication
- Analytics and monitoring

### 5. Event-Driven Architecture

Services communicate by producing and consuming events. When something happens (an event), interested services react to it.

**Example Flow:**
```
1. User places order → OrderService emits "OrderCreated" event
2. PaymentService receives event → processes payment
3. InventoryService receives event → updates stock
4. EmailService receives event → sends confirmation email
```

## API Design Best Practices

### 1. Versioning
```
/api/v1/users
/api/v2/users
```

### 2. Error Handling
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": {
      "field": "email",
      "value": "invalid-email"
    }
  }
}
```

### 3. Rate Limiting
```
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1640995200
```

### 4. Authentication and Authorization
- API Keys
- OAuth 2.0
- JWT tokens
- Basic Auth (over HTTPS only)

### 5. Documentation
- Clear endpoint descriptions
- Request/response examples
- Error codes and messages
- Authentication requirements

## When to Use Each API Type

### Use REST When:
- Building web applications
- Need simple CRUD operations
- Want to leverage HTTP caching
- Team is familiar with HTTP
- Need wide compatibility

### Use RPC When:
- Building microservices
- Need high performance
- Want type safety
- Have complex business logic
- Internal service communication

### Use GraphQL When:
- Client needs vary significantly
- Want to reduce over-fetching
- Need real-time features
- Have complex data relationships
- Want a single API endpoint

## Conclusion

APIs are the nervous system of distributed applications. REST provides simplicity and familiarity, RPC offers performance and type safety, while GraphQL gives flexibility and efficiency. The choice depends on your specific requirements, team expertise, and system constraints.

Understanding these communication patterns helps you design systems that are scalable, maintainable, and efficient. Most large systems use a combination of these approaches, choosing the right tool for each specific use case.