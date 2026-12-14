# 🧠 Software Design, Patterns & Spring Boot Architecture — Visual Revision Guide

> **"Don't just write code that works; design code that survives change."**  
> — *A quick, visual, zero-fluff revision guide covering Core OOP principles, GoF Design Patterns, and Spring Boot IoC Internals.*

---

## 🗺️ The Learning Roadmap (How Everything Connects)

```mermaid
graph TD
    A[1. OOP Foundations<br/>Abstract Class vs Interface] --> B[2. Relationships<br/>IS-A vs HAS-A / Aggregation]
    B --> C[3. SOLID & Design Thinking<br/>Open/Closed & 4 Golden Rules]
    C --> D[4. Core Design Patterns<br/>Strategy • Factory • Observer]
    D --> E[5. Spring Boot Internals<br/>IoC Container, Map Injection & Stateless Beans]
    
    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000
    style B fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000
    style C fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#000
    style D fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#000
    style E fill:#ffebee,stroke:#d32f2f,stroke-width:2px,color:#000
```

---

## 1️⃣ Foundation: Two Golden Principles

### 🔹 Principle 1: "Code to an Interface, Not an Implementation"
* **Analogy (3-Pin Plug Socket):** Your wall socket (`Interface`) doesn't care whether you plug in a phone charger, laptop, or TV (`Implementations`).
* **Why?** Loosely coupled code. Changing the implementation doesn't break the main logic.

```java
// ❌ Tightly Coupled (Hard to change later)
ArrayList<String> list = new ArrayList<>();

// ✅ Loosely Coupled (Coded to an Interface)
List<String> list = new ArrayList<>(); // Easily swappable with LinkedList
```

### 🔹 Principle 2: "Favor Aggregation (HAS-A) Over Inheritance (IS-A)"

```mermaid
classDiagram
    class Person {
        <<abstract>>
        #String name
        #int age
    }
    class Doctor {
        -String specialization
    }
    class Patient {
        -String disease
    }
    class Appointment {
        -Patient patient
        -Doctor doctor
        -LocalDateTime time
    }

    Person <|-- Doctor : IS-A (extends)
    Person <|-- Patient : IS-A (extends)
    Appointment o-- Patient : HAS-A (Aggregation)
    Appointment o-- Doctor : HAS-A (Aggregation)
```

| Feature | `Abstract Class` (`extends`) | `Interface` (`implements`) |
| :--- | :--- | :--- |
| **Relationship** | **IS-A** (Identity — *Doctor is a Person*) | **CAN-DO / Behavior** (*Payment, Notification*) |
| **State (Variables)** | Can hold instance fields (`name`, `price`) | No instance state (only `public static final`) |
| **Inheritance Limit** | Single inheritance only (`extends` 1 class) | Multiple implementation (`implements` N interfaces) |
| **When to use?** | Share common data & base logic across family | Define contracts for behaviors that frequently change |

