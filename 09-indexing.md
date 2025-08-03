# Database Indexing

Database indexing is like creating a library catalog system for your data. Just as a library catalog helps you quickly find books without searching through every shelf, database indexes help queries find data without scanning every row. Indexing is one of the most powerful techniques for improving database performance.

## What is Database Indexing?

An index is a data structure that improves the speed of data retrieval operations on a database table. Think of it as a shortcut that points directly to the data you're looking for, rather than forcing the database to examine every single row.

### Book Library Analogy

```
Without Index (Full Table Scan):
Looking for "Harry Potter" → Check every book on every shelf → Found after 2 hours

With Index (Library Catalog):
Looking for "Harry Potter" → Check catalog → "Fantasy Section, Shelf 5, Position 3" → Found in 2 minutes
```

### Database Example

```sql
-- Without index: Database scans all 1 million users
SELECT * FROM users WHERE email = 'john@example.com';
-- Execution time: 500ms (scans entire table)

-- With index on email column: Database jumps directly to the record
CREATE INDEX idx_users_email ON users(email);
SELECT * FROM users WHERE email = 'john@example.com';
-- Execution time: 2ms (uses index lookup)
```

## How Indexes Work

### B-Tree Index Structure
Most databases use B-tree (Balanced Tree) structures for indexes.

```
B-Tree Index on "age" column:

                    [30]
                   /    \
              [15, 25]   [45, 60]
             /   |   \   /   |   \
        [5,10] [20] [28] [35,40] [50] [65,70]
         |      |    |     |     |      |
    Pointers to actual table rows
```

### Index Lookup Process

```python
class BTreeIndex:
    def __init__(self):
        self.root = None
    
    def search(self, key):
        """Simulate B-tree search"""
        current_node = self.root
        comparisons = 0
        
        while current_node:
            comparisons += 1
            
            if key in current_node.keys:
                # Found the key
                row_pointer = current_node.get_pointer(key)
                print(f"Found key {key} after {comparisons} comparisons")
                return self.fetch_row(row_pointer)
            
            elif key < current_node.min_key():
                current_node = current_node.left_child
            elif key > current_node.max_key():
                current_node = current_node.right_child
            else:
                # Navigate to appropriate child
                current_node = current_node.get_child_for_key(key)
        
        print(f"Key {key} not found after {comparisons} comparisons")
        return None
    
    def fetch_row(self, row_pointer):
        """Simulate fetching actual row data"""
        return f"Row data at position {row_pointer}"

# Comparison: Index vs Full Table Scan
def full_table_scan(table, target_value):
    """Simulate scanning entire table"""
    comparisons = 0
    
    for row in table:
        comparisons += 1
        if row['email'] == target_value:
            print(f"Found via table scan after {comparisons} comparisons")
            return row
    
    print(f"Not found after scanning {comparisons} rows")
    return None

# Example with 1 million users
users_table = [{'id': i, 'email': f'user{i}@example.com'} for i in range(1000000)]

# Without index: O(n) - might need to check up to 1 million rows
# With index: O(log n) - only need ~20 comparisons for 1 million rows
```

## Types of Indexes

### 1. Primary Index (Clustered Index)
Physically orders the table data based on the index key.

```sql
-- Primary key automatically creates a clustered index
CREATE TABLE users (
    id INT PRIMARY KEY,  -- Clustered index on id
    name VARCHAR(100),
    email VARCHAR(255)
);

-- Table data is physically ordered by id:
-- Row 1: id=1, name="Alice", email="alice@example.com"
-- Row 2: id=2, name="Bob", email="bob@example.com"
-- Row 3: id=3, name="Charlie", email="charlie@example.com"
```

**Characteristics:**
- Only one clustered index per table
- Table data is physically sorted by this index
- Fastest for range queries on the clustered column
- Automatically created for primary keys

```python
class ClusteredIndex:
    """Simulation of clustered index behavior"""
    
    def __init__(self):
        self.data = []  # Data is stored in sorted order
    
    def insert(self, key, data):
        """Insert data in sorted order"""
        insert_position = self._find_insert_position(key)
        self.data.insert(insert_position, (key, data))
    
    def search(self, key):
        """Binary search since data is sorted"""
        left, right = 0, len(self.data) - 1
        
        while left <= right:
            mid = (left + right) // 2
            mid_key = self.data[mid][0]
            
            if mid_key == key:
                return self.data[mid][1]
            elif mid_key < key:
                left = mid + 1
            else:
                right = mid - 1
        
        return None
    
    def range_search(self, start_key, end_key):
        """Efficient range queries"""
        start_pos = self._find_insert_position(start_key)
        results = []
        
        for i in range(start_pos, len(self.data)):
            key, data = self.data[i]
            if key <= end_key:
                results.append((key, data))
            else:
                break
        
        return results
    
    def _find_insert_position(self, key):
        """Binary search for insert position"""
        left, right = 0, len(self.data)
        
        while left < right:
            mid = (left + right) // 2
            if self.data[mid][0] < key:
                left = mid + 1
            else:
                right = mid
        
        return left

# Example usage
clustered_idx = ClusteredIndex()

# Insert users (will be stored in sorted order by ID)
clustered_idx.insert(3, {'name': 'Charlie', 'email': 'charlie@example.com'})
clustered_idx.insert(1, {'name': 'Alice', 'email': 'alice@example.com'})
clustered_idx.insert(2, {'name': 'Bob', 'email': 'bob@example.com'})

# Efficient range query
users_1_to_2 = clustered_idx.range_search(1, 2)
print(f"Users with ID 1-2: {users_1_to_2}")
```

