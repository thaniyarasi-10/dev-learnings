# SOLID Principles in Java

SOLID is a set of **5 Object-Oriented Design principles** that help you write code that is:

- Easy to understand
- Easy to maintain
- Easy to extend
- Easy to test
- Less coupled

---

# 1. S - Single Responsibility Principle (SRP)

## Definition

> A class should have **only one reason to change**.

Simply put:

**One class = One responsibility = One job**

---

## Bad Example

A `UserService` is doing too many things.

```java
class UserService {

    public void saveUser(User user) {
        // Save to DB
    }

    public void sendEmail(User user) {
        // Send welcome email
    }

    public void generateReport() {
        // Generate report
    }
}
```

Why is this bad?

If:

- Database changes
- Email changes
- Report format changes

You modify the **same class**.

Too many reasons to change.

---

## Good Example

Separate responsibilities.

```java
class UserService {

    public void saveUser(User user) {
        // Save to DB
    }
}
```

```java
class EmailService {

    public void sendEmail(User user) {
        // Send email
    }
}
```

```java
class ReportService {

    public void generateReport() {
        // Generate report
    }
}
```

Now:

- DB changes → UserService
- Email changes → EmailService
- Report changes → ReportService

Each class has only one responsibility.

---

## Real-world Example

Hospital

- Doctor → Treat patient
- Receptionist → Register patient
- Accountant → Billing

You wouldn't ask the doctor to prepare bills.

Same idea in software.

---

# 2. O - Open/Closed Principle (OCP)

## Definition

> Software entities should be **open for extension** but **closed for modification**.

Meaning:

You should be able to **add new functionality without changing existing code.**

---

## Bad Example

```java
class PaymentService {

    public void pay(String type) {

        if(type.equals("CARD")) {
            System.out.println("Card Payment");
        }
        else if(type.equals("UPI")) {
            System.out.println("UPI Payment");
        }
    }
}
```

Now company introduces:

- PayPal
- Crypto

You'll keep editing this class forever.

---

## Good Example

Create an interface.

```java
interface Payment {

    void pay();
}
```

Card Payment

```java
class CardPayment implements Payment {

    public void pay() {
        System.out.println("Card Payment");
    }
}
```

UPI Payment

```java
class UpiPayment implements Payment {

    public void pay() {
        System.out.println("UPI Payment");
    }
}
```

Payment Service

```java
class PaymentService {

    public void process(Payment payment) {
        payment.pay();
    }
}
```

Usage

```java
Payment payment = new CardPayment();

PaymentService service = new PaymentService();

service.process(payment);
```

Later add:

```java
class PaypalPayment implements Payment {

    public void pay() {
        System.out.println("Paypal");
    }
}
```

No existing class changes.

Only a new class is added.

---

## Real-world Example

Universal plug socket.

You don't redesign the wall every time you buy a new charger.

You simply plug in a new adapter.

---

# 3. L - Liskov Substitution Principle (LSP)

## Definition

> A subclass should be able to replace its parent class **without breaking the program.**

If

```java
Animal animal = new Dog();
```

works,

then replacing it with another child

```java
Animal animal = new Cat();
```

should also work correctly.

---

## Bad Example

```java
class Bird {

    public void fly() {
        System.out.println("Flying");
    }
}
```

```java
class Penguin extends Bird {

    public void fly() {
        throw new UnsupportedOperationException();
    }
}
```

Penguins cannot fly.

So inheritance is wrong.

The child breaks the parent's behavior.

---

## Good Example

```java
class Bird {
}
```

```java
interface Flyable {

    void fly();
}
```

```java
class Sparrow extends Bird implements Flyable {

    public void fly() {
        System.out.println("Flying");
    }
}
```

```java
class Penguin extends Bird {

}
```

Now every subclass behaves correctly.

---

## Real-world Example

Suppose every vehicle has:

```text
start()
drive()
```

If Bicycle extends Vehicle but cannot start an engine,

the hierarchy is wrong.

---

# 4. I - Interface Segregation Principle (ISP)

## Definition

> Don't force a class to implement methods it doesn't need.

Instead of one huge interface,

create smaller interfaces.

---

## Bad Example

```java
interface Worker {

    void work();

    void eat();

    void sleep();
}
```

Robot

```java
class Robot implements Worker {

    public void work() {}

    public void eat() {
        throw new UnsupportedOperationException();
    }

    public void sleep() {
        throw new UnsupportedOperationException();
    }
}
```

