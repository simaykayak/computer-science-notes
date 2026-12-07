# Software Testing

## 1. What is Software Testing?

Software testing is the process of evaluating software to verify that it works as expected and meets its requirements.

Testing helps developers identify bugs, verify functionality, and prevent existing features from breaking when new changes are introduced.

The main purposes of software testing are:

- Detecting bugs and errors.
- Verifying expected behavior.
- Improving software reliability.
- Preventing regression.
- Increasing confidence in code changes.

---

## 2. Types of Software Testing

There are different levels of software testing depending on which parts of an application are being tested.

| Test Type | Function |
|---|---|
| Unit Testing | Tests individual components in isolation |
| Integration Testing | Tests interactions between components |
| End-to-End Testing (E2E) | Tests complete application workflows |

Each testing level focuses on a different part of the software system.

---

## 3. Unit Testing

Unit testing is the process of testing individual units of software, such as functions, methods, or classes, in isolation.

The purpose of unit testing is to verify that a specific component behaves correctly.

### Example

Consider a function that calculates the sum of two numbers.

```text
add(2, 3)   → Expected: 5
add(0, 0)   → Expected: 0
add(-2, 3)  → Expected: 1
add(-2, -3) → Expected: -5
```

Each test provides an input and checks whether the actual result matches the expected result.

| Input | Expected Result | Actual Result | Status |
|---|---|---|---|
| 2, 3 | 5 | 5 | PASS |
| 0, 0 | 0 | 0 | PASS |
| -2, 3 | 1 | 1 | PASS |
| -2, -3 | -5 | 5 | FAIL |

A failed test indicates that the actual behavior does not match the expected behavior.

### Characteristics

- Fast execution
- Small testing scope
- Easy identification of bugs
- Minimal external dependencies

---

## 4. Integration Testing

Integration testing verifies that different software components work correctly together.

Even if individual components pass their unit tests, problems may occur when they communicate with each other.

### Example

Consider a user registration system.

```text
Registration Service
         |
         v
      Database
```

Integration testing can verify whether:

- The registration service connects to the database.
- User information is stored correctly.
- Duplicate email addresses are handled correctly.
- Database errors are handled properly.

The main purpose is to verify communication and data exchange between components.

### Common Use Cases

- Database connections
- API communication
- Backend services
- Communication between application modules

---

## 5. End-to-End Testing (E2E)

End-to-End testing verifies a complete application workflow from beginning to end.

It tests the system from the user's perspective and checks whether different parts of the application work together correctly.

### Example

Consider an online shopping application.

```text
User Login
     |
     v
Select Product
     |
     v
Add to Cart
     |
     v
Make Payment
     |
     v
Order Confirmation
```

An E2E test verifies whether a user can successfully complete the entire shopping process.

### Common Use Cases

- User registration and login
- Online shopping
- Booking systems
- Payment processes
- Complete application workflows

E2E tests generally require more execution time and maintenance than unit tests.

---

## 6. Unit vs. Integration vs. E2E Testing

| Feature | Unit Testing | Integration Testing | E2E Testing |
|---|---|---|---|
| Scope | Individual component | Multiple components | Complete workflow |
| Execution Speed | Fast | Medium | Usually slow |
| Complexity | Low | Medium | High |
| External Dependencies | Minimal | Often required | Often required |
| Bug Identification | More precise | Moderate | More difficult |
| Maintenance Cost | Usually low | Medium | Usually high |

### Example – Online Shopping Application

| Test Type | Example |
|---|---|
| Unit Test | Verify that a discount is calculated correctly |
| Integration Test | Verify that an order is stored in the database |
| E2E Test | Verify that a user can complete a purchase |

These testing levels complement each other rather than replace each other.

---

## 7. Testing Pyramid

The testing pyramid represents a common approach to organizing automated software tests.

```text
              /\
             /  \
            / E2E\
           /------\
          /        \
         /Integration\
        /--------------\
       /                \
      /    Unit Tests    \
     /____________________\
```

The testing pyramid generally recommends:

- Many unit tests.
- Fewer integration tests.
- A smaller number of E2E tests.

Unit tests form the foundation because they are usually faster and easier to maintain.

E2E tests are placed at the top because they test larger workflows and generally require more resources.

The appropriate distribution depends on the application's architecture and requirements.

---

## 8. Mocking

Mocking is a testing technique that replaces real dependencies with controlled simulated objects.

It allows developers to test a component without relying on external systems or services.

### Example

Consider an application that uses an external payment service.

Without mocking:

```text
Application
     |
     v
Real Payment Service
```

With mocking:

```text
Application
     |
     v
Mock Payment Service
```

The mock payment service can simulate different responses.

| Scenario | Simulated Response |
|---|---|
| Successful payment | Payment approved |
| Failed payment | Payment rejected |
| Connection problem | Service unavailable |
| Invalid card | Invalid payment information |

This allows developers to test different situations without making real payments.

### Why Do We Use Mocking?

- To isolate components during testing.
- To avoid depending on external services.
- To reduce testing execution time.
- To simulate errors and exceptional situations.
- To make test results more predictable.

Mocking is especially useful when working with databases, external APIs, payment services, and email services.

However, excessive mocking may hide integration problems because simulated dependencies may behave differently from real systems.

---

## 9. Basic Structure of a Test – AAA Pattern

The AAA pattern is a common approach to organizing software tests.

AAA stands for **Arrange, Act, and Assert**.

| Step | Function |
|---|---|
| Arrange | Prepare the input and required conditions |
| Act | Execute the functionality being tested |
| Assert | Verify the actual result against the expected result |

### Example

```text
Arrange:
    Product price = 100
    Discount = 20%

Act:
    Calculate the discounted price

Assert:
    Expected price = 80
    Actual price = 80

Result:
    PASS
```

The AAA pattern makes tests easier to understand, organize, and maintain.

---

## 10. Edge Cases

Edge cases are situations that occur at the boundaries of expected input or behavior.

Testing only normal inputs may not be sufficient to identify all possible problems.

### Example

Consider a system that accepts ages between 18 and 65.

| Input | Expected Result |
|---|---|
| 25 | Accepted |
| 18 | Accepted |
| 65 | Accepted |
| 17 | Rejected |
| 66 | Rejected |
| -1 | Rejected |
| Empty input | Rejected |

Common edge cases include:

- Empty inputs
- Zero values
- Negative numbers
- Minimum and maximum values
- Invalid data types
- Extremely large inputs

Testing edge cases helps developers identify unexpected behavior.

---

## 11. Regression Testing

Regression testing verifies that existing functionality continues to work correctly after software changes.

Changes that may require regression testing include:

- Adding new features.
- Fixing bugs.
- Refactoring existing code.
- Updating dependencies.
- Changing application architecture.

### Example

An online shopping application introduces a new discount feature.

After implementing the feature, existing tests are executed again to verify that:

- Product prices are calculated correctly.
- Products can still be added to the cart.
- Payments are processed correctly.
- Orders are created successfully.

```text
Existing Application
         |
         v
   Add New Feature
         |
         v
 Run Existing Tests
         |
         v
Verify Existing Functionality
```

Regression testing helps prevent new changes from breaking previously working functionality.

---

## 12. Manual vs. Automated Testing

Software testing can be performed manually or automatically.

| Feature | Manual Testing | Automated Testing |
|---|---|---|
| Execution | Performed by a person | Performed by software |
| Repetition | Requires manual effort | Can be repeated automatically |
| Speed | Generally slower | Generally faster for repeated tests |
| Initial Setup | Usually lower | Requires test development |
| Common Use | Exploratory and usability testing | Repeated and regression testing |

Automated testing is particularly useful in CI/CD pipelines, where tests can be executed automatically whenever code changes are introduced.

```text
Code Change
     |
     v
Git Commit / Push
     |
     v
CI Pipeline
     |
     v
Run Automated Tests
     |
     +-- PASS --> Continue Pipeline
     |
     +-- FAIL --> Stop Pipeline
```

---

## 13. Common Testing Tools

Different programming languages and development environments provide different testing tools.

| Tool | Common Usage |
|---|---|
| JUnit | Java testing |
| pytest | Python testing |
| GoogleTest | C++ testing |
| Jest | JavaScript and TypeScript testing |
| Mockito | Mocking in Java |
| Selenium | Web browser automation |
| Playwright | Web application E2E testing |
| Cypress | Web application testing |

---

## 14. Why is Software Testing Important?

As software applications grow, introducing new features becomes more complex.

Without proper testing, small changes may cause unexpected problems in other parts of the application.

| Without Proper Testing | With Proper Testing |
|---|---|
| Bugs may remain undetected | Bugs can be detected earlier |
| Changes introduce uncertainty | Changes can be verified |
| Repeated manual verification | Automated verification |
| Refactoring becomes risky | Safer refactoring |
| Difficult maintenance | Easier maintenance |
| Lower confidence in releases | Higher confidence in releases |

However, passing all tests does not guarantee that software is completely free of bugs.

The goal of software testing is to reduce risks, improve reliability, and allow software to grow without breaking existing functionality.