### 2. Secondary Index (Non-Clustered Index)
Separate structure that points to the actual table rows.

```sql
-- Secondary indexes on non-primary columns
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_name ON users(name);
CREATE INDEX idx_users_age ON users(age);

-- Multiple secondary indexes can exist on the same table
```

```python
class SecondaryIndex:
    """Simulation of secondary (non-clustered) index"""
    
    def __init__(self, table_reference):
        self.index = {}  # key -> [row_pointers]
        self.table = table_reference
    
    def add_entry(self, key, row_pointer):
        """Add index entry"""
        if key not in self.index:
            self.index[key] = []
        self.index[key].append(row_pointer)
    
    def search(self, key):
        """Search using secondary index"""
        if key in self.index:
            row_pointers = self.index[key]
            # Fetch actual rows from table
            return [self.table.get_row(pointer) for pointer in row_pointers]
        return []
    
    def range_search(self, start_key, end_key):
        """Range search on secondary index"""
        results = []
        for key in sorted(self.index.keys()):
            if start_key <= key <= end_key:
                row_pointers = self.index[key]
                results.extend([self.table.get_row(pointer) for pointer in row_pointers])
        return results

class Table:
    def __init__(self):
        self.rows = {}  # row_id -> row_data
        self.next_id = 1
    
    def insert(self, data):
        row_id = self.next_id
        self.rows[row_id] = {**data, '_row_id': row_id}
        self.next_id += 1
        return row_id
    
    def get_row(self, row_id):
        return self.rows.get(row_id)

# Example: Email index
users_table = Table()
email_index = SecondaryIndex(users_table)

# Insert users and build index
users_data = [
    {'name': 'Alice', 'email': 'alice@example.com', 'age': 25},
    {'name': 'Bob', 'email': 'bob@example.com', 'age': 30},
    {'name': 'Charlie', 'email': 'charlie@example.com', 'age': 28}
]

for user_data in users_data:
    row_id = users_table.insert(user_data)
    email_index.add_entry(user_data['email'], row_id)

# Query using email index
result = email_index.search('alice@example.com')
print(f"User with email alice@example.com: {result}")
```

### 3. Unique Index
Ensures uniqueness and provides fast lookups.

```sql
-- Unique index prevents duplicate values
CREATE UNIQUE INDEX idx_users_email_unique ON users(email);

-- This will fail if email already exists
INSERT INTO users (name, email) VALUES ('John', 'alice@example.com'); -- Error
```

### 4. Composite Index
Index on multiple columns together.

```sql
-- Composite index on multiple columns
CREATE INDEX idx_users_name_age ON users(name, age);

-- Efficient for queries that filter on both columns
SELECT * FROM users WHERE name = 'John' AND age = 25;

-- Also efficient for queries on the leading column
SELECT * FROM users WHERE name = 'John';

-- NOT efficient for queries on only the trailing column
SELECT * FROM users WHERE age = 25; -- Won't use the composite index
```

```python
class CompositeIndex:
    """Composite index on multiple columns"""
    
    def __init__(self):
        self.index = {}  # (col1_value, col2_value) -> [row_pointers]
    
    def add_entry(self, col1_value, col2_value, row_pointer):
        key = (col1_value, col2_value)
        if key not in self.index:
            self.index[key] = []
        self.index[key].append(row_pointer)
    
    def search_both_columns(self, col1_value, col2_value):
        """Search using both columns - most efficient"""
        key = (col1_value, col2_value)
        return self.index.get(key, [])
    
    def search_leading_column(self, col1_value):
        """Search using only leading column - still efficient"""
        results = []
        for (c1, c2), row_pointers in self.index.items():
            if c1 == col1_value:
                results.extend(row_pointers)
        return results
    
    def search_trailing_column(self, col2_value):
        """Search using only trailing column - inefficient"""
        # This requires scanning all index entries
        results = []
        for (c1, c2), row_pointers in self.index.items():
            if c2 == col2_value:
                results.extend(row_pointers)
        return results

# Example: Composite index on (department, salary)
dept_salary_index = CompositeIndex()

# Add entries
dept_salary_index.add_entry('Engineering', 100000, 1)
dept_salary_index.add_entry('Engineering', 120000, 2)
dept_salary_index.add_entry('Sales', 80000, 3)
dept_salary_index.add_entry('Sales', 90000, 4)

# Efficient queries
eng_100k = dept_salary_index.search_both_columns('Engineering', 100000)  # Very fast
eng_all = dept_salary_index.search_leading_column('Engineering')         # Fast
salary_100k = dept_salary_index.search_trailing_column(100000)          # Slow

print(f"Engineering employees with 100K salary: {eng_100k}")
print(f"All Engineering employees: {eng_all}")
```

### 5. Partial Index
Index on a subset of rows that meet certain conditions.

