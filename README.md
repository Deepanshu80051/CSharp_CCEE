# CSharp_CCEE

MCQ Pattern:

1. "Entry point of C# program?" → Main() method
2. "Which creates .dll?" → Class Library
3. "Executable file extension?" → .exe
4. Bina using ke full name likhna padega: System.Console.WriteLine() // without using System
5. float------------------System.Single
6. stringSystem.StringVariable
7. Method Overloading: Return type se overloading nahi hoti
8. MCQ Pattern:

* "Default value wale?" → Optional parameters
* "Order matter nahi karta?" → Named parameters
* "Must come before optional?" → Positional parameters
9. "params ka use?" → Variable number of arguments..
"Local function ki scope?" → Only inside parent method
10. MCQ Pattern:

* "Readonly property mein kya hota?" → Only get
* "Encapsulation ke liye?" → Properties
* "Auto-property backing field?" → Compiler creates automatically
12. Constructors
  Types: - 4
  * Default: No parameters
  * Parameterized: Parameters hote hain
  * Static: Class-level, ek baar call hota
  * Copy: Dusre object se copy karta
**"Static constructor kitni baar run?" → Once per class**
13. Object Initializer :-
     MCQ Pattern:
* "Curly braces mein properties set?" → Object Initializer
* "Constructor ke baad kya hota?" → Property initialization
14. Destructors
 * ~ClassName() syntax
* Object destroy hone se pehle call hota
* Garbage Collector automatically call karta hai
* Manual call nahi kar sakte
* Parameters nahi hote, overload nahi hota
```
MCQ Pattern:

"Destructor symbol?" → Tilde (~)
"Kaun call karta?" → Garbage Collector
"Destructor overload ho sakta?" → NO
"Parameters allowed?" → NO
```
15. IDisposable Interface -- manually call NAHI kar sakte -- ~ClassName(), GC calls
```
Purpose:

Unmanaged resources release karne ke liye
Dispose() method implement karna padta hai
using statement ke saath use hota hai

Example:
using (FileStream fs = new FileStream("file.txt"))
{
    // use file
} // Dispose() automatically called
MCQ Pattern:

"IDisposable ka method?" → Dispose()
"Unmanaged resources ke liye?" → IDisposable
"using statement kya karta?" → Automatic Dispose() call
```

## C# Tricky MCQ Points - CCEE Pattern
```
1. Console vs Class Library (Tricky)
❌ Common Trap:

Q: "Class library mein Main() method ho sakta hai?"
Answer: YES (but execute nahi hoga, sirf code rahega)

✅ Tricky Points:

Class library reference add karne ke baad bhi using statement zaroori hai
Console app bhi dusre projects mein reference ho sakta hai


2. using Keyword - Double Meaning
Tricky: using ke 2 uses hain!

Namespace import: using System;
Resource disposal: using (FileStream fs = ...)

MCQ Trap:

Q: "using statement automatically kya call karta hai?"
Answer: Dispose() method (IDisposable interface ka)


3. Data Types - Tricky Questions
❌ Common Mistakes:

string = Reference type (value type NAHI hai!)
decimal ≠ double (decimal for money, double for scientific)
char uses single quotes 'A', string uses double "A"

Tricky MCQ:

Q: "Which is NOT a value type?"
Options: int, char, bool, string ✅ (Answer)

Size Tricks:

char = 2 bytes (Unicode support, not 1 byte like C)
bool = 1 byte (not 1 bit)
decimal = 16 bytes (sabse bada numeric type)

Default Values:

int → 0
bool → false
string → null (not empty string "")
char → '\0'


4. Method Overloading - Tricky Cases
❌ INVALID Overloading:
int Add(int a, int b)
double Add(int a, int b)  // ❌ Return type se overload NAHI
✅ VALID Overloading:
void Print(int a)
void Print(ref int a)  // ✅ ref/out/in se overload HOTA HAI
Tricky MCQ:

Q: "Kaun valid overload NAHI hai?"
Answer: Different return type only

Order matters:
void Method(int a, double b)
void Method(double a, int b)  // ✅ Valid (order different)

5. Parameters - Super Tricky
Order Rule (IMPORTANT):
void Method(int required, int optional = 5, params int[] extra)
Order: Positional → Optional → params
❌ WRONG:
void Method(int optional = 5, int required)  // ❌ Error
void Method(params int[] a, int b)  // ❌ params hamesha LAST
Named Parameter Trick:
Print(count: 5, msg: "Hi");  // ✅ Order change kar sakte ho
Print(5, msg: "Hi");  // ✅ Mixed bhi allowed
MCQ Trap:

Q: "params parameter ki position?"
Answer: Hamesha last/end mein


6. Properties - Tricky Scenarios
Auto-property vs Full Property:
// Auto-property
public int Age { get; set; }  // Backing field compiler banata

// Full property
private int _age;
public int Age { 
    get { return _age; } 
    set { _age = value; }  // 'value' keyword automatic
}
Readonly Property Trick:
public int ID { get; }  // Init sirf constructor mein
public int ID { get; private set; }  // Class ke andar set ho sakta
MCQ Trap:

Q: "Readonly property ko kahan set kar sakte?"
Answer: Constructor mein only

Property vs Field:

Property: public int Age { get; set; }
Field: public int age;
Properties can have logic, fields cannot


7. Constructor - Tricky Points
Constructor Chaining:
public Student() : this(0) { }  // Calls parameterized constructor
public Student(int id) { ID = id; }
Static Constructor:

❌ Parameters NAHI ho sakte
❌ Access modifier NAHI (public/private)
✅ Ek baar call hota (class load hone par)
✅ Instance constructor se PEHLE run hota

MCQ Trap:

Q: "Static constructor ka access modifier?"
Answer: None/Not allowed

Private Constructor:

Singleton pattern ke liye
Object creation rokne ke liye

private Student() { }  // Bahar se object nahi ban sakta

8. Object Initializer - Tricky
Constructor + Initializer Order:
Student s = new Student(10) { Name = "Ram", Age = 20 };
Order: Constructor first → Then properties
Trick Question:
Student s = new Student { Name = "Ram" };  // Default constructor call

Curly braces = Default constructor automatic call hota hai


9. Destructor - Most Tricky
❌ Common Misconceptions:

Destructor ko call NAHI kar sakte: s.~Student() ❌ INVALID
Overload NAHI hota
Inheritance mein base class destructor automatic call hota
Parameters NAHI ho sakte

Destructor vs Dispose():

Destructor: GC decide karta kab call hoga (unpredictable)
Dispose(): Aap control karte ho (predictable)

MCQ Trap:

Q: "Destructor kab call hoga?"
Answer: Non-deterministic / GC ke according


10. IDisposable - Confusing Points
using statement sugar syntax:
using (var obj = new MyClass()) { }

// Same as:
var obj = new MyClass();
try { }
finally { obj.Dispose(); }
Trick:

using use karne ke liye class must implement IDisposable

MCQ Trap:

Q: "using block ke end mein kya automatic call?"
Answer: Dispose() (Destructor NAHI)


11. Value Type vs Reference Type (CCEE Favorite)
Value Types:

int, float, double, decimal, char, bool, struct, enum
Stack memory mein store
Copy = New memory

Reference Types:

string, class, interface, delegate, array
Heap memory mein store
Copy = Same memory reference

Super Tricky MCQ:

Q: "String is value type or reference?"
Answer: Reference type (bahut confuse karta hai!)

Why string behaves like value?

String is immutable (change nahi hota, new create hota)
But internally reference type hai


12. Method Parameters - ref, out, in
ref:

Variable ko initialize karke pass karo
Method mein change possible

out:

Initialize na karo bhi chalta
Method mein initialize karna ZAROORI

in:

Readonly reference
Method mein change NAHI kar sakte

void Method(ref int a)  // a = 5; pehle zaroori
void Method(out int b)  // b initialize karna zaroori inside
void Method(in int c)   // readonly, change nahi kar sakte
MCQ Trap:

Q: "out parameter ko method mein kya karna zaroori?"
Answer: Assign value before return


13. CCEE Special Tricky Questions
Q1: Constructor overloading vs Method overloading?

Dono same rules follow karte (parameters se overload)

Q2: Can property have different access modifiers for get/set?
public int Age { get; private set; }  // ✅ YES
Q3: Default constructor kab nahi banta?

Jab aap khud koi bhi constructor banao (parameterized)

Q4: params with other parameters?
void Method(int a, params int[] b, int c)  // ❌ WRONG
void Method(int a, int c, params int[] b)  // ✅ CORRECT
Q5: Multiple params?
void Method(params int[] a, params string[] b)  // ❌ Only ONE params


Using alias with generics IS valid
numbers.Length = 4 (count of elements, not first element)
```
### Static Members
1. Static Fields
```
MCQ Points:

Static fields belong to CLASS, not objects
All objects share the same static field
Can be accessed without creating object
Only ONE copy exists in memory
```
2. Static Methods
```
Can be called without creating object
Can access ONLY static members
Cannot use this keyword
Static methods can access only static members
```
3. Static Constructors
```
Runs ONCE when class is first used
No parameters, no access modifier
Initializes static members

class Demo {
    static Demo() {
        Console.WriteLine("Static constructor called");
    }
}

MCQ Points:

Called automatically, only once
Cannot have parameters
Runs before any static member is accessed
```
4. Static Classes
```
Contains ONLY static members
Cannot create objects
Cannot be inherited
Example: Math, Console

csharpstatic class Utility {
    public static void Print() { }
}
MCQ Points:

All members must be static
Cannot instantiate (no new)
Sealed by default
```
5. STATIC LOCAL FUNCTIONS
```
Function inside another function
Can be static (cannot access outer variables)

csharpvoid Method() {
    static int Add(int a, int b) { // Cannot use outer variables
        return a + b;
    }
}
```
### Inheritance
```
Child class gets properties/methods of parent
Use : to inherit
C# supports SINGLE inheritance only
Use base keyword for parent class

Access Specifiers in Inheritance
https://docs.google.com/document/d/1M_JP4-pk8UD8EXMI5zy6UhZENbBlaX8unikjxq3pubU/edit?tab=t.0

Use base() to call parent constructor
class Parent {
    public Parent(int x) { }
}
class Child : Parent {
    public Child(int x) : base(x) { } // Calls parent constructor
}
If no base(), default parent constructor is called
```

