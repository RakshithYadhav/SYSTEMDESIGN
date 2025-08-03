# Web Authentication and Basic Security

Security is the foundation of any system that handles user data or sensitive information. Authentication verifies who users are, while authorization determines what they can access. Getting security wrong can lead to data breaches, financial losses, and destroyed user trust.

## Understanding Authentication vs Authorization

### Authentication: "Who are you?"
Authentication verifies the identity of a user or system. It's like checking someone's ID at a nightclub entrance.

### Authorization: "What are you allowed to do?"  
Authorization determines what an authenticated user can access or do. It's like checking if someone with a valid ID is on the VIP list.

```
User Login Flow:
1. User provides credentials → Authentication
2. System verifies identity → Authentication
3. System checks permissions → Authorization
4. User accesses allowed resources → Authorization
```

## Password Security

### The Problem with Plain Text Passwords

**Never store passwords in plain text!** This is a cardinal sin in security.

```python
# NEVER DO THIS - Catastrophically insecure
class BadUserStorage:
    def create_user(self, username, password):
        # Storing password as plain text
        database.insert("INSERT INTO users (username, password) VALUES (?, ?)", 
                        username, password)
    
    def verify_login(self, username, password):
        stored_password = database.query("SELECT password FROM users WHERE username = ?", username)
        return stored_password == password  # Direct comparison
```

**Why this is dangerous:**
- Database breaches expose all passwords immediately
- System administrators can see user passwords
- Logs might accidentally capture passwords
- No protection against insider threats

### Password Hashing

Hash functions are one-way mathematical functions that convert passwords into fixed-length strings.

```python
import hashlib

def hash_password(password):
    # SHA-256 hash (still not secure enough alone)
    return hashlib.sha256(password.encode()).hexdigest()

# Example
password = "mypassword123"
hashed = hash_password(password)
print(hashed)  # Output: a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3
```

**But simple hashing isn't enough!** Attackers can use:
- **Rainbow tables**: Pre-computed hash databases
- **Dictionary attacks**: Common password hashes
- **Brute force**: Try every possible combination

### Salt: Adding Randomness

A salt is a random value added to passwords before hashing to prevent rainbow table attacks.

```python
import hashlib
import secrets

def hash_password_with_salt(password):
    # Generate a random salt
    salt = secrets.token_hex(32)  # 32-byte random salt
    
    # Combine password and salt, then hash
    combined = password + salt
    password_hash = hashlib.sha256(combined.encode()).hexdigest()
    
    # Store both hash and salt
    return password_hash, salt

def verify_password(password, stored_hash, stored_salt):
    # Recreate the hash using stored salt
    combined = password + stored_salt
    computed_hash = hashlib.sha256(combined.encode()).hexdigest()
    
    # Compare with stored hash
    return computed_hash == stored_hash

# Example usage
password = "mypassword123"
hash_value, salt = hash_password_with_salt(password)

# Later, during login
is_valid = verify_password("mypassword123", hash_value, salt)  # True
is_valid = verify_password("wrongpassword", hash_value, salt)  # False
```

### Advanced Password Hashing: bcrypt, scrypt, Argon2

Modern password hashing uses algorithms specifically designed to be slow and resource-intensive.

```python
import bcrypt

class SecurePasswordManager:
    @staticmethod
    def hash_password(password):
        # Generate salt and hash password
        salt = bcrypt.gensalt(rounds=12)  # Cost factor of 12
        hashed = bcrypt.hashpw(password.encode('utf-8'), salt)
        return hashed
    
    @staticmethod
    def verify_password(password, hashed):
        # bcrypt handles salt extraction automatically
        return bcrypt.checkpw(password.encode('utf-8'), hashed)

# Example usage
password_manager = SecurePasswordManager()

# During user registration
user_password = "mypassword123"
hashed_password = password_manager.hash_password(user_password)
# Store hashed_password in database

# During user login
login_password = "mypassword123"
is_valid = password_manager.verify_password(login_password, hashed_password)
```