```sql
-- Only index active users
CREATE INDEX idx_active_users_email ON users(email) WHERE status = 'active';

-- Only index recent orders
CREATE INDEX idx_recent_orders ON orders(customer_id) 
WHERE created_at > '2024-01-01';
```

```python
class PartialIndex:
    """Index that only includes rows meeting certain conditions"""
    
    def __init__(self, condition_func):
        self.index = {}
        self.condition = condition_func
    
    def add_entry(self, key, row_data, row_pointer):
        """Only add to index if condition is met"""
        if self.condition(row_data):
            if key not in self.index:
                self.index[key] = []
            self.index[key].append(row_pointer)
    
    def search(self, key):
        return self.index.get(key, [])

# Example: Index only active users
def is_active_user(user_data):
    return user_data.get('status') == 'active'

active_users_index = PartialIndex(is_active_user)

# Only active users are indexed
active_users_index.add_entry('alice@example.com', {'status': 'active'}, 1)
active_users_index.add_entry('bob@example.com', {'status': 'inactive'}, 2)  # Not indexed

# Search only finds active users
result = active_users_index.search('alice@example.com')  # Found
result = active_users_index.search('bob@example.com')    # Not found
```

## Advanced Indexing Concepts

### 1. Covering Index
Index contains all columns needed for a query.

```sql
-- Covering index includes all columns in SELECT
CREATE INDEX idx_users_covering ON users(name) INCLUDE (email, age);

-- This query can be satisfied entirely from the index
SELECT name, email, age FROM users WHERE name = 'John';
-- No need to access the main table!
```

```python
class CoveringIndex:
    """Index that includes additional columns"""
    
    def __init__(self):
        self.index = {}  # key -> {indexed_cols: value, included_cols: {col: value}}
    
    def add_entry(self, indexed_key, indexed_data, included_data, row_pointer):
        self.index[indexed_key] = {
            'indexed_data': indexed_data,
            'included_data': included_data,
            'row_pointer': row_pointer
        }
    
    def search_covering(self, key):
        """Return data directly from index without table access"""
        if key in self.index:
            entry = self.index[key]
            # Return both indexed and included data
            return {**entry['indexed_data'], **entry['included_data']}
        return None

# Example: Index on name, include email and age
covering_index = CoveringIndex()

covering_index.add_entry(
    'John',
    {'name': 'John'},
    {'email': 'john@example.com', 'age': 30},
    1
)

# Query can be satisfied entirely from index
user_data = covering_index.search_covering('John')
print(f"User data from index: {user_data}")  # No table access needed!
```

### 2. Functional Index
Index on computed expressions or function results.

```sql
-- Index on computed value
CREATE INDEX idx_users_email_domain ON users(SUBSTRING(email FROM '@(.*)$'));

-- Index on function result
CREATE INDEX idx_users_name_lower ON users(LOWER(name));

-- Now these queries can use the index
SELECT * FROM users WHERE LOWER(name) = 'john';
SELECT * FROM users WHERE SUBSTRING(email FROM '@(.*)$') = 'example.com';
```

```python
class FunctionalIndex:
    """Index on computed values"""
    
    def __init__(self, compute_func):
        self.index = {}
        self.compute_function = compute_func
    
    def add_entry(self, row_data, row_pointer):
        """Compute index key using function"""
        computed_key = self.compute_function(row_data)
        if computed_key not in self.index:
            self.index[computed_key] = []
        self.index[computed_key].append(row_pointer)
    
    def search(self, computed_value):
        return self.index.get(computed_value, [])

# Example: Index on email domain
def extract_domain(user_data):
    email = user_data.get('email', '')
    if '@' in email:
        return email.split('@')[1]
    return None

domain_index = FunctionalIndex(extract_domain)

# Add users
domain_index.add_entry({'email': 'alice@example.com'}, 1)
domain_index.add_entry({'email': 'bob@example.com'}, 2)
domain_index.add_entry({'email': 'charlie@gmail.com'}, 3)

# Find users by domain
example_users = domain_index.search('example.com')
gmail_users = domain_index.search('gmail.com')

print(f"Users with example.com domain: {example_users}")
print(f"Users with gmail.com domain: {gmail_users}")
```

## Index Performance Analysis

### Query Execution Plans

```python
class QueryExecutionPlan:
    def __init__(self):
        self.operations = []
        self.cost = 0
        self.rows_examined = 0
    
    def add_operation(self, op_type, cost, rows):
        self.operations.append({
            'type': op_type,
            'cost': cost,
            'rows_examined': rows
        })
        self.cost += cost
        self.rows_examined += rows
    
    def explain(self):
        print("Query Execution Plan:")
        for i, op in enumerate(self.operations):
            print(f"  {i+1}. {op['type']} (Cost: {op['cost']}, Rows: {op['rows_examined']})")
        print(f"Total Cost: {self.cost}, Total Rows Examined: {self.rows_examined}")

def analyze_query_with_index(table_size, has_index=True):
    plan = QueryExecutionPlan()
    
    if has_index:
        # Index seek: O(log n) cost
        import math
        index_cost = math.log2(table_size)
        plan.add_operation("Index Seek", index_cost, 1)
        plan.add_operation("Key Lookup", 1, 1)
    else:
        # Table scan: O(n) cost
        plan.add_operation("Table Scan", table_size, table_size)
    
    return plan

# Compare query plans
table_size = 1000000  # 1 million rows

print("Without Index:")
no_index_plan = analyze_query_with_index(table_size, has_index=False)
no_index_plan.explain()

print("\nWith Index:")
with_index_plan = analyze_query_with_index(table_size, has_index=True)
with_index_plan.explain()

print(f"\nPerformance improvement: {no_index_plan.cost / with_index_plan.cost:.1f}x faster")
```