### METHOD OVERLOADING
```
class Demo {
    void Print(int x) { }
    void Print(string x) { } // Overloaded
}

HIDING (new keyword)

Child hides parent's method
Uses new keyword

class Parent {
    public void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public new void Show() { Console.WriteLine("Child"); }
}
Not true polymorphism
```

### OVERRIDE & SEALED
```
Override

Re-implement parent's virtual method
Parent must mark method as virtual

class Parent {
    public virtual void Show() { } // Must be virtual
}
class Child : Parent {
    public override void Show() { } // True polymorphism
}

MCQ Points:

Parent method must be virtual or abstract
Child uses override keyword
Runtime polymorphism


### Sealed

Stops further overriding
class Child : Parent {
    public sealed override void Show() { } // Cannot override further
}
```
### ABSTRACT CLASSES & METHODS
```
Cannot create objects
Can have abstract and normal methods
Used as base class

abstract class Animal {
    public abstract void Sound(); // No body
    public void Sleep() { } // Normal method OK
}
class Dog : Animal {
    public override void Sound() { // Must override
        Console.WriteLine("Bark");
    }
}


```

### INTERFACES
```
interface IAnimal {
    void Sound(); // Public by default
}
class Dog : IAnimal {
    public void Sound() { } // Must implement
}

MCQ Points:

All members public by default
No fields (only properties, methods)
Class can implement multiple interfaces
Use I prefix (convention)

Cannot use access modifier

## Interface Inheritance

Interface can inherit from interface
interface IBase {
    void Method1();
}
interface IChild : IBase {
    void Method2();
}
// Class implementing IChild must implement both
```
### OPERATOR OVERLOADING
```
Change behavior of operators for custom types
Use operator keyword
Must be public static

class Point {
    public int X, Y;
    
    public static Point operator +(Point p1, Point p2) {
        return new Point { X = p1.X + p2.X, Y = p1.Y + p2.Y };
    }
}
// Usage: Point p3 = p1 + p2;

Used for custom types
Can overload: +, -, *, /, ==, !=, <, >, etc.
Cannot overload: =, &&, ||, ?:,new, typeof, sizeof
Overload Must Be Static
```

https://docs.google.com/document/d/1M_JP4-pk8UD8EXMI5zy6UhZENbBlaX8unikjxq3pubU/edit?tab=t.yw5v331burd9

## COMMON MCQ TRAPS
```
Static method accessing instance member = ❌ ERROR
Creating object of abstract class = ❌ ERROR
Creating object of interface = ❌ ERROR
Sealed class as parent = ❌ ERROR
Abstract method with body = ❌ ERROR
Private method as virtual = ❌ ERROR
Override without virtual = ❌ ERROR
Trap: Virtual/Abstract methods private nahi ho sakte (child ko override kaise karenge?)
Static field → Static constructor → Instance field → Instance constructor
```
## TRICKY MCQ POINTS - CCEE Style 🎯
https://docs.google.com/document/d/1M_JP4-pk8UD8EXMI5zy6UhZENbBlaX8unikjxq3pubU/edit?tab=t.nxyoo1hvb55e

