# C# Advanced Concepts - Complete Theory & Practice Guide

---

## 1. GENERICS - Type-Safe Collections and Methods

### Theory
Generics allow you to write code that works with any data type while maintaining type safety. Instead of writing separate methods for int, string, etc., you write one generic method with a type parameter (usually `T`).

**Key Points:**
- Use angle brackets `<T>` to define type parameters
- `T` is placeholder for actual type (can be any name)
- Type is specified when creating instance or calling method
- Compile-time type checking (no casting needed)
- Better performance than `object` type
- Can have constraints on types (`where T : class`)

### Why We Need Generics
- **Type Safety**: Catch errors at compile time, not runtime
- **Code Reuse**: One implementation for all types
- **Performance**: No boxing/unboxing for value types
- **No Casting**: Compiler knows exact type
- **Maintainability**: Less duplicate code

### When to Use
- Creating collections that work with any type
- Utility methods that work on different types
- Building frameworks and libraries
- When type shouldn't matter to algorithm

### Real-World Examples
- `List<T>` - list of any type
- `Dictionary<TKey, TValue>` - key-value pairs
- Repository pattern `Repository<T>`
- Data structures (Stack, Queue, Tree)

### Code Example
```csharp
// Generic Class
class Box<T>
{
    private T item;
    
    public void Pack(T item)
    {
        this.item = item;
        Console.WriteLine($"Packed: {item}");
    }
    
    public T Unpack()
    {
        Console.WriteLine($"Unpacked: {item}");
        return item;
    }
}

// Generic Method
class Utility
{
    public static void Swap<T>(ref T a, ref T b)
    {
        T temp = a;
        a = b;
        b = temp;
    }
    
    public static T FindMax<T>(T a, T b) where T : IComparable<T>
    {
        return a.CompareTo(b) > 0 ? a : b;
    }
}

// Generic with Multiple Type Parameters
class Pair<TFirst, TSecond>
{
    public TFirst First { get; set; }
    public TSecond Second { get; set; }
    
    public Pair(TFirst first, TSecond second)
    {
        First = first;
        Second = second;
    }
    
    public override string ToString()
    {
        return $"({First}, {Second})";
    }
}

// Generic Interface
interface IRepository<T>
{
    void Add(T item);
    T GetById(int id);
    List<T> GetAll();
    void Update(T item);
    void Delete(int id);
}

// Implementing Generic Interface
class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public double Price { get; set; }
}

class ProductRepository : IRepository<Product>
{
    private List<Product> products = new List<Product>();
    
    public void Add(Product item)
    {
        products.Add(item);
        Console.WriteLine($"Added: {item.Name}");
    }
    
    public Product GetById(int id)
    {
        return products.Find(p => p.Id == id);
    }
    
    public List<Product> GetAll()
    {
        return products;
    }
    
    public void Update(Product item)
    {
        var existing = GetById(item.Id);
        if (existing != null)
        {
            existing.Name = item.Name;
            existing.Price = item.Price;
        }
    }
    
    public void Delete(int id)
    {
        var product = GetById(id);
        if (product != null)
        {
            products.Remove(product);
        }
    }
}

// Generic Constraints
class DataStore<T> where T : class, new()
{
    public T CreateNew()
    {
        return new T();  // Only works with 'new()' constraint
    }
}

// Usage Examples
static void Main()
{
    // Generic class usage
    Box<int> intBox = new Box<int>();
    intBox.Pack(123);
    int number = intBox.Unpack();
    
    Box<string> stringBox = new Box<string>();
    stringBox.Pack("Hello");
    string text = stringBox.Unpack();
    
    // Generic method usage
    int a = 5, b = 10;
    Utility.Swap(ref a, ref b);
    Console.WriteLine($"a={a}, b={b}");  // a=10, b=5
    
    int max = Utility.FindMax(15, 8);
    Console.WriteLine($"Max: {max}");
    
    // Multiple type parameters
    Pair<string, int> nameAge = new Pair<string, int>("John", 25);
    Console.WriteLine(nameAge);
    
    Pair<int, double> idPrice = new Pair<int, double>(101, 99.99);
    Console.WriteLine(idPrice);
    
    // Generic repository
    ProductRepository repo = new ProductRepository();
    repo.Add(new Product { Id = 1, Name = "Laptop", Price = 999.99 });
    repo.Add(new Product { Id = 2, Name = "Mouse", Price = 29.99 });
    
    var products = repo.GetAll();
    foreach (var product in products)
    {
        Console.WriteLine($"{product.Id}: {product.Name} - ${product.Price}");
    }
}
```

### Generic Constraints

```csharp
// where T : struct        - T must be value type
// where T : class         - T must be reference type
// where T : new()         - T must have parameterless constructor
// where T : BaseClass     - T must inherit from BaseClass
// where T : IInterface    - T must implement IInterface
// where T : U             - T must be or derive from U

class Example<T> where T : class, IComparable<T>, new()
{
    // T must be a class
    // T must implement IComparable<T>
    // T must have parameterless constructor
}
```

---

## 2. COLLECTIONS (Advanced) - Stack, Queue, HashSet, SortedList

### Theory
Advanced collections provide specialized data structures for specific scenarios. Each has unique characteristics and performance benefits.

**Key Collections:**
- **Stack<T>** - LIFO (Last In, First Out)
- **Queue<T>** - FIFO (First In, First Out)
- **HashSet<T>** - Unique elements, fast lookup
- **SortedList<TKey, TValue>** - Sorted key-value pairs
- **SortedSet<T>** - Sorted unique elements
- **LinkedList<T>** - Doubly linked list

### STACK<T> - Last In, First Out

**Key Points:**
- LIFO structure (like stack of plates)
- `Push()` - add to top
- `Pop()` - remove from top
- `Peek()` - view top without removing
- O(1) for push, pop, peek

**When to Use:**
- Undo/Redo functionality
- Browser back button
- Expression evaluation
- Function call stack
- Backtracking algorithms

```csharp
Stack<string> browserHistory = new Stack<string>();

// Visiting websites
browserHistory.Push("google.com");
browserHistory.Push("github.com");
browserHistory.Push("stackoverflow.com");

Console.WriteLine($"Current page: {browserHistory.Peek()}");

// Going back
string previousPage = browserHistory.Pop();
Console.WriteLine($"Went back from: {previousPage}");
Console.WriteLine($"Now at: {browserHistory.Peek()}");

// Check if stack has items
if (browserHistory.Count > 0)
{
    Console.WriteLine($"Can go back to: {browserHistory.Peek()}");
}

// Real-world: Undo functionality
Stack<string> undoStack = new Stack<string>();
undoStack.Push("Typed 'Hello'");
undoStack.Push("Typed 'World'");
undoStack.Push("Deleted 'World'");

Console.WriteLine("\nUndo history:");
while (undoStack.Count > 0)
{
    Console.WriteLine($"Undo: {undoStack.Pop()}");
}
```

### QUEUE<T> - First In, First Out

**Key Points:**
- FIFO structure (like waiting line)
- `Enqueue()` - add to back
- `Dequeue()` - remove from front
- `Peek()` - view front without removing
- O(1) for enqueue, dequeue, peek

**When to Use:**
- Task scheduling
- Print queue
- Customer service queue
- Breadth-first search
- Message processing

```csharp
Queue<string> printQueue = new Queue<string>();

// Adding print jobs
printQueue.Enqueue("Document1.pdf");
printQueue.Enqueue("Photo.jpg");
printQueue.Enqueue("Report.docx");

Console.WriteLine($"Next to print: {printQueue.Peek()}");

// Processing queue
while (printQueue.Count > 0)
{
    string job = printQueue.Dequeue();
    Console.WriteLine($"Printing: {job}");
}

// Real-world: Customer service
Queue<string> customerQueue = new Queue<string>();
customerQueue.Enqueue("Customer 1");
customerQueue.Enqueue("Customer 2");
customerQueue.Enqueue("Customer 3");

Console.WriteLine($"\nNow serving: {customerQueue.Dequeue()}");
Console.WriteLine($"Next: {customerQueue.Peek()}");
Console.WriteLine($"Customers waiting: {customerQueue.Count}");
```

### HASHSET<T> - Unique Elements

**Key Points:**
- No duplicate elements
- Unordered collection
- Very fast lookup O(1)
- Set operations (union, intersection, difference)
- Based on hash table

**When to Use:**
- Removing duplicates
- Checking membership quickly
- Set operations
- Tracking unique items

```csharp
HashSet<string> uniqueEmails = new HashSet<string>();

// Add emails (duplicates ignored)
uniqueEmails.Add("john@example.com");
uniqueEmails.Add("jane@example.com");
uniqueEmails.Add("john@example.com");  // Duplicate - won't be added

Console.WriteLine($"Unique emails: {uniqueEmails.Count}");  // 2

// Fast lookup
if (uniqueEmails.Contains("john@example.com"))
{
    Console.WriteLine("Email already registered");
}

// Set operations
HashSet<int> setA = new HashSet<int> { 1, 2, 3, 4, 5 };
HashSet<int> setB = new HashSet<int> { 4, 5, 6, 7, 8 };

// Union (all elements from both)
HashSet<int> union = new HashSet<int>(setA);
union.UnionWith(setB);
Console.WriteLine($"Union: {string.Join(", ", union)}");  // 1,2,3,4,5,6,7,8

// Intersection (common elements)
HashSet<int> intersection = new HashSet<int>(setA);
intersection.IntersectWith(setB);
Console.WriteLine($"Intersection: {string.Join(", ", intersection)}");  // 4,5

// Difference (in A but not in B)
HashSet<int> difference = new HashSet<int>(setA);
difference.ExceptWith(setB);
Console.WriteLine($"Difference: {string.Join(", ", difference)}");  // 1,2,3

// Real-world: Removing duplicates
List<string> namesWithDuplicates = new List<string> 
{ 
    "John", "Jane", "John", "Bob", "Jane" 
};

HashSet<string> uniqueNames = new HashSet<string>(namesWithDuplicates);
Console.WriteLine($"\nUnique names: {string.Join(", ", uniqueNames)}");
```

### SORTEDLIST<TKey, TValue> - Sorted Key-Value Pairs

**Key Points:**
- Key-value pairs sorted by key
- Maintains sort order automatically
- Keys must be unique
- Slower insert than Dictionary (O(n))
- Faster than SortedDictionary for small collections

**When to Use:**
- Need sorted data
- Small to medium collections
- Memory efficiency important
- Frequent access by index

```csharp
SortedList<int, string> students = new SortedList<int, string>();

// Add students (automatically sorted by roll number)
students.Add(105, "Alice");
students.Add(102, "Bob");
students.Add(108, "Charlie");
students.Add(101, "David");

// Automatically sorted by key
foreach (var student in students)
{
    Console.WriteLine($"Roll {student.Key}: {student.Value}");
}
// Output: 101: David, 102: Bob, 105: Alice, 108: Charlie

// Access by key
Console.WriteLine($"Student 105: {students[105]}");

// Access by index
Console.WriteLine($"First student: {students.Values[0]}");

// Real-world: Leaderboard
SortedList<int, string> leaderboard = new SortedList<int, string>(
    Comparer<int>.Create((a, b) => b.CompareTo(a))  // Descending order
);

leaderboard.Add(500, "Player1");
leaderboard.Add(1200, "Player2");
leaderboard.Add(850, "Player3");

Console.WriteLine("\nTop Players:");
int rank = 1;
foreach (var player in leaderboard)
{
    Console.WriteLine($"{rank++}. {player.Value}: {player.Key} points");
}
```

### SORTEDSET<T> - Sorted Unique Elements

**Key Points:**
- Unique elements (like HashSet)
- Maintains sort order
- Set operations available
- Tree-based structure
- O(log n) for add, remove, contains

**When to Use:**
- Need both uniqueness and sorting
- Range queries
- Set operations on sorted data

```csharp
SortedSet<int> sortedNumbers = new SortedSet<int> { 5, 2, 8, 1, 9, 2 };

// Automatically sorted and no duplicates
Console.WriteLine(string.Join(", ", sortedNumbers));  // 1, 2, 5, 8, 9

// Range operations
var subset = sortedNumbers.GetViewBetween(2, 8);
Console.WriteLine($"Between 2 and 8: {string.Join(", ", subset)}");

// Real-world: Priority ranges
SortedSet<int> priorities = new SortedSet<int> { 1, 3, 5, 7, 9 };
Console.WriteLine($"Highest priority: {priorities.Max}");
Console.WriteLine($"Lowest priority: {priorities.Min}");
```

### Collection Comparison