### Index Selectivity

```python
class IndexSelectivityAnalyzer:
    def __init__(self):
        self.column_stats = {}
    
    def analyze_column(self, column_name, values):
        """Analyze selectivity of a column"""
        total_rows = len(values)
        unique_values = len(set(values))
        
        selectivity = unique_values / total_rows if total_rows > 0 else 0
        
        # Calculate cardinality distribution
        value_counts = {}
        for value in values:
            value_counts[value] = value_counts.get(value, 0) + 1
        
        self.column_stats[column_name] = {
            'total_rows': total_rows,
            'unique_values': unique_values,
            'selectivity': selectivity,
            'cardinality': value_counts
        }
        
        return selectivity
    
    def recommend_index(self, column_name):
        """Recommend whether to create index based on selectivity"""
        stats = self.column_stats.get(column_name)
        if not stats:
            return "No data available"
        
        selectivity = stats['selectivity']
        
        if selectivity > 0.8:
            return "HIGH - Excellent candidate for indexing"
        elif selectivity > 0.5:
            return "MEDIUM - Good candidate for indexing"
        elif selectivity > 0.1:
            return "LOW - Consider composite index or partial index"
        else:
            return "VERY LOW - Index may not be beneficial"
    
    def print_analysis(self, column_name):
        stats = self.column_stats.get(column_name)
        if not stats:
            print(f"No analysis available for column: {column_name}")
            return
        
        print(f"\nColumn Analysis: {column_name}")
        print(f"Total rows: {stats['total_rows']:,}")
        print(f"Unique values: {stats['unique_values']:,}")
        print(f"Selectivity: {stats['selectivity']:.4f}")
        print(f"Index recommendation: {self.recommend_index(column_name)}")

# Example analysis
analyzer = IndexSelectivityAnalyzer()

# Analyze different types of columns
user_ids = list(range(1, 100001))  # 100K unique values
analyzer.analyze_column('user_id', user_ids)

email_domains = ['gmail.com'] * 60000 + ['yahoo.com'] * 30000 + ['outlook.com'] * 10000
analyzer.analyze_column('email_domain', email_domains)

countries = ['US'] * 70000 + ['UK'] * 20000 + ['CA'] * 5000 + ['AU'] * 5000
analyzer.analyze_column('country', countries)

statuses = ['active'] * 80000 + ['inactive'] * 20000
analyzer.analyze_column('status', statuses)

# Print recommendations
for column in ['user_id', 'email_domain', 'country', 'status']:
    analyzer.print_analysis(column)
```

## Index Maintenance and Optimization

### 1. Index Fragmentation

```python
class IndexFragmentationMonitor:
    def __init__(self):
        self.fragmentation_stats = {}
    
    def calculate_fragmentation(self, index_name, pages_data):
        """Calculate index fragmentation percentage"""
        total_pages = len(pages_data)
        if total_pages <= 1:
            return 0
        
        # Count out-of-order pages
        out_of_order = 0
        for i in range(1, total_pages):
            if pages_data[i] < pages_data[i-1]:
                out_of_order += 1
        
        fragmentation = (out_of_order / (total_pages - 1)) * 100
        
        self.fragmentation_stats[index_name] = {
            'fragmentation_percent': fragmentation,
            'total_pages': total_pages,
            'out_of_order_pages': out_of_order
        }
        
        return fragmentation
    
    def recommend_action(self, index_name):
        """Recommend maintenance action based on fragmentation"""
        stats = self.fragmentation_stats.get(index_name)
        if not stats:
            return "No fragmentation data available"
        
        fragmentation = stats['fragmentation_percent']
        
        if fragmentation < 5:
            return "No action needed"
        elif fragmentation < 30:
            return "Consider index reorganization"
        else:
            return "Index rebuild recommended"
    
    def simulate_index_operations(self, index_name):
        """Simulate common index maintenance operations"""
        
        def reorganize_index():
            print(f"Reorganizing index {index_name}...")
            # Simulates online operation, doesn't block reads
            print("  - Defragmenting leaf pages")
            print("  - Compacting index pages")
            print("  - Operation completed online")
        
        def rebuild_index():
            print(f"Rebuilding index {index_name}...")
            # Simulates offline operation, may block access
            print("  - Dropping old index structure")
            print("  - Creating new optimized structure")
            print("  - Rebuilding complete")
        
        stats = self.fragmentation_stats.get(index_name)
        if stats and stats['fragmentation_percent'] >= 30:
            rebuild_index()
        elif stats and stats['fragmentation_percent'] >= 5:
            reorganize_index()
        else:
            print(f"Index {index_name} is healthy, no maintenance needed")

# Example usage
fragmentation_monitor = IndexFragmentationMonitor()

# Simulate fragmented index pages (should be sequential, but are not)
fragmented_pages = [1, 3, 2, 5, 4, 7, 6, 9, 8, 10]  # Out of order
healthy_pages = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]     # In order

frag_percent = fragmentation_monitor.calculate_fragmentation('idx_users_email', fragmented_pages)
print(f"Fragmentation: {frag_percent:.2f}%")
print(f"Recommendation: {fragmentation_monitor.recommend_action('idx_users_email')}")

fragmentation_monitor.simulate_index_operations('idx_users_email')
```