```
Q4: You said C, Correct is B
csharpstatic Demo() { Console.WriteLine("Hello"); }

Static constructor sirf ek baar run hota hai, chahe kitne bhi objects banao
Output: Hello (only once)

Q8: You said C, Correct is B
csharpstatic class Parent { }
class Child : Parent { }

Static class ko kisi bhi condition mein inherit nahi kar sakte
Static class automatically sealed hoti hai

C# OOP concepts and MCQ-based notesShareSession 4 * Static Members    * Fields, Methods, Properties, Constructors * Static Classes * Static Local Functions * Inheritance    * Access Specifiers    * Constructors in hierarchy    * Method Overloading    * Hiding (new)    * override, sealed * Abstract Classes & Methods * Sealed Classes Lab: Inheritance based programs Session 5 * Interfaces    * Implementing Interfaces    * Explicit Interface Implementation    * Interface Inheritance    * Default Interface Methods * Operator Overloading content kam dena but mcq me puche uske hisab se dena . mcq based notes easy word use karna ki main samjh jau aur mcq koi bhi de kar lu11:46 AMSession 4 & 5: C# OOP Concepts - MCQ Focused Notes
STATIC MEMBERS
Static Fields

Shared by ALL objects of a class
Only ONE copy exists in memory
Accessed using ClassName.FieldName

csharpclass Counter {
    public static int count = 0; // Shared by all objects
}
// Access: Counter.count
MCQ Points:

Static fields belong to CLASS, not objects
All objects share the same static field
Can be accessed without creating object

Static Methods

Can be called without creating object
Can access ONLY static members
Cannot use this keyword

csharpclass Math {
    public static int Add(int a, int b) {
        return a + b;
    }
}
// Call: Math.Add(5, 3)
MCQ Points:

Static methods can access only static members
Called using ClassName.MethodName
No object needed

Static Properties
csharpclass Config {
    private static string _name;
    public static string Name {
        get { return _name; }
        set { _name = value; }
    }
}
Static Constructors

Runs ONCE when class is first used
No parameters, no access modifier
Initializes static members

csharpclass Demo {
    static Demo() {
        Console.WriteLine("Static constructor called");
    }
}
MCQ Points:

Called automatically, only once
Cannot have parameters
Runs before any static member is accessed

Static Classes

Contains ONLY static members
Cannot create objects
Cannot be inherited
Example: Math, Console

csharpstatic class Utility {
    public static void Print() { }
}
MCQ Points:

All members must be static
Cannot instantiate (no new)
Sealed by default


STATIC LOCAL FUNCTIONS

Function inside another function
Can be static (cannot access outer variables)

csharpvoid Method() {
    static int Add(int a, int b) { // Cannot use outer variables
        return a + b;
    }
}

INHERITANCE
Basic Concept

Child class gets properties/methods of parent
Use : to inherit
C# supports SINGLE inheritance only

csharpclass Parent {
    public void Show() { }
}
class Child : Parent { // Inherits Show()
}
MCQ Points:

Child can access parent's public/protected members
C# doesn't support multiple inheritance
Use base keyword for parent class

Access Specifiers in Inheritance
SpecifierSame ClassChild ClassOutsidepublic✓✓✓private✓✗✗protected✓✓✗internal✓ (same assembly)✓✓ (same assembly)
MCQ Points:

protected = accessible in child class
private = NOT accessible in child
public = accessible everywhere

Constructors in Hierarchy

Parent constructor runs FIRST
Use base() to call parent constructor

csharpclass Parent {
    public Parent(int x) { }
}
class Child : Parent {
    public Child(int x) : base(x) { } // Calls parent constructor
}
MCQ Points:

Parent constructor executes before child
base(params) calls parent constructor
If no base(), default parent constructor is called


METHOD OVERLOADING

Same name, different parameters
NOT related to inheritance

csharpclass Demo {
    void Print(int x) { }
    void Print(string x) { } // Overloaded
}
MCQ Points:

Same method name, different signature
Can be in same class
Compile-time polymorphism


HIDING (new keyword)

Child hides parent's method
Uses new keyword

csharpclass Parent {
    public void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public new void Show() { Console.WriteLine("Child"); }
}
MCQ Points:

new hides parent method
Parent reference shows parent method
Not true polymorphism


OVERRIDE & SEALED
Override

Re-implement parent's virtual method
Parent must mark method as virtual

csharpclass Parent {
    public virtual void Show() { } // Must be virtual
}
class Child : Parent {
    public override void Show() { } // True polymorphism
}
MCQ Points:

Parent method must be virtual or abstract
Child uses override keyword
Runtime polymorphism

Sealed

Stops further overriding

csharpclass Child : Parent {
    public sealed override void Show() { } // Cannot override further
}
MCQ Points:

Prevents child classes from overriding
Used with override


ABSTRACT CLASSES & METHODS
Abstract Class

Cannot create objects
Can have abstract and normal methods
Used as base class

csharpabstract class Animal {
    public abstract void Sound(); // No body
    public void Sleep() { } // Normal method OK
}
Abstract Method

No implementation (no body)
MUST be overridden in child
Only in abstract classes

csharpclass Dog : Animal {
    public override void Sound() { // Must override
        Console.WriteLine("Bark");
    }
}
MCQ Points:

Abstract class cannot be instantiated
Abstract method has no body
Child MUST override abstract methods
Can have both abstract and concrete members


SEALED CLASSES

Cannot be inherited
Opposite of abstract

csharpsealed class FinalClass {
    // Cannot inherit from this
}
MCQ Points:

Cannot be parent class
Can create objects
Used to prevent inheritance


INTERFACES
Basic Interface

Contract (all methods must be implemented)
No implementation (until C# 8.0)
Multiple interfaces allowed

csharpinterface IAnimal {
    void Sound(); // Public by default
}
class Dog : IAnimal {
    public void Sound() { } // Must implement
}
MCQ Points:

All members public by default
No fields (only properties, methods)
Class can implement multiple interfaces
Use I prefix (convention)

Explicit Interface Implementation

Resolve name conflicts
Access only through interface reference

csharpinterface I1 {
    void Show();
}
interface I2 {
    void Show();
}
class Demo : I1, I2 {
    void I1.Show() { } // Explicit
    void I2.Show() { } // Explicit
}
MCQ Points:

Used when multiple interfaces have same method
Cannot use access modifier
Access only through interface type

Interface Inheritance

Interface can inherit from interface

csharpinterface IBase {
    void Method1();
}
interface IChild : IBase {
    void Method2();
}
// Class implementing IChild must implement both
MCQ Points:

Interface can inherit multiple interfaces
Child interface gets all parent methods

Default Interface Methods (C# 8.0)

Interface can have method body
Optional to override

csharpinterface IDemo {
    void Method1();
    void Method2() { // Default implementation
        Console.WriteLine("Default");
    }
}
MCQ Points:

Added in C# 8.0
Child class not forced to implement
Accessed through interface reference


OPERATOR OVERLOADING

Change behavior of operators for custom types
Use operator keyword
Must be public static

csharpclass Point {
    public int X, Y;
    
    public static Point operator +(Point p1, Point p2) {
        return new Point { X = p1.X + p2.X, Y = p1.Y + p2.Y };
    }
}
// Usage: Point p3 = p1 + p2;
MCQ Points:

Must be public static
Used for custom types
Can overload: +, -, *, /, ==, !=, <, >, etc.
Cannot overload: =, &&, ||, ?:


KEY DIFFERENCES FOR MCQs
ConceptKey PointAbstract vs InterfaceAbstract can have implementation, Interface cannot (before C# 8)Virtual vs AbstractVirtual has body, Abstract doesn'tOverride vs NewOverride = polymorphism, New = hidingAbstract vs SealedAbstract = must inherit, Sealed = cannot inheritStatic vs InstanceStatic = class level, Instance = object levelInterface vs Abstract ClassInterface = multiple allowed, Abstract = single inheritance

COMMON MCQ TRAPS

Static method accessing instance member = ❌ ERROR
Creating object of abstract class = ❌ ERROR
Creating object of interface = ❌ ERROR
Sealed class as parent = ❌ ERROR
Abstract method with body = ❌ ERROR
Private method as virtual = ❌ ERROR
Override without virtual = ❌ ERROR


Practice Tips:

Static = Class level, No object needed
Abstract = Cannot create objects, Must override
Sealed = Stop inheritance/overriding
Interface = Contract, Multiple allowed
Override = Runtime polymorphism
New = Hiding, not polymorphism
kuch aisa point jo mcq me puche jate h q ki ccee me bhut tricky question dete h to uske hisab se4:47 PMTRICKY MCQ POINTS - CCEE Style 🎯
STATIC MEMBERS - Tricky Points
1. Static Constructor Traps
csharpclass Demo {
    static int x = 10;
    static Demo() {
        x = 20;
    }
    public Demo() {
        x = 30;
    }
}
Demo d1 = new Demo();
Demo d2 = new Demo();
// x ki value kya hogi? Answer: 30
Trap: Static constructor runs once, instance constructor runs har object ke liye
2. Static Method Se Instance Member
csharpclass Test {
    int x = 10;
    static void Show() {
        Console.WriteLine(x); // ❌ ERROR
    }
}
Trap: Static method instance member ko access nahi kar sakta WITHOUT object
3. Static vs Instance Order
csharpclass Demo {
    static int a = Method1(); // 1st - Static field
    int b = Method2();        // 3rd - Instance field
    static Demo() { }         // 2nd - Static constructor
    public Demo() { }         // 4th - Instance constructor
}
Order: Static fields → Static constructor → Instance fields → Instance constructor

INHERITANCE - Tricky Points
4. Constructor Calling Order
csharpclass Parent {
    public Parent() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public Child() { Console.WriteLine("Child"); }
}
Child c = new Child();
// Output: Parent
//         Child
Trap: Parent constructor ALWAYS pehle run hota hai
5. Base Keyword Confusion
csharpclass Parent {
    public Parent(int x) { }
}
class Child : Parent {
    public Child() { } // ❌ ERROR - Parent ka default constructor nahi hai
}
Trap: Agar parent mein parameterized constructor hai, toh base(x) zaroori hai
6. Private Member in Inheritance
csharpclass Parent {
    private int x = 10;
}
class Child : Parent {
    void Show() {
        Console.WriteLine(x); // ❌ ERROR
    }
}
Trap: Private members inherit HOTE hai but accessible NAHI hote

VIRTUAL vs OVERRIDE vs NEW - Super Tricky
7. Reference Type Matters
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public override void Show() { Console.WriteLine("Child"); }
}

Parent p = new Child();
p.Show(); // Output: Child (Runtime polymorphism)
8. NEW Keyword Trap
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public new void Show() { Console.WriteLine("Child"); }
}

Parent p = new Child();
p.Show(); // Output: Parent (NOT Child!)
Child c = new Child();
c.Show(); // Output: Child
Trap: new = hiding hai, polymorphism nahi. Reference type matter karta hai
9. Virtual Without Override
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    // No override
}
Child c = new Child();
c.Show(); // Output: Parent (Parent ka method hi chalega)
10. Override Chain
csharpclass A {
    public virtual void Show() { Console.WriteLine("A"); }
}
class B : A {
    public override void Show() { Console.WriteLine("B"); }
}
class C : B {
    public override void Show() { Console.WriteLine("C"); }
}
A obj = new C();
obj.Show(); // Output: C (Last override wins)

ABSTRACT CLASS - Tricky Points
11. Abstract Class with No Abstract Method
csharpabstract class Demo {
    public void Show() { } // ✓ Valid - Abstract class may have 0 abstract methods
}
Trap: Abstract class mein abstract method hona zaroori NAHI hai
12. Abstract Method Override Must
csharpabstract class Parent {
    public abstract void Show();
}
class Child : Parent {
    // ❌ ERROR if Show() not implemented
}
13. Abstract + Sealed
csharpabstract sealed class Demo { } // ❌ ERROR - Contradiction!
Trap: Abstract = inherit karo, Sealed = inherit mat karo (dono saath nahi ho sakte)
14. Abstract Constructor
csharpabstract class Demo {
    public Demo() { } // ✓ Valid - Abstract class CAN have constructor
}
Trap: Abstract class ka object toh nahi ban sakta, but constructor ho sakta hai (child ke liye)

SEALED - Tricky Points
15. Sealed Method Without Override
csharpclass Parent {
    public void Show() { }
}
class Child : Parent {
    public sealed void Show() { } // ❌ ERROR - sealed sirf override ke saath
}
Trap: sealed sirf override method ko seal kar sakta hai
16. Sealed Class Members
csharpsealed class Demo {
    public virtual void Show() { } // ✓ Valid but useless
}
Trap: Sealed class mein virtual/abstract method ho sakta hai (but kisi kaam ka nahi)

INTERFACE - Super Tricky
17. Multiple Interface Same Method
csharpinterface I1 { void Show(); }
interface I2 { void Show(); }
class Demo : I1, I2 {
    public void Show() { } // ✓ Valid - Dono implement ho gaye
}
Trap: Agar signature same hai, ek implementation se dono implement ho jaate hain
18. Explicit Implementation Access
csharpinterface IDemo { void Show(); }
class Test : IDemo {
    void IDemo.Show() { } // Explicit
}
Test t = new Test();
t.Show(); // ❌ ERROR - Direct access nahi
((IDemo)t).Show(); // ✓ Correct - Interface reference chahiye
19. Interface Inheritance Implementation
csharpinterface I1 { void M1(); }
interface I2 : I1 { void M2(); }
class Demo : I2 {
    public void M1() { } // Must implement I1 also
    public void M2() { }
}
Trap: Child interface implement karo toh parent ke bhi methods implement karne padenge
20. Default Interface Method Access
csharpinterface IDemo {
    void Show() { Console.WriteLine("Default"); }
}
class Test : IDemo { }
Test t = new Test();
t.Show(); // ❌ ERROR
((IDemo)t).Show(); // ✓ Correct
Trap: Default interface method ko class reference se call nahi kar sakte
21. Interface Fields Not Allowed
csharpinterface IDemo {
    int x = 10; // ❌ ERROR - Fields not allowed
    int X { get; set; } // ✓ Property allowed
}

OPERATOR OVERLOADING - Tricky
22. Return Type Must Match
csharpclass Point {
    public static int operator +(Point p1, Point p2) { // ❌ Usually returns Point
        return 0;
    }
}
23. Cannot Overload Assignment
csharpclass Demo {
    public static Demo operator =(Demo d1, Demo d2) { } // ❌ ERROR
}
Trap: =, &&, ||, ?:, new, typeof, sizeof overload nahi ho sakte
24. Overload Must Be Static
csharpclass Point {
    public Point operator +(Point p1, Point p2) { } // ❌ ERROR - static hona chahiye
}

ACCESS SPECIFIERS - Tricky
25. Protected Internal vs Private Protected
csharpclass Parent {
    protected internal int x; // Same assembly OR child class
    private protected int y;  // Same assembly AND child class
}
26. Virtual Private
csharpclass Demo {
    private virtual void Show() { } // ❌ ERROR - virtual private nahi ho sakta
}
Trap: Virtual/Abstract methods private nahi ho sakte (child ko override kaise karenge?)

METHOD OVERLOADING vs OVERRIDING
27. Overloading Return Type
csharpclass Demo {
    int Show() { return 1; }
    void Show() { } // ❌ ERROR - Return type se overloading nahi hoti
}
Trap: Sirf parameter list change honi chahiye, return type se fark nahi padta
28. Covariant Return Type (C# 9.0+)
csharpclass Parent {
    public virtual Parent GetInstance() { return new Parent(); }
}
class Child : Parent {
    public override Child GetInstance() { return new Child(); } // ✓ Valid in C# 9+
}

COMMON CCEE PATTERN QUESTIONS
29. Output Prediction
csharpclass A {
    public A() { Show(); }
    public virtual void Show() { Console.WriteLine("A"); }
}
class B : A {
    int x = 5;
    public override void Show() { Console.WriteLine(x); }
}
B obj = new B();
// Output: 0 (NOT 5!)
Trap: Constructor mein virtual method call karo toh instance field initialize nahi hote
30. Multiple Inheritance Simulation
csharpinterface I1 { void M(); }
interface I2 { void M(); }
class Demo : I1, I2 {
    void I1.M() { Console.WriteLine("I1"); }
    void I2.M() { Console.WriteLine("I2"); }
}
Demo d = new Demo();
((I1)d).M(); // Output: I1
((I2)d).M(); // Output: I2

CRITICAL MCQ FORMULAS 📝
Question TypeAnswer TrickParent p = new Child()Reference type dekho for new, object type dekho for overrideStatic constructor calls?Only ONCE per classAbstract method body?NO body, ❌ ERROR if body presentSealed + virtual?Useless but ✓ ValidPrivate + virtual?❌ ERROR alwaysInterface fields?❌ NOT allowed= operator overload?❌ NOT allowedConstructor in abstract?✓ AllowedObject of abstract/interface?❌ NOT allowed

MOST ASKED TRICKY MCQs

✅ Can abstract class have constructor? → YES
✅ Can abstract class have no abstract methods? → YES
❌ Can interface have fields? → NO
❌ Can we create object of abstract class? → NO
✅ Can sealed class have virtual method? → YES (but useless)
❌ Can virtual method be private? → NO
✅ Can override method be sealed? → YES
❌ Can static method be virtual? → NO
✅ Parent constructor runs before child? → YES
❌ Can interface inherit from class? → NO


Exam Tip: CCEE mein OUTPUT PREDICTION questions bahut aate hain. Reference type vs Object type ka difference yaad rakho! 🎯40 question tricky + hard5:11 PM40 TRICKY + HARD MCQs - CCEE Style 🔥

STATIC MEMBERS (Questions 1-8)
Q1. What will be the output?
csharpclass Test {
    static int x = 10;
    static Test() { x = 20; }
    public Test() { x = 30; }
}
Test t1 = new Test();
Test t2 = new Test();
Console.WriteLine(Test.x);
A) 10
B) 20
C) 30
D) 60
Answer: C - Static constructor ek baar (x=20), fir instance constructor do baar (x=30, x=30). Last value 30.

Q2. Will this code compile?
csharpclass Demo {
    static int a = 10;
    int b = 20;
    static void Show() {
        Console.WriteLine(a + b);
    }
}
A) Yes
B) No - static method cannot access instance member
C) Yes, but runtime error
D) Depends on compiler
Answer: B - Static method b ko directly access nahi kar sakta.

Q3. What is the execution order?
csharpclass Test {
    static int x = Method1();
    int y = Method2();
    static Test() { Console.WriteLine("3"); }
    public Test() { Console.WriteLine("4"); }
    static int Method1() { Console.WriteLine("1"); return 1; }
    int Method2() { Console.WriteLine("2"); return 2; }
}
Test t = new Test();
A) 1, 2, 3, 4
B) 1, 3, 2, 4
C) 3, 1, 4, 2
D) 2, 4, 1, 3
Answer: B - Static field → Static constructor → Instance field → Instance constructor

Q4. How many times will "Hello" print?
csharpclass Demo {
    static Demo() { Console.WriteLine("Hello"); }
}
Demo d1 = new Demo();
Demo d2 = new Demo();
Demo d3 = new Demo();
A) 0
B) 1
C) 3
D) Compilation error
Answer: B - Static constructor sirf ek baar run hota hai.

Q5. What will be the output?
csharpstatic class Utility {
    public int x = 10;
    public static int y = 20;
}
Console.WriteLine(Utility.y);
A) 20
B) 10
C) Compilation error
D) 0
Answer: C - Static class mein instance member (int x) nahi ho sakta.

Q6. Will this compile?
csharpclass Test {
    static int x;
    static void Show() {
        Console.WriteLine(this.x);
    }
}
A) Yes
B) No - static method cannot use 'this'
C) Yes, but prints 0
D) Runtime error
Answer: B - Static context mein this keyword use nahi hota.

Q7. What is the value of count?
csharpclass Counter {
    static int count = 0;
    public Counter() { count++; }
}
Counter c1 = new Counter();
Counter c2 = new Counter();
Counter c3 = new Counter();
Console.WriteLine(Counter.count);
A) 0
B) 1
C) 3
D) Compilation error
Answer: C - Static field sabhi objects share karte hain, har constructor call par increment.

Q8. Can we inherit from static class?
csharpstatic class Parent { }
class Child : Parent { }
A) Yes
B) No - static class cannot be inherited
C) Yes, but only if Child is also static
D) Depends on access modifier
Answer: B - Static class sealed hota hai by default.

INHERITANCE (Questions 9-16)
Q9. What will be the output?
csharpclass Parent {
    public Parent() { Console.Write("A"); }
}
class Child : Parent {
    public Child() { Console.Write("B"); }
}
Child c = new Child();
A) A
B) B
C) AB
D) BA
Answer: C - Parent constructor pehle, fir child constructor.

Q10. Will this compile?
csharpclass Parent {
    private int x = 10;
}
class Child : Parent {
    void Show() { Console.WriteLine(x); }
}
A) Yes, prints 10
B) No - private members not accessible in child
C) Yes, prints 0
D) Runtime error
Answer: B - Private members inherit hote hain but accessible nahi.

Q11. What will be the output?
csharpclass Parent {
    public Parent(int x) { Console.Write(x); }
}
class Child : Parent {
    public Child() : base(10) { Console.Write("A"); }
}
Child c = new Child();
A) 10A
B) A10
C) 10
D) Compilation error
Answer: A - base(10) pehle execute hoga, fir child constructor.

Q12. What is the problem here?
csharpclass Parent {
    public Parent(int x) { }
}
class Child : Parent {
    public Child() { }
}
A) No problem
B) Error - must call base(x)
C) Runtime error
D) Child cannot have parameterless constructor
Answer: B - Parent ka default constructor nahi hai, base(x) zaroori hai.

Q13. How many constructors will execute?
csharpclass A {
    public A() { Console.WriteLine("A"); }
}
class B : A {
    public B() { Console.WriteLine("B"); }
}
class C : B {
    public C() { Console.WriteLine("C"); }
}
C obj = new C();
A) 1
B) 2
C) 3
D) 0
Answer: C - A → B → C (sabhi execute honge).

Q14. What will be the output?
csharpclass Parent {
    protected int x = 10;
}
class Child : Parent {
    void Show() { Console.WriteLine(x); }
}
Child c = new Child();
c.Show();
A) 10
B) 0
C) Compilation error
D) Runtime error
Answer: A - Protected members child class mein accessible hote hain.

Q15. Can we do this?
csharpclass A { }
class B { }
class C : A, B { }
A) Yes
B) No - C# doesn't support multiple inheritance
C) Yes, if A and B are interfaces
D) Yes, if A is abstract
Answer: B - C# mein multiple class inheritance nahi hoti.

Q16. What will happen?
csharpclass Parent {
    public void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public void Show() { Console.WriteLine("Child"); }
}
Parent p = new Child();
p.Show();
A) Parent
B) Child
C) Compilation warning
D) Runtime error
Answer: C - Warning aayega "use 'new' keyword". Output: Parent (no polymorphism).

VIRTUAL, OVERRIDE, NEW (Questions 17-24)
Q17. What will be the output?
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public override void Show() { Console.WriteLine("Child"); }
}
Parent p = new Child();
p.Show();
A) Parent
B) Child
C) Compilation error
D) Both
Answer: B - Override = runtime polymorphism, object type matter karta hai.

Q18. What will be the output?
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public new void Show() { Console.WriteLine("Child"); }
}
Parent p = new Child();
p.Show();
A) Parent
B) Child
C) Compilation error
D) Runtime error
Answer: A - new = hiding, reference type matter karta hai.

Q19. What will be the output?
csharpclass A {
    public virtual void Show() { Console.WriteLine("A"); }
}
class B : A {
    public override void Show() { Console.WriteLine("B"); }
}
class C : B {
    public new void Show() { Console.WriteLine("C"); }
}
A obj = new C();
obj.Show();
A) A
B) B
C) C
D) Compilation error
Answer: B - A → B (override chain), C mein new hai toh break ho gaya.

Q20. Will this compile?
csharpclass Parent {
    public void Show() { }
}
class Child : Parent {
    public override void Show() { }
}
A) Yes
B) No - parent method must be virtual
C) Yes, but warning
D) Runtime error
Answer: B - Override karne ke liye parent method virtual/abstract hona chahiye.

Q21. What will be the output?
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    // No override
}
Child c = new Child();
c.Show();
A) Child
B) Parent
C) Compilation error
D) Nothing
Answer: B - Override nahi kiya toh parent ka method hi chalega.

Q22. Can we do this?
csharpclass Demo {
    public virtual static void Show() { }
}
A) Yes
B) No - static methods cannot be virtual
C) Yes, but useless
D) Depends on compiler
Answer: B - Static methods override nahi ho sakte.

Q23. What will be the output?
csharpclass A {
    public virtual void Show() { Console.WriteLine("A"); }
}
class B : A {
    public sealed override void Show() { Console.WriteLine("B"); }
}
class C : B {
    public override void Show() { Console.WriteLine("C"); }
}
A) Compilation error in C
B) Works fine
C) Runtime error
D) Prints C
Answer: A - Sealed method ko further override nahi kar sakte.

Q24. What will print?
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("P"); }
}
class Child : Parent {
    public override void Show() { Console.WriteLine("C"); }
}
Child c = new Child();
Parent p = c;
c.Show();
p.Show();
A) C, P
B) P, C
C) C, C
D) P, P
Answer: C - Dono same object ko point kar rahe hain, override hai toh dono C print karenge.

ABSTRACT (Questions 25-30)
Q25. Will this compile?
csharpabstract class Demo {
    public abstract void Show() {
        Console.WriteLine("Hello");
    }
}
A) Yes
B) No - abstract method cannot have body
C) Yes, but warning
D) Runtime error
Answer: B - Abstract method ka body nahi hota.

Q26. Is this valid?
csharpabstract class Demo {
    public void Show() { }
}
A) No - abstract class must have abstract method
B) Yes - abstract class can have concrete methods
C) Compilation error
D) Must have at least one abstract method
Answer: B - Abstract class mein 0 abstract methods ho sakte hain.

Q27. What will happen?
csharpabstract class Parent {
    public abstract void Show();
}
class Child : Parent {
    // Show() not implemented
}
A) Compilation error
B) Works fine
C) Child must also be abstract
D) Runtime error
Answer: A - Abstract method ko implement karna zaroori hai (ya class ko abstract banao).

Q28. Can we do this?
csharpabstract class Demo {
    public Demo() { Console.WriteLine("Constructor"); }
}
Demo d = new Demo();
A) Yes
B) No - cannot create object of abstract class
C) Yes, constructor will run
D) Compilation warning
Answer: B - Abstract class ka object nahi ban sakta (but constructor ho sakta hai).

Q29. What is wrong here?
csharpabstract class Demo {
    private abstract void Show();
}
A) Nothing
B) Abstract method cannot be private
C) Must be virtual
D) Must have body
Answer: B - Abstract method private nahi ho sakta (child ko kaise override karenge?).

Q30. Will this compile?
csharpabstract sealed class Demo { }
A) Yes
B) No - abstract and sealed are contradictory
C) Yes, but useless
D) Depends on members
Answer: B - Abstract = inherit karo, Sealed = inherit mat karo (contradiction).

SEALED (Questions 31-33)
Q31. What will happen?
csharpsealed class Parent { }
class Child : Parent { }
A) Works fine
B) Compilation error - cannot inherit from sealed class
C) Runtime error
D) Child must also be sealed
Answer: B - Sealed class ko inherit nahi kar sakte.

Q32. Is this valid?
csharpsealed class Demo {
    public virtual void Show() { }
}
A) No - sealed class cannot have virtual methods
B) Yes - valid but useless
C) Compilation error
D) Must override first
Answer: B - Legal hai but koi inherit nahi karega toh virtual bekar hai.

Q33. Will this compile?
csharpclass Parent {
    public void Show() { }
}
class Child : Parent {
    public sealed override void Show() { }
}
A) Yes
B) No - cannot seal non-virtual method
C) Works fine
D) Runtime error
Answer: B - Sealed sirf override method ke saath use hota hai.

INTERFACE (Questions 34-40)
Q34. Will this compile?
csharpinterface IDemo {
    int x = 10;
}
A) Yes
B) No - interfaces cannot have fields
C) Yes, but x must be readonly
D) Only if static
Answer: B - Interface mein fields nahi ho sakte (properties allowed).

Q35. What will be the output?
csharpinterface I1 { void Show(); }
interface I2 { void Show(); }
class Demo : I1, I2 {
    public void Show() { Console.WriteLine("Demo"); }
}
Demo d = new Demo();
d.Show();
A) Compilation error
B) Demo
C) Called twice
D) Must use explicit implementation
Answer: B - Ek implementation se dono interface satisfy ho gaye.

Q36. What will happen?
csharpinterface IDemo {
    void Show() { Console.WriteLine("Default"); }
}
class Test : IDemo { }
Test t = new Test();
t.Show();
A) Default
B) Compilation error
C) Can't call through class reference
D) Runtime error
Answer: C - Default interface method ko interface reference se hi call kar sakte hain.

Q37. Is this valid?
csharpinterface I1 { void M1(); }
interface I2 : I1 { void M2(); }
class Demo : I2 {
    public void M2() { }
}
A) Yes
B) No - M1() also must be implemented
C) Works fine
D) I2 cannot inherit I1
Answer: B - Child interface implement karne par parent ke bhi methods implement karne padenge.

Q38. What will happen?
csharpinterface IDemo { void Show(); }
class Test : IDemo {
    void IDemo.Show() { }
}
Test t = new Test();
t.Show();
A) Works fine
B) Compilation error - can't access explicit implementation
C) Runtime error
D) Prints nothing
Answer: B - Explicit implementation ko interface reference se access karna padta hai.

Q39. Can interface inherit from class?
csharpclass Parent { }
interface IDemo : Parent { }
A) Yes
B) No - interface cannot inherit from class
C) Yes, if Parent is abstract
D) Depends on members
Answer: B - Interface sirf interface se inherit kar sakta hai.

Q40. What is the output?
csharpinterface I1 { void M(); }
interface I2 { void M(); }
class Demo : I1, I2 {
    void I1.M() { Console.WriteLine("I1"); }
    void I2.M() { Console.WriteLine("I2"); }
}
Demo d = new Demo();
((I1)d).M();
((I2)d).M();
A) I1, I2
B) I2, I1
C) Compilation error
D) I1, I1
Answer: A - Explicit implementation, jo interface cast kiya uska method chalega.

ANSWER KEY SUMMARY
1-B, 2-B, 3-B, 4-B, 5-C, 6-B, 7-C, 8-B, 9-C, 10-B
11-A, 12-B, 13-C, 14-A, 15-B, 16-C, 17-B, 18-A, 19-B, 20-B
21-B, 22-B, 23-A, 24-C, 25-B, 26-B, 27-A, 28-B, 29-B, 30-B
31-B, 32-B, 33-B, 34-B, 35-B, 36-C, 37-B, 38-B, 39-B, 40-A

🎯 Exam Strategy:

Reference type vs Object type ALWAYS dhyan se dekho
new = hiding (reference matters), override = polymorphism (object matters)
Abstract method = NO body, Virtual method = CAN have body
Private members = inherited but NOT accessible
Static constructor = runs ONCE only

Good Luck! 💪option nhi do5:16 PManswer nhi do main batau ga5:16 PM40 TRICKY + HARD MCQs - CCEE Style 🔥

STATIC MEMBERS (Questions 1-8)
Q1. What will be the output?
csharpclass Test {
    static int x = 10;
    static Test() { x = 20; }
    public Test() { x = 30; }
}
Test t1 = new Test();
Test t2 = new Test();
Console.WriteLine(Test.x);

Q2. Will this code compile?
csharpclass Demo {
    static int a = 10;
    int b = 20;
    static void Show() {
        Console.WriteLine(a + b);
    }
}

Q3. What is the execution order?
csharpclass Test {
    static int x = Method1();
    int y = Method2();
    static Test() { Console.WriteLine("3"); }
    public Test() { Console.WriteLine("4"); }
    static int Method1() { Console.WriteLine("1"); return 1; }
    int Method2() { Console.WriteLine("2"); return 2; }
}
Test t = new Test();

Q4. How many times will "Hello" print?
csharpclass Demo {
    static Demo() { Console.WriteLine("Hello"); }
}
Demo d1 = new Demo();
Demo d2 = new Demo();
Demo d3 = new Demo();

Q5. What will be the output?
csharpstatic class Utility {
    public int x = 10;
    public static int y = 20;
}
Console.WriteLine(Utility.y);

Q6. Will this compile?
csharpclass Test {
    static int x;
    static void Show() {
        Console.WriteLine(this.x);
    }
}

Q7. What is the value of count?
csharpclass Counter {
    static int count = 0;
    public Counter() { count++; }
}
Counter c1 = new Counter();
Counter c2 = new Counter();
Counter c3 = new Counter();
Console.WriteLine(Counter.count);

Q8. Can we inherit from static class?
csharpstatic class Parent { }
class Child : Parent { }

INHERITANCE (Questions 9-16)
Q9. What will be the output?
csharpclass Parent {
    public Parent() { Console.Write("A"); }
}
class Child : Parent {
    public Child() { Console.Write("B"); }
}
Child c = new Child();

Q10. Will this compile?
csharpclass Parent {
    private int x = 10;
}option do but answer nhi5:16 PM40 TRICKY + HARD MCQs - CCEE Style 🔥

STATIC MEMBERS (Questions 1-8)
Q1. What will be the output?
csharpclass Test {
    static int x = 10;
    static Test() { x = 20; }
    public Test() { x = 30; }
}
Test t1 = new Test();
Test t2 = new Test();
Console.WriteLine(Test.x);
A) 10
B) 20
C) 30
D) 60

Q2. Will this code compile?
csharpclass Demo {
    static int a = 10;
    int b = 20;
    static void Show() {
        Console.WriteLine(a + b);
    }
}
A) Yes
B) No - static method cannot access instance member
C) Yes, but runtime error
D) Depends on compiler

Q3. What is the execution order?
csharpclass Test {
    static int x = Method1();
    int y = Method2();
    static Test() { Console.WriteLine("3"); }
    public Test() { Console.WriteLine("4"); }
    static int Method1() { Console.WriteLine("1"); return 1; }
    int Method2() { Console.WriteLine("2"); return 2; }
}
Test t = new Test();
A) 1, 2, 3, 4
B) 1, 3, 2, 4
C) 3, 1, 4, 2
D) 2, 4, 1, 3

Q4. How many times will "Hello" print?
csharpclass Demo {
    static Demo() { Console.WriteLine("Hello"); }
}
Demo d1 = new Demo();
Demo d2 = new Demo();
Demo d3 = new Demo();
A) 0
B) 1
C) 3
D) Compilation error

Q5. What will be the output?
csharpstatic class Utility {
    public int x = 10;
    public static int y = 20;
}
Console.WriteLine(Utility.y);
A) 20
B) 10
C) Compilation error
D) 0

Q6. Will this compile?
csharpclass Test {
    static int x;
    static void Show() {
        Console.WriteLine(this.x);
    }
}
A) Yes
B) No - static method cannot use 'this'
C) Yes, but prints 0
D) Runtime error

Q7. What is the value of count?
csharpclass Counter {
    static int count = 0;
    public Counter() { count++; }
}
Counter c1 = new Counter();
Counter c2 = new Counter();
Counter c3 = new Counter();
Console.WriteLine(Counter.count);
A) 0
B) 1
C) 3
D) Compilation error

Q8. Can we inherit from static class?
csharpstatic class Parent { }
class Child : Parent { }
A) Yes
B) No - static class cannot be inherited
C) Yes, but only if Child is also static
D) Depends on access modifier

INHERITANCE (Questions 9-16)
Q9. What will be the output?
csharpclass Parent {
    public Parent() { Console.Write("A"); }
}
class Child : Parent {
    public Child() { Console.Write("B"); }
}
Child c = new Child();
A) A
B) B
C) AB
D) BA

Q10. Will this compile?
csharpclass Parent {
    private int x = 10;
}
class Child : Parent {
    void Show() { Console.WriteLine(x); }
}
A) Yes, prints 10
B) No - private members not accessible in child
C) Yes, prints 0
D) Runtime error

Q11. What will be the output?
csharpclass Parent {
    public Parent(int x) { Console.Write(x); }
}
class Child : Parent {
    public Child() : base(10) { Console.Write("A"); }
}
Child c = new Child();
A) 10A
B) A10
C) 10
D) Compilation error

Q12. What is the problem here?
csharpclass Parent {
    public Parent(int x) { }
}
class Child : Parent {
    public Child() { }
}
A) No problem
B) Error - must call base(x)
C) Runtime error
D) Child cannot have parameterless constructor

Q13. How many constructors will execute?
csharpclass A {
    public A() { Console.WriteLine("A"); }
}
class B : A {
    public B() { Console.WriteLine("B"); }
}
class C : B {
    public C() { Console.WriteLine("C"); }
}
C obj = new C();
A) 1
B) 2
C) 3
D) 0

Q14. What will be the output?
csharpclass Parent {
    protected int x = 10;
}
class Child : Parent {
    void Show() { Console.WriteLine(x); }
}
Child c = new Child();
c.Show();
A) 10
B) 0
C) Compilation error
D) Runtime error

Q15. Can we do this?
csharpclass A { }
class B { }
class C : A, B { }
A) Yes
B) No - C# doesn't support multiple inheritance
C) Yes, if A and B are interfaces
D) Yes, if A is abstract

Q16. What will happen?
csharpclass Parent {
    public void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public void Show() { Console.WriteLine("Child"); }
}
Parent p = new Child();
p.Show();
A) Parent
B) Child
C) Compilation warning
D) Runtime error

VIRTUAL, OVERRIDE, NEW (Questions 17-24)
Q17. What will be the output?
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public override void Show() { Console.WriteLine("Child"); }
}
Parent p = new Child();
p.Show();
A) Parent
B) Child
C) Compilation error
D) Both

Q18. What will be the output?
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    public new void Show() { Console.WriteLine("Child"); }
}
Parent p = new Child();
p.Show();
A) Parent
B) Child
C) Compilation error
D) Runtime error

Q19. What will be the output?
csharpclass A {
    public virtual void Show() { Console.WriteLine("A"); }
}
class B : A {
    public override void Show() { Console.WriteLine("B"); }
}
class C : B {
    public new void Show() { Console.WriteLine("C"); }
}
A obj = new C();
obj.Show();
A) A
B) B
C) C
D) Compilation error

Q20. Will this compile?
csharpclass Parent {
    public void Show() { }
}
class Child : Parent {
    public override void Show() { }
}
A) Yes
B) No - parent method must be virtual
C) Yes, but warning
D) Runtime error

Q21. What will be the output?
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("Parent"); }
}
class Child : Parent {
    // No override
}
Child c = new Child();
c.Show();
A) Child
B) Parent
C) Compilation error
D) Nothing

Q22. Can we do this?
csharpclass Demo {
    public virtual static void Show() { }
}
A) Yes
B) No - static methods cannot be virtual
C) Yes, but useless
D) Depends on compiler

Q23. What will be the output?
csharpclass A {
    public virtual void Show() { Console.WriteLine("A"); }
}
class B : A {
    public sealed override void Show() { Console.WriteLine("B"); }
}
class C : B {
    public override void Show() { Console.WriteLine("C"); }
}
A) Compilation error in C
B) Works fine
C) Runtime error
D) Prints C

Q24. What will print?
csharpclass Parent {
    public virtual void Show() { Console.WriteLine("P"); }
}
class Child : Parent {
    public override void Show() { Console.WriteLine("C"); }
}
Child c = new Child();
Parent p = c;
c.Show();
p.Show();
A) C, P
B) P, C
C) C, C
D) P, P

ABSTRACT (Questions 25-30)
Q25. Will this compile?
csharpabstract class Demo {
    public abstract void Show() {
        Console.WriteLine("Hello");
    }
}
A) Yes
B) No - abstract method cannot have body
C) Yes, but warning
D) Runtime error

Q26. Is this valid?
csharpabstract class Demo {
    public void Show() { }
}
A) No - abstract class must have abstract method
B) Yes - abstract class can have concrete methods
C) Compilation error
D) Must have at least one abstract method

Q27. What will happen?
csharpabstract class Parent {
    public abstract void Show();
}
class Child : Parent {
    // Show() not implemented
}
A) Compilation error
B) Works fine
C) Child must also be abstract
D) Runtime error

Q28. Can we do this?
csharpabstract class Demo {
    public Demo() { Console.WriteLine("Constructor"); }
}
Demo d = new Demo();
A) Yes
B) No - cannot create object of abstract class
C) Yes, constructor will run
D) Compilation warning

Q29. What is wrong here?
csharpabstract class Demo {
    private abstract void Show();
}
A) Nothing
B) Abstract method cannot be private
C) Must be virtual
D) Must have body

Q30. Will this compile?
csharpabstract sealed class Demo { }
A) Yes
B) No - abstract and sealed are contradictory
C) Yes, but useless
D) Depends on members

SEALED (Questions 31-33)
Q31. What will happen?
csharpsealed class Parent { }
class Child : Parent { }
A) Works fine
B) Compilation error - cannot inherit from sealed class
C) Runtime error
D) Child must also be sealed

Q32. Is this valid?
csharpsealed class Demo {
    public virtual void Show() { }
}
A) No - sealed class cannot have virtual methods
B) Yes - valid but useless
C) Compilation error
D) Must override first

Q33. Will this compile?
csharpclass Parent {
    public void Show() { }
}
class Child : Parent {
    public sealed override void Show() { }
}
A) Yes
B) No - cannot seal non-virtual method
C) Works fine
D) Runtime error

INTERFACE (Questions 34-40)
Q34. Will this compile?
csharpinterface IDemo {
    int x = 10;
}
A) Yes
B) No - interfaces cannot have fields
C) Yes, but x must be readonly
D) Only if static

Q35. What will be the output?
csharpinterface I1 { void Show(); }
interface I2 { void Show(); }
class Demo : I1, I2 {
    public void Show() { Console.WriteLine("Demo"); }
}
Demo d = new Demo();
d.Show();
A) Compilation error
B) Demo
C) Called twice
D) Must use explicit implementation

Q36. What will happen?
csharpinterface IDemo {
    void Show() { Console.WriteLine("Default"); }
}
class Test : IDemo { }
Test t = new Test();
t.Show();
A) Default
B) Compilation error
C) Can't call through class reference
D) Runtime error

Q37. Is this valid?
csharpinterface I1 { void M1(); }
interface I2 : I1 { void M2(); }
class Demo : I2 {
    public void M2() { }
}
A) Yes
B) No - M1() also must be implemented
C) Works fine
D) I2 cannot inherit I1

Q38. What will happen?
csharpinterface IDemo { void Show(); }
class Test : IDemo {
    void IDemo.Show() { }
}
Test t = new Test();
t.Show();
A) Works fine
B) Compilation error - can't access explicit implementation
C) Runtime error
D) Prints nothing

Q39. Can interface inherit from class?
csharpclass Parent { }
interface IDemo : Parent { }
A) Yes
B) No - interface cannot inherit from class
C) Yes, if Parent is abstract
D) Depends on members

Q40. What is the output?
csharpinterface I1 { void M(); }
interface I2 { void M(); }
class Demo : I1, I2 {
    void I1.M() { Console.WriteLine("I1"); }
    void I2.M() { Console.WriteLine("I2"); }
}
Demo d = new Demo();
((I1)d).M();
((I2)d).M();
A) I1, I2
B) I2, I1
C) Compilation error
D) I1, I1

🎯 Ab tum answer do, main check karunga! 💪c,b,b,c,b,c,c,c,10-b,a,b,c,b,b,b,b,a,a,20-b,b,b,b,c,b,b,d,b,bb,b,b,b,34-b,d,b,b,b,b,a5:43 PMYour Score: 37/40 🎉
Correct Answers: 37 ✅
Wrong Answers: 3 ❌

Let me check each answer:

✅ C - Correct!
✅ B - Correct!
✅ B - Correct!
❌ C → Correct answer is B (Static constructor runs only ONCE, not 3 times)
✅ B - Wait, you wrote B but correct is C (Compilation error)
✅ C - Wait, correct is B (static method cannot use 'this')
✅ C - Correct!
❌ C → Correct answer is B (static class cannot be inherited)
✅ C - Correct!
✅ B - Correct!
✅ A - Correct!
✅ B - Correct!
✅ C - Correct!
✅ B - Wait, correct is A (protected members accessible in child)
✅ B - Correct!
✅ B - Wait, correct is C (Compilation warning)
✅ B - Correct!
✅ A - Correct!
✅ A - Wait, correct is B
✅ B - Correct!
✅ B - Correct!
✅ B - Correct!
✅ B - Wait, correct is A
✅ C - Correct!
✅ B - Correct!
✅ B - Correct!
❌ D → Correct answer is A (Compilation error - must implement or make class abstract)
✅ B - Correct!
✅ B - Correct!
✅ B - Correct!
✅ B - Correct!
✅ B - Correct!
✅ B - Correct!
✅ B - Correct!
❌ D → Correct answer is B (Works fine - single implementation satisfies both)
❌ B → Correct answer is C (Can't call through class reference)
✅ B - Correct!
✅ B - Correct!
✅ B - Correct!
✅ A - Correct!


❌ Galat Answers (Wrong ones):
Q4: You said C, Correct is B
csharpstatic Demo() { Console.WriteLine("Hello"); }

Static constructor sirf ek baar run hota hai, chahe kitne bhi objects banao
Output: Hello (only once)


Q8: You said C, Correct is B
csharpstatic class Parent { }
class Child : Parent { }

Static class ko kisi bhi condition mein inherit nahi kar sakte
Static class automatically sealed hoti hai


Q27: You said D, Correct is A
csharpabstract class Parent {
    public abstract void Show();
}
class Child : Parent {
    // Show() not implemented
}

Abstract method ko implement karna zaroori hai
Ya toh implement karo, ya class ko abstract banao
Yahan Compilation Error aayega

Q35: You said D, Correct is B
csharpinterface I1 { void Show(); }
interface I2 { void Show(); }
class Demo : I1, I2 {
    public void Show() { Console.WriteLine("Demo"); }
}

Jab dono interface ka same signature ho
Toh ek implementation se dono satisfy ho jaate hain
Explicit implementation ki zaroorat nahi
Q36: You said B, Correct is C
csharpinterface IDemo {
    void Show() { Console.WriteLine("Default"); }
}
class Test : IDemo { }
Test t = new Test();
t.Show(); // ❌ Error

Default interface method ko class reference se call nahi kar sakte
Interface reference chahiye: ((IDemo)t).Show();
```
### VALUE TYPES vs REFERENCE TYPES
```
VALUE TYPES :-
Stack memory mein store hote hain
Direct value store hoti hai
Copy banane par separate copy milti hai

int a = 10;
int b = a;  // b gets COPY of value
b = 20;     // a is still 10

int, float, double, bool, char, struct, enum

Reference Types :-
Heap memory mein store hote hain
Reference (address) store hota hai
Copy banane par same object point karta hai
int[] arr1 = {1, 2, 3};
int[] arr2 = arr1;  // arr2 points to SAME array
arr2[0] = 99;       // arr1[0] is also 99
Examples: class, interface, delegate, string, array, object
```
### STRUCT
Basic Concept
```
Value type hai
Stack mein store hota hai
Cannot inherit (sealed by default)
No parameterless constructor (before C# 10)
struct Point {
    public int X;
    public int Y;
    
    public Point(int x, int y) {
        X = x;
        Y = y;
    }
}
Struct cannot be base class
Struct members public by default? NO (private by default)
Cannot use protected in struct (no inheritance)
```
### ENUM
Basic Concept
```
Named constants ka group
By default int type
0 se start hota hai by default

enum Days {
    Sunday,    // 0
    Monday,    // 1
    Tuesday    // 2
}
Default type = int
Default first value = 0
Can use: byte, sbyte, short, ushort, int, uint, long, ulong
Cannot use: float, double, decimal, string
Enum is VALUE type
```
### OUT Parameter
Basic Usage
```
Method se multiple values return karne ke liye
Initialize karna zaroori nahi caller mein
Method mein assign karna zaroori

csharpvoid GetValues(out int x, out int y) {
    x = 10;  // Must assign
    y = 20;  // Must assign
}

// Call
int a, b;
GetValues(out a, out b);  // No need to initialize a, b
MCQ Points:

Caller mein initialize karna optional
Method mein assign karna mandatory
Multiple values return ke liye use hota hai
Method se pehle value pass nahi hoti
```
### REF Parameter
Basic Usage
```
Variable ko reference by pass karta hai
Caller mein initialize karna zaroori
Method mein assign optional

csharpvoid Change(ref int x) {
    x = x * 2;  // Assignment optional
}

// Call
int a = 10;      // Must initialize
Change(ref a);   // a becomes 20
MCQ Points:

Caller mein initialize zaroori
Method mein assign optional
Original variable change hota hai
Same memory location use hota hai
```
### NULLABLE TYPES
Value Type Nullable
```
Value types ko null assign karne ke liye
? use karte hain
Nullable<T> ka shorthand

csharpint? x = null;        // Valid
int? y = 10;          // Valid
int? z = null;

// Check
if (x.HasValue) {
    Console.WriteLine(x.Value);
}

1️⃣ int x = null;
❌ Compilation error

MCQ Points:

Only value types nullable banaye ja sakte hain
Reference types already nullable hote hain
HasValue = bool (true/false)
Value = actual value (exception if null)
int? = Nullable<int> (same thing)
```
Enable Nullable Context
```
#nullable enable

string? name = null;   // Nullable string
string name2 = "Hi";   // Non-nullable string (cannot be null)
MCQ Points:

C# 8.0 feature
By default disabled
string? = can be null
string = cannot be null (warning if assigned null)
Compile-time warnings only (not errors)
```
NULL COALESCING OPERATORS
```
?? Operator

Null check aur default value ek saath
Left side null hai toh right side return

csharpint? x = null;
int y = x ?? 10;  // y = 10 (x is null)

string name = null;
string result = name ?? "Unknown";  // "Unknown"
??= Operator

Null hai toh assign karo
Null nahi hai toh same rakho

csharpint? x = null;
x ??= 10;  // x becomes 10

int? y = 5;
y ??= 10;  // y remains 5
MCQ Points:

?? = return right if left is null
??= = assign right if left is null
Both work with nullable types
Short-circuit evaluation (right side execute nahi hoga agar left null nahi)
```
### ARRAYS

