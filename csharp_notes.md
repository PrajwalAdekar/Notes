# C# Programming — Complete Notes (Basic to Advanced)

## Table of Contents

- [1. Language Fundamentals & Syntax](#1-language-fundamentals--syntax)
- [2. Core Object-Oriented Programming (OOP)](#2-core-object-oriented-programming-oop)
- [3. Relationships & Polymorphism](#3-relationships--polymorphism)
- [4. Quality, Reliability & Tooling](#4-quality-reliability--tooling)
- [5. Generic Programming & Collections](#5-generic-programming--collections)
- [6. Modern C# & Functional Features](#6-modern-c--functional-features)
- [7. System, Concurrency & Architecture](#7-system-concurrency--architecture)
- [8. SOLID Principles (with Examples)](#8-solid-principles-with-examples)

---

## 1. Language Fundamentals & Syntax

### 1.1 Program Structure, Nullable Types, Control Flow & Arrays
- **Program Structure**: Organized into `namespace` → `class` → `Main()` entry point.
- **Nullable Types**: Value types cannot be `null` by default; add `?` (e.g., `int? age = null;`) to allow `null`.



### 1.2 Value Types, Reference Types, Type Conversion & Boxing
- **Value Types** (`int`, `double`, `bool`, `struct`): Stored on the stack; copying creates an independent copy.
- **Reference Types** (`class`, `string`, `array`): Stored on the heap; copying copies the reference.

**Common C Data-Type Ranges:**

| Data type | Typical size | Typical range |
| :--- | :--- | :--- |
| `signed char` | 1 byte | −128 to 127 |
| `unsigned char` | 1 byte | 0 to 255 |
| `short` | 2 bytes | −32,768 to 32,767 |
| `unsigned short` | 2 bytes | 0 to 65,535 |
| `int` | 4 bytes | −2,147,483,648 to 2,147,483,647 |
| `unsigned int` | 4 bytes | 0 to 4,294,967,295 |
| `long` | 4 or 8 bytes | Implementation-dependent |
| `unsigned long` | 4 or 8 bytes | Implementation-dependent |
| `long long` | 8 bytes | −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| `unsigned long long` | 8 bytes | 0 to 18,446,744,073,709,551,615 |
| `float` | 4 bytes | Approximately ±3.4 × 10³⁸ |
| `double` | 8 bytes | Approximately ±1.7 × 10³⁰⁸ |
| `long double` | 8, 12, or 16 bytes | Compiler/platform-dependent |
| `_Bool` / `bool` | Implementation-dependent | 0 or 1 |



---

## 2. Core Object-Oriented Programming (OOP)

### 2.1 Classes & Objects
A **class** is a blueprint; an **object** is a concrete instance created with `new`.

```csharp
public class Car
{
    public string Brand { get; set; }
    public void Drive() => Console.WriteLine($"{Brand} is driving.");
}

Car myCar = new Car { Brand = "Toyota" };
myCar.Drive(); // Output: Toyota is driving.
```

**4 Pillars of OOP:**

1. **Encapsulation**
   - **Detail**: Bundles data (fields) and behavior (methods) into a single unit and restricts direct external access using `private` fields + `public` properties.
   - **Real-Time Example**: A `BankAccount` hides `_balance` so nobody can set it to `-5000` directly; deposits/withdrawals go through validated methods.
   ```csharp
   public class Account
   {
       private decimal _balance;
       public void Deposit(decimal amt) { if (amt > 0) _balance += amt; }
   }
   ```

2. **Abstraction**
   - **Detail**: Hides complex internal implementation details and exposes only the essential operations to the caller.
   - **Real-Time Example**: When you press the brake pedal in a car (`car.Stop()`), you don't manage hydraulic pressure—you just call `Stop()`.
   ```csharp
   public interface IPaymentGateway { void Pay(decimal amount); }
   // Caller only calls Pay(100), without knowing Stripe/UPI internals
   ```

3. **Inheritance**
   - **Detail**: Allows a child class to reuse and extend fields/methods from a parent class (`is-a` relationship).
   - **Real-Time Example**: `SavingsAccount` and `CurrentAccount` inherit common `AccountNumber` and `Balance` logic from `BankAccount`.
   ```csharp
   public class Employee { public string Name { get; set; } }
   public class Manager : Employee { public int TeamSize { get; set; } }
   ```

4. **Polymorphism**
   - **Detail**: One interface or method name can take multiple forms—either at compile time (overloading) or runtime (overriding).
   - **Real-Time Example**: Calling `notification.Send()` sends an Email for `EmailNotification` or an SMS for `SmsNotification`.
   ```csharp
   public class Notification { public virtual void Send() => Console.WriteLine("Sending..."); }
   public class EmailNotification : Notification { public override void Send() => Console.WriteLine("Email sent!"); }
   ```

### 2.2 Constructors (Overloading & Chaining `: this`)
```csharp
public class Product
{
    public string Name { get; }
    public decimal Price { get; }

    public Product(string name) : this(name, 0m) { } // Constructor chaining
    public Product(string name, decimal price)
    {
        Name = name;
        Price = price;
    }
}
```

### 2.3 Access Specifiers (`public`, `private`, `protected`)
- `public`: Accessible from anywhere.
- `private`: Accessible **only** inside the declaring class (default for class members).
- `protected`: Accessible inside the declaring class and its derived classes.

```csharp
public class User
{
    private string _password = "secret"; // Hidden
    public string Username { get; set; } // Accessible anywhere

    public bool CheckPassword(string input) => input == _password;
}
```

### 2.4 Encapsulation (Properties & Indexers)
Protect internal state with `private` fields and expose validated access via **Properties** and **Indexers**.

```csharp
public class BankAccount
{
    private decimal _balance;

    public decimal Balance
    {
        get => _balance;
        private set
        {
            if (value >= 0) _balance = value;
        }
    }

    public void Deposit(decimal amount)
    {
        if (amount > 0) Balance += amount;
    }
}

// Indexer: allows indexing an object like an array
public class WeekSchedule
{
    private string[] _days = new string[7];
    public string this[int index]
    {
        get => _days[index];
        set => _days[index] = value;
    }
}
```

### 2.5 Static Members (Variables, Methods & Constructors)
`static` members belong to the **class itself**, shared across all instances. A `static` constructor runs **once** before the class is first used.

```csharp
public class Counter
{
    public static int TotalCount { get; private set; }

    static Counter() // Static constructor (runs once)
    {
        TotalCount = 100;
    }

    public Counter() => TotalCount++;
    public static void PrintTotal() => Console.WriteLine(TotalCount);
}

new Counter();
new Counter();
Counter.PrintTotal(); // Output: 102
```

### 2.6 Parameter Types (`value`, `ref`, `out`, `params`, optional)
```csharp
void DemoParams(int val, ref int r, out int o, params int[] nums)
{
    val = 99;        // Does NOT affect caller
    r += 10;         // Modifies caller's variable (must be initialized first)
    o = 42;          // Must be assigned before returning
    Console.WriteLine($"Sum of params: {nums.Sum()}");
}

int x = 1, y = 5, z;
DemoParams(x, ref y, out z, 1, 2, 3);
// x = 1, y = 15, z = 42, Sum = 6
```

---

## 3. Relationships & Polymorphism

### 3.1 Object Relationships & Inheritance (`is-a`, `: base`, `sealed`)
- **Association ("uses-a")**: Independent objects interact (e.g., `Teacher` teaches `Student`).
- **Aggregation ("has-a", weak)**: `Department` has `Professor`s; professors exist even if the department closes.
- **Composition ("part-of", strong)**: `House` creates and owns `Room`s; if `House` is destroyed, `Room`s are too.
- **Inheritance ("is-a")**: `Dog` is an `Animal`.

```csharp
// Composition
public class Room { public string Name { get; set; } }
public class House
{
    private readonly List<Room> _rooms = new() { new Room { Name = "Kitchen" } };
}

// Inheritance, protected, and : base(...) constructor chaining
public class Animal
{
    protected string Species { get; }
    public Animal(string species) => Species = species;
    public void Eat() => Console.WriteLine($"{Species} is eating...");
}

public class Dog : Animal
{
    public Dog() : base("Canine") { } // Calls parent constructor
    public void Bark() => Console.WriteLine($"{Species} says Woof!");
}

// Sealed Class: prevents further inheritance
public sealed class FinalConfig
{
    public string Env => "Production";
}
```

### 3.2 Static Polymorphism (Compile-Time / Method Overloading)
Same method name, **different parameter list** (count, types, or order).

```csharp
public class Calculator
{
    public int Add(int a, int b) => a + b;
    public double Add(double a, double b) => a + b;
    public int Add(int a, int b, int c) => a + b + c;
}
```

### 3.3 Dynamic Polymorphism (Runtime / Method Overriding)
Base class marks a method `virtual`; derived class uses `override`. Resolved at **runtime** based on the actual object.

```csharp
public class AnimalBase
{
    public virtual void Speak() => Console.WriteLine("Some sound");
}

public class Cat : AnimalBase
{
    public override void Speak() => Console.WriteLine("Meow!");
}

AnimalBase pet = new Cat();
pet.Speak(); // Output: Meow! (runtime type is Cat)
```

### 3.4 Abstract Classes & Methods
An `abstract class` cannot be instantiated. It can mix `abstract` methods (no body) and concrete methods.

```csharp
public abstract class Shape
{
    public abstract double Area(); // Must be overridden
    public void PrintInfo() => Console.WriteLine($"Area = {Area()}");
}

public class Circle : Shape
{
    public double Radius { get; set; }
    public override double Area() => Math.PI * Radius * Radius;
}
```

### 3.5 Interfaces (Multiple & Explicit Implementation)
A pure contract defining *what* a class must do. A class can implement **multiple interfaces**.

```csharp
public interface IPrinter { void Print(string doc); }
public interface IScanner { void Scan(); }

public class AllInOne : IPrinter, IScanner
{
    public void Print(string doc) => Console.WriteLine($"Printing: {doc}");
    public void Scan() => Console.WriteLine("Scanning...");
}

// Explicit Interface Implementation (resolves name conflicts)
public interface IA { void Run(); }
public interface IB { void Run(); }
public class Runner : IA, IB
{
    void IA.Run() => Console.WriteLine("IA.Run");
    void IB.Run() => Console.WriteLine("IB.Run");
}
```

---

## 4. Quality, Reliability & Tooling

### 4.1 Debugging
- **Breakpoint (`F9`)**: Pauses execution at a line so you can inspect state.
- **Step Over (`F10`)**: Runs the current line without entering method calls.
- **Step Into (`F11`)**: Enters inside the called method.
- **Step Out (`Shift + F11`)**: Finishes the current method and returns to the caller.
- **Watch / Locals**: Inspect variable values live while paused.

### 4.2 Exception Handling
```csharp
try
{
    int[] nums = { 1, 2 };
    Console.WriteLine(nums[5]);
}
catch (IndexOutOfRangeException ex)
{
    Console.WriteLine($"Invalid index: {ex.Message}");
}
catch (Exception ex)
{
    Console.WriteLine($"General error: {ex.Message}");
    throw; // Preserves original stack trace
}
finally
{
    Console.WriteLine("Cleanup always runs.");
}

// Custom (User-Defined) Exception
public class InsufficientFundsException : Exception
{
    public InsufficientFundsException(string msg) : base(msg) { }
}
```

### 4.3 Unit Testing (AAA Pattern)
Automated tests verify individual methods using **Arrange, Act, Assert**.

```csharp
[Fact]
public void Add_TwoNumbers_ReturnsSum()
{
    // Arrange
    var calc = new Calculator();

    // Act
    int result = calc.Add(2, 3);

    // Assert
    Assert.Equal(5, result);
}
```

### 4.4 Static Code Analysis
Analyzing source code **without running it** using tools like **Roslyn Analyzers**, **SonarLint**, or **StyleCop** to catch bugs, unused variables, null risks, and style violations at build time.

---

## 5. Generic Programming & Collections

### 5.1 Generics
Type-safe, reusable code without boxing/unboxing.

```csharp
public class Repository<T> where T : class
{
    private readonly List<T> _items = new();
    public void Add(T item) => _items.Add(item);
    public T Get(int index) => _items[index];

    // Generic Method
    public void PrintType<TItem>(TItem item) => Console.WriteLine(typeof(TItem).Name);
}

var userRepo = new Repository<User>();
userRepo.Add(new User { Username = "Alice" });
```

### 5.2 Collections (`System.Collections.Generic`)
```csharp
var list = new List<string> { "A", "B" };
var dict = new Dictionary<int, string> { [1] = "One", [2] = "Two" };
var set = new HashSet<int> { 1, 2, 2, 3 }; // { 1, 2, 3 } (unique)
var queue = new Queue<string>(); queue.Enqueue("First"); // FIFO
var stack = new Stack<string>(); stack.Push("Top");      // LIFO
var sorted = new SortedList<int, string> { [2] = "B", [1] = "A" }; // Sorted by key
```

---

## 6. Modern C# & Functional Features

### 6.1 Language Enhancements
```csharp
var count = 10; // Implicit typing (int, compile-time)
dynamic dyn = "Hello"; dyn = 123; // Dynamic typing (resolved at runtime)
var anon = new { Name = "Alex", Role = "Dev" }; // Anonymous type
var numsList = new List<int> { 1, 2, 3 }; // Collection initializer
int? score = null;
int finalScore = score ?? 0; // Null-coalescing: 0

// Pattern matching switch expression
string grade = finalScore switch
{
    >= 90 => "A",
    >= 75 => "B",
    _ => "C"
};

// Record (immutable with value equality)
public record Person(string Name, int Age);
```

### 6.2 Delegates & Events
A **delegate** is a type-safe reference to a method.

```csharp
public delegate void Notify(string message);

void SendEmail(string msg) => Console.WriteLine($"Email: {msg}");
void SendSms(string msg) => Console.WriteLine($"SMS: {msg}");

Notify notifier = SendEmail;
notifier += SendSms; // Multicast
notifier("Server is up!");
```

### 6.3 Delegate Enhancements (Lambdas, `Action`, `Func`, `Predicate`)
```csharp
// Action: takes input, returns void
Action<string> log = msg => Console.WriteLine(msg);

// Func: last type parameter is return type
Func<int, int, int> multiply = (a, b) => a * b;

// Predicate: returns bool
Predicate<int> isEven = n => n % 2 == 0;

log($"3 * 4 = {multiply(3, 4)}, Is 4 even? {isEven(4)}");
```

### 6.4 Extension Methods
Add methods to existing types using a `static class`, `static method`, and `this` on the first parameter.

```csharp
public static class StringExtensions
{
    public static bool IsShort(this string text) => text.Length < 5;
}

bool result = "Hi".IsShort(); // true
```

### 6.5 LINQ (Language Integrated Query)
```csharp
var numbers = new List<int> { 1, 2, 3, 4, 5, 6 };

var evenSquares = numbers
    .Where(n => n % 2 == 0)
    .OrderByDescending(n => n)
    .Select(n => n * n)
    .ToList(); // Immediate execution (.ToList() materializes [36, 16, 4])

// Query Syntax (Deferred execution: runs only when iterated)
var query = from n in numbers where n > 3 select n;
```

---

## 7. System, Concurrency & Architecture

### 7.1 File Handling (`System.IO`)
```csharp
string path = Path.Combine("logs", "app.txt");
File.WriteAllText(path, "Hello C#");
string content = File.ReadAllText(path);

// Streaming large files safely
using var reader = new StreamReader(path);
string? line;
while ((line = reader.ReadLine()) != null)
    Console.WriteLine(line);
```

### 7.2 Asynchronous Programming (`async` / `await`)
```csharp
public async Task<string> FetchDataAsync()
{
    await Task.Delay(1000); // Non-blocking wait
    return "Data loaded!";
}

// Calling it
string data = await FetchDataAsync();
```

### 7.3 Memory Management (GC, `IDisposable`, `using`)
- **Garbage Collector (GC)** automatically frees unreferenced managed objects (Gen 0, Gen 1, Gen 2).
- **`IDisposable` + `using`** deterministically releases **unmanaged resources** (files, DB connections, sockets).

```csharp
public class ResourceHolder : IDisposable
{
    public void Dispose()
    {
        Console.WriteLine("Unmanaged resources released.");
    }
}

using (var res = new ResourceHolder())
{
    // Use resource
} // Dispose() is automatically called here
```

---

## 8. SOLID Principles (with Examples)

### 8.1 S — Single Responsibility Principle (SRP)
- **Detail**: A class should have **only one job** and one reason to change. Mixing business logic, database saving, and printing in one class makes it fragile.
- **Real-Time Example**: In an e-commerce app, `InvoiceCalculator` computes totals/taxes, while `InvoicePrinter` handles formatting/printing—changing the receipt layout won't risk breaking tax math.

```csharp
public class InvoiceCalculator
{
    public decimal CalculateTotal(decimal price, decimal tax) => price + tax;
}

public class InvoicePrinter
{
    public void Print(decimal total) => Console.WriteLine($"Total: {total}");
}
```

### 8.2 O — Open/Closed Principle (OCP)
- **Detail**: Classes should be **open for extension, closed for modification**. Add new behavior by creating new classes/implementations rather than editing existing `if/else` chains.
- **Real-Time Example**: In a checkout system, adding a new `FestivalDiscount` or `VipDiscount` implements `IDiscount` without modifying the core `Checkout` class.

```csharp
public interface IDiscount { decimal Apply(decimal amount); }

public class SeasonalDiscount : IDiscount
{
    public decimal Apply(decimal amount) => amount * 0.90m;
}

public class VipDiscount : IDiscount
{
    public decimal Apply(decimal amount) => amount * 0.80m;
}
```

### 8.3 L — Liskov Substitution Principle (LSP)
- **Detail**: A derived (child) class must be **safely substitutable for its base (parent) class** without throwing unexpected errors or breaking the caller's assumptions.
- **Real-Time Example**: In a payment/delivery app, any `Bird` subclass (`Sparrow`, `Penguin`) can be passed to `Move()` without crashing—avoiding a `Fly()` method on `Bird` that `Penguin` would have to throw `NotSupportedException` on.

```csharp
public abstract class Bird
{
    public abstract void Move();
}

public class Sparrow : Bird
{
    public override void Move() => Console.WriteLine("Flying");
}

public class Penguin : Bird
{
    public override void Move() => Console.WriteLine("Swimming");
}
```

### 8.4 I — Interface Segregation Principle (ISP)
- **Detail**: Clients should not be forced to implement methods they don't use. Split large "fat" interfaces into **small, focused interfaces**.
- **Real-Time Example**: In a factory system, `HumanWorker` implements both `IWorkable` and `IEatable`, whereas `RobotWorker` only implements `IWorkable`—it isn't forced to implement `Eat()`.

```csharp
public interface IWorkable { void Work(); }
public interface IEatable { void Eat(); }

public class HumanWorker : IWorkable, IEatable
{
    public void Work() => Console.WriteLine("Working");
    public void Eat() => Console.WriteLine("Eating");
}

public class RobotWorker : IWorkable
{
    public void Work() => Console.WriteLine("Working");
}
```

### 8.5 D — Dependency Inversion Principle (DIP)
- **Detail**: High-level business logic should depend on **abstractions (interfaces)**, not concrete low-level classes. This makes swapping implementations and unit testing easy.
- **Real-Time Example**: `OrderService` depends on `ILogger` instead of `ConsoleLogger` or `FileLogger`—you can switch from console logging to cloud logging without touching `OrderService`.

```csharp
public interface ILogger { void Log(string msg); }
public class ConsoleLogger : ILogger { public void Log(string msg) => Console.WriteLine(msg); }

public class OrderService
{
    private readonly ILogger _logger;
    public OrderService(ILogger logger) => _logger = logger; // Injected abstraction
    public void PlaceOrder() => _logger.Log("Order placed.");
}
```