### 2. Index Usage Statistics

```python
class IndexUsageTracker:
    def __init__(self):
        self.usage_stats = {}
    
    def record_index_usage(self, index_name, query_type, execution_time):
        """Record when an index is used"""
        if index_name not in self.usage_stats:
            self.usage_stats[index_name] = {
                'total_uses': 0,
                'query_types': {},
                'total_time_saved': 0,
                'last_used': None
            }
        
        stats = self.usage_stats[index_name]
        stats['total_uses'] += 1
        stats['query_types'][query_type] = stats['query_types'].get(query_type, 0) + 1
        stats['total_time_saved'] += execution_time
        stats['last_used'] = time.time()
    
    def find_unused_indexes(self, days_threshold=30):
        """Find indexes that haven't been used recently"""
        current_time = time.time()
        threshold_seconds = days_threshold * 24 * 3600
        
        unused_indexes = []
        
        for index_name, stats in self.usage_stats.items():
            if (stats['last_used'] is None or 
                current_time - stats['last_used'] > threshold_seconds):
                unused_indexes.append(index_name)
        
        return unused_indexes
    
    def get_index_efficiency(self, index_name):
        """Calculate index efficiency metrics"""
        if index_name not in self.usage_stats:
            return None
        
        stats = self.usage_stats[index_name]
        
        if stats['total_uses'] == 0:
            return {'efficiency': 0, 'avg_time_saved': 0}
        
        avg_time_saved = stats['total_time_saved'] / stats['total_uses']
        
        return {
            'total_uses': stats['total_uses'],
            'avg_time_saved': avg_time_saved,
            'query_types': stats['query_types'],
            'efficiency_score': min(100, stats['total_uses'] * avg_time_saved / 10)
        }
    
    def generate_maintenance_report(self):
        """Generate index maintenance recommendations"""
        print("Index Maintenance Report")
        print("=" * 50)
        
        # Find unused indexes
        unused = self.find_unused_indexes(30)
        if unused:
            print(f"\nUnused Indexes (drop candidates):")
            for index in unused:
                print(f"  - {index}")
        
        # Analyze efficiency
        print(f"\nIndex Efficiency Analysis:")
        for index_name in self.usage_stats:
            efficiency = self.get_index_efficiency(index_name)
            if efficiency:
                print(f"  {index_name}:")
                print(f"    Uses: {efficiency['total_uses']}")
                print(f"    Avg time saved: {efficiency['avg_time_saved']:.3f}ms")
                print(f"    Efficiency score: {efficiency['efficiency_score']:.1f}/100")

# Example usage
usage_tracker = IndexUsageTracker()

# Simulate index usage over time
import time

# Frequently used index
for i in range(100):
    usage_tracker.record_index_usage('idx_users_email', 'SELECT', 2.5)

# Occasionally used index
for i in range(10):
    usage_tracker.record_index_usage('idx_users_name', 'SELECT', 3.2)

# Rarely used index
usage_tracker.record_index_usage('idx_users_phone', 'SELECT', 1.8)

# Generate maintenance report
usage_tracker.generate_maintenance_report()
```

## Common Indexing Strategies

### 1. Query-Driven Index Design