| Collection | Ordered | Duplicates | Lookup | Insert | Use Case |
|-----------|---------|------------|--------|--------|----------|
| List<T> | Yes | Yes | O(n) | O(1)* | General purpose |
| Stack<T> | LIFO | Yes | N/A | O(1) | Undo/Redo |
| Queue<T> | FIFO | Yes | N/A | O(1) | Task queue |
| HashSet<T> | No | No | O(1) | O(1) | Unique items |
| SortedSet<T> | Yes | No | O(log n) | O(log n) | Sorted unique |
| Dictionary<K,V> | No | No keys | O(1) | O(1) | Key lookup |
| SortedList<K,V> | Yes | No keys | O(log n) | O(n) | Small sorted |

---

## 3. DELEGATES - Method References

### Theory
Delegates are type-safe function pointers. They reference methods and can be passed as parameters, enabling callback functionality and event handling.

**Key Points:**
- Type-safe method references
- Can point to multiple methods (multicast)
- Defined like method signature
- `delegate` keyword
- Can be generic
- Foundation for events and callbacks

### Why We Need Delegates
- **Callbacks**: Execute code after operation completes
- **Events**: Notification system
- **Flexibility**: Pass behavior as parameters
- **Loose Coupling**: Caller doesn't need to know implementation

### When to Use
- Event handling
- Callback methods
- Strategy pattern
- Observer pattern
- Passing methods as parameters

### Real-World Examples
- Button click events
- File operation callbacks
- Filtering/processing data
- Asynchronous operations

### Code Example

```csharp
// Defining delegate (like method signature)
delegate void NotificationHandler(string message);
delegate int MathOperation(int a, int b);
delegate bool FilterDelegate(int number);

class Program
{
    // Methods that match delegate signatures
    static void SendEmail(string message)
    {
        Console.WriteLine($"Email sent: {message}");
    }
    
    static void SendSMS(string message)
    {
        Console.WriteLine($"SMS sent: {message}");
    }
    
    static void LogMessage(string message)
    {
        Console.WriteLine($"Logged: {message}");
    }
    
    static int Add(int a, int b) => a + b;
    static int Subtract(int a, int b) => a - b;
    static int Multiply(int a, int b) => a * b;
    
    // Method that accepts delegate
    static void ProcessNotification(string msg, NotificationHandler handler)
    {
        Console.WriteLine("Processing notification...");
        handler(msg);  // Call the delegate
    }
    
    // Method with delegate parameter
    static int Calculate(int x, int y, MathOperation operation)
    {
        return operation(x, y);
    }
    
    // Filtering with delegates
    static List<int> Filter(List<int> numbers, FilterDelegate filter)
    {
        List<int> result = new List<int>();
        foreach (int num in numbers)
        {
            if (filter(num))
            {
                result.Add(num);
            }
        }
        return result;
    }
    
    static bool IsEven(int number) => number % 2 == 0;
    static bool IsPositive(int number) => number > 0;
    
    static void Main()
    {
        // 1. Simple delegate usage
        NotificationHandler handler = SendEmail;
        handler("Welcome!");  // Calls SendEmail
        
        // Change what delegate points to
        handler = SendSMS;
        handler("Welcome!");  // Calls SendSMS
        
        // 2. Multicast delegate (call multiple methods)
        NotificationHandler multiHandler = SendEmail;
        multiHandler += SendSMS;      // Add another method
        multiHandler += LogMessage;   // Add another method
        
        Console.WriteLine("\nMulticast delegate:");
        multiHandler("System alert!");  // Calls all three methods
        
        // Remove method from delegate
        multiHandler -= SendSMS;
        Console.WriteLine("\nAfter removing SMS:");
        multiHandler("Another alert");
        
        // 3. Passing delegate as parameter
        Console.WriteLine("\n--- Callback Example ---");
        ProcessNotification("Important message", SendEmail);
        ProcessNotification("Urgent alert", SendSMS);
        
        // 4. Using delegates for calculations
        Console.WriteLine("\n--- Calculator Example ---");
        MathOperation operation = Add;
        Console.WriteLine($"5 + 3 = {Calculate(5, 3, operation)}");
        
        operation = Multiply;
        Console.WriteLine($"5 * 3 = {Calculate(5, 3, operation)}");
        
        // 5. Filtering with delegates
        Console.WriteLine("\n--- Filter Example ---");
        List<int> numbers = new List<int> { -2, -1, 0, 1, 2, 3, 4, 5 };
        
        List<int> evenNumbers = Filter(numbers, IsEven);
        Console.WriteLine($"Even: {string.Join(", ", evenNumbers)}");
        
        List<int> positiveNumbers = Filter(numbers, IsPositive);
        Console.WriteLine($"Positive: {string.Join(", ", positiveNumbers)}");
        
        // 6. Anonymous methods
        FilterDelegate greaterThanTwo = delegate(int n) { return n > 2; };
        List<int> filtered = Filter(numbers, greaterThanTwo);
        Console.WriteLine($"Greater than 2: {string.Join(", ", filtered)}");
    }
}

// Real-world example: Order processing
class OrderProcessor
{
    public delegate void OrderStatusChanged(string orderId, string status);
    
    private OrderStatusChanged statusHandler;
    
    public void SubscribeToStatusChanges(OrderStatusChanged handler)
    {
        statusHandler += handler;
    }
    
    public void ProcessOrder(string orderId)
    {
        Console.WriteLine($"Processing order: {orderId}");
        NotifyStatus(orderId, "Processing");
        
        // Simulate processing
        System.Threading.Thread.Sleep(1000);
        
        NotifyStatus(orderId, "Completed");
    }
    
    private void NotifyStatus(string orderId, string status)
    {
        statusHandler?.Invoke(orderId, status);  // Null-safe invocation
    }
}

// Usage
static void EmailNotification(string orderId, string status)
{
    Console.WriteLine($"Email: Order {orderId} is now {status}");
}

static void SMSNotification(string orderId, string status)
{
    Console.WriteLine($"SMS: Order {orderId} - {status}");
}

static void TestOrderProcessor()
{
    OrderProcessor processor = new OrderProcessor();
    
    processor.SubscribeToStatusChanges(EmailNotification);
    processor.SubscribeToStatusChanges(SMSNotification);
    
    processor.ProcessOrder("ORD-001");
}
```

### Built-in Delegates

```csharp
// Func<T> - returns value
Func<int, int, int> add = (a, b) => a + b;
Console.WriteLine(add(5, 3));  // 8

// Action<T> - returns void
Action<string> print = message => Console.WriteLine(message);
print("Hello!");

// Predicate<T> - returns bool
Predicate<int> isEven = num => num % 2 == 0;
Console.WriteLine(isEven(4));  // True
```

---

## 4. EVENTS - Publisher-Subscriber Pattern

### Theory
Events enable objects to notify other objects when something happens. Based on delegates, events provide a publish-subscribe mechanism where publishers don't need to know about subscribers.

**Key Points:**
- Built on top of delegates
- `event` keyword restricts delegate access
- Publishers raise events
- Subscribers handle events
- Loose coupling between components
- Can have multiple subscribers

### Why We Need Events
- **Decoupling**: Publishers don't know subscribers
- **Notification**: Inform multiple objects of changes
- **Extensibility**: Add handlers without modifying code
- **Standard Pattern**: UI frameworks, .NET libraries use it

### When to Use
- UI events (button clicks, form submissions)
- State change notifications
- Logging and monitoring
- Observer pattern implementation
- Asynchronous notifications

### Real-World Examples
- Button clicks in UI
- Stock price changes
- File system watchers
- User authentication events
- Order status changes

### Code Example

```csharp
// Event arguments class
class OrderEventArgs : EventArgs
{
    public string OrderId { get; set; }
    public double Amount { get; set; }
    public DateTime OrderDate { get; set; }
}

// Publisher class
class OrderService
{
    // Define event with EventHandler delegate
    public event EventHandler<OrderEventArgs> OrderPlaced;
    public event EventHandler<OrderEventArgs> OrderShipped;
    public event EventHandler<OrderEventArgs> OrderDelivered;
    
    // Method to raise event
    protected virtual void OnOrderPlaced(OrderEventArgs e)
    {
        // Null-safe event invocation
        OrderPlaced?.Invoke(this, e);
    }
    
    protected virtual void OnOrderShipped(OrderEventArgs e)
    {
        OrderShipped?.Invoke(this, e);
    }
    
    protected virtual void OnOrderDelivered(OrderEventArgs e)
    {
        OrderDelivered?.Invoke(this, e);
    }
    
    public void PlaceOrder(string orderId, double amount)
    {
        Console.WriteLine($"Placing order: {orderId}");
        
        // Raise event
        OnOrderPlaced(new OrderEventArgs
        {
            OrderId = orderId,
            Amount = amount,
            OrderDate = DateTime.Now
        });
        
        // Simulate processing
        ProcessOrder(orderId, amount);
    }
    
    private void ProcessOrder(string orderId, double amount)
    {
        System.Threading.Thread.Sleep(1000);
        
        OnOrderShipped(new OrderEventArgs
        {
            OrderId = orderId,
            Amount = amount,
            OrderDate = DateTime.Now
        });
        
        System.Threading.Thread.Sleep(1000);
        
        OnOrderDelivered(new OrderEventArgs
        {
            OrderId = orderId,
            Amount = amount,
            OrderDate = DateTime.Now
        });
    }
}

// Subscriber classes
class EmailService
{
    public void OnOrderPlaced(object sender, OrderEventArgs e)
    {
        Console.WriteLine($"[Email] Order confirmation sent for {e.OrderId}");
        Console.WriteLine($"       Amount: ${e.Amount}, Date: {e.OrderDate:g}");
    }
    
    public void OnOrderShipped(object sender, OrderEventArgs e)
    {
        Console.WriteLine($"[Email] Shipping notification sent for {e.OrderId}");
    }
    
    public void OnOrderDelivered(object sender, OrderEventArgs e)
    {
        Console.WriteLine($"[Email] Delivery confirmation sent for {e.OrderId}");
    }
}

class SMSService
{
    public void OnOrderPlaced(object sender, OrderEventArgs e)
    {
        Console.WriteLine($"[SMS] Order {e.OrderId} placed successfully");
    }
    
    public void OnOrderShipped(object sender, OrderEventArgs e)
    {
        Console.WriteLine($"[SMS] Order {e.OrderId} shipped");
    }
}

class InventoryService
{
    public void OnOrderPlaced(object sender, OrderEventArgs e)
    {
        Console.WriteLine($"[Inventory] Stock updated for order {e.OrderId}");
    }
}

// Usage
static void Main()
{
    // Create publisher
    OrderService orderService = new OrderService();
    
    // Create subscribers
    EmailService emailService = new EmailService();
    SMSService smsService = new SMSService();
    InventoryService inventoryService = new InventoryService();
    
    // Subscribe to events
    orderService.OrderPlaced += emailService.OnOrderPlaced;
    orderService.OrderPlaced += smsService.OnOrderPlaced;
    orderService.OrderPlaced += inventoryService.OnOrderPlaced;
    
    orderService.OrderShipped += emailService.OnOrderShipped;
    orderService.OrderShipped += smsService.OnOrderShipped;
    
    orderService.OrderDelivered += emailService.OnOrderDelivered;
    
    // Place order (triggers events)
    Console.WriteLine("=== Placing Order ===\n");
    orderService.PlaceOrder("ORD-001", 299.99);
    
    Console.WriteLine("\n=== Unsubscribing SMS from OrderPlaced ===\n");
    // Unsubscribe
    orderService.OrderPlaced -= smsService.OnOrderPlaced;
    
    orderService.PlaceOrder("ORD-002", 499.99);
}

// Real-world example: Stock price monitoring
class Stock
{
    private string symbol;
    private double price;
    
    public event EventHandler<StockPriceChangedEventArgs> PriceChanged;
    
    public string Symbol
    {
        get => symbol;
        set => symbol = value;
    }
    
    public double Price
    {
        get => price;
        set
        {
            if (price != value)
            {
                double oldPrice = price;
                price = value;
                OnPriceChanged(new StockPriceChangedEventArgs
                {
                    Symbol = symbol,
                    OldPrice = oldPrice,
                    NewPrice = value,
                    ChangePercent = ((value - oldPrice) / oldPrice) * 100
                });
            }
        }
    }
    
    protected virtual void OnPriceChanged(StockPriceChangedEventArgs e)
    {
        PriceChanged?.Invoke(this, e);
    }
}

class StockPriceChangedEventArgs : EventArgs
{
    public string Symbol { get; set; }
    public double OldPrice { get; set; }
    public double NewPrice { get; set; }
    public double ChangePercent { get; set; }
}

class StockAlert
{
    public void OnPriceChanged(object sender, StockPriceChangedEventArgs e)
    {
        string direction = e.NewPrice > e.OldPrice ? "UP" : "DOWN";
        Console.WriteLine($"[Alert] {e.Symbol} is {direction}!");
        Console.WriteLine($"        {e.OldPrice:C} → {e.NewPrice:C} ({e.ChangePercent:+0.00;-0.00}%)");
    }
}

// Button click example (similar to UI frameworks)
class Button
{
    public event EventHandler Click;
    
    public void SimulateClick()
    {
        Console.WriteLine("Button clicked!");
        OnClick(EventArgs.Empty);
    }
    
    protected virtual void OnClick(EventArgs e)
    {
        Click?.Invoke(this, e);
    }
}

static void TestButton()
{
    Button button = new Button();
    
    // Subscribe to click event
    button.Click += (sender, e) => Console.WriteLine("Handler 1: Processing click");
    button.Click += (sender, e) => Console.WriteLine("Handler 2: Logging click");
    
    button.SimulateClick();
}
```

