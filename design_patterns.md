# Design Patterns

## 1. What are Design Patterns?

Design patterns are reusable solutions to common problems in software design.

They are not complete programs or ready-to-use code. Instead, they provide general approaches to solving recurring software design problems.

Design patterns are not specific to a particular programming language.

---

## 2. Types of Design Patterns

Design patterns are divided into three main categories:

| Category | Function |
|---|---|
| Creational | Manage how objects are created |
| Structural | Organize relationships between classes and objects |
| Behavioral | Manage object behavior and communication |

| Category | Examples |
|---|---|
| Creational | Singleton, Factory Method |
| Structural | Adapter, Decorator |
| Behavioral | Strategy, Observer |

---

## 3. Singleton Pattern

Singleton is a creational design pattern that ensures a class has only one instance and provides a global access point to that instance.

### Example

An application may require a single configuration manager that stores application settings.

Instead of creating multiple configuration managers, different parts of the application access the same instance.

```text
Component A ──┐
Component B ──┼──> Configuration Manager
Component C ──┘
```

### Common Use Cases

- Application configuration
- Logging systems
- Shared resource management

Singleton should be used carefully because global shared state can make testing more difficult.

---

## 4. Factory Pattern

Factory patterns separate object creation from the code that uses the objects.

Instead of creating objects directly, the client delegates object creation to a factory.

### Example

A notification system supports different notification types:

- Email
- SMS
- Push notification

The factory creates the appropriate notification object based on the requested type.

```text
                  ┌──> Email Notification
Notification      |
Factory ──────────┼──> SMS Notification
                  |
                  └──> Push Notification
```

The client does not need to know the internal details of object creation.

### Common Use Cases

- Notification systems
- Document creation
- UI component creation

---

## 5. Strategy Pattern

Strategy is a behavioral design pattern that allows different algorithms or behaviors to be used interchangeably.

Each strategy is defined separately, allowing the application to select the appropriate behavior without modifying its main logic.

### Example

An online shopping application supports different payment methods.

```text
             ┌──> Credit Card
             |
Checkout ────┼──> PayPal
             |
             └──> Bank Transfer
```

The payment method can change depending on the user's selection.

New payment strategies can be introduced without modifying the main checkout logic.

### Common Use Cases

- Payment methods
- Sorting algorithms
- Discount calculations
- Navigation systems

---

## 6. Observer Pattern

Observer is a behavioral design pattern that establishes a one-to-many relationship between objects.

When an object changes its state or publishes an event, all registered observers are notified automatically.

### Example

A YouTube channel publishes a new video.

Users who have subscribed and enabled notifications receive a notification automatically.

```text
YouTube Channel
       |
   New Video
       |
       ├──> Subscriber A
       ├──> Subscriber B
       └──> Subscriber C
```

The channel does not need to notify each subscriber manually.

### Common Use Cases

- Notification systems
- Event handling
- Subscription systems
- Graphical user interfaces

---

## 7. Adapter Pattern

Adapter is a structural design pattern that allows objects with incompatible interfaces to work together.

It converts an existing interface into an interface expected by the client.

### Example

A European electrical plug cannot be connected directly to an American electrical socket.

A plug adapter allows the two incompatible interfaces to work together.

```text
European Plug ──> Adapter ──> American Socket
```

Similarly, in software development, an adapter allows existing components to communicate without modifying their original implementation.

### Common Use Cases

- Third-party libraries
- API integration
- Legacy systems
- Incompatible software interfaces

---

## 8. Decorator Pattern

Decorator is a structural design pattern that adds new functionality to an existing object without modifying its original class.

Additional features can be combined dynamically through composition.

### Example

A coffee shop offers different additions to a basic coffee.

| Product | Price |
|---|---|
| Basic Coffee | $3.00 |
| Milk | +$0.50 |
| Chocolate | +$1.00 |

```text
Basic Coffee
     |
  Add Milk
     |
Add Chocolate
     |
Total: $4.50
```

Each additional feature extends the original product without changing its basic structure.

In software development, decorators work by wrapping an existing object and adding extra behavior.

### Common Use Cases

- UI component customization
- Logging
- Data processing
- Adding optional features

---

## 9. Comparison of Design Patterns

| Pattern | Category | Main Purpose |
|---|---|---|
| Singleton | Creational | Ensures a single instance exists |
| Factory | Creational | Separates object creation from usage |
| Strategy | Behavioral | Allows interchangeable behaviors |
| Observer | Behavioral | Notifies registered objects about changes |
| Adapter | Structural | Connects incompatible interfaces |
| Decorator | Structural | Adds functionality to existing objects |

---

## 10. Why Do We Use Design Patterns?

As software applications grow, their structure becomes more complex.

Design patterns help developers manage this complexity by providing established solutions to common design problems.

| Benefit | Description |
|---|---|
| Reusability | Allows existing components to be reused |
| Maintainability | Makes software easier to maintain |
| Flexibility | Makes it easier to introduce changes |
| Scalability | Helps manage increasing software complexity |
| Loose Coupling | Reduces dependencies between components |
| Testability | Makes components easier to test independently |
| Readability | Improves code organization and understanding |
| Communication | Provides common terminology between developers |

---

## 11. Basic Code vs. Well-Designed Code

Professional software development is not only about writing code that works.

It also involves designing software that can be maintained, tested, and extended over time.

| Basic Approach | Well-Designed Approach |
|---|---|
| Repeated code | Reusable components |
| Hardcoded behavior | Flexible behavior |
| Tight coupling | Loose coupling |
| Large and complex classes | Clear responsibilities |
| Difficult to modify | Easy to extend |
| Difficult to test | Independently testable components |
| Focus on immediate functionality | Consideration of future requirements |

For example, adding a new payment method to a poorly designed application may require changes in multiple parts of the system.

In a well-designed application, a new payment strategy can be introduced without changing the existing payment logic.

---

## 12. Overengineering

Design patterns should not be used unnecessarily.

Applying complex design patterns to simple problems can make software harder to understand and maintain. This is known as **overengineering**.

Developers should consider:

- Whether the pattern solves an actual problem.
- Whether a simpler solution is available.
- Whether the pattern improves maintainability.
- Whether the additional complexity is necessary.

The goal of software design is not to use as many design patterns as possible, but to choose the most appropriate solution for each problem.