```python
class QueryAnalyzer:
    def __init__(self):
        self.query_patterns = {}
    
    def analyze_query(self, sql_query, frequency=1):
        """Analyze query patterns to suggest indexes"""
        # Simplified SQL parsing (in reality, you'd use a proper SQL parser)
        query_lower = sql_query.lower()
        
        # Extract WHERE clause patterns
        where_patterns = self._extract_where_patterns(query_lower)
        
        # Extract ORDER BY patterns
        order_patterns = self._extract_order_patterns(query_lower)
        
        # Extract JOIN patterns
        join_patterns = self._extract_join_patterns(query_lower)
        
        query_signature = f"{where_patterns}|{order_patterns}|{join_patterns}"
        
        if query_signature not in self.query_patterns:
            self.query_patterns[query_signature] = {
                'count': 0,
                'example_query': sql_query,
                'where_columns': where_patterns,
                'order_columns': order_patterns,
                'join_columns': join_patterns
            }
        
        self.query_patterns[query_signature]['count'] += frequency
    
    def _extract_where_patterns(self, query):
        """Extract columns used in WHERE clauses"""
        # Simplified pattern matching
        import re
        
        where_match = re.search(r'where\s+(.+?)(?:\s+order\s+by|\s+group\s+by|\s*$)', query)
        if not where_match:
            return []
        
        where_clause = where_match.group(1)
        
        # Find column references (simplified)
        columns = re.findall(r'\b(\w+)\s*[=<>!]', where_clause)
        return columns
    
    def _extract_order_patterns(self, query):
        """Extract columns used in ORDER BY"""
        import re
        
        order_match = re.search(r'order\s+by\s+(.+?)(?:\s+limit|\s*$)', query)
        if not order_match:
            return []
        
        order_clause = order_match.group(1)
        columns = re.findall(r'\b(\w+)', order_clause)
        return columns
    
    def _extract_join_patterns(self, query):
        """Extract columns used in JOINs"""
        import re
        
        join_matches = re.findall(r'join\s+\w+\s+on\s+(\w+)\s*=\s*(\w+)', query)
        return [f"{col1}={col2}" for col1, col2 in join_matches]
    
    def suggest_indexes(self):
        """Suggest indexes based on query patterns"""
        suggestions = []
        
        for pattern, data in self.query_patterns.items():
            frequency = data['count']
            where_cols = data['where_columns']
            order_cols = data['order_columns']
            
            if frequency < 10:  # Skip infrequent queries
                continue
            
            # Suggest composite index for WHERE + ORDER BY
            if where_cols and order_cols:
                index_cols = where_cols + [col for col in order_cols if col not in where_cols]
                suggestions.append({
                    'type': 'composite',
                    'columns': index_cols,
                    'reason': f'Frequent query pattern (used {frequency} times)',
                    'example': data['example_query']
                })
            
            # Suggest single-column indexes for frequent WHERE conditions
            elif where_cols:
                for col in where_cols:
                    suggestions.append({
                        'type': 'single',
                        'columns': [col],
                        'reason': f'Frequent WHERE condition (used {frequency} times)',
                        'example': data['example_query']
                    })
        
        return suggestions
    
    def print_index_suggestions(self):
        """Print index recommendations"""
        suggestions = self.suggest_indexes()
        
        print("Index Recommendations")
        print("=" * 50)
        
        for i, suggestion in enumerate(suggestions, 1):
            print(f"\n{i}. {suggestion['type'].title()} Index")
            print(f"   Columns: {', '.join(suggestion['columns'])}")
            print(f"   Reason: {suggestion['reason']}")
            print(f"   Example query: {suggestion['example']}")
            
            # Generate CREATE INDEX statement
            index_name = f"idx_{'_'.join(suggestion['columns'])}"
            columns_str = ', '.join(suggestion['columns'])
            print(f"   SQL: CREATE INDEX {index_name} ON table_name({columns_str});")

# Example usage
analyzer = QueryAnalyzer()

# Analyze common query patterns
analyzer.analyze_query("SELECT * FROM users WHERE email = 'john@example.com'", frequency=150)
analyzer.analyze_query("SELECT * FROM users WHERE name = 'John' AND age > 25", frequency=80)
analyzer.analyze_query("SELECT * FROM users WHERE status = 'active' ORDER BY created_at", frequency=200)
analyzer.analyze_query("SELECT u.*, o.* FROM users u JOIN orders o ON u.id = o.user_id WHERE u.country = 'US'", frequency=120)

# Get index recommendations
analyzer.print_index_suggestions()
```

### 2. Index Design for Different Query Types