---

## 5. LAMBDA EXPRESSIONS - Anonymous Functions

### Theory
Lambda expressions are anonymous functions (functions without names) that provide a concise way to write inline code. They're heavily used with LINQ, delegates, and events.

**Key Points:**
- Syntax: `(parameters) => expression` or `(parameters) => { statements }`
- Anonymous function (no name)
- Can capture variables from outer scope (closures)
- Used with delegates, Func, Action, Predicate
- Foundation for LINQ queries
- Expression lambdas vs Statement lambdas

### Why We Need Lambdas
- **Conciseness**: Less code than named methods
- **Readability**: Logic right where it's used
- **Flexibility**: Quick inline functions
- **LINQ**: Essential for query syntax
- **Functional Programming**: Enables functional style

### When to Use
- LINQ queries
- Short callback functions
- Event handlers
- Sorting custom objects
- Filtering collections
- One-time use functions

### Real-World Examples
- Filtering lists
- Sorting data
- Event handling
- LINQ queries
- Task callbacks

### Code Example

```csharp
class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public double Price { get; set; }
    public string Category { get; set; }
    public int Stock { get; set; }
    
    public override string ToString()
    {
        return $"{Id}: {Name} - ${Price} ({Category}) Stock: {Stock}";
    }
}

class Program
{
    static void Main()
    {
        List<Product> products = new List<Product>
        {
            new Product { Id = 1, Name = "Laptop", Price = 999.99, Category = "Electronics", Stock = 5 },
            new Product { Id = 2, Name = "Mouse", Price = 29.99, Category = "Electronics", Stock = 50 },
            new Product { Id = 3, Name = "Desk", Price = 299.99, Category = "Furniture", Stock = 10 },
            new Product { Id = 4, Name = "Chair", Price = 199.99, Category = "Furniture", Stock = 15 },
            new Product { Id = 5, Name = "Monitor", Price = 399.99, Category = "Electronics", Stock = 8 }
        };
        
        // 1. Expression Lambda (single expression)
        Func<int, int> square = x => x * x;
        Console.WriteLine($"Square of 5: {square(5)}");
        
        // 2. Statement Lambda (multiple statements)
        Func<int, string> classify = n =>
        {
            if (n < 0) return "Negative";
            if (n == 0) return "Zero";
            return "Positive";
        };
        Console.WriteLine($"10 is: {classify(10)}");
        
        // 3. Lambda with multiple parameters
        Func<int, int, int> add = (a, b) => a + b;
        Console.WriteLine($"5 + 3 = {add(5, 3)}");
        
        // 4. Filtering with lambda
        var expensiveProducts = products.Where(p => p.Price > 200).ToList();
        Console.WriteLine("\nExpensive Products (>$200):");
        expensiveProducts.ForEach(p => Console.WriteLine(p));
        
        // 5. Sorting with lambda
        var sortedByPrice = products.OrderBy(p => p.Price).ToList();
        Console.WriteLine("\nSorted by Price:");
        sortedByPrice.ForEach(p => Console.WriteLine($"{p.Name}: ${p.Price}"));
        
        // 6. Finding with lambda
        var laptop = products.FirstOrDefault(p => p.Name == "Laptop");
        Console.WriteLine($"\nFound: {laptop}");
        
        // 7. Selecting (projection) with lambda
        var productNames = products.Select(p => p.Name).ToList();
        Console.WriteLine($"\nProduct Names: {string.Join(", ", productNames)}");
        
        // 8. Grouping with lambda
        var groupedByCategory = products.GroupBy(p => p.Category);
        Console.WriteLine("\nGrouped by Category:");
        foreach (var group in groupedByCategory)
        {
            Console.WriteLine($"{group.Key}:");
            foreach (var product in group)
            {
                Console.WriteLine($"  - {product.Name}");
            }
        }
        
        // 9. Aggregation with lambda
        double totalValue = products.Sum(p => p.Price * p.Stock);
        Console.WriteLine($"\nTotal Inventory Value: ${totalValue:F2}");
        
        // 10. Any/All with lambda
        bool hasExpensive = products.Any(p => p.Price > 500);
        Console.WriteLine($"\nHas expensive products (>$500): {hasExpensive}");
        
        bool allInStock = products.All(p => p.Stock > 0);
        Console.WriteLine($"All products in stock: {allInStock}");
        
        // 11. Custom sorting with lambda
        var sortedComplex = products.OrderByDescending(p => p.Price)
                                   .ThenBy(p => p.Name)
                                   .ToList();
        Console.WriteLine("\nSorted by Price (desc) then Name:");
        sortedComplex.ForEach(p => Console.WriteLine($"{p.Name}: ${p.Price}"));
        
        // 12. Lambda with event handler
        Button button = new Button();
        button.Click += (sender, e) => Console.WriteLine("\nButton clicked!");
        button.SimulateClick();
        
        // 13. Closures (capturing variables)
        int multiplier = 10;
        Func<int, int> multiply = n => n * multiplier;
        Console.WriteLine($"\n5 * {multiplier} = {multiply(5)}");
        
        multiplier = 20;  // Lambda captures updated value
        Console.WriteLine($"5 * {multiplier} = {multiply(5)}");
        
        // 14. Action lambda (no return value)
        Action<string> printUpper = s => Console.WriteLine(s.ToUpper());
        printUpper("hello");
        
        // 15. Predicate lambda (returns bool)
        Predicate<int> isEven = n => n % 2 == 0;
        Console.WriteLine($"\nIs 4 even? {isEven(4)}");
        Console.WriteLine($"Is 5 even? {isEven(5)}");
    }
}

// Real-world example: Data processing pipeline
class DataProcessor
{
    public static void ProcessData()
    {
        List<int> numbers = Enumerable.Range(1, 20).ToList();
        
        // Chaining lambda operations
        var result = numbers
            .Where(n => n % 2 == 0)           // Filter evens
            .Select(n => n * n)                // Square them
            .Where(n => n > 50)                // Keep only > 50
            .OrderByDescending(n => n)         // Sort descending
            .Take(5)                           // Take first 5
            .ToList();
        
        Console.WriteLine("\nProcessed numbers: " + string.Join(", ", result));
    }
}

// Comparison: Lambda vs Named Method
class Comparison
{
    // Named method
    static bool IsExpensive(Product p)
    {
        return p.Price > 200;
    }
    
    static void Demo(List<Product> products)
    {
        // Using named method
        var expensive1 = products.Where(IsExpensive).ToList();
        
        // Using lambda (more concise)
        var expensive2 = products.Where(p => p.Price > 200).ToList();
        
        // Both produce same result
    }
}
```

---

## 6. LINQ - Language Integrated Query

### Theory
LINQ (Language Integrated Query) provides a consistent way to query data from different sources (collections, databases, XML) using C# syntax. It brings SQL-like query capabilities directly into C#.

**Key Points:**
- Query syntax (SQL-like) and Method syntax (lambda-based)
- Works with any IEnumerable<T>
- Deferred execution (query executes when enumerated)
- Standard query operators (Where, Select, OrderBy, etc.)
- Type-safe queries
- IntelliSense support

### Why We Need LINQ
- **Consistency**: Same syntax for different data sources
- **Readability**: SQL-like queries in C#
- **Type Safety**: Compile-time checking
- **Productivity**: Less code, more functionality
- **Declarative**: Focus on what, not how

### When to Use
- Filtering collections
- Sorting and grouping data
- Transforming data (projection)
- Joining datasets
- Aggregating data
- Database queries (LINQ to SQL, Entity Framework)

### Real-World Examples
- Searching products
- Filtering user records
- Generating reports
- Data transformations
- Database queries

### Code Example