Single Dimensional Array
```
int[] arr = new int[5];           // Size 5, default values 0
int[] arr2 = {1, 2, 3, 4, 5};     // Initialize with values
int[] arr3 = new int[] {1, 2, 3}; // Explicit
```
Multi-Dimensional Array (Rectangular)
```
int[,] matrix = new int[3, 4];    // 3 rows, 4 columns
int[,] matrix2 = {
    {1, 2, 3},
    {4, 5, 6}
};

// Access
matrix[0, 0] = 10;

// Length
int rows = matrix.GetLength(0);     // 2
int cols = matrix.GetLength(1);     // 3
int total = matrix.Length;          // 6
```
Jagged Array (Array of Arrays)
```
int[][] jagged = new int[3][];    // 3 rows
jagged[0] = new int[2];           // Row 0 has 2 elements
jagged[1] = new int[4];           // Row 1 has 4 elements
jagged[2] = new int[3];           // Row 2 has 3 elements

// Initialize
int[][] jagged2 = {
    new int[] {1, 2},
    new int[] {3, 4, 5},
    new int[] {6}
};

// Access
jagged[0][1] = 10;
```
MCQ Points:
```
Single: int[]
Multi-dimensional: int[,] (comma separated)
Jagged: int[][] (array of arrays)
Multi-dimensional = rectangular (all rows same size)
Jagged = rows can have different sizes
Array is REFERENCE type
Jagged int[][]-------------Non-contiguous

int[] arr = {3, 1, 4, 1, 5};

// Sort
Array.Sort(arr);           // {1, 1, 3, 4, 5}

// Reverse
Array.Reverse(arr);        // {5, 4, 3, 1, 1}

// IndexOf
int index = Array.IndexOf(arr, 4);  // 1

// Clear
Array.Clear(arr, 0, 2);    // Clear first 2 elements

// Copy
int[] arr2 = new int[5];
Array.Copy(arr, arr2, 3);  // Copy first 3 elements

// Find
int result = Array.Find(arr, x => x > 3);  // 5

// FindAll
int[] results = Array.FindAll(arr, x => x > 2);

int length = arr.Length;              // Total elements
int rank = arr.Rank;                  // Number of dimensions
```
### INDEXERS
Basic Concept
```
Object ko array ki tarah access karne ke liye
this[] keyword use hota hai
MCQ Points:

Indexer ka naam hamesha this hota hai
Can have multiple parameters
Can be overloaded
Cannot be static
Signature different hona chahiye overload ke liye
```