```python
class IndexStrategies:
    @staticmethod
    def equality_queries():
        """Best practices for equality queries (WHERE col = value)"""
        return {
            'strategy': 'Single-column B-tree index',
            'example': 'CREATE INDEX idx_users_email ON users(email);',
            'sql': 'SELECT * FROM users WHERE email = ?',
            'notes': 'Perfect for primary key lookups and unique constraints'
        }
    
    @staticmethod
    def range_queries():
        """Best practices for range queries (WHERE col BETWEEN x AND y)"""
        return {
            'strategy': 'Single-column B-tree index',
            'example': 'CREATE INDEX idx_orders_date ON orders(order_date);',
            'sql': 'SELECT * FROM orders WHERE order_date BETWEEN ? AND ?',
            'notes': 'B-tree naturally supports range scans'
        }
    
    @staticmethod
    def sorting_queries():
        """Best practices for ORDER BY queries"""
        return {
            'strategy': 'Index on ORDER BY columns',
            'example': 'CREATE INDEX idx_users_name_age ON users(name, age);',
            'sql': 'SELECT * FROM users ORDER BY name, age',
            'notes': 'Index eliminates the need for sorting step'
        }
    
    @staticmethod
    def filtering_and_sorting():
        """Best practices for WHERE + ORDER BY"""
        return {
            'strategy': 'Composite index: WHERE columns first, then ORDER BY',
            'example': 'CREATE INDEX idx_users_status_created ON users(status, created_at);',
            'sql': 'SELECT * FROM users WHERE status = ? ORDER BY created_at',
            'notes': 'Filter first to reduce dataset, then sort'
        }
    
    @staticmethod
    def join_queries():
        """Best practices for JOIN operations"""
        return {
            'strategy': 'Index on join columns in both tables',
            'example': [
                'CREATE INDEX idx_orders_user_id ON orders(user_id);',
                'CREATE INDEX idx_users_id ON users(id);'  # Usually PK
            ],
            'sql': 'SELECT * FROM users u JOIN orders o ON u.id = o.user_id',
            'notes': 'Index the foreign key side for efficient joins'
        }
    
    @staticmethod
    def text_search():
        """Best practices for text search"""
        return {
            'strategy': 'Full-text index or functional index',
            'example': [
                'CREATE INDEX idx_articles_title_gin ON articles USING gin(to_tsvector(\'english\', title));',  # PostgreSQL
                'CREATE INDEX idx_users_name_lower ON users(LOWER(name));'  # Case-insensitive
            ],
            'sql': [
                'SELECT * FROM articles WHERE to_tsvector(\'english\', title) @@ to_tsquery(\'search\');',
                'SELECT * FROM users WHERE LOWER(name) LIKE LOWER(?)'
            ],
            'notes': 'Use specialized indexes for text search'
        }
    
    @staticmethod
    def aggregation_queries():
        """Best practices for GROUP BY and aggregate functions"""
        return {
            'strategy': 'Covering index with GROUP BY columns',
            'example': 'CREATE INDEX idx_orders_status_total ON orders(status) INCLUDE (total);',
            'sql': 'SELECT status, COUNT(*), SUM(total) FROM orders GROUP BY status',
            'notes': 'Covering index can satisfy entire query from index'
        }

# Print strategies
strategies = IndexStrategies()

print("Index Design Strategies")
print("=" * 50)

strategy_methods = [
    ('Equality Queries', strategies.equality_queries),
    ('Range Queries', strategies.range_queries),
    ('Sorting Queries', strategies.sorting_queries),
    ('Filtering + Sorting', strategies.filtering_and_sorting),
    ('Join Queries', strategies.join_queries),
    ('Text Search', strategies.text_search),
    ('Aggregation Queries', strategies.aggregation_queries)
]

for name, method in strategy_methods:
    print(f"\n{name}:")
    strategy = method()
    print(f"  Strategy: {strategy['strategy']}")
    
    examples = strategy['example']
    if isinstance(examples, list):
        for i, example in enumerate(examples):
            print(f"  Example {i+1}: {example}")
    else:
        print(f"  Example: {examples}")
    
    sqls = strategy['sql']
    if isinstance(sqls, list):
        for i, sql in enumerate(sqls):
            print(f"  SQL {i+1}: {sql}")
    else:
        print(f"  SQL: {sqls}")
    
    print(f"  Notes: {strategy['notes']}")
```

## Index Monitoring and Troubleshooting

### Real-world Index Performance Issues