```csharp
class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
    public int Age { get; set; }
    public string Major { get; set; }
    public double GPA { get; set; }
    
    public override string ToString()
    {
        return $"{Id}: {Name}, {Age}yo, {Major}, GPA: {GPA}";
    }
}

class Program
{
    static void Main()
    {
        List<Student> students = new List<Student>
        {
            new Student { Id = 1, Name = "Alice", Age = 20, Major = "CS", GPA = 3.8 },
            new Student { Id = 2, Name = "Bob", Age = 22, Major = "Math", GPA = 3.5 },
            new Student { Id = 3, Name = "Charlie", Age = 21, Major = "CS", GPA = 3.9 },
            new Student { Id = 4, Name = "Diana", Age = 19, Major = "Physics", GPA = 3.7 },
            new Student { Id = 5, Name = "Eve", Age = 23, Major = "CS", GPA = 3.6 },
            new Student { Id = 6, Name = "Frank", Age = 20, Major = "Math", GPA = 3.4 }
        };
        
        // 1. QUERY SYNTAX (SQL-like)
        var csStudents = from s in students
                        where s.Major == "CS"
                        orderby s.GPA descending
                        select s;
        
        Console.WriteLine("CS Students (Query Syntax):");
        foreach (var student in csStudents)
        {
            Console.WriteLine(student);
        }
        
        // 2. METHOD SYNTAX (Lambda-based) - Same query
        var csStudents2 = students
            .Where(s => s.Major == "CS")
            .OrderByDescending(s => s.GPA);
        
        Console.WriteLine("\nCS Students (Method Syntax):");
        foreach (var student in csStudents2)
        {
            Console.WriteLine(student);
        }
        
        // 3. WHERE - Filtering
        var youngStudents = students.Where(s => s.Age < 21).ToList();
        Console.WriteLine($"\nStudents under 21: {youngStudents.Count}");
        
        // 4. SELECT - Projection (transform data)
        var studentNames = students.Select(s => s.Name).ToList();
        Console.WriteLine($"\nStudent Names: {string.Join(", ", studentNames)}");
        
        // Anonymous type projection
        var studentInfo = students.Select(s => new 
        { 
            s.Name, 
            s.Major,
            Grade = s.GPA >= 3.7 ? "A" : "B"
        });
        
        Console.WriteLine("\nStudent Info:");
        foreach (var info in studentInfo)
        {
            Console.WriteLine($"{info.Name} - {info.Major} - Grade: {info.Grade}");
        }
        
        // 5. ORDERBY - Sorting
        var sortedByName = students.OrderBy(s => s.Name).ToList();
        var sortedByGPA = students.OrderByDescending(s => s.GPA).ToList();
        
        // Multiple sorting
        var sorted = students.OrderBy(s => s.Major)
                           .ThenByDescending(s => s.GPA)
                           .ToList();
        
        // 6. GROUPBY - Grouping
        var groupedByMajor = students.GroupBy(s => s.Major);
        
        Console.WriteLine("\nStudents by Major:");
        foreach (var group in groupedByMajor)
        {
            Console.WriteLine($"{group.Key}: {group.Count()} students");
            foreach (var student in group)
            {
                Console.WriteLine($"  - {student.Name} (GPA: {student.GPA})");
            }
        }
        
        // 7. AGGREGATE FUNCTIONS
        int totalStudents = students.Count();
        double averageGPA = students.Average(s => s.GPA);
        double maxGPA = students.Max(s => s.GPA);
        double minGPA = students.Min(s => s.GPA);
        double sumGPA = students.Sum(s => s.GPA);
        
        Console.WriteLine($"\nStatistics:");
        Console.WriteLine($"Total Students: {totalStudents}");
        Console.WriteLine($"Average GPA: {averageGPA:F2}");
        Console.WriteLine($"Highest GPA: {maxGPA}");
        Console.WriteLine($"Lowest GPA: {minGPA}");
        
        // 8. FIRST / SINGLE / LAST
        var firstStudent = students.First();  // Throws if empty
        var firstOrDefault = students.FirstOrDefault(s => s.Name == "Alice");
        var singleCS = students.Single(s => s.Id == 1);  // Throws if 0 or >1
        var lastStudent = students.Last();
        
        // 9. ANY / ALL
        bool hasCSStudents = students.Any(s => s.Major == "CS");
        bool allAbove3 = students.All(s => s.GPA >= 3.0);
        
        Console.WriteLine($"\nHas CS students: {hasCSStudents}");
        Console.WriteLine($"All GPA >= 3.0: {allAbove3}");
        
        // 10. TAKE / SKIP
        var top3 = students.OrderByDescending(s => s.GPA).Take(3);
        var skip2 = students.Skip(2).Take(3);
        
        Console.WriteLine("\nTop 3 by GPA:");
        foreach (var student in top3)
        {
            Console.WriteLine(student);
        }
        
        // 11. DISTINCT
        var majors = students.Select(s => s.Major).Distinct().ToList();
        Console.WriteLine($"\nUnique Majors: {string.Join(", ", majors)}");
        
        // 12. JOIN
        List<Course> courses = new List<Course>
        {
            new Course { CourseId = 101, CourseName = "Data Structures", Major = "CS" },
            new Course { CourseId = 102, CourseName = "Calculus", Major = "Math" },
            new Course { CourseId = 103, CourseName = "Algorithms", Major = "CS" }
        };
        
        var studentCourses = from s in students
                           join c in courses on s.Major equals c.Major
                           select new { s.Name, s.Major, c.CourseName };
        
        Console.WriteLine("\nStudent Courses:");
        foreach (var sc in studentCourses)
        {
            Console.WriteLine($"{sc.Name} ({sc.Major}) - {sc.CourseName}");
        }
        
        // 13. COMPLEX QUERY
        var topCSStudents = students
            .Where(s => s.Major == "CS" && s.GPA >= 3.7)
            .OrderByDescending(s => s.GPA)
            .Select(s => new { s.Name, s.GPA })
            .Take(2);
        
        Console.WriteLine("\nTop CS Students (GPA >= 3.7):");
        foreach (var student in topCSStudents)
        {
            Console.WriteLine($"{student.Name}: {student.GPA}");
        }
        
        // 14. DEFERRED EXECUTION DEMO
        Console.WriteLine("\n--- Deferred Execution ---");
        var query = students.Where(s => s.Age > 20);  // Query created, not executed
        
        Console.WriteLine("Adding new student...");
        students.Add(new Student { Id = 7, Name = "Grace", Age = 21, Major = "CS", GPA = 3.8 });
        
        // Query executes now, includes new student
        Console.WriteLine($"Students over 20: {query.Count()}");
        
        // 15. IMMEDIATE EXECUTION with ToList()
        var queryImmediate = students.Where(s => s.Age > 20).ToList();  // Executes immediately
        
        students.Add(new Student { Id = 8, Name = "Henry", Age = 22, Major = "Math", GPA = 3.5 });
        
        // New student NOT included (query already executed)
        Console.WriteLine($"Immediate query count: {queryImmediate.Count}");
    }
}

class Course
{
    public int CourseId { get; set; }
    public string CourseName { get; set; }
    public string Major { get; set; }
}

// Real-world example: E-commerce order analysis
class Order
{
    public int OrderId { get; set; }
    public string CustomerName { get; set; }
    public DateTime OrderDate { get; set; }
    public double TotalAmount { get; set; }
    public string Status { get; set; }
}

class OrderAnalytics
{
    public static void AnalyzeOrders()
    {
        List<Order> orders = new List<Order>
        {
            new Order { OrderId = 1, CustomerName = "John", OrderDate = DateTime.Now.AddDays(-5), TotalAmount = 299.99, Status = "Delivered" },
            new Order { OrderId = 2, CustomerName = "Jane", OrderDate = DateTime.Now.AddDays(-3), TotalAmount = 499.99, Status = "Shipped" },
            new Order { OrderId = 3, CustomerName = "John", OrderDate = DateTime.Now.AddDays(-2), TotalAmount = 159.99, Status = "Processing" },
            new Order { OrderId = 4, CustomerName = "Bob", OrderDate = DateTime.Now.AddDays(-1), TotalAmount = 899.99, Status = "Delivered" }
        };
        
        // Total revenue
        double totalRevenue = orders.Sum(o => o.TotalAmount);
        
        // Average order value
        double avgOrderValue = orders.Average(o => o.TotalAmount);
        
        // Orders by customer
        var ordersByCustomer = orders.GroupBy(o => o.CustomerName)
                                    .Select(g => new 
                                    { 
                                        Customer = g.Key,
                                        OrderCount = g.Count(),
                                        TotalSpent = g.Sum(o => o.TotalAmount)
                                    })
                                    .OrderByDescending(x => x.TotalSpent);
        
        Console.WriteLine("Order Analytics:");
        Console.WriteLine($"Total Revenue: ${totalRevenue:F2}");
        Console.WriteLine($"Average Order: ${avgOrderValue:F2}");
        Console.WriteLine("\\nTop Customers:");
        foreach (var customer in ordersByCustomer)
        {
            Console.WriteLine($"{customer.Customer}: {customer.OrderCount} orders, ${customer.TotalSpent:F2}");
        }
    }
}
```

### LINQ Query Operators Reference

| Category | Operators | Purpose |
|----------|-----------|---------|
| Filtering | Where, OfType | Filter elements |
| Projection | Select, SelectMany | Transform data |
| Sorting | OrderBy, ThenBy, Reverse | Sort elements |
| Grouping | GroupBy | Group elements |
| Join | Join, GroupJoin | Combine datasets |
| Aggregation | Count, Sum, Average, Min, Max | Calculate values |
| Quantifiers | Any, All, Contains | Boolean tests |
| Element | First, Last, Single, ElementAt | Get specific element |
| Set | Distinct, Union, Intersect, Except | Set operations |
| Partitioning | Take, Skip, TakeWhile, SkipWhile | Get subset |
| Generation | Range, Repeat, Empty | Create sequences |
| Conversion | ToList, ToArray, ToDictionary | Convert results |

---

## 7. EXTENSION METHODS - Adding Methods to Existing Types

### Theory
Extension methods allow you to add new methods to existing types without modifying the original type or creating a derived class. They appear as instance methods but are actually static methods.

**Key Points:**
- Static methods that appear as instance methods
- Defined in static class
- First parameter uses `this` keyword
- Can extend any type (even sealed classes)
- Cannot access private members
- Resolved at compile time

### Why We Need Extension Methods
- **Extend Sealed Classes**: Add methods to string, int, etc.
- **Fluent APIs**: Chain method calls
- **Organization**: Group related functionality
- **Non-invasive**: Don't modify original code
- **LINQ**: Built using extension methods

### When to Use
- Adding utility methods to common types
- Creating fluent APIs
- Organizing helper methods
- When inheritance isn't possible
- Building libraries

### Real-World Examples
- String utilities (IsValidEmail, ToTitleCase)
- Collection extensions (AddRange, ForEach)
- Validation extensions
- LINQ methods (Where, Select, etc.)

### Code Example

```csharp
// Extension methods must be in static class
public static class StringExtensions
{
    // Extension method for string
    public static bool IsValidEmail(this string email)
    {
        if (string.IsNullOrWhiteSpace(email))
            return false;
        
        return email.Contains("@") && email.Contains(".");
    }
    
    public static string ToTitleCase(this string text)
    {
        if (string.IsNullOrWhiteSpace(text))
            return text;
        
        var words = text.Split(' ');
        for (int i = 0; i < words.Length; i++)
        {
            if (words[i].Length > 0)
            {
                words[i] = char.ToUpper(words[i][0]) + words[i].Substring(1).ToLower();
            }
        }
        return string.Join(" ", words);
    }
    
    public static string Truncate(this string text, int maxLength)
    {
        if (string.IsNullOrEmpty(text) || text.Length <= maxLength)
            return text;
        
        return text.Substring(0, maxLength) + "...";
    }
    
    public static int WordCount(this string text)
    {
        if (string.IsNullOrWhiteSpace(text))
            return 0;
        
        return text.Split(new[] { ' ', '\\t', '\\n' }, StringSplitOptions.RemoveEmptyEntries).Length;
    }
}

public static class IntExtensions
{
    public static bool IsEven(this int number)
    {
        return number % 2 == 0;
    }
    
    public static bool IsOdd(this int number)
    {
        return number % 2 != 0;
    }
    
    public static bool IsPrime(this int number)
    {
        if (number <= 1) return false;
        if (number == 2) return true;
        if (number % 2 == 0) return false;
        
        for (int i = 3; i <= Math.Sqrt(number); i += 2)
        {
            if (number % i == 0) return false;
        }
        return true;
    }
    
    public static string ToOrdinal(this int number)
    {
        if (number <= 0) return number.ToString();
        
        switch (number % 100)
        {
            case 11:
            case 12:
            case 13:
                return number + "th";
        }
        
        switch (number % 10)
        {
            case 1: return number + "st";
            case 2: return number + "nd";
            case 3: return number + "rd";
            default: return number + "th";
        }
    }
}

public static class DateTimeExtensions
{
    public static bool IsWeekend(this DateTime date)
    {
        return date.DayOfWeek == DayOfWeek.Saturday || 
               date.DayOfWeek == DayOfWeek.Sunday;
    }
    
    public static bool IsWeekday(this DateTime date)
    {
        return !date.IsWeekend();
    }
    
    public static DateTime NextDay(this DateTime date, DayOfWeek dayOfWeek)
    {
        int daysToAdd = ((int)dayOfWeek - (int)date.DayOfWeek + 7) % 7;
        return date.AddDays(daysToAdd == 0 ? 7 : daysToAdd);
    }
    
    public static int Age(this DateTime birthDate)
    {
        DateTime today = DateTime.Today;
        int age = today.Year - birthDate.Year;
        if (birthDate.Date > today.AddYears(-age)) age--;
        return age;
    }
}

public static class ListExtensions
{
    public static void Print<T>(this List<T> list)
    {
        Console.WriteLine(string.Join(", ", list));
    }
    
    public static List<T> Shuffle<T>(this List<T> list)
    {
        Random rng = new Random();
        int n = list.Count;
        while (n > 1)
        {
            n--;
            int k = rng.Next(n + 1);
            T temp = list[k];
            list[k] = list[n];
            list[n] = temp;
        }
        return list;
    }
    
    public static bool IsNullOrEmpty<T>(this List<T> list)
    {
        return list == null || list.Count == 0;
    }
}

class Program
{
    static void Main()
    {
        // String extensions
        Console.WriteLine("=== String Extensions ===");
        string email = "test@example.com";
        Console.WriteLine($"{email} is valid: {email.IsValidEmail()}");
        
        string text = "hello world";
        Console.WriteLine($"Title case: {text.ToTitleCase()}");
        
        string longText = "This is a very long text that needs to be truncated";
        Console.WriteLine($"Truncated: {longText.Truncate(20)}");
        
        Console.WriteLine($"Word count: {longText.WordCount()}");
        
        // Int extensions
        Console.WriteLine("\n=== Int Extensions ===");
        int number = 17;
        Console.WriteLine($"{number} is even: {number.IsEven()}");
        Console.WriteLine($"{number} is prime: {number.IsPrime()}");
        Console.WriteLine($"{number} ordinal: {number.ToOrdinal()}");
        
        Console.WriteLine($"1st: {1.ToOrdinal()}");
        Console.WriteLine($"22nd: {22.ToOrdinal()}");
        Console.WriteLine($"103rd: {103.ToOrdinal()}");
        
        // DateTime extensions
        Console.WriteLine("\n=== DateTime Extensions ===");
        DateTime today = DateTime.Today;
        Console.WriteLine($"Today is weekend: {today.IsWeekend()}");
        Console.WriteLine($"Today is weekday: {today.IsWeekday()}");
        
        DateTime nextMonday = today.NextDay(DayOfWeek.Monday);
        Console.WriteLine($"Next Monday: {nextMonday:D}");
        
        DateTime birthDate = new DateTime(1995, 6, 15);
        Console.WriteLine($"Age: {birthDate.Age()} years");
        
        // List extensions
        Console.WriteLine("\n=== List Extensions ===");
        List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };
        Console.Write("Original: ");
        numbers.Print();
        
        Console.Write("Shuffled: ");
        numbers.Shuffle().Print();
        
        List<string> emptyList = new List<string>();
        Console.WriteLine($"Empty list: {emptyList.IsNullOrEmpty()}");
    }
}

// Real-world example: Fluent API
public static class ValidationExtensions
{
    public static ValidationResult IsRequired(this string value, string fieldName)
    {
        return new ValidationResult 
        { 
            IsValid = !string.IsNullOrWhiteSpace(value),
            ErrorMessage = string.IsNullOrWhiteSpace(value) ? $"{fieldName} is required" : null
        };
    }
    
    public static ValidationResult MinLength(this string value, int length, string fieldName)
    {
        return new ValidationResult
        {
            IsValid = value?.Length >= length,
            ErrorMessage = value?.Length < length ? $"{fieldName} must be at least {length} characters" : null
        };
    }
    
    public static ValidationResult IsEmail(this string value)
    {
        bool isValid = value.IsValidEmail();
        return new ValidationResult
        {
            IsValid = isValid,
            ErrorMessage = isValid ? null : "Invalid email format"
        };
    }
}

public class ValidationResult
{
    public bool IsValid { get; set; }
    public string ErrorMessage { get; set; }
}

// Usage: Fluent validation
static void ValidateUser()
{
    string email = "test@example.com";
    string password = "12345";
    
    var emailValidation = email.IsRequired("Email").IsEmail();
    var passwordValidation = password.IsRequired("Password").MinLength(6, "Password");
    
    if (!emailValidation.IsValid)
        Console.WriteLine(emailValidation.ErrorMessage);
    
    if (!passwordValidation.IsValid)
        Console.WriteLine(passwordValidation.ErrorMessage);
}
```