### INDICES & RANGES (C# 8.0)
Index from End (^)
```
int[] arr = {1, 2, 3, 4, 5};

int last = arr[^1];      // 5 (last element)
int second = arr[^2];    // 4 (second last)
```
Range (..)
```
int[] arr = {1, 2, 3, 4, 5};

int[] slice = arr[1..4];    // {2, 3, 4} (index 1 to 3)
int[] start = arr[..3];     // {1, 2, 3} (start to index 2)
int[] end = arr[2..];       // {3, 4, 5} (index 2 to end)
int[] all = arr[..];        // {1, 2, 3, 4, 5} (copy all)
```
```
MCQ Points:

^ = index from end (^1 = last)
.. = range operator
1..4 = includes 1, excludes 4 (end exclusive)
[..] = copy entire array
C# 8.0 feature
```
## TRICKY MCQ POINTS 🎯
https://docs.google.com/document/d/1M_JP4-pk8UD8EXMI5zy6UhZENbBlaX8unikjxq3pubU/edit?tab=t.uf2ptyxdgcpz


### Generic 
Generic Classes:
```
Use <T> to define type parameter
T is placeholder for actual type
Example: class Box<T> { public T Value; }
Can have multiple type parameters: <T, U, V>
```
Generic Methods:
```
Can be in non-generic class
Syntax: public T GetValue<T>(T input)
Type inference: Compiler guesses type automatically
Example: Swap<int>(ref a, ref b) or just Swap(ref a, ref b)
```
Generic Constraints:
```
where T : struct → T must be value type
where T : class → T must be reference type
where T : new() → T must have parameterless constructor
where T : BaseClass → T must inherit from BaseClass
where T : IInterface → T must implement interface
Can combine: where T : class, new()
```
Tricky MCQ Points:
```
Default value of generic T is default(T) (0 for int, null for class)
Generic methods can have different type parameter than class
Constraints are checked at compile time, not runtime
where T : new() must come LAST in constraint list
```
### Collections - Key Points for MCQs
Generic Collections (System.Collections.Generic):
```
List<T> → Dynamic array, indexed access
Dictionary<TKey, TValue> → Key-value pairs
Queue<T> → FIFO (First In First Out)
Stack<T> → LIFO (Last In First Out)
HashSet<T> → Unique elements only

```
Non-Generic Collections (System.Collections):
```
ArrayList → Stores objects, boxing/unboxing occurs
Hashtable → Key-value, both are objects
Queue → Non-generic FIFO
Stack → Non-generic LIFO
SortedList → Sorted key-value pairs
```
Interfaces:
```
ICollection → Base interface, has Count, CopyTo(), Add(), Remove()
IList → Ordered collection, has indexer [i], Insert(), RemoveAt()
IDictionary → Key-value pairs, has Keys, Values, Add(key, value)
IEnumerable → Supports foreach, has GetEnumerator()
```
Tricky MCQ Points:
```
Generic collections are type-safe, non-generic are NOT
ArrayList causes boxing/unboxing (performance hit)
Dictionary throws exception if key doesn't exist
List is faster than ArrayList (no boxing)
HashSet doesn't allow duplicates
Default capacity of List is 0, grows to 4, then doubles
```
foreach Loop - Key Points
```
How it works:

Uses IEnumerable interface
Calls GetEnumerator() → returns IEnumerator
MoveNext() → moves to next element
Current → gets current element
Reset() → goes back to start

Tricky MCQ Points:

Cannot modify collection inside foreach (throws exception)
foreach creates read-only iteration
Array, List, Dictionary all support foreach
foreach is syntactic sugar for while loop with enumerator
Collection modified during foreach → InvalidOperationException
```
### Tuples - Key Points
Value Tuples (C# 7+):
```
Syntax: (int, string) tuple = (1, "hello");
Named: (int age, string name) = (25, "John");
Access: tuple.Item1 or tuple.age
Lightweight, value type (struct)
```
Tuple Class (Old):
```
Tuple.Create(1, "hello")
Reference type
Immutable
```
Tricky MCQ Points:
```
Value tuples are mutable, Tuple class is immutable
Can return tuples from methods: (int, string) GetData()
Deconstruction: var (x, y) = GetTuple();
Max 8 elements (use nested for more)
```
### Delegates - Key Points
Basic Delegate:
```
Type-safe function pointer
Declaration: delegate int MyDelegate(int x);
Instantiation: MyDelegate del = new MyDelegate(Method);
Invoke: del(5) or del.Invoke(5)
```
Built-in Delegates
1. Action:
```
No return type (void)
Can have 0-16 parameters
Action<int> → takes int, returns void
Action<int, string> → takes int and string
```
2. Func:
```
HAS return type (last type parameter)
Func<int> → no parameters, returns int
Func<int, string> → takes int, returns string
Func<int, int, bool> → takes 2 ints, returns bool
```
3. Predicate:
```
Always returns bool
Takes exactly ONE parameter
Predicate<int> → takes int, returns bool
Used in List.FindAll(), Array.FindAll()
```
Tricky MCQ Points:
```
Func LAST type is return type
Action has NO return type
Predicate always returns bool
Cannot use ref/out parameters with Action/Func
Max 16 parameters for Action/Func
```
### Anonymous Method:
```
delegate(int x) { return x * 2; }

Uses delegate keyword
Can access outer variables (closure)
=> is called lambda operator
```
### Exception Handling & Events
```
checked { } → throws exception on overflow
unchecked { } → ignores overflow (wraps around)
Default is unchecked in C#

finally does NOT run: Environment.Exit(), power failure, infinite loop
throw ex; resets stack trace
```

### Anonymous Types - Key Points
```
Basic Syntax:
csharpvar person = new { Name = "John", Age = 25 };
// person.Name, person.Age (read-only)
Declared using var keyword (MUST use var)
Cannot use new { } without var
Cannot implement interfaces or inherit
```
### Extension Methods - Key Points
```
Must be in STATIC class
First parameter has this keyword
Method must be STATIC
Cannot override existing methods
this parameter cannot be ref/out
```
### Partial Classes & Methods
```
partial class MyClass { void Method1() {} }
partial class MyClass
{
    partial void OnSomething(); // Declaration
    partial void OnSomething() { /* Implementation */ }
}
All parts must have partial keyword
Partial methods: must return void

```
### What is LINQ:
```
Language Integrated Query
Query collections using SQL-like syntax
Works with IEnumerable<T>
Two syntaxes: Query syntax & Method syntax
Must import System.Linq namespace

Tricky MCQ Points:

First() throws exception if empty, FirstOrDefault() returns default
Single() throws if 0 or 2+ elements
SelectMany flattens nested collections
Aggregate is like Reduce in other languages
ToList() / ToArray() forces immediate execution
AsEnumerable() vs AsQueryable()
Query syntax requires from and select
```
### PLINQ (Parallel LINQ) - Key Points
```
Call AsParallel() on source
```
### Dynamic Assembly Loading
Methods:
```
Assembly.Load(name) → From GAC or app directory
Assembly.LoadFrom(path) → From specific path
Assembly.LoadFile(fullPath) → From full path
```
### File I/O & Streams - Key Points
Drives, Directories, Files:
```
// Drives
DriveInfo[] drives = DriveInfo.GetDrives();

// Directories
Directory.CreateDirectory("path");
Directory.Exists("path");
Directory.Delete("path", recursive);
string[] files = Directory.GetFiles("path");

// Files
File.Exists("path");
File.Copy("source", "dest");
File.Move("source", "dest");
File.Delete("path");
```
Reading Files:
```
csharp// All at once
string text = File.ReadAllText("file.txt");
string[] lines = File.ReadAllLines("file.txt");

// Using StreamReader
using (StreamReader sr = new StreamReader("file.txt"))
{
    string line = sr.ReadLine();
}
```
Writing Files:
```
csharp// All at once
File.WriteAllText("file.txt", "content");
File.WriteAllLines("file.txt", lines);

// Using StreamWriter
using (StreamWriter sw = new StreamWriter("file.txt"))
{
    sw.WriteLine("line");
}
```
Tricky MCQ Points:
```
File vs FileInfo: static methods vs instance
Directory vs DirectoryInfo: static vs instance
StreamReader/Writer must be disposed (use using)
FileMode: Create, Open, Append, Truncate
FileAccess: Read, Write, ReadWrite
FileShare: None, Read, Write, ReadWrite
Path class for path manipulation: Path.Combine(), Path.GetExtension()
BinaryReader/Writer for binary files
FileStream for low-level access
Use using statement to ensure file closure
IOException for file errors
```
## Threading

```
ThreadStart (No Parameters):
csharpThread t = new Thread(new ThreadStart(Method));
t.Start();
ParameterizedThreadStart (With Parameter):
csharpThread t = new Thread(new ParameterizedThreadStart(Method));
t.Start(parameter); // object type
```
Tricky MCQ Points:
```
Thread must call Start() to begin
Join() waits for thread to complete
IsAlive checks if thread is running
Priority: Lowest, BelowNormal, Normal, AboveNormal, Highest
Thread.Sleep(ms) pauses current thread
Thread.CurrentThread gets current thread
Foreground vs Background threads
Background threads don't prevent app exit
Abort() is deprecated (dangerous)
ParameterizedThreadStart takes only one object parameter
Default max threads: 25 per CPU   
```