> 💡 **YAGNI Rule (You Aren't Gonna Need It):** Don't create sub-interfaces for minor variations. If `GPay` and `PhonePe` use the exact same UPI payment logic, a single `UpiPayment` class with a `String appName` field is enough!

---

## 2️⃣ How to Think Like a Software Architect (The 4 Golden Rules)

Before creating classes or adding Spring annotations, run your idea through these **4 mental filters**:

```mermaid
flowchart LR
    Q1["1. Noun vs Verb?<br/>(Data vs Machine)"] -->|Noun / Data| DTO["DTO / Entity<br/>(No @Service)"]
    Q1 -->|Verb / Action| SVC["@Service / @Component<br/>(Stateless Logic)"]
    
    SVC --> Q2{"2. Does logic vary<br/>or change often?"}
    Q2 -->|Yes: FIFO, FEFO, UPI, Card| OCP["Create Interface<br/>(Open/Closed Principle)"]
    Q2 -->|No: Fixed logic| STD["Standard Service Method"]
    
    SVC --> Q3{"3. Storing User Data<br/>inside @Service field?"}
    Q3 -->|Yes: Danger!| FIX["Move data to DTO<br/>Pass via Method Param"]
    Q3 -->|No: Only other Beans| SAFE["Thread-Safe Singleton"]
```

1. **Noun vs. Verb (Data vs. Action):**
   * **Nouns (Data carriers):** `Order`, `PaymentDetails`, `Product` $\rightarrow$ Make them **DTOs / Entities**.
   * **Verbs (Machines):** `PaymentProcessor`, `BillingService` $\rightarrow$ Make them **`@Service`**.
2. **Open/Closed Principle (OCP):**
   * *"Open for extension, closed for modification."* Whenever you see growing `if-else` / `switch` blocks (e.g., Inventory FIFO vs. Expiry-first, Normal vs. Insurance Billing), extract an **Interface** and add new implementations without touching existing code.
3. **Stateless `@Service` Check:**
   * Never store user-specific variables (`private String upiId`) inside a `@Service` class. Pass user data via **Method Parameters (DTO)**.
4. **Make It Work $\rightarrow$ Refactor:**
   * First write working code $\rightarrow$ Then apply Rules 1, 2, and 3 to clean and split classes.

---

## 3️⃣ Essential Design Patterns (In Action)

### 🎯 1. Strategy Pattern (One Goal, Multiple Algorithms)
* **Concept:** Encapsulate interchangeable business algorithms behind a single interface and switch them dynamically at runtime.
* **Structure:** Context class holds **ONE** interface reference (`HAS-A`).

```mermaid
classDiagram
    class CheckoutService {
        -PaymentStrategy strategy
        +checkout(PaymentDetails details)
    }
    class PaymentStrategy {
        <<interface>>
        +pay(PaymentDetails details)
    }
    class UpiPayment {
        +pay(PaymentDetails details)
    }
    class CreditCardPayment {
        +pay(PaymentDetails details)
    }

    CheckoutService o-- PaymentStrategy : uses
    PaymentStrategy <|.. UpiPayment : implements
    PaymentStrategy <|.. CreditCardPayment : implements
```

### 🏭 2. Factory Pattern (The Object Creation Kitchen)
* **Concept:** Centralize `new` object creation based on input, keeping business logic clean from instantiation `if-else` checks.
* **Analogy:** You order *"Paneer Pizza"* at the counter; the kitchen (`Factory`) prepares and hands you the ready object.

```java
class NotificationFactory {
    public static Notification create(String type) {
        return switch (type.toUpperCase()) {
            case "SMS" -> new SmsNotification();
            case "EMAIL" -> new EmailNotification();
            default -> throw new IllegalArgumentException("Unknown channel: " + type);
        };
    }
}
```

### 🔔 3. Observer Pattern (YouTube Subscribe + Bell Icon)
* **Concept:** One-to-many dependency. When a state changes in the **Subject** (`EmergencyRoom`), all subscribed **Observers** (`Doctors`, `Nurses`) get notified automatically.
* **Structure:** Subject class holds a **`List<Observer>`** (`HAS-A`).

```mermaid
sequenceDiagram
    participant ER as EmergencyRoom (Subject)
    participant Doc as Dr. Karthik (Observer)
    participant Nurse as Nurse Priya (Observer)

    Doc->>ER: subscribe(this)
    Nurse->>ER: subscribe(this)
    Note over ER: 🚨 Code Blue Triggered!
    loop For each obs in observers
        ER->>Doc: obs.update("Code Blue!")
        ER->>Nurse: obs.update("Code Blue!")
    end
```

### 📊 Pattern Comparison Cheat-Sheet

| Pattern | Category | Core Purpose | Signature Inside Main Class |
| :--- | :--- | :--- | :--- |
| **Factory** | Creational | Creates & returns the right object | `if-else` / `switch` returning an Interface |
| **Strategy** | Behavioral | Swaps how a task is performed | **Single** Interface field (`private Strategy s;`) |
| **Observer** | Behavioral | Broadcasts events to active listeners | **List** of Interface fields (`List<Observer> list;`) |

---

## 4️⃣ Spring Boot Internals: IoC, Beans & Zero-Boilerplate Patterns

### ⚙️ How Spring Replaces Manual Factories (`Map` & `List` Injection)
Inside Spring's IoC Container (`DefaultListableBeanFactory`), all beans live in a flat map: `Map<String, Object> singletonObjects`.

When you inject a `List<Interface>` or `Map<String, Interface>`, Spring uses **Java Reflection** (`isAssignableFrom`), filters all matching beans, builds a new collection, and injects it **without needing `@Primary`, `@Qualifier`, or manual typecasting**!

```java
// 1. Stateless DTO (Carries user-specific data)
public record PaymentDetails(String type, int amount, String upiId, String cardNumber) {}

// 2. Strategy Interface
public interface PaymentStrategy {
    void pay(PaymentDetails details);
}

// 3. Stateless @Service Beans (Bean names act as Map Keys!)
@Service("UPI")
public class UpiPayment implements PaymentStrategy {
    @Override
    public void pay(PaymentDetails details) {
        System.out.println("Paid ₹" + details.amount() + " via UPI: " + details.upiId());
    }
}

@Service("CARD")
public class CreditCardPayment implements PaymentStrategy {
    @Override
    public void pay(PaymentDetails details) {
        System.out.println("Paid ₹" + details.amount() + " via Card: " + details.cardNumber());
    }
}

// 4. Auto-Wired Factory + Strategy Combined!
@Service
public class CheckoutService {
    private final Map<String, PaymentStrategy> strategyMap;

    // Spring automatically populates {"UPI": UpiPaymentBean, "CARD": CreditCardPaymentBean}
    public CheckoutService(Map<String, PaymentStrategy> strategyMap) {
        this.strategyMap = strategyMap;
    }

    public void processPayment(PaymentDetails details) {
        PaymentStrategy strategy = strategyMap.get(details.type().toUpperCase());
        if (strategy == null) throw new IllegalArgumentException("Invalid payment type");
        strategy.pay(details);
    }
}
```

### 🛡️ `@Service` vs. Non-Bean Classes (Thread-Safety Rule)
Spring creates **1 Singleton Object** per `@Service` shared across 10,000+ concurrent requests.

| Class Type | Example | `@Service` / `@Component`? | Why? |
| :--- | :--- | :--- | :--- |
| **Stateless Machine** | `UpiPayment`, `CheckoutService` | ✅ **YES** | Contains no user variables; safe to share globally. |
| **Stateful Data** | `Cart`, `PaymentDetails`, `User` | ❌ **NO** (Use `new` or DTO) | Storing user data in a singleton causes data corruption across users! |

---

## 5️⃣ Quick Java Collections & Generics Traps

* **`List.of(a, b)` (Java 9+):** Strictly **Immutable**. Throws `UnsupportedOperationException` on `.add()` / `.set()`, and `NullPointerException` on `null`. Best for read-only lists.
* **`Arrays.asList(a, b)`:** **Fixed-size**. Cannot `.add()` or `.remove()`, but **allows `.set(index, val)`** and `null` elements.
* **`new ArrayList<>(...)`:** Fully **Mutable**. Use only when you need to dynamically add/remove items later.
* **Why no typecasting in `Map<String, PaymentStrategy>`?** Because Java **Generics** enforce compile-time type safety after Spring verifies `instanceof` via Reflection during injection.