---

## 8. NULLABLE TYPES - Handling Null Values

### Theory
Nullable types allow value types (int, bool, DateTime, etc.) to have `null` as a valid value. Reference types are already nullable, but value types need the `?` modifier.

**Key Points:**
- Syntax: `int?` or `Nullable<int>`
- Value types can be null
- `.HasValue` property checks if value exists
- `.Value` property gets the value (throws if null)
- `.GetValueOrDefault()` returns value or default
- Null-coalescing operator `??`
- Null-conditional operator `?.`

### Why We Need Nullable Types
- **Database Values**: Database fields can be NULL
- **Optional Values**: Represent absence of data
- **Tri-state Logic**: True, False, or Unknown
- **API Responses**: Handle missing data

### When to Use
- Database mapping (nullable columns)
- Optional method parameters
- Return values that might not exist
- Form inputs (unchecked checkboxes)
- API responses

### Real-World Examples
- Optional birth date in form
- Nullable price (pending/TBD)
- Optional discount percentage
- Tri-state checkbox (Yes/No/Not Set)

### Code Example

```csharp
class Program
{
    static void Main()
    {
        // 1. Declaring nullable types
        int? nullableInt = null;
        double? nullableDouble = 3.14;
        bool? nullableBool = null;
        DateTime? nullableDate = DateTime.Now;
        
        Console.WriteLine($"Nullable int: {nullableInt}");  // (empty)
        Console.WriteLine($"Nullable double: {nullableDouble}");  // 3.14
        
        // 2. HasValue and Value
        if (nullableDouble.HasValue)
        {
            Console.WriteLine($"Value exists: {nullableDouble.Value}");
        }
        
        if (!nullableInt.HasValue)
        {
            Console.WriteLine("nullableInt has no value");
        }
        
        // 3. GetValueOrDefault
        int defaultValue = nullableInt.GetValueOrDefault();  // Returns 0
        int customDefault = nullableInt.GetValueOrDefault(99);  // Returns 99
        Console.WriteLine($"Default value: {defaultValue}");
        Console.WriteLine($"Custom default: {customDefault}");
        
        // 4. Null-coalescing operator (??)
        int? age = null;
        int actualAge = age ?? 18;  // If age is null, use 18
        Console.WriteLine($"Age: {actualAge}");
        
        // 5. Null-conditional operator (?.)
        string name = null;
        int? nameLength = name?.Length;  // Returns null instead of throwing
        Console.WriteLine($"Name length: {nameLength}");  // (empty)
        
        // 6. Nullable with calculations
        int? a = 5;
        int? b = null;
        int? sum = a + b;  // Result is null
        Console.WriteLine($"Sum: {sum}");  // (empty)
        
        // 7. Comparison with null
        int? x = 10;
        int? y = null;
        
        Console.WriteLine($"x == null: {x == null}");  // False
        Console.WriteLine($"y == null: {y == null}");  // True
        Console.WriteLine($"x > 5: {x > 5}");  // True
        Console.WriteLine($"y > 5: {y > 5}");  // False
        
        // 8. Real-world example: User profile
        UserProfile user1 = new UserProfile
        {
            Name = "John Doe",
            Age = 25,
            BirthDate = new DateTime(1998, 5, 15),
            PhoneNumber = "555-1234",
            Salary = 50000
        };
        
        UserProfile user2 = new UserProfile
        {
            Name = "Jane Smith",
            Age = null,  // Age not provided
            BirthDate = null,
            PhoneNumber = null,
            Salary = null
        };
        
        user1.Display();
        user2.Display();
        
        // 9. Nullable in methods
        Console.WriteLine($"\nDiscount: ${CalculateDiscount(100, 10)}");
        Console.WriteLine($"No discount: ${CalculateDiscount(100, null)}");
        
        // 10. Nullable return values
        int? result = FindNumber(new List<int> { 1, 2, 3 }, 2);
        if (result.HasValue)
        {
            Console.WriteLine($"\nFound at index: {result.Value}");
        }
        
        result = FindNumber(new List<int> { 1, 2, 3 }, 10);
        Console.WriteLine($"Not found: {result}");  // (empty)
    }
    
    // Method with nullable parameter
    static double CalculateDiscount(double price, double? discountPercent)
    {
        double discount = discountPercent ?? 0;  // Use 0 if null
        return price * (1 - discount / 100);
    }
    
    // Method returning nullable
    static int? FindNumber(List<int> numbers, int target)
    {
        for (int i = 0; i < numbers.Count; i++)
        {
            if (numbers[i] == target)
                return i;
        }
        return null;  // Not found
    }
}

class UserProfile
{
    public string Name { get; set; }
    public int? Age { get; set; }
    public DateTime? BirthDate { get; set; }
    public string PhoneNumber { get; set; }
    public decimal? Salary { get; set; }
    
    public void Display()
    {
        Console.WriteLine($"\n=== {Name} ===");
        Console.WriteLine($"Age: {Age?.ToString() ?? "Not specified"}");
        Console.WriteLine($"Birth Date: {BirthDate?.ToString("MM/dd/yyyy") ?? "Not specified"}");
        Console.WriteLine($"Phone: {PhoneNumber ?? "Not specified"}");
        Console.WriteLine($"Salary: {(Salary.HasValue ? $"${Salary.Value:N0}" : "Not specified")}");
    }
}

// Real-world: Product with optional fields
class Product
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public decimal? DiscountPrice { get; set; }  // Optional discount
    public int? StockQuantity { get; set; }      // null = unlimited
    public DateTime? ExpiryDate { get; set; }    // null = doesn't expire
    
    public decimal GetEffectivePrice()
    {
        return DiscountPrice ?? Price;  // Use discount if available
    }
    
    public bool IsInStock()
    {
        return !StockQuantity.HasValue || StockQuantity.Value > 0;
    }
    
    public bool IsExpired()
    {
        return ExpiryDate.HasValue && ExpiryDate.Value < DateTime.Now;
    }
    
    public void Display()
    {
        Console.WriteLine($"\n{Name}:");
        Console.WriteLine($"  Price: ${Price}");
        
        if (DiscountPrice.HasValue)
        {
            Console.WriteLine($"  Discount Price: ${DiscountPrice.Value} (Save ${Price - DiscountPrice.Value})");
        }
        
        if (StockQuantity.HasValue)
        {
            Console.WriteLine($"  Stock: {StockQuantity.Value} units");
        }
        else
        {
            Console.WriteLine($"  Stock: Unlimited");
        }
        
        if (ExpiryDate.HasValue)
        {
            Console.WriteLine($"  Expires: {ExpiryDate.Value:MM/dd/yyyy}");
        }
        
        Console.WriteLine($"  In Stock: {IsInStock()}");
        Console.WriteLine($"  Expired: {IsExpired()}");
    }
}

static void TestProduct()
{
    Product product1 = new Product
    {
        Name = "Laptop",
        Price = 999.99M,
        DiscountPrice = 799.99M,
        StockQuantity = 5,
        ExpiryDate = null
    };
    
    Product product2 = new Product
    {
        Name = "Software License",
        Price = 49.99M,
        DiscountPrice = null,
        StockQuantity = null,  // Unlimited (digital product)
        ExpiryDate = DateTime.Now.AddYears(1)
    };
    
    product1.Display();
    product2.Display();
}

// Nullable in database mapping
class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    public DateTime HireDate { get; set; }
    public DateTime? TerminationDate { get; set; }  // null = still employed
    public decimal? Bonus { get; set; }             // null = no bonus
    
    public bool IsActive => !TerminationDate.HasValue;
    
    public int YearsOfService
    {
        get
        {
            DateTime endDate = TerminationDate ?? DateTime.Today;
            return endDate.Year - HireDate.Year;
        }
    }
}
```

---

## 9. ASYNC/AWAIT - Asynchronous Programming

### Theory
Async/Await enables asynchronous programming, allowing operations to run without blocking the main thread. This keeps applications responsive while waiting for long-running operations like I/O, network calls, or database queries.

**Key Points:**
- `async` keyword marks method as asynchronous
- `await` keyword waits for async operation without blocking
- Returns `Task` or `Task<T>`
- Non-blocking (thread is free to do other work)
- Exception handling with try-catch
- Use for I/O-bound operations

### Why We Need Async/Await
- **Responsiveness**: UI stays responsive during long operations
- **Scalability**: Server can handle more requests
- **Efficiency**: Threads aren't blocked waiting
- **Modern APIs**: Most frameworks use async patterns

### When to Use
- File I/O operations
- Network requests (HTTP, database)
- UI operations (keep responsive)
- Multiple independent operations
- Any operation that waits

### When NOT to Use
- CPU-intensive calculations (use Task.Run instead)
- Very fast operations (overhead not worth it)
- Synchronous APIs only

### Real-World Examples
- Loading data from API
- Reading/writing files
- Database queries
- Sending emails
- Image processing

### Code Example

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using System.Net.Http;

class Program
{
    static async Task Main()  // async Main (C# 7.1+)
    {
        Console.WriteLine("=== Async/Await Examples\n");
        
        // 1. Simple async method
        await SimpleAsyncExample();
        
        // 2. Async with return value
        string result = await GetDataAsync();
        Console.WriteLine($"Result: {result}");
        
        // 3. Multiple async operations (sequential)
        await SequentialOperations();
        
        // 4. Multiple async operations (parallel)
        await ParallelOperations();
        
        // 5. Real-world examples
        await DownloadWebsiteExample();
        await FileOperationsExample();
    }
    
    // 1. Basic async method
    static async Task SimpleAsyncExample()
    {
        Console.WriteLine("Starting operation...");
        
        await Task.Delay(2000);  // Simulate async operation (2 seconds)
        
        Console.WriteLine("Operation completed!\n");
    }
    
    // 2. Async method with return value
    static async Task<string> GetDataAsync()
    {
        Console.WriteLine("Fetching data...");
        
        await Task.Delay(1000);  // Simulate delay
        
        return "Data retrieved successfully";
    }
    
    // 3. Sequential operations (one after another)
    static async Task SequentialOperations()
    {
        Console.WriteLine("\n--- Sequential Operations ---");
        var watch = System.Diagnostics.Stopwatch.StartNew();
        
        await Task.Delay(1000);  // Operation 1: 1 second
        Console.WriteLine("Operation 1 completed");
        
        await Task.Delay(1000);  // Operation 2: 1 second
        Console.WriteLine("Operation 2 completed");
        
        await Task.Delay(1000);  // Operation 3: 1 second
        Console.WriteLine("Operation 3 completed");
        
        watch.Stop();
        Console.WriteLine($"Total time: {watch.ElapsedMilliseconds}ms (approx 3000ms)\n");
    }
    
    // 4. Parallel operations (all at once)
    static async Task ParallelOperations()
    {
        Console.WriteLine("--- Parallel Operations ---");
        var watch = System.Diagnostics.Stopwatch.StartNew();
        
        // Start all tasks
        Task task1 = Task.Delay(1000);
        Task task2 = Task.Delay(1000);
        Task task3 = Task.Delay(1000);
        
        // Wait for all to complete
        await Task.WhenAll(task1, task2, task3);
        
        Console.WriteLine("All operations completed");
        watch.Stop();
        Console.WriteLine($"Total time: {watch.ElapsedMilliseconds}ms (approx 1000ms)\n");
    }
    
    // 5. Real-world: Download website content
    static async Task DownloadWebsiteExample()
    {
        Console.WriteLine("--- Downloading Websites ---");
        
        using (HttpClient client = new HttpClient())
        {
            try
            {
                string content = await client.GetStringAsync("https://www.example.com");
                Console.WriteLine($"Downloaded {content.Length} characters");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error: {ex.Message}");
            }
        }
    }
    