```python
class IndexPerformanceProfiler:
    def __init__(self):
        self.slow_queries = []
        self.index_metrics = {}
    
    def profile_query(self, query, execution_time, rows_examined, rows_returned):
        """Profile a query's performance"""
        
        # Detect potential issues
        issues = []
        
        # High execution time
        if execution_time > 1000:  # > 1 second
            issues.append("HIGH_EXECUTION_TIME")
        
        # Low selectivity (examining many rows, returning few)
        if rows_examined > 1000 and rows_returned / rows_examined < 0.01:
            issues.append("LOW_SELECTIVITY")
        
        # Full table scan indicators
        if rows_examined > 10000:
            issues.append("POSSIBLE_FULL_SCAN")
        
        # Inefficient query pattern
        selectivity_ratio = rows_returned / rows_examined if rows_examined > 0 else 1
        if selectivity_ratio < 0.1 and execution_time > 100:
            issues.append("INEFFICIENT_QUERY")
        
        query_profile = {
            'query': query,
            'execution_time': execution_time,
            'rows_examined': rows_examined,
            'rows_returned': rows_returned,
            'selectivity': selectivity_ratio,
            'issues': issues
        }
        
        if issues:  # Only store problematic queries
            self.slow_queries.append(query_profile)
        
        return query_profile
    
    def analyze_index_usage(self, table_name, index_name, seeks, scans, lookups):
        """Analyze how an index is being used"""
        
        total_operations = seeks + scans + lookups
        
        if total_operations == 0:
            usage_pattern = "UNUSED"
        elif scans / total_operations > 0.8:
            usage_pattern = "MOSTLY_SCANS"  # Bad - means no selective queries
        elif seeks / total_operations > 0.8:
            usage_pattern = "MOSTLY_SEEKS"  # Good - selective access
        else:
            usage_pattern = "MIXED_USAGE"
        
        self.index_metrics[f"{table_name}.{index_name}"] = {
            'seeks': seeks,
            'scans': scans,
            'lookups': lookups,
            'usage_pattern': usage_pattern,
            'efficiency_score': seeks / total_operations if total_operations > 0 else 0
        }
    
    def suggest_optimizations(self):
        """Suggest optimizations based on profiling data"""
        
        suggestions = []
        
        # Analyze slow queries
        for query_profile in self.slow_queries:
            query = query_profile['query']
            issues = query_profile['issues']
            
            if "LOW_SELECTIVITY" in issues:
                suggestions.append({
                    'type': 'INDEX_MISSING',
                    'query': query,
                    'suggestion': 'Add index on WHERE clause columns',
                    'impact': 'HIGH'
                })
            
            if "POSSIBLE_FULL_SCAN" in issues:
                suggestions.append({
                    'type': 'FULL_TABLE_SCAN',
                    'query': query,
                    'suggestion': 'Query is scanning entire table - add appropriate index',
                    'impact': 'CRITICAL'
                })
            
            if "HIGH_EXECUTION_TIME" in issues:
                suggestions.append({
                    'type': 'PERFORMANCE',
                    'query': query,
                    'suggestion': 'Consider query optimization or better indexing',
                    'impact': 'MEDIUM'
                })
        
        # Analyze index usage patterns
        for index_key, metrics in self.index_metrics.items():
            if metrics['usage_pattern'] == 'UNUSED':
                suggestions.append({
                    'type': 'UNUSED_INDEX',
                    'index': index_key,
                    'suggestion': 'Consider dropping this unused index',
                    'impact': 'LOW'
                })
            
            elif metrics['usage_pattern'] == 'MOSTLY_SCANS':
                suggestions.append({
                    'type': 'INEFFICIENT_INDEX',
                    'index': index_key,
                    'suggestion': 'Index is not selective - consider composite index',
                    'impact': 'MEDIUM'
                })
        
        return suggestions
    
    def generate_performance_report(self):
        """Generate comprehensive performance report"""
        
        print("Database Index Performance Report")
        print("=" * 50)
        
        # Slow query analysis
        print(f"\nSlow Queries Analysis ({len(self.slow_queries)} queries):")
        for i, profile in enumerate(self.slow_queries[:5], 1):  # Top 5
            print(f"\n{i}. Query: {profile['query'][:80]}...")
            print(f"   Execution time: {profile['execution_time']:.2f}ms")
            print(f"   Rows examined: {profile['rows_examined']:,}")
            print(f"   Rows returned: {profile['rows_returned']:,}")
            print(f"   Selectivity: {profile['selectivity']:.4f}")
            print(f"   Issues: {', '.join(profile['issues'])}")
        
        # Index usage analysis
        print(f"\nIndex Usage Analysis:")
        for index_key, metrics in self.index_metrics.items():
            print(f"\n{index_key}:")
            print(f"  Seeks: {metrics['seeks']:,}")
            print(f"  Scans: {metrics['scans']:,}")
            print(f"  Lookups: {metrics['lookups']:,}")
            print(f"  Pattern: {metrics['usage_pattern']}")
            print(f"  Efficiency: {metrics['efficiency_score']:.2f}")
        
        # Optimization suggestions
        suggestions = self.suggest_optimizations()
        print(f"\nOptimization Suggestions ({len(suggestions)} items):")
        
        for i, suggestion in enumerate(suggestions, 1):
            print(f"\n{i}. {suggestion['type']} ({suggestion['impact']} impact)")
            print(f"   {suggestion['suggestion']}")
            if 'query' in suggestion:
                print(f"   Query: {suggestion['query'][:60]}...")
            elif 'index' in suggestion:
                print(f"   Index: {suggestion['index']}")

# Example usage
profiler = IndexPerformanceProfiler()

# Profile some queries (simulated data)
profiler.profile_query(
    "SELECT * FROM users WHERE name LIKE '%john%'",
    execution_time=1500,  # 1.5 seconds
    rows_examined=100000,
    rows_returned=25
)

profiler.profile_query(
    "SELECT * FROM orders WHERE status = 'pending'",
    execution_time=50,
    rows_examined=1000,
    rows_returned=800
)

profiler.profile_query(
    "SELECT COUNT(*) FROM products",
    execution_time=2000,  # 2 seconds
    rows_examined=500000,
    rows_returned=1
)

# Analyze index usage patterns
profiler.analyze_index_usage('users', 'idx_users_email', seeks=10000, scans=100, lookups=5000)
profiler.analyze_index_usage('users', 'idx_users_phone', seeks=0, scans=0, lookups=0)
profiler.analyze_index_usage('orders', 'idx_orders_date', seeks=500, scans=5000, lookups=200)

# Generate comprehensive report
profiler.generate_performance_report()
```

## Conclusion

Database indexing is a critical performance optimization technique that can dramatically improve query speed. Key takeaways:

1. **Understand your queries**: Design indexes based on actual query patterns
2. **Choose the right index type**: B-tree for most cases, specialized indexes for specific needs
3. **Consider composite indexes**: Multiple columns often work better than multiple single-column indexes
4. **Monitor and maintain**: Indexes require ongoing maintenance to stay effective
5. **Balance read vs write performance**: More indexes improve reads but slow down writes
6. **Use covering indexes**: Include all needed columns to avoid table lookups

**Index Design Principles:**
- Index columns used in WHERE clauses
- Index columns used in ORDER BY clauses
- Index foreign key columns for joins
- Consider composite indexes for multi-column queries
- Use partial indexes for subset filtering
- Include frequently accessed columns in covering indexes

**Monitoring and Maintenance:**
- Track index usage statistics
- Monitor query execution plans
- Identify and drop unused indexes
- Rebuild fragmented indexes
- Analyze selectivity for new indexes

**Common Pitfalls to Avoid:**
- Over-indexing (too many indexes slow down writes)
- Wrong column order in composite indexes
- Indexing low-selectivity columns
- Ignoring index maintenance
- Not considering query patterns when designing indexes

Remember: Indexing is both an art and a science. Start with the most frequent and important queries, measure performance impact, and iterate based on real-world usage patterns.