**Why bcrypt/scrypt/Argon2 are better:**
- **Adaptive**: Can increase difficulty over time
- **Salt included**: Automatically handles salt generation and storage
- **Time-consuming**: Designed to be slow (defeats brute force)
- **Memory-hard**: Some variants use significant memory (defeats specialized hardware)

## Session Management

### Stateful Sessions (Server-side)

Traditional sessions store user state on the server and give clients a session ID.

```python
import uuid
import time
from datetime import datetime, timedelta

class SessionManager:
    def __init__(self):
        self.sessions = {}  # In production, use Redis or database
        self.session_timeout = 3600  # 1 hour
    
    def create_session(self, user_id):
        session_id = str(uuid.uuid4())
        session_data = {
            'user_id': user_id,
            'created_at': datetime.now(),
            'last_accessed': datetime.now(),
            'ip_address': None,  # Set during creation
            'user_agent': None   # Set during creation
        }
        
        self.sessions[session_id] = session_data
        return session_id
    
    def get_session(self, session_id):
        if session_id not in self.sessions:
            return None
        
        session = self.sessions[session_id]
        
        # Check if session has expired
        if self._is_expired(session):
            self.destroy_session(session_id)
            return None
        
        # Update last accessed time
        session['last_accessed'] = datetime.now()
        return session
    
    def destroy_session(self, session_id):
        if session_id in self.sessions:
            del self.sessions[session_id]
    
    def _is_expired(self, session):
        elapsed = datetime.now() - session['last_accessed']
        return elapsed.total_seconds() > self.session_timeout

# Usage example
session_manager = SessionManager()

# User logs in
user_id = 12345
session_id = session_manager.create_session(user_id)

# Set cookie in HTTP response
# Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict

# Later requests
session = session_manager.get_session(session_id)
if session:
    current_user_id = session['user_id']
    # User is authenticated
else:
    # Redirect to login
    pass
```

### Stateless Sessions (JWT Tokens)

JSON Web Tokens (JWT) store user information in the token itself, eliminating server-side session storage.

```python
import jwt
import datetime
from typing import Optional

class JWTManager:
    def __init__(self, secret_key):
        self.secret_key = secret_key
        self.algorithm = 'HS256'
        self.token_lifetime = timedelta(hours=1)
    
    def create_token(self, user_id, email=None, roles=None):
        payload = {
            'user_id': user_id,
            'email': email,
            'roles': roles or [],
            'iat': datetime.datetime.utcnow(),  # Issued at
            'exp': datetime.datetime.utcnow() + self.token_lifetime  # Expires
        }
        
        token = jwt.encode(payload, self.secret_key, algorithm=self.algorithm)
        return token
    
    def verify_token(self, token) -> Optional[dict]:
        try:
            payload = jwt.decode(token, self.secret_key, algorithms=[self.algorithm])
            return payload
        except jwt.ExpiredSignatureError:
            # Token has expired
            return None
        except jwt.InvalidTokenError:
            # Invalid token
            return None
    
    def refresh_token(self, token):
        payload = self.verify_token(token)
        if payload:
            # Create new token with extended expiration
            return self.create_token(
                payload['user_id'], 
                payload.get('email'),
                payload.get('roles')
            )
        return None

# Usage example
jwt_manager = JWTManager('your-secret-key-keep-it-secret')

# User logs in successfully
user_id = 12345
token = jwt_manager.create_token(user_id, email='user@example.com', roles=['user'])

# Client includes token in Authorization header
# Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...

# Server verifies token
payload = jwt_manager.verify_token(token)
if payload:
    current_user_id = payload['user_id']
    user_roles = payload['roles']
    # User is authenticated and authorized
else:
    # Invalid or expired token
    pass
```

### Session vs JWT Comparison