    // 6. Real-world: File operations
    static async Task FileOperationsExample()
    {
        Console.WriteLine("\n--- File Operations ---");
        string filePath = "async_test.txt";
        
        // Write asynchronously
        await File.WriteAllTextAsync(filePath, "Hello from async operation!");
        Console.WriteLine("File written");
        
        // Read asynchronously
        string content = await File.ReadAllTextAsync(filePath);
        Console.WriteLine($"File content: {content}");
    }
}

// Real-world example: Data service
class DataService
{
    public async Task<List<Product>> GetProductsAsync()
    {
        Console.WriteLine("Loading products...");
        
        // Simulate database call
        await Task.Delay(2000);
        
        return new List<Product>
        {
            new Product { Id = 1, Name = "Laptop", Price = 999.99 },
            new Product { Id = 2, Name = "Mouse", Price = 29.99 },
            new Product { Id = 3, Name = "Keyboard", Price = 79.99 }
        };
    }
    
    public async Task<Product> GetProductByIdAsync(int id)
    {
        Console.WriteLine($"Loading product {id}...");
        
        await Task.Delay(1000);
        
        return new Product { Id = id, Name = "Product " + id, Price = 99.99 };
    }
    
    public async Task SaveProductAsync(Product product)
    {
        Console.WriteLine($"Saving {product.Name}...");
        
        await Task.Delay(1500);
        
        Console.WriteLine("Product saved!");
    }
}

class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public double Price { get; set; }
}

// Error handling in async methods
class ErrorHandlingExample
{
    public static async Task DemonstrateErrorHandling()
    {
        try
        {
            await MethodThatThrows();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Caught exception: {ex.Message}");
        }
    }
    
    static async Task MethodThatThrows()
    {
        await Task.Delay(1000);
        throw new InvalidOperationException("Something went wrong!");
    }
}

// Task.WhenAll and Task.WhenAny
class MultipleTasksExample
{
    public static async Task WhenAllExample()
    {
        Console.WriteLine("\n--- Task.WhenAll ---");
        
        Task<int> task1 = GetNumberAsync(1, 1000);
        Task<int> task2 = GetNumberAsync(2, 1500);
        Task<int> task3 = GetNumberAsync(3, 500);
        
        // Wait for all tasks and get results
        int[] results = await Task.WhenAll(task1, task2, task3);
        
        Console.WriteLine($"Results: {string.Join(", ", results)}");
    }
    
    public static async Task WhenAnyExample()
    {
        Console.WriteLine("\n--- Task.WhenAny ---");
        
        Task<int> task1 = GetNumberAsync(1, 3000);
        Task<int> task2 = GetNumberAsync(2, 1000);
        Task<int> task3 = GetNumberAsync(3, 2000);
        
        // Wait for first task to complete
        Task<int> firstCompleted = await Task.WhenAny(task1, task2, task3);
        
        Console.WriteLine($"First result: {await firstCompleted}");
    }
    
    static async Task<int> GetNumberAsync(int number, int delay)
    {
        Console.WriteLine($"Starting task {number}");
        await Task.Delay(delay);
        Console.WriteLine($"Task {number} completed");
        return number;
    }
}

// Progress reporting
class ProgressExample
{
    public static async Task DownloadWithProgress()
    {
        var progress = new Progress<int>(percent =>
        {
            Console.WriteLine($"Progress: {percent}%");
        });
        
        await DownloadFileAsync(progress);
    }
    
    static async Task DownloadFileAsync(IProgress<int> progress)
    {
        for (int i = 0; i <= 100; i += 10)
        {
            await Task.Delay(500);  // Simulate work
            progress?.Report(i);
        }
    }
}

// Cancellation tokens
class CancellationExample
{
    public static async Task CancellableOperation()
    {
        var cts = new CancellationTokenSource();
        cts.CancelAfter(3000);  // Cancel after 3 seconds
        
        try
        {
            await LongRunningOperationAsync(cts.Token);
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("Operation was cancelled");
        }
    }
    
    static async Task LongRunningOperationAsync(CancellationToken token)
    {
        for (int i = 0; i < 10; i++)
        {
            token.ThrowIfCancellationRequested();
            
            Console.WriteLine($"Step {i + 1}");
            await Task.Delay(1000, token);
        }
    }
}
```

### Async/Await Best Practices

```csharp
// ✅ GOOD: Use async all the way
public async Task<string> GetDataAsync()
{
    return await FetchFromDatabaseAsync();
}

// ❌ BAD: Blocking async code
public string GetDataBlocking()
{
    return FetchFromDatabaseAsync().Result;  // Blocks thread!
}

// ✅ GOOD: ConfigureAwait(false) in libraries
public async Task<string> LibraryMethod()
{
    return await FetchDataAsync().ConfigureAwait(false);
}

// ✅ GOOD: Return Task directly when no await needed
public Task<string> GetDataAsync()
{
    return FetchFromDatabaseAsync();  // No need for async/await
}

// ✅ GOOD: Parallel execution
public async Task<Results> GetMultipleDataAsync()
{
    var task1 = GetData1Async();
    var task2 = GetData2Async();
    
    await Task.WhenAll(task1, task2);
    
    return new Results { Data1 = task1.Result, Data2 = task2.Result };
}
```

---

## 10. MULTITHREADING - Parallel Execution

### Theory
Multithreading allows multiple operations to execute simultaneously on different threads. Use for CPU-intensive operations that can benefit from parallel execution.

**Key Points:**
- Multiple threads execute concurrently
- `Thread` class for manual thread management
- `Task.Run()` for background operations
- `Parallel` class for parallel loops
- Thread-safe collections needed for shared data
- Synchronization with `lock`, `Monitor`, `Semaphore`

### Why We Need Multithreading
- **Performance**: Utilize multiple CPU cores
- **Responsiveness**: Keep UI responsive during heavy work
- **Throughput**: Process multiple items simultaneously
- **Efficiency**: Better hardware utilization

### When to Use
- CPU-intensive calculations
- Processing large datasets
- Image/video processing
- Data transformations
- Background tasks

### When NOT to Use
- I/O operations (use async/await instead)
- Simple sequential operations
- When overhead exceeds benefit

### Real-World Examples
- Image processing (resize multiple images)
- Data analysis (process large datasets)
- Video encoding
- Scientific calculations
- Batch processing

### Code Example

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using System.Collections.Concurrent;
using System.Diagnostics;
using System.Linq;

class Program
{
    static void Main()
    {
        // 1. Basic thread creation
        BasicThreadExample();
        
        // 2. Task.Run for background work
        TaskRunExample();
        
        // 3. Parallel loops
        ParallelLoopsExample();
        
        // 4. Thread-safe collections
        ThreadSafeCollectionsExample();
        
        // 5. Real-world examples
        ImageProcessingSimulation();
    }
    
    // 1. Basic thread creation
    static void BasicThreadExample()
    {
        Console.WriteLine("=== Basic Thread Example ===");
        
        Thread thread1 = new Thread(DoWork);
        Thread thread2 = new Thread(DoWork);
        
        thread1.Start("Thread 1");
        thread2.Start("Thread 2");
        
        thread1.Join();  // Wait for thread1 to complete
        thread2.Join();  // Wait for thread2 to complete
        
        Console.WriteLine("Both threads completed\n");
    }
    
    static void DoWork(object threadName)
    {
        for (int i = 0; i < 3; i++)
        {
            Console.WriteLine($"{threadName}: Step {i + 1}");
            Thread.Sleep(500);
        }
    }
    
    // 2. Task.Run for background operations
    static void TaskRunExample()
    {
        Console.WriteLine("=== Task.Run Example ===");
        
        Task<int> task = Task.Run(() =>
        {
            Console.WriteLine("Computing in background...");
            Thread.Sleep(2000);
            return 42;
        });
        
        Console.WriteLine("Main thread continues...");
        
        int result = task.Result;  // Wait for result
        Console.WriteLine($"Result: {result}\n");
    }
    
    // 3. Parallel loops
    static void ParallelLoopsExample()
    {
        Console.WriteLine("=== Parallel Loops ===");
        
        List<int> numbers = Enumerable.Range(1, 10).ToList();
        
        // Sequential loop
        Stopwatch sw = Stopwatch.StartNew();
        foreach (int num in numbers)
        {
            Thread.Sleep(100);  // Simulate work
        }
        sw.Stop();
        Console.WriteLine($"Sequential: {sw.ElapsedMilliseconds}ms");
        
        // Parallel loop
        sw.Restart();
        Parallel.ForEach(numbers, num =>
        {
            Thread.Sleep(100);  // Simulate work
        });
        sw.Stop();
        Console.WriteLine($"Parallel: {sw.ElapsedMilliseconds}ms\n");
    }
    
    // 4. Thread-safe collections
    static void ThreadSafeCollectionsExample()
    {
        Console.WriteLine("=== Thread-Safe Collections ===");
        
        // ConcurrentBag - thread-safe unordered collection
        ConcurrentBag<int> bag = new ConcurrentBag<int>();
        
        Parallel.For(0, 10, i =>
        {
            bag.Add(i);
            Console.WriteLine($"Added {i} by thread {Thread.CurrentThread.ManagedThreadId}");
        });
        
        Console.WriteLine($"Total items: {bag.Count}\n");
    }
    
    // 5. Real-world: Image processing simulation
    static void ImageProcessingSimulation()
    {
        Console.WriteLine("=== Image Processing Simulation ===");
        
        List<string> images = new List<string>
        {
            "image1.jpg", "image2.jpg", "image3.jpg", 
            "image4.jpg", "image5.jpg"
        };
        
        // Sequential processing
        Stopwatch sw = Stopwatch.StartNew();
        foreach (string image in images)
        {
            ProcessImage(image);
        }
        sw.Stop();
        Console.WriteLine($"Sequential: {sw.ElapsedMilliseconds}ms");
        
        // Parallel processing
        sw.Restart();
        Parallel.ForEach(images, image =>
        {
            ProcessImage(image);
        });
        sw.Stop();
        Console.WriteLine($"Parallel: {sw.ElapsedMilliseconds}ms\n");
    }
    
    static void ProcessImage(string imageName)
    {
        Thread.Sleep(500);  // Simulate processing
        Console.WriteLine($"Processed {imageName}");
    }
}

// Thread synchronization with lock
class BankAccount
{
    private decimal balance = 0;
    private readonly object lockObject = new object();
    
    public void Deposit(decimal amount)
    {
        lock (lockObject)  // Only one thread at a time
        {
            decimal temp = balance;
            Thread.Sleep(10);  // Simulate processing
            temp += amount;
            balance = temp;
            Console.WriteLine($"Deposited {amount:C}, Balance: {balance:C}");
        }
    }
    
    public decimal GetBalance()
    {
        lock (lockObject)
        {
            return balance;
        }
    }
}

static void BankAccountExample()
{
    BankAccount account = new BankAccount();
    
    // Multiple threads depositing simultaneously
    Parallel.For(0, 5, i =>
    {
        account.Deposit(100);
    });
    
    Console.WriteLine($"Final balance: {account.GetBalance():C}");
}

// Producer-Consumer pattern
class ProducerConsumer
{
    private static BlockingCollection<int> queue = new BlockingCollection<int>(10);
    
    public static void Example()
    {
        // Producer task
        Task producer = Task.Run(() =>
        {
            for (int i = 0; i < 20; i++)
            {
                queue.Add(i);
                Console.WriteLine($"Produced: {i}");
                Thread.Sleep(100);
            }
            queue.CompleteAdding();
        });
        
        // Consumer task
        Task consumer = Task.Run(() =>
        {
            foreach (int item in queue.GetConsumingEnumerable())
            {
                Console.WriteLine($"  Consumed: {item}");
                Thread.Sleep(150);
            }
        });
        
        Task.WaitAll(producer, consumer);
    }
}

// Parallel data processing
class DataProcessor
{
    public static void ProcessLargeDataset()
    {
        List<int> data = Enumerable.Range(1, 1000).ToList();
        
        // Parallel processing with PLINQ
        var results = data.AsParallel()
                         .Where(n => IsPrime(n))
                         .OrderBy(n => n)
                         .ToList();
        
        Console.WriteLine($"Found {results.Count} prime numbers");
    }
    
    static bool IsPrime(int number)
    {
        if (number <= 1) return false;
        if (number == 2) return true;
        if (number % 2 == 0) return false;
        
        for (int i = 3; i <= Math.Sqrt(number); i += 2)
        {
            if (number % i == 0) return false;
        }
        return true;
    }
}

// Real-world: Batch email sending
class EmailService
{
    public void SendBulkEmails(List<string> recipients)
    {
        ConcurrentBag<string> successful = new ConcurrentBag<string>();
        ConcurrentBag<string> failed = new ConcurrentBag<string>();
        
        Parallel.ForEach(recipients, new ParallelOptions { MaxDegreeOfParallelism = 5 }, email =>
        {
            try
            {
                SendEmail(email);
                successful.Add(email);
            }
            catch
            {
                failed.Add(email);
            }
        });
        
        Console.WriteLine($"Sent: {successful.Count}, Failed: {failed.Count}");
    }
    
    void SendEmail(string email)
    {
        Thread.Sleep(200);  // Simulate sending
        Console.WriteLine($"Email sent to {email}");
    }
}
```

