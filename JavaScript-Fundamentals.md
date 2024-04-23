Welcome to the JS wiki!

> Click :star: if you like the project. Pull Requests are highly appreciated.<br/>

### Table of Contents - Node JS

| No. | Questions                                                                                                                 |
| --- | ------------------------------------------------------------------------------------------------------------------------- |
|     | **JavaScript**                                                                                                            |
| 1   | [JS Closures](#1-js-closures)                                                                                             |
| 2   | [Closures Versus Classes](#2-closures-versus-classes)                                                                     |
| 3   | [Event listeners and callbacks using closure](#3-event-listeners-and-callbacks-using-closure)                             |
| 4   | [Memoization](#4-memoization)                                                                                             |
| 5   | [Use of Closure in Promises and asynchronous programming](#5-use-of-closure-in-promises-and-asynchronous-programming)     |
| 6   | [Closure for Partial application and currying](#6-closure-for-partial-application-and-currying)                           |
| 7   | [globalThis and global difference in JS node.js](#7-globalthis-and-global-difference-in-js-nodejs)                        |
| 8   | [call, bind, and apply](#8-call-bind-and-apply)                                                                           |
| 9   | [Generator Functions](#9-generator-functions)                                                                             |
| 10  | [Function Hoisting](#10-function-hoisting)                                                                                |
| 11  | [3 major differences between arrow syntax and function syntax.](#11-differences-between-arrow-syntax-and-function-syntax) |
| 12  | [Rest Arguments](#12-rest-arguments)                                                                                      |
| 13  | [factory functions](#13-factory-or-higher-order-functions)                                                                |

### 1. JS Closures

List of common uses of Closure

    1. Private variables and methods in object-oriented programming.
    2. Function factories that create functions with specific behavior depending on a parameter.
    3. Memoization, caching the result of an expensive function call to avoid recomputation.
    4. Event listeners and callbacks that need to access variables in the enclosing scope.
    5. Partial application and currying, creating a new function by fixing some of its arguments.
    6. Iteration over an array using forEach, map, filter, or reduce functions, which all take a function as an argument and can make use of closures to access variables in the outer scope.
    7. Emulating block scope in JavaScript before the introduction of the let and const keywords in ES6.
    8. Promises and asynchronous programming, using closures to capture variables that need to be accessed in a callback function.
    9. Managing state in Redux, a popular library for managing application state in React applications.
    10. Creating reusable utility functions that can be used in different parts of a codebase and require access to variables in the enclosing scope.

### 2. Closures Versus Classes

Besides differences in syntax, both code examples essentially serve the same purpose. They both allow you to pass in some state in a "constructor" and have "methods" that access this state.<br/>

One key difference is that closures allow for true encapsulation. In the class example, there is nothing stopping you from writing addTo2.a = 3; and breaking it's expected behavior. However, in the closure example, it is theoretically impossible to access a. Note that as of 2022, true encapsulation is achievable in classes with private keyword.<br/>

Another difference is how the functions are stored in memory. If you create many instances of a class, each instance stores a single reference to the prototype object where all the methods are stored. Whereas for closures, all the "methods" are generated and a "copy" of each is stored in memory each time the outer function is called. For this reason, classes can be more efficient, particularly in the case where there are many methods.<br/>

### 3. Event listeners and callbacks using closure

Using closures in event listeners and callbacks is a common practice in JavaScript, especially when you want to maintain access to variables or state from the outer scope within the event handler or callback function. Closures provide a way to encapsulate variables and maintain their values even after the outer function has finished executing.
Let's consider a simple example where we have an HTML button and we want to add an event listener to it. When the button is clicked, we want to log a message along with a counter that increments each time the button is clicked. We'll use a closure to maintain the state of the counter across multiple clicks.<br/>

```javascript
function handleClick() {
  // Define a counter variable within the outer function scope
  let counter = 0;

  // Return an event listener function that logs a message with the current counter value
  return function () {
    counter++; // Increment the counter
    console.log(`Button clicked ${counter} times`);
  };
}

// Get a reference to the button element
const button = document.getElementById("myButton");

// Add an event listener to the button, using the handleClick function as the callback
button.addEventListener("click", handleClick());
```

**[ Back to Top ⬆ ](#table-of-contents---node-js)**

### 4. Memoization

Memoization is a technique used to optimize the performance of functions by caching the results of expensive function calls and returning the cached result when the same inputs occur again. This can significantly reduce the need for redundant computations, especially in scenarios where the function is called with the same arguments multiple times. <br/>

Here's how you can implement memoization in JavaScript using closures and lexical scoping:

```javascript
function memoize(func) {
    const cache = {}; // Cache to store computed results

    return function(...args) {
        const key = JSON.stringify(args); // Generate a unique key based on function arguments
        if (!(key in cache)) {
            // If result is not in cache, compute and store it
            cache[key] = func.apply(this, args);
        }
        return cache[key]; // Return cached result
    };
}

// Example expensive function to calculate factorial
function factorial(n) {
    if (n === 0 || n === 1) {
        return 1;
    }
    return n * factorial(n - 1);
}

// Memoize the factorial function
const memoizedFactorial = memoize(factorial);

// Calculate factorial of 5 (result not in cache, so compute and cache it)
console.log(memoizedFactorial(5)); // Output: 120

// Calculate factorial of 5 again (result is already in cache, so return cached result)
console.log(memoizedFactorial(5)); // Output: 120

// Calculate factorial of 10 (result not in cache, so compute and cache it)
console.log(memoizedFactorial(10)); // Output: 3628800

// Calculate factorial of 10 again (result is already in cache, so return cached result)
console.log(memoizedFactorial(10)); // Output: 3628800


immediately invoked function expressions (IIFE)
(function() {
    // Code block 1
    let x = 10;
    console.log("Inside block 1:", x); // Output: Inside block 1: 10
})();

```

**[ Back to Top ⬆ ](#table-of-contents---node-js)**

### 5. Use of Closure in Promises and asynchronous programming

Promises and asynchronous programming are powerful concepts in JavaScript for handling asynchronous operations in a more organized and manageable way. Closures can be used in conjunction with promises to capture and maintain the context in asynchronous operations, ensuring that variables and functions have access to the correct scope even after the original function has finished executing. </br>

Here's an example to illustrate how closures can be used with promises in asynchronous programming:

```javascript
function fetchData(url) {
  return new Promise((resolve, reject) => {
    // Simulate asynchronous operation (e.g., fetching data from an API)
    setTimeout(() => {
      const data = { id: 1, name: "John Doe" };
      resolve(data);
    }, 1000);
  });
}

function processData(data) {
  return new Promise((resolve, reject) => {
    // Simulate asynchronous operation (e.g., processing data)
    setTimeout(() => {
      data.age = 30;
      resolve(data);
    }, 1000);
  });
}

// Fetch data asynchronously and process it
fetchData("https://api.example.com/data")
  .then(processData)
  .then((processedData) => {
    console.log("Processed data:", processedData);
  })
  .catch((error) => {
    console.error("Error:", error);
  });
```

### 6. Closure for Partial application and currying

Partial application and currying are both techniques used in functional programming to create new functions by partially applying arguments to existing functions. While they are related concepts, they differ slightly in their approach.
</br>

#### Partial Application:

Partial application involves fixing a number of arguments to a function, producing a new function with fewer arguments. The new function retains the fixed arguments and expects the remaining arguments when called. This allows for greater flexibility and reusability of functions. </br>

Here's an example of partial application using closure in JavaScript:

```javascript
function add(x, y) {
  return x + y;
}

function partial(fn, ...args) {
  return function (...moreArgs) {
    return fn(...args, ...moreArgs);
  };
}

const addFive = partial(add, 5); // Partially apply add function with 5
console.log(addFive(3)); // Output: 8 (5 + 3)
```

#### Currying:

Currying is the process of converting a function that takes multiple arguments into a sequence of functions that each take a single argument. Curried functions are also partially applied, but they are applied one argument at a time, resulting in a chain of single-argument functions. </br>

Here's an example of currying using closure in JavaScript:

```javascript
function add(x) {
  return function (y) {
    return x + y;
  };
}

const addFive = add(5); // Currying: partially apply add function with 5
console.log(addFive(3)); // Output: 8 (5 + 3)
```

**[ Back to Top ⬆ ](#table-of-contents---node-js)**

### 7. globalThis and global difference in JS node.js

In JavaScript, both globalThis and global are used to access the global object, but they have some differences, particularly in the context of Node.js.
<br>
globalThis: Introduced in ECMAScript 2020, globalThis provides a standard way to access the global object in JavaScript regardless of the environment. It ensures cross-environment compatibility by providing a single global object reference. In browsers, globalThis refers to the window object, while in Node.js, it refers to the global object.

```javascript
console.log(globalThis === window); // In a browser environment, outputs: true
console.log(globalThis === global); // In Node.js, outputs: true
```

global: In Node.js, global is the global object that represents the global scope. It contains built-in objects, functions, and variables available globally throughout the Node.js application. Anything declared without the var, let, or const keywords is added to the global object.

```javascript
global.myVariable = "Hello";
console.log(myVariable); // Outputs: Hello
```

Unlike in browsers where window is the global object and properties declared without a keyword are added to window, in Node.js, you can access global variables directly or through the global object.

### 8. call, bind, and apply

In Node.js, just like in browser-based JavaScript, you can use the call, bind, and apply methods to control the context (the value of this) and argument passing when invoking functions. Here's how you can use them:

#### call:

The call method is used to invoke a function with a specified this value and arguments provided individually.

```javascript
function greet(name) {
  console.log(`Hello, ${name}! I am ${this.role}.`);
}

const user = { role: "admin" };

greet.call(user, "John"); // Outputs: Hello, John! I am admin.
```

#### apply:

The apply method is similar to call, but it accepts arguments as an array.

```javascript
function greet(name) {
  console.log(`Hello, ${name}! I am ${this.role}.`);
}

const user = { role: "admin" };
const args = ["John"];

greet.apply(user, args); // Outputs: Hello, John! I am admin.
```
When we call fn.apply(null, args), we're telling JS to execute the fn function with the arguments in the args array. The null argument specifies that the function should be executed in the global scope rather than in the scope of some other object. This is useful because we want to call a function defined in the global scope from within another function.

#### bind:

The bind method creates a new function that, when called, has its this keyword set to the provided value.

```javascript
function greet(name) {
  console.log(`Hello, ${name}! I am ${this.role}.`);
}

const user = { role: "admin" };
const greetUser = greet.bind(user);

greetUser("John"); // Outputs: Hello, John! I am admin.
```

**[ Back to Top ⬆ ](#table-of-contents---node-js)**

### 9. Generator Functions

Generator functions in JavaScript are a powerful tool for creating iterators in a lazy, memory-efficient manner. They allow you to pause and resume the execution of a function, which is particularly useful for scenarios where you need to iterate over large datasets or perform asynchronous operations.

Here's an example use case of a generator function:

Suppose you have a large array of numbers, and you want to calculate the sum of squares of all even numbers in the array. Instead of iterating through the entire array at once, you can use a generator function to lazily iterate over the array, calculate the sum of squares for each even number, and yield the result one by one.

```javascript
function* generateEvenSquaresSum(numbers) {
  let sum = 0;
  for (const num of numbers) {
    if (num % 2 === 0) {
      sum += num ** 2;
      yield sum;
    }
  }
}

const numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const iterator = generateEvenSquaresSum(numbers);

let result;
while (!(result = iterator.next()).done) {
  console.log(result.value); // Outputs: 4, 20, 56, 120, 220
}
```

Generator functions can indeed be useful for implementing memory-efficient searching algorithms, especially when dealing with large datasets that cannot fit entirely into memory. One common approach is to use a generator function to lazily search through the dataset, processing one chunk at a time and yielding results as they are found.
</br>
Let's consider an example where we have a large array of objects representing users, and we want to search for users based on certain criteria, such as their age or location. Instead of loading the entire array into memory and searching through it, we can use a generator function to iterate over the array lazily, processing only one user object at a time and yielding results as they match the search criteria. 10. ### Function Hoisting 11. ### 3 major differences between arrow syntax and function syntax 12. ### Generator Functions 13. ### factory functions

```javascript
// Assume userData is a large array of user objects

function* searchUsers(criteria) {
  for (const user of userData) {
    if (matchesCriteria(user, criteria)) {
      yield user;
    }
  }
}

function matchesCriteria(user, criteria) {
  // Implement your matching logic here
  // For example, match based on age or location
  return user.age === criteria.age && user.location === criteria.location;
}

// Example criteria for searching users
const criteria = { age: 30, location: "New York" };

// Initialize a generator iterator for searching users
const userSearchIterator = searchUsers(criteria);

// Iterate over the generator iterator and log matching users
for (const user of userSearchIterator) {
  console.log(user);
}
```

### 10. Function Hoisting

JavaScript has a feature called hoisting where a function can sometimes be used before it is initialized. You can only do this if you declare functions with the function syntax.

```javascript
function createFunction() {
  return f;
  function f(a, b) {
    const sum = a + b;
    return sum;
  }
}
const f = createFunction();
console.log(f(3, 4)); // 7
```

### 11. Differences between arrow syntax and function syntax

More minimalistic syntax. This is especially true for anonymous functions and single-line functions. For this reason, this way is generally preferred when passing short anonymous functions to other functions.
No automatic hoisting. You are only allowed to use the function after it was declared. This is generally considered a good thing for readability.
Can't be bound to this, super, and arguments or be used as a constructor. These are all complex topics in themselves but the basic takeaway should be that arrow functions are simpler in their feature set. You can read more about these differences here.

### 12. Rest Arguments

You can use rest syntax to access all the passed arguments as an array. This isn't necessary for this problem, but it will be a critical concept for many problems.

```javascript
function f(...args) {
  const sum = args[0] + args[1];
  return sum;
}
console.log(f(3, 4)); // 7
```

### 13. Factory or Higher-Order Functions

A function that accept any function as input and return a new version of the function with some specific modification.

### 13. Test pyramid

#### Unit Tests:
* Unit tests are the foundation of the test pyramid and form the base layer.
* They are small, focused tests that verify the behavior of individual components or units of code, such as functions, methods, or classes, in isolation from their dependencies.
* Unit tests are typically fast to execute, easy to write, and provide quick feedback during development.
* They help ensure that each unit of code behaves as expected and can be easily maintained and refactored without breaking existing functionality.
* In Node.js applications, unit tests are often written using testing frameworks like Jest, Mocha, or Jasmine, along with mocking libraries like Sinon or Jest's mocking capabilities.
#### Integration Tests:
* Integration tests sit in the middle layer of the test pyramid, above unit tests.
* They verify the interactions and collaborations between different units or components of the system, ensuring that they work together correctly as a cohesive whole.
* Integration tests focus on testing the integration points between components, such as API endpoints, database interactions, external service integrations, or communication between modules.
* Integration tests are slower and more complex than unit tests because they involve more moving parts and often require setting up and tearing down test environments.
* In Node.js applications, integration tests may involve using testing frameworks like Supertest or Axios for API testing, database libraries like Knex or Sequelize for database testing, or mocking external services using tools like Nock.
#### End-to-End (E2E) Tests:
* End-to-end tests form the top layer of the test pyramid.
* They simulate real user interactions with the application from end to end, covering the entire application stack, including frontend interfaces, backend services, and external dependencies.
* End-to-end tests focus on verifying the application's behavior from the user's perspective, ensuring that all components work together seamlessly to deliver the intended functionality.
* E2E tests are the slowest and most complex type of tests because they involve running the entire application stack and often require setting up and deploying the application in a test environment.
* In Node.js applications, E2E tests may be written using frameworks like Cypress, Selenium, or Puppeteer for browser automation, or tools like SuperTest or TestCafe for API testing.