| Aspect | Sessions | JWT |
|--------|----------|-----|
| **Storage** | Server-side | Client-side |
| **Scalability** | Requires shared storage | Stateless, scales easily |
| **Security** | Server controls revocation | Cannot revoke until expiry |
| **Data Size** | Only session ID sent | Full payload in each request |
| **Network** | Smaller requests | Larger requests |
| **Complexity** | Simple implementation | More complex validation |

## Authentication Methods

### 1. Basic Authentication

Simplest form: username and password sent with each request.

```python
import base64

class BasicAuth:
    @staticmethod
    def encode_credentials(username, password):
        credentials = f"{username}:{password}"
        encoded = base64.b64encode(credentials.encode()).decode()
        return f"Basic {encoded}"
    
    @staticmethod
    def decode_credentials(auth_header):
        if not auth_header.startswith('Basic '):
            return None, None
        
        encoded = auth_header[6:]  # Remove 'Basic '
        try:
            decoded = base64.b64decode(encoded).decode()
            username, password = decoded.split(':', 1)
            return username, password
        except:
            return None, None

# Usage
auth_header = BasicAuth.encode_credentials('john', 'password123')
print(auth_header)  # Basic am9objpwYXNzd29yZDEyMw==

username, password = BasicAuth.decode_credentials(auth_header)
# Verify username/password against database
```

**Use only over HTTPS!** Basic auth sends credentials with every request.

### 2. API Keys

Long-lived tokens for programmatic access.

```python
import secrets
import hashlib

class APIKeyManager:
    def __init__(self):
        self.api_keys = {}  # key_hash -> user_data
    
    def generate_api_key(self, user_id, name="Default"):
        # Generate a cryptographically secure random key
        api_key = secrets.token_urlsafe(32)  # 32 bytes -> 43 characters
        
        # Store hash of key, not the key itself
        key_hash = hashlib.sha256(api_key.encode()).hexdigest()
        
        self.api_keys[key_hash] = {
            'user_id': user_id,
            'name': name,
            'created_at': datetime.now(),
            'last_used': None,
            'rate_limit': 1000  # requests per hour
        }
        
        # Return the actual key to user (show only once)
        return api_key
    
    def verify_api_key(self, api_key):
        key_hash = hashlib.sha256(api_key.encode()).hexdigest()
        
        if key_hash in self.api_keys:
            key_data = self.api_keys[key_hash]
            key_data['last_used'] = datetime.now()
            return key_data
        
        return None

# Usage
api_manager = APIKeyManager()

# Generate key for user
api_key = api_manager.generate_api_key(user_id=123, name="Mobile App")
print(f"Your API key: {api_key}")  # Show to user once

# Later, verify incoming requests
# GET /api/data?api_key=abc123...
incoming_key = request.args.get('api_key')
key_data = api_manager.verify_api_key(incoming_key)

if key_data:
    user_id = key_data['user_id']
    # Process request
else:
    # Unauthorized
    pass
```

### 3. OAuth 2.0

Industry standard for authorization, especially for third-party integrations.

```python
class OAuth2Flow:
    def __init__(self, client_id, client_secret, redirect_uri):
        self.client_id = client_id
        self.client_secret = client_secret
        self.redirect_uri = redirect_uri
        self.authorization_codes = {}  # code -> user_data
        self.access_tokens = {}  # token -> user_data
    
    def get_authorization_url(self, state=None):
        # Step 1: Redirect user to authorization server
        params = {
            'response_type': 'code',
            'client_id': self.client_id,
            'redirect_uri': self.redirect_uri,
            'scope': 'read write',
            'state': state  # CSRF protection
        }
        
        query_string = '&'.join([f"{k}={v}" for k, v in params.items()])
        return f"https://auth.example.com/oauth/authorize?{query_string}"
    
    def exchange_code_for_token(self, authorization_code):
        # Step 2: Exchange authorization code for access token
        if authorization_code in self.authorization_codes:
            user_data = self.authorization_codes[authorization_code]
            
            # Generate access token
            access_token = secrets.token_urlsafe(32)
            self.access_tokens[access_token] = user_data
            
            # Remove used authorization code
            del self.authorization_codes[authorization_code]
            
            return {
                'access_token': access_token,
                'token_type': 'Bearer',
                'expires_in': 3600,
                'scope': 'read write'
            }
        
        return None
    
    def verify_access_token(self, token):
        return self.access_tokens.get(token)

# OAuth 2.0 Flow Example:
# 1. Client redirects user to authorization server
# 2. User logs in and grants permission
# 3. Authorization server redirects back with code
# 4. Client exchanges code for access token
# 5. Client uses access token for API requests
```