Robot doesn't eat or sleep.

Bad design.

---

## Good Example

Split interfaces.

```java
interface Workable {

    void work();
}
```

```java
interface Eatable {

    void eat();
}
```

```java
interface Sleepable {

    void sleep();
}
```

Human

```java
class Human implements Workable, Eatable, Sleepable {

    public void work() {}

    public void eat() {}

    public void sleep() {}
}
```

Robot

```java
class Robot implements Workable {

    public void work() {}
}
```

Now everyone implements only what they need.

---

## Real-world Example

Restaurant Menu

Vegetarians shouldn't receive seafood options.

Customers should only receive relevant choices.

---

# 5. D - Dependency Inversion Principle (DIP)

## Definition

> High-level modules should not depend on low-level modules.

Both should depend on **abstractions (interfaces).**

---

## Bad Example

```java
class MySQLDatabase {

    public void save() {
        System.out.println("Saved");
    }
}
```

```java
class UserService {

    private MySQLDatabase db = new MySQLDatabase();

    public void save() {
        db.save();
    }
}
```

Problem:

Want PostgreSQL?

Need to modify `UserService`.

---

## Good Example

Create an abstraction.

```java
interface Database {

    void save();
}
```

MySQL

```java
class MySQLDatabase implements Database {

    public void save() {
        System.out.println("MySQL");
    }
}
```

PostgreSQL

```java
class PostgreSQLDatabase implements Database {

    public void save() {
        System.out.println("PostgreSQL");
    }
}
```

UserService

```java
class UserService {

    private Database database;

    public UserService(Database database) {
        this.database = database;
    }

    public void save() {
        database.save();
    }
}
```

Usage

```java
Database db = new PostgreSQLDatabase();

UserService service = new UserService(db);

service.save();
```

Now UserService doesn't care which database is used.

This is exactly how **Spring Dependency Injection** works.

---

## Real-world Example

Your phone charges through a USB-C cable.

The phone depends on the **USB standard**, not on Samsung's or Apple's charger.

You can replace the charger without replacing the phone.

---

# Complete SOLID Summary

| Principle | Means | Goal |
|-----------|-------|------|
| **S** | One class, one responsibility | Easy maintenance |
| **O** | Extend without modifying | Flexible code |
| **L** | Child should replace parent safely | Correct inheritance |
| **I** | Small, focused interfaces | No unnecessary methods |
| **D** | Depend on interfaces, not implementations | Loose coupling |

---

# How Spring Boot Uses SOLID

### SRP

- Controller → Handles requests
- Service → Business logic
- Repository → Database operations

Each layer has one responsibility.

---

### OCP

Spring lets you create a new implementation:

```java
@Service
class StripePaymentService implements PaymentService
```

without modifying existing code.

---

### LSP

Every implementation of

```java
UserDetailsService
```

can replace another implementation.

---

### ISP

Spring provides many small interfaces like:

```java
CrudRepository
JpaRepository
PagingAndSortingRepository
```

Instead of one huge interface.

---

### DIP

This is the heart of Spring.

Instead of

```java
new UserRepository()
```

Spring injects dependencies.

```java
@Service
class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

UserService depends on an abstraction, while Spring provides the implementation.

---

# 30-Second Revision Cheat Sheet

| Principle | Remember This |
|-----------|---------------|
| **S** | One class → One job |
| **O** | Add new code, don't modify old code |
| **L** | Child should behave like parent |
| **I** | Don't force unused methods |
| **D** | Depend on interfaces, not concrete classes |

---

# Easy Memory Trick

Think of the word **SOLID**:

- **S** → Single Job
- **O** → Open to Add
- **L** → Legit Child
- **I** → Individual Interfaces
- **D** → Depend on Interfaces

---

# Interview One-Liners

**SRP**
> Every class should have only one responsibility.

**OCP**
> Extend functionality without modifying existing code.

**LSP**
> Child classes should replace parent classes without breaking behavior.

**ISP**
> Clients shouldn't depend on methods they don't use.

**DIP**
> Depend on abstractions, not concrete implementations.

---

# Final Rule

Whenever you design a class, ask yourself:

- Is this class doing only one job? (**SRP**)
- Can I add new features without changing existing code? (**OCP**)
- Can every child safely replace its parent? (**LSP**)
- Is my interface small and focused? (**ISP**)
- Am I depending on interfaces instead of concrete classes? (**DIP**)

If the answer is **yes** to all five, you're following the SOLID principles.
