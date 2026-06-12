# Beginner Explanatory Guide: DEVTOOLS-102: Add Test Coverage for Shopping Cart Module

> **Task Type**: Product Task  
> **Domain/Focus**: Testing, JavaScript, Test-Driven Development (TDD)

---

## 1. The Goal (In-Depth Beginner Explanation)

### The Core Problem
The primary issue addressed by this task is the lack of automated tests for the `shoppingCart.js` module, which is responsible for managing the shopping cart functionality in an application. Currently, this module operates without any test coverage, meaning that while it has been functioning correctly for six months, there is no assurance that it will continue to do so after any changes or refactoring. This situation poses a significant risk because manual testing is not only time-consuming but also prone to human error. Automated tests are essential for ensuring that the code behaves as expected and that any future modifications do not introduce new bugs.

Automated tests serve as a safety net, allowing developers to make changes with confidence. By writing tests for the shopping cart module, we can verify that all functionalities—such as adding and removing items, calculating totals, and applying discounts—work correctly. This is crucial for maintaining a reliable user experience, as users depend on the shopping cart to function seamlessly during their shopping journey. Without tests, any updates to the code could lead to unexpected behavior, potentially frustrating users and impacting sales.

### Jargon Buster (Key Terms Explained)
* **Test Coverage**: This refers to the percentage of your code that is tested by automated tests. High test coverage means that most of your code is being validated by tests, which helps catch bugs early. For example, if you have a function that adds two numbers, a test that checks if the function returns the correct sum increases your test coverage.

* **Automated Tests**: These are scripts written to automatically check if your code behaves as expected. Unlike manual testing, where a person checks the application, automated tests run on their own and can quickly verify multiple scenarios. For instance, an automated test can check if adding an item to the cart updates the total price correctly.

* **Edge Cases**: These are scenarios that occur at the extreme ends of input ranges or conditions. They often reveal bugs that regular testing might miss. For example, if a shopping cart allows a maximum of 99 items, an edge case would be trying to add the 100th item, which should trigger an error.

* **Test-Driven Development (TDD)**: This is a software development approach where tests are written before the actual code. The process involves writing a test that defines a function's expected behavior, running the test (which fails initially), and then writing the minimum code necessary to pass the test. This ensures that the code is always tested against its requirements.

### Expected Outcome
After implementing the solution, the shopping cart module will have a comprehensive suite of automated tests that cover all its public methods and various edge cases. 

**Before**: The shopping cart module operates without any tests, meaning any changes could introduce bugs without detection.

**After**: The shopping cart module has at least 10 automated tests that validate its functionality, including adding/removing items, calculating totals, and handling edge cases. This ensures that the module behaves correctly and consistently, providing a reliable experience for users.

---

## 2. Related Coding Concepts & Syntax (50% Theory, 50% Practice)

### Concept 1: Writing Unit Tests
#### 📘 Theoretical Overview (50%)
* **Why it exists**: Unit tests are essential for verifying that individual components of your application work as intended. They help catch bugs early in the development process, making it easier to identify where issues arise. Without unit tests, developers may inadvertently introduce errors when modifying code, leading to unexpected behavior in the application.

* **Key Mechanisms**: Unit tests typically involve setting up a specific scenario, executing a function, and then checking if the output matches the expected result. They can also include assertions that throw errors when the actual output does not match the expected output, providing immediate feedback to the developer.

#### 💻 Syntax & Practical Examples (50%)
* **Language Syntax**:
  ```javascript
  const { expect } = require('chai'); // Importing the assertion library

  describe('Function Name', () => {
      it('should do something expected', () => {
          const result = functionName(input);
          expect(result).to.equal(expectedOutput); // Assertion
      });
  });
  ```

* **Real-World Application**:
  ```javascript
  const ShoppingCart = require('../src/shoppingCart');

  describe('ShoppingCart', () => {
      let cart;

      beforeEach(() => {
          cart = new ShoppingCart(); // Setup a new cart before each test
      });

      it('should add an item to the cart', () => {
          cart.addItem('Apple', 1.00, 1); // Add an item
          expect(cart.items.length).to.equal(1); // Check if the item was added
          expect(cart.items[0].name).to.equal('Apple'); // Check item name
      });
  });
  ```

---

## 3. Step-by-Step Logic & Walkthrough

1. **Step 1: Locate and Analyze the Target File**
   * Navigate to the `p-w09-task-04` folder and open the `test_cart.js` file. This file is where you will implement your tests for the `ShoppingCart` module.
   * Familiarize yourself with the existing structure of the tests and the methods available in the `shoppingCart.js` file.

2. **Step 2: Input Verification & Validation**
   * Before writing tests, consider the various inputs that the `ShoppingCart` methods can accept. For example, when adding an item, check for valid names, prices, and quantities. Think about edge cases like adding an item with a negative price or exceeding the maximum quantity.

3. **Step 3: Core Implementation / Modification**
   * Start implementing the tests for each public method in the `ShoppingCart` class. For instance, write a test for `addItem` that checks if an item is added correctly and another that verifies the error handling for invalid inputs.

4. **Step 4: Output Verification & Testing**
   * After writing the tests, run them using the command `npx jest tests/ --verbose`. This will execute all the tests in the `test_cart.js` file and provide feedback on which tests passed or failed. Ensure that all tests pass before considering the task complete.

---

## 4. Detailed Walkthrough of Test Cases

### Test Case 1: Standard / Success Case
* **Description**: This test checks if a single item can be added to the shopping cart successfully.
* **Inputs**:
  ```json
  {
      "name": "Apple",
      "price": 1.00,
      "quantity": 1
  }
  ```
* **Step-by-Step Execution Trace**:
  1. The `addItem` method is called with the parameters: name as "Apple", price as 1.00, and quantity as 1.
  2. The method checks if the name is valid (not null or empty) and if the price is non-negative.
  3. Since the item does not exist in the cart, it is added successfully.
  4. The method returns, and the cart now contains one item.

* **Expected Output**: The cart should contain one item with the name "Apple", price 1.00, and quantity 1.

### Test Case 2: Edge Case / Validation Fail
* **Description**: This test checks if adding an item with a negative price throws an error.
* **Inputs**:
  ```json
  {
      "name": "Banana",
      "price": -1.00,
      "quantity": 1
  }
  ```
* **Step-by-Step Execution Trace**:
  1. The `addItem` method is called with the parameters: name as "Banana", price as -1.00, and quantity as 1.
  2. The method checks if the price is negative.
  3. Since the price is negative, it throws an error with the message "Price cannot be negative".
  4. The execution is halted, and the item is not added to the cart.

* **Expected Output**: An error is thrown with the message "Price cannot be negative".