## Authorization Patterns

### Role-Based Access Control (RBAC)

Users are assigned roles, and roles have permissions.

```python
class RBACSystem:
    def __init__(self):
        self.users = {}        # user_id -> user_data
        self.roles = {}        # role_name -> permissions
        self.user_roles = {}   # user_id -> [role_names]
    
    def create_role(self, role_name, permissions):
        self.roles[role_name] = set(permissions)
    
    def assign_role(self, user_id, role_name):
        if user_id not in self.user_roles:
            self.user_roles[user_id] = []
        self.user_roles[user_id].append(role_name)
    
    def has_permission(self, user_id, permission):
        user_roles = self.user_roles.get(user_id, [])
        
        for role_name in user_roles:
            role_permissions = self.roles.get(role_name, set())
            if permission in role_permissions:
                return True
        
        return False
    
    def check_access(self, user_id, resource, action):
        permission = f"{resource}:{action}"
        return self.has_permission(user_id, permission)

# Example setup
rbac = RBACSystem()

# Define roles and permissions
rbac.create_role('admin', [
    'users:read', 'users:write', 'users:delete',
    'posts:read', 'posts:write', 'posts:delete'
])

rbac.create_role('editor', [
    'posts:read', 'posts:write',
    'users:read'
])

rbac.create_role('viewer', [
    'posts:read'
])

# Assign roles to users
rbac.assign_role(user_id=1, role_name='admin')
rbac.assign_role(user_id=2, role_name='editor')
rbac.assign_role(user_id=3, role_name='viewer')

# Check permissions
can_delete_user = rbac.check_access(user_id=1, resource='users', action='delete')  # True
can_edit_post = rbac.check_access(user_id=2, resource='posts', action='write')     # True
can_delete_post = rbac.check_access(user_id=3, resource='posts', action='delete') # False
```

### Attribute-Based Access Control (ABAC)

More flexible: access decisions based on attributes of users, resources, and environment.

```python
class ABACSystem:
    def __init__(self):
        self.policies = []
    
    def add_policy(self, policy_func, description=""):
        self.policies.append({
            'function': policy_func,
            'description': description
        })
    
    def check_access(self, user_attrs, resource_attrs, action, env_attrs=None):
        env_attrs = env_attrs or {}
        
        for policy in self.policies:
            try:
                if policy['function'](user_attrs, resource_attrs, action, env_attrs):
                    return True
            except Exception:
                continue  # Policy evaluation failed
        
        return False  # No policy granted access

# Example policies
def owner_can_edit(user_attrs, resource_attrs, action, env_attrs):
    return (action == 'edit' and 
            user_attrs.get('user_id') == resource_attrs.get('owner_id'))

def admin_can_do_anything(user_attrs, resource_attrs, action, env_attrs):
    return user_attrs.get('role') == 'admin'

def business_hours_only(user_attrs, resource_attrs, action, env_attrs):
    current_hour = env_attrs.get('hour', 12)
    return 9 <= current_hour <= 17  # 9 AM to 5 PM

def manager_can_read_team_docs(user_attrs, resource_attrs, action, env_attrs):
    return (action == 'read' and
            user_attrs.get('role') == 'manager' and
            user_attrs.get('department') == resource_attrs.get('department'))

# Setup ABAC system
abac = ABACSystem()
abac.add_policy(owner_can_edit, "Owners can edit their own resources")
abac.add_policy(admin_can_do_anything, "Admins have full access")
abac.add_policy(business_hours_only, "Actions only during business hours")
abac.add_policy(manager_can_read_team_docs, "Managers can read department docs")

# Check access
user = {'user_id': 123, 'role': 'user', 'department': 'engineering'}
document = {'owner_id': 123, 'department': 'engineering', 'type': 'document'}
environment = {'hour': 14}  # 2 PM

can_edit = abac.check_access(user, document, 'edit', environment)  # True (owner)
```