### Thread Safety Mechanisms

```csharp
// 1. lock statement
private object lockObj = new object();
lock (lockObj)
{
    // Critical section - only one thread at a time
}

// 2. Monitor (more control than lock)
Monitor.Enter(lockObj);
try
{
    // Critical section
}
finally
{
    Monitor.Exit(lockObj);
}

// 3. Semaphore (limit concurrent access)
SemaphoreSlim semaphore = new SemaphoreSlim(3);  // Max 3 threads
await semaphore.WaitAsync();
try
{
    // Up to 3 threads can be here
}
finally
{
    semaphore.Release();
}

// 4. ReaderWriterLockSlim (multiple readers, single writer)
ReaderWriterLockSlim rwLock = new ReaderWriterLockSlim();
rwLock.EnterReadLock();  // Multiple readers OK
rwLock.EnterWriteLock();  // Only one writer
```

---

## 11. ATTRIBUTES - Metadata for Code

### Theory
Attributes are declarative tags that add metadata to code elements (classes, methods, properties). They provide information to the compiler, runtime, or reflection at runtime.

**Key Points:**
- Declared with `[AttributeName]`
- Add metadata without changing code behavior
- Can have parameters
- Read via reflection
- Built-in and custom attributes
- Applied to classes, methods, properties, parameters

### Why We Need Attributes
- **Metadata**: Describe code elements
- **Serialization**: Control how objects are serialized
- **Validation**: Data validation rules
- **Configuration**: Framework behavior
- **Documentation**: Add descriptive information

### When to Use
- Data validation (Required, Range, StringLength)
- Serialization control (JsonProperty, XmlElement)
- Obsolete code marking
- Unit testing (Test, TestMethod)
- Dependency injection configuration

### Real-World Examples
- ASP.NET routing `[Route("/api/products")]`
- Entity Framework `[Key]`, `[Required]`
- JSON serialization `[JsonProperty("name")]`
- Unit tests `[Test]`, `[Fact]`
- Obsolete warnings `[Obsolete]`

### Code Example

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using System.Reflection;

// 1. Built-in attributes
class BuiltInAttributesExample
{
    // Obsolete - warns about deprecated code
    [Obsolete("Use NewMethod instead")]
    public void OldMethod()
    {
        Console.WriteLine("This is obsolete");
    }
    
    public void NewMethod()
    {
        Console.WriteLine("This is the new method");
    }
}

// 2. Data validation attributes
class User
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(50, MinimumLength = 2, ErrorMessage = "Name must be 2-50 characters")]
    public string Name { get; set; }
    
    [Required]
    [EmailAddress(ErrorMessage = "Invalid email format")]
    public string Email { get; set; }
    
    [Range(18, 100, ErrorMessage = "Age must be between 18 and 100")]
    public int Age { get; set; }
    
    [Phone(ErrorMessage = "Invalid phone number")]
    public string PhoneNumber { get; set; }
    
    [Url(ErrorMessage = "Invalid URL")]
    public string Website { get; set; }
    
    [RegularExpression(@"^[a-zA-Z0-9]*$", ErrorMessage = "Only alphanumeric characters allowed")]
    public string Username { get; set; }
}

// Validate method
static void ValidateUser()
{
    User user = new User
    {
        Name = "J",  // Too short
        Email = "invalid-email",
        Age = 15,  // Too young
        PhoneNumber = "abc",
        Website = "not-a-url",
        Username = "user@123"  // Contains special char
    };
    
    var context = new ValidationContext(user);
    var results = new List<ValidationResult>();
    
    bool isValid = Validator.TryValidateObject(user, context, results, true);
    
    if (!isValid)
    {
        Console.WriteLine("Validation errors:");
        foreach (var error in results)
        {
            Console.WriteLine($"- {error.ErrorMessage}");
        }
    }
}

// 3. Custom attribute
[AttributeUsage(AttributeTargets.Class | AttributeTargets.Method, AllowMultiple = false)]
class AuthorAttribute : Attribute
{
    public string Name { get; set; }
    public string Date { get; set; }
    public int Version { get; set; }
    
    public AuthorAttribute(string name)
    {
        Name = name;
        Date = DateTime.Now.ToString("yyyy-MM-dd");
        Version = 1;
    }
}

[Author("John Doe", Version = 2)]
class Calculator
{
    [Author("Jane Smith")]
    public int Add(int a, int b)
    {
        return a + b;
    }
}

// Reading attributes via reflection
static void ReadAttributes()
{
    Type type = typeof(Calculator);
    
    // Get class attribute
    AuthorAttribute classAttr = (AuthorAttribute)Attribute.GetCustomAttribute(type, typeof(AuthorAttribute));
    Console.WriteLine($"Class Author: {classAttr.Name}, Version: {classAttr.Version}");
    
    // Get method attribute
    MethodInfo method = type.GetMethod("Add");
    AuthorAttribute methodAttr = (AuthorAttribute)Attribute.GetCustomAttribute(method, typeof(AuthorAttribute));
    Console.WriteLine($"Method Author: {methodAttr.Name}, Date: {methodAttr.Date}");
}

// 4. Serialization attributes
[Serializable]
class Product
{
    [NonSerialized]
    private string internalId;  // Won't be serialized
    
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}

// 5. Conditional compilation
class DebugHelper
{
    [Conditional("DEBUG")]
    public static void Log(string message)
    {
        Console.WriteLine($"[DEBUG] {message}");
    }
}

// 6. Caller information attributes
class Logger
{
    public static void Log(string message,
        [System.Runtime.CompilerServices.CallerMemberName] string memberName = "",
        [System.Runtime.CompilerServices.CallerFilePath] string filePath = "",
        [System.Runtime.CompilerServices.CallerLineNumber] int lineNumber = 0)
    {
        Console.WriteLine($"[{memberName}] {message}");
        Console.WriteLine($"  File: {filePath}:{lineNumber}");
    }
}

// Usage
static void SomeMethod()
{
    Logger.Log("Something happened");
    // Output: [SomeMethod] Something happened
    //         File: Program.cs:123
}

// 7. Real-world: API Documentation attribute
[AttributeUsage(AttributeTargets.Method)]
class ApiEndpointAttribute : Attribute
{
    public string Route { get; set; }
    public string Method { get; set; }
    public string Description { get; set; }
    
    public ApiEndpointAttribute(string route, string method)
    {
        Route = route;
        Method = method;
    }
}

class ProductController
{
    [ApiEndpoint("/api/products", "GET", Description = "Get all products")]
    public List<Product> GetProducts()
    {
        return new List<Product>();
    }
    
    [ApiEndpoint("/api/products/{id}", "GET", Description = "Get product by ID")]
    public Product GetProduct(int id)
    {
        return new Product();
    }
    
    [ApiEndpoint("/api/products", "POST", Description = "Create new product")]
    public void CreateProduct(Product product)
    {
    }
}

// Generate API documentation
static void GenerateApiDocs()
{
    Type controllerType = typeof(ProductController);
    MethodInfo[] methods = controllerType.GetMethods(BindingFlags.Public | BindingFlags.Instance);
    
    Console.WriteLine("=== API Documentation ===\n");
    
    foreach (MethodInfo method in methods)
    {
        ApiEndpointAttribute attr = method.GetCustomAttribute<ApiEndpointAttribute>();
        if (attr != null)
        {
            Console.WriteLine($"{attr.Method} {attr.Route}");
            Console.WriteLine($"Description: {attr.Description}");
            Console.WriteLine($"Handler: {method.Name}");
            Console.WriteLine();
        }
    }
}
```

---

## 12. REFLECTION - Inspecting Code at Runtime

### Theory
Reflection allows you to inspect and manipulate code at runtime. You can examine types, create instances, invoke methods, and access properties dynamically.

**Key Points:**
- Examine types at runtime
- Get type information with `typeof` or `.GetType()`
- Create instances dynamically
- Invoke methods dynamically
- Access private members
- Performance overhead

### Why We Need Reflection
- **Dynamic Loading**: Load types from assemblies at runtime
- **Frameworks**: Dependency injection, ORMs use reflection
- **Serialization**: Convert objects to/from different formats
- **Testing**: Access private methods for testing
- **Plugin Systems**: Load and use plugins dynamically

### When to Use
- Building frameworks/libraries
- Dependency injection containers
- Serialization/deserialization
- Plugin architectures
- Attribute reading
- Dynamic proxy generation

### When NOT to Use
- Performance-critical code (reflection is slow)
- When compile-time types are known
- Simple operations (use direct access)

### Real-World Examples
- Entity Framework (inspect entities)
- ASP.NET Core (controller discovery)
- JSON serializers
- Unit test frameworks
- Dependency injection containers

### Code Example

```csharp
using System;
using System.Reflection;
using System.Linq;

class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
    private string secret = "Hidden data";
    
    public Person() { }
    
    public Person(string name, int age)
    {
        Name = name;
        Age = age;
    }
    
    public void SayHello()
    {
        Console.WriteLine($"Hello, I'm {Name}");
    }
    
    private void PrivateMethod()
    {
        Console.WriteLine("This is private");
    }
}

class Program
{
    static void Main()
    {
        // 1. Getting type information
        Type personType = typeof(Person);
        Console.WriteLine($"Type name: {personType.Name}");
        Console.WriteLine($"Full name: {personType.FullName}");
        Console.WriteLine($"Namespace: {personType.Namespace}");
        
        // 2. Get properties
        Console.WriteLine("\n=== Properties ===");
        PropertyInfo[] properties = personType.GetProperties();
        foreach (PropertyInfo prop in properties)
        {
            Console.WriteLine($"{prop.Name} ({prop.PropertyType.Name})");
        }
        
        // 3. Get methods
        Console.WriteLine("\n=== Methods ===");
        MethodInfo[] methods = personType.GetMethods(BindingFlags.Public | BindingFlags.Instance | BindingFlags.DeclaredOnly);
        foreach (MethodInfo method in methods)
        {
            Console.WriteLine($"{method.Name}");
        }
        
        // 4. Creating instances dynamically
        Console.WriteLine("\n=== Creating Instance ===");
        object personInstance = Activator.CreateInstance(personType);
        Person person1 = (Person)personInstance;
        person1.Name = "John";
        person1.Age = 25;
        Console.WriteLine($"Created: {person1.Name}, {person1.Age}");
        
        // Creating with constructor parameters
        object person2Instance = Activator.CreateInstance(personType, "Jane", 30);
        Person person2 = (Person)person2Instance;
        Console.WriteLine($"Created with constructor: {person2.Name}, {person2.Age}");
        
        // 5. Getting and setting property values
        Console.WriteLine("\n=== Property Access ===");
        PropertyInfo nameProp = personType.GetProperty("Name");
        nameProp.SetValue(person1, "Bob");
        string name = (string)nameProp.GetValue(person1);
        Console.WriteLine($"Name changed to: {name}");
        
        // 6. Invoking methods
        Console.WriteLine("\n=== Method Invocation ===");
        MethodInfo sayHelloMethod = personType.GetMethod("SayHello");
        sayHelloMethod.Invoke(person1, null);
        
        // 7. Accessing private members
        Console.WriteLine("\n=== Private Members ===");
        FieldInfo secretField = personType.GetField("secret", BindingFlags.NonPublic | BindingFlags.Instance);
        string secretValue = (string)secretField.GetValue(person1);
        Console.WriteLine($"Secret value: {secretValue}");
        
        MethodInfo privateMethod = personType.GetMethod("PrivateMethod", BindingFlags.NonPublic | BindingFlags.Instance);
        privateMethod.Invoke(person1, null);
        
        // 8. Real-world examples
        ObjectInspector.Inspect(person1);
        SimpleSerializer.SerializeToConsole(person1);
        DependencyInjectionExample.Demo();
    }
}

// Real-world example 1: Object inspector
class ObjectInspector
{
    public static void Inspect(object obj)
    {
        Console.WriteLine("\n=== Object Inspector ===");
        Type type = obj.GetType();
        Console.WriteLine($"Type: {type.Name}\n");
        
        Console.WriteLine("Properties:");
        foreach (PropertyInfo prop in type.GetProperties())
        {
            object value = prop.GetValue(obj);
            Console.WriteLine($"  {prop.Name}: {value}");
        }
    }
}