## Common Security Vulnerabilities

### 1. SQL Injection

**Problem**: Unsanitized user input in SQL queries.

```python
# VULNERABLE CODE - Never do this!
def get_user_bad(username):
    query = f"SELECT * FROM users WHERE username = '{username}'"
    return database.execute(query)

# Attack: username = "admin'; DROP TABLE users; --"
# Results in: SELECT * FROM users WHERE username = 'admin'; DROP TABLE users; --'
```

**Solution**: Use parameterized queries.

```python
# SECURE CODE
def get_user_safe(username):
    query = "SELECT * FROM users WHERE username = ?"
    return database.execute(query, (username,))

# Or with named parameters
def get_user_named(username):
    query = "SELECT * FROM users WHERE username = :username"
    return database.execute(query, {'username': username})
```

### 2. Cross-Site Scripting (XSS)

**Problem**: Untrusted data included in web pages without proper validation.

```python
# VULNERABLE CODE
def display_comment(comment_text):
    return f"<div class='comment'>{comment_text}</div>"

# Attack: comment_text = "<script>alert('XSS!');</script>"
```

**Solution**: Escape output and validate input.

```python
import html

# SECURE CODE
def display_comment_safe(comment_text):
    escaped_text = html.escape(comment_text)
    return f"<div class='comment'>{escaped_text}</div>"

# Or use a templating engine with auto-escaping
from jinja2 import Template

template = Template("<div class='comment'>{{ comment }}</div>")
safe_output = template.render(comment=comment_text)  # Auto-escaped
```

### 3. Cross-Site Request Forgery (CSRF)

**Problem**: Unauthorized commands transmitted from a trusted user.

```python
# VULNERABLE: Simple form without CSRF protection
# <form action="/transfer" method="POST">
#   <input name="to_account" value="123">
#   <input name="amount" value="1000">
# </form>
```

**Solution**: Use CSRF tokens.

```python
import secrets
import hmac
import hashlib

class CSRFProtection:
    def __init__(self, secret_key):
        self.secret_key = secret_key
    
    def generate_token(self, session_id):
        # Create token based on session and secret
        message = f"{session_id}:{int(time.time())}"
        signature = hmac.new(
            self.secret_key.encode(),
            message.encode(),
            hashlib.sha256
        ).hexdigest()
        
        return f"{message}:{signature}"
    
    def verify_token(self, token, session_id, max_age=3600):
        try:
            message, signature = token.rsplit(':', 1)
            session_part, timestamp_part = message.split(':', 1)
            
            # Verify session matches
            if session_part != session_id:
                return False
            
            # Verify token age
            timestamp = int(timestamp_part)
            if int(time.time()) - timestamp > max_age:
                return False
            
            # Verify signature
            expected_signature = hmac.new(
                self.secret_key.encode(),
                message.encode(),
                hashlib.sha256
            ).hexdigest()
            
            return hmac.compare_digest(signature, expected_signature)
        except:
            return False

# Usage in forms
csrf = CSRFProtection('your-secret-key')

# Generate token for form
session_id = get_current_session_id()
csrf_token = csrf.generate_token(session_id)

# HTML form includes hidden token
# <input type="hidden" name="csrf_token" value="{csrf_token}">

# Verify on form submission
def handle_form_submission(form_data, session_id):
    csrf_token = form_data.get('csrf_token')
    if not csrf.verify_token(csrf_token, session_id):
        raise SecurityError("Invalid CSRF token")
    
    # Process form safely
```

## HTTPS and Transport Security

### Why HTTPS Matters

HTTP traffic is sent in plain text, making it vulnerable to:
- **Eavesdropping**: Attackers can read all data
- **Man-in-the-middle attacks**: Attackers can modify data
- **Session hijacking**: Steal session cookies

### TLS/SSL Implementation

```python
# Example: Enforcing HTTPS in a Flask application
from flask import Flask, request, redirect, url_for

app = Flask(__name__)

@app.before_request
def force_https():
    if not request.is_secure and app.env != 'development':
        return redirect(request.url.replace('http://', 'https://'))

# Security headers
@app.after_request
def add_security_headers(response):
    # Force HTTPS for future requests
    response.headers['Strict-Transport-Security'] = 'max-age=31536000; includeSubDomains'
    
    # Prevent clickjacking
    response.headers['X-Frame-Options'] = 'DENY'
    
    # Prevent MIME type sniffing
    response.headers['X-Content-Type-Options'] = 'nosniff'
    
    # XSS protection
    response.headers['X-XSS-Protection'] = '1; mode=block'
    
    return response
```

### Certificate Management

```bash
# Generate self-signed certificate for development
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

# In production, use certificates from trusted CAs:
# - Let's Encrypt (free)
# - DigiCert, GlobalSign (paid)
# - Cloud provider certificates (AWS ACM, Google Cloud SSL)
```

## Rate Limiting and DDoS Protection

### Token Bucket Algorithm

```python
import time
import threading

class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity          # Maximum tokens
        self.tokens = capacity           # Current tokens
        self.refill_rate = refill_rate   # Tokens per second
        self.last_refill = time.time()
        self.lock = threading.Lock()
    
    def consume(self, tokens=1):
        with self.lock:
            self._refill()
            
            if self.tokens >= tokens:
                self.tokens -= tokens
                return True
            
            return False
    
    def _refill(self):
        now = time.time()
        tokens_to_add = (now - self.last_refill) * self.refill_rate
        self.tokens = min(self.capacity, self.tokens + tokens_to_add)
        self.last_refill = now

# Rate limiting middleware
class RateLimiter:
    def __init__(self):
        self.buckets = {}  # client_id -> TokenBucket
    
    def is_allowed(self, client_id, requests=1):
        if client_id not in self.buckets:
            # 100 requests per minute (1.67 per second)
            self.buckets[client_id] = TokenBucket(capacity=100, refill_rate=1.67)
        
        return self.buckets[client_id].consume(requests)

# Usage example
rate_limiter = RateLimiter()

def api_endpoint(request):
    client_id = get_client_id(request)  # IP address or API key
    
    if not rate_limiter.is_allowed(client_id):
        return {
            'error': 'Rate limit exceeded',
            'retry_after': 60
        }, 429  # Too Many Requests
    
    # Process request normally
    return {'data': 'success'}
```

## Conclusion

Security is not a feature you add at the end—it must be built into every layer of your system from the beginning. The key principles are:

1. **Defense in depth**: Multiple layers of security
2. **Principle of least privilege**: Give minimum necessary access
3. **Fail securely**: When things go wrong, fail to a secure state
4. **Keep it simple**: Complex security is often insecure security
5. **Regular updates**: Security is an ongoing process, not a one-time task

**Security Checklist for System Design:**
- ✅ Use HTTPS everywhere
- ✅ Hash passwords with salt (bcrypt/Argon2)
- ✅ Implement proper session management
- ✅ Validate and sanitize all inputs
- ✅ Use parameterized queries
- ✅ Implement rate limiting
- ✅ Add CSRF protection
- ✅ Set security headers
- ✅ Regular security audits
- ✅ Monitor for suspicious activity

Remember: Security is about managing risk, not eliminating it entirely. The goal is to make attacks so difficult and expensive that attackers move on to easier targets.