// Real-world example 2: Simple serializer
class SimpleSerializer
{
    public static void SerializeToConsole(object obj)
    {
        Console.WriteLine("\n=== Serialized Object ===");
        Type type = obj.GetType();
        Console.WriteLine($"{{");
        
        PropertyInfo[] properties = type.GetProperties();
        for (int i = 0; i < properties.Length; i++)
        {
            PropertyInfo prop = properties[i];
            object value = prop.GetValue(obj);
            string valueStr = value is string ? $"\"{value}\"" : value.ToString();
            Console.WriteLine($"  \"{prop.Name}\": {valueStr}{(i < properties.Length - 1 ? "," : "")}");
        }
        
        Console.WriteLine($"}}");
    }
}

// Real-world example 3: Simple dependency injection container
class DependencyContainer
{
    private Dictionary<Type, Type> registrations = new Dictionary<Type, Type>();
    
    public void Register<TInterface, TImplementation>() where TImplementation : TInterface
    {
        registrations[typeof(TInterface)] = typeof(TImplementation);
    }
    
    public T Resolve<T>()
    {
        Type typeToCreate = registrations.ContainsKey(typeof(T)) 
            ? registrations[typeof(T)] 
            : typeof(T);
        
        // Get constructor
        ConstructorInfo constructor = typeToCreate.GetConstructors()[0];
        
        // Get constructor parameters
        ParameterInfo[] parameters = constructor.GetParameters();
        
        // Resolve dependencies
        object[] parameterInstances = new object[parameters.Length];
        for (int i = 0; i < parameters.Length; i++)
        {
            parameterInstances[i] = Resolve(parameters[i].ParameterType);
        }
        
        // Create instance
        return (T)Activator.CreateInstance(typeToCreate, parameterInstances);
    }
    
    private object Resolve(Type type)
    {
        Type typeToCreate = registrations.ContainsKey(type) ? registrations[type] : type;
        ConstructorInfo constructor = typeToCreate.GetConstructors()[0];
        ParameterInfo[] parameters = constructor.GetParameters();
        
        object[] parameterInstances = new object[parameters.Length];
        for (int i = 0; i < parameters.Length; i++)
        {
            parameterInstances[i] = Resolve(parameters[i].ParameterType);
        }
        
        return Activator.CreateInstance(typeToCreate, parameterInstances);
    }
}

// DI Example classes
interface ILogger
{
    void Log(string message);
}

class ConsoleLogger : ILogger
{
    public void Log(string message)
    {
        Console.WriteLine($"[LOG] {message}");
    }
}

interface IRepository
{
    void Save(string data);
}

class DatabaseRepository : IRepository
{
    private ILogger logger;
    
    public DatabaseRepository(ILogger logger)
    {
        this.logger = logger;
    }
    
    public void Save(string data)
    {
        logger.Log($"Saving: {data}");
    }
}

class UserService
{
    private IRepository repository;
    private ILogger logger;
    
    public UserService(IRepository repository, ILogger logger)
    {
        this.repository = repository;
        this.logger = logger;
    }
    
    public void CreateUser(string name)
    {
        logger.Log($"Creating user: {name}");
        repository.Save(name);
    }
}

class DependencyInjectionExample
{
    public static void Demo()
    {
        Console.WriteLine("\n=== Dependency Injection Demo ===");
        
        DependencyContainer container = new DependencyContainer();
        
        // Register dependencies
        container.Register<ILogger, ConsoleLogger>();
        container.Register<IRepository, DatabaseRepository>();
        
        // Resolve service (automatically resolves dependencies)
        UserService userService = container.Resolve<UserService>();
        userService.CreateUser("John Doe");
    }
}

// Real-world example 4: Plugin system
interface IPlugin
{
    string Name { get; }
    void Execute();
}

class PluginManager
{
    public static void LoadAndExecutePlugins(string dllPath)
    {
        // Load assembly
        Assembly assembly = Assembly.LoadFrom(dllPath);
        
        // Find all types that implement IPlugin
        Type[] types = assembly.GetTypes();
        foreach (Type type in types)
        {
            if (typeof(IPlugin).IsAssignableFrom(type) && !type.IsInterface)
            {
                // Create instance
                IPlugin plugin = (IPlugin)Activator.CreateInstance(type);
                
                Console.WriteLine($"Loading plugin: {plugin.Name}");
                plugin.Execute();
            }
        }
    }
}

// Real-world example 5: Attribute-based command handler
[AttributeUsage(AttributeTargets.Method)]
class CommandAttribute : Attribute
{
    public string Name { get; set; }
    public string Description { get; set; }
    
    public CommandAttribute(string name, string description)
    {
        Name = name;
        Description = description;
    }
}

class CommandHandler
{
    [Command("help", "Shows available commands")]
    public void Help()
    {
        Console.WriteLine("Available commands:");
        Type type = GetType();
        MethodInfo[] methods = type.GetMethods();
        
        foreach (MethodInfo method in methods)
        {
            CommandAttribute attr = method.GetCustomAttribute<CommandAttribute>();
            if (attr != null)
            {
                Console.WriteLine($"  {attr.Name}: {attr.Description}");
            }
        }
    }
    
    [Command("greet", "Greets the user")]
    public void Greet()
    {
        Console.WriteLine("Hello, User!");
    }
    
    [Command("time", "Shows current time")]
    public void ShowTime()
    {
        Console.WriteLine($"Current time: {DateTime.Now}");
    }
    
    public void ExecuteCommand(string commandName)
    {
        Type type = GetType();
        MethodInfo[] methods = type.GetMethods();
        
        foreach (MethodInfo method in methods)
        {
            CommandAttribute attr = method.GetCustomAttribute<CommandAttribute>();
            if (attr != null && attr.Name.Equals(commandName, StringComparison.OrdinalIgnoreCase))
            {
                method.Invoke(this, null);
                return;
            }
        }
        
        Console.WriteLine($"Command '{commandName}' not found");
    }
}

// Usage
static void TestCommandHandler()
{
    CommandHandler handler = new CommandHandler();
    handler.ExecuteCommand("help");
    handler.ExecuteCommand("greet");
    handler.ExecuteCommand("time");
}

// Real-world example 6: Object mapper
class ObjectMapper
{
    public static TTarget Map<TSource, TTarget>(TSource source) where TTarget : new()
    {
        TTarget target = new TTarget();
        
        Type sourceType = typeof(TSource);
        Type targetType = typeof(TTarget);
        
        PropertyInfo[] sourceProps = sourceType.GetProperties();
        PropertyInfo[] targetProps = targetType.GetProperties();
        
        foreach (PropertyInfo sourceProp in sourceProps)
        {
            PropertyInfo targetProp = Array.Find(targetProps, p => 
                p.Name == sourceProp.Name && p.PropertyType == sourceProp.PropertyType);
            
            if (targetProp != null && targetProp.CanWrite)
            {
                object value = sourceProp.GetValue(source);
                targetProp.SetValue(target, value);
            }
        }
        
        return target;
    }
}

class PersonDto
{
    public string Name { get; set; }
    public int Age { get; set; }
}

class PersonViewModel
{
    public string Name { get; set; }
    public int Age { get; set; }
    public string DisplayName { get; set; }
}

static void TestObjectMapper()
{
    PersonDto dto = new PersonDto { Name = "John", Age = 25 };
    PersonViewModel viewModel = ObjectMapper.Map<PersonDto, PersonViewModel>(dto);
    
    Console.WriteLine($"Mapped: {viewModel.Name}, {viewModel.Age}");
}
```

---

## SUMMARY - Quick Reference for Advanced Topics

### When to Use What?

| Concept | Use When | Don't Use When |
|---------|----------|----------------|
| **Generics** | Code works with any type | Specific type behavior needed |
| **Stack** | LIFO needed (undo/redo) | Need random access |
| **Queue** | FIFO needed (task queue) | Need priority ordering |
| **HashSet** | Unique items, fast lookup | Need ordering or duplicates |
| **Delegates** | Callback methods | Simple method calls |
| **Events** | Notification pattern | Direct method calls sufficient |
| **Lambda** | Short inline functions | Complex reusable logic |
| **LINQ** | Query/transform collections | Simple loops sufficient |
| **Extension Methods** | Add to existing types | Can modify original |
| **Nullable** | Value types need null | Reference types (already nullable) |
| **Async/Await** | I/O operations | CPU-intensive work |
| **Multithreading** | CPU-intensive parallel work | I/O operations |
| **Attributes** | Add metadata | Direct code is clearer |
| **Reflection** | Dynamic type inspection | Types known at compile time |

### Performance Considerations

**Fast → Slow:**
1. Direct method call
2. Generics (compile-time)
3. Lambda expressions
4. LINQ (method syntax)
5. Delegates
6. Reflection

**Memory Efficiency:**
- Generics: No boxing for value types
- HashSet: Fast but uses more memory
- Stack/Queue: Memory efficient
- Reflection: Creates overhead

### Best Practices

**Generics:**
- Use meaningful type parameter names (`T`, `TKey`, `TValue`)
- Add constraints when needed
- Prefer generics over `object` type

**Collections:**
- List<T> for general use
- Stack for LIFO, Queue for FIFO
- HashSet for uniqueness
- Dictionary for key lookups

**Delegates & Events:**
- Use built-in delegates (Action, Func, EventHandler)
- Events for notifications
- Unsubscribe to prevent memory leaks

**Lambda & LINQ:**
- Keep lambdas short and readable
- Use meaningful variable names
- ToList() for immediate execution
- AsParallel() for large datasets

**Async/Await:**
- Use async all the way (avoid .Result)
- ConfigureAwait(false) in libraries
- CancellationToken for long operations
- Handle exceptions with try-catch

**Multithreading:**
- Use Task.Run for CPU work
- Lock for thread safety
- Avoid deadlocks
- Use concurrent collections

**Reflection:**
- Cache reflection results
- Avoid in loops
- Use only when necessary
- Consider code generation alternatives

### Common Patterns

```csharp
// Repository pattern with generics
public interface IRepository<T>
{
    Task<T> GetByIdAsync(int id);
    Task<List<T>> GetAllAsync();
    Task AddAsync(T entity);
}

// Observer pattern with events
public class DataService
{
    public event EventHandler<DataChangedEventArgs> DataChanged;
    protected virtual void OnDataChanged() => DataChanged?.Invoke(this, EventArgs.Empty);
}

// Strategy pattern with delegates
public class Sorter
{
    public void Sort(List<int> list, Func<int, int, bool> compare)
    {
        // Use compare delegate for sorting strategy
    }
}

// Factory pattern with reflection
public class Factory
{
    public T Create<T>() where T : class
    {
        return (T)Activator.CreateInstance(typeof(T));
    }
}
```

### Interview Questions

**Generics:**
- What are generics and why use them?
- What are generic constraints?
- Difference between `List<T>` and `ArrayList`?

**Collections:**
- When to use Stack vs Queue?
- HashSet vs List difference?
- Thread-safe collections?

**Delegates & Events:**
- What is a delegate?
- Delegate vs event?
- Multicast delegates?

**LINQ:**
- Deferred vs immediate execution?
- Method syntax vs query syntax?
- What is IQueryable?

**Async/Await:**
- Async vs multithreading?
- What does await do?
- ConfigureAwait purpose?

**Reflection:**
- What is reflection?
- When to use it?
- Performance implications?

---

## Practice Projects

### Beginner Level
1. **Generic Collection**: Create custom Stack<T> and Queue<T>
2. **Event System**: Build notification system with events
3. **LINQ Queries**: Process CSV data with LINQ
4. **Async Downloader**: Download multiple files asynchronously

### Intermediate Level
5. **Plugin System**: Load and execute plugins with reflection
6. **Object Mapper**: Auto-map between objects
7. **Validation Framework**: Attribute-based validation
8. **Task Scheduler**: Queue tasks with multithreading

### Advanced Level
9. **Dependency Injection**: Build DI container with reflection
10. **ORM (Simple)**: Map database to objects
11. **Expression Builder**: Dynamic query builder with LINQ
12. **Async Pipeline**: Process data through async pipeline

---

## Additional Resources

### Microsoft Documentation
- Generics: docs.microsoft.com/dotnet/csharp/fundamentals/types/generics
- LINQ: docs.microsoft.com/dotnet/csharp/linq
- Async: docs.microsoft.com/dotnet/csharp/async

### Best Practices
- Use async for I/O, Task.Run for CPU work
- Prefer LINQ method syntax for complex queries
- Cache reflection results for performance
- Use concurrent collections for thread safety
- Dispose resources properly (using statement)

### Common Mistakes to Avoid
- Blocking async code with .Result or .Wait()
- Not unsubscribing from events (memory leaks)
- Using reflection in performance-critical code
- Incorrect lock usage (deadlocks)
- Not handling cancellation tokens
- Catching Exception instead of specific types

Good luck mastering C# advanced concepts! 🚀
