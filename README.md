<!-- Banner (replace with your image if available) -->
<p align="center">
  <img src="https://coderpad.io/wp-content/uploads/2022/07/javascript-functions.png" />
</p>

<h1 align="center">🎯 JavaScript Function - Complete Guide</h1>

> ✅ *Author*: [Piyash Hasan](https://github.com/piyashhasan)  
> 📝 *Topic*: All About javaScript Function </br>
> 📅 *Published*: 01 February 2026

> A comprehensive guide to understanding JavaScript functions from beginner to advanced level. 🚀

---

## Table of Contents

1. [What is a Function?](#1-what-is-a-function)
2. [Why Use Functions?](#2-why-use-functions)
3. [Function Scope](#3-function-scope)
4. [Function Syntax](#4-function-syntax)
5. [Types of Functions](#5-types-of-functions)
6. [Function Declaration Methods](#6-function-declaration-methods)
7. [Calling Functions](#7-calling-functions)
8. [Hoisting Behavior](#8-hoisting-behavior)
9. [Parameters and Arguments](#9-parameters-and-arguments)
10. [The `this` Keyword](#10-the-this-keyword)
11. [Function Context Manipulation (call, apply, bind)](#11-function-context-manipulation)
12. [Closures](#12-closures)
13. [Currying](#13-currying)
14. [Arrow Functions](#14-arrow-functions)
15. [Higher-Order Functions](#15-higher-order-functions)
16. [Callback Functions](#16-callback-functions)
17. [Best Practices](#17-best-practices)

---

## 1. What is a Function?

A **function** is a reusable block of code designed to perform a specific task. Functions are one of the fundamental building blocks in JavaScript.

### Key Characteristics:
- Encapsulates code for reusability
- Can accept inputs (parameters)
- Can return outputs (return values)
- Executes only when called/invoked

### Basic Example:

```javascript
function greet() {
    console.log("Hello, World!");
}

greet(); // Output: Hello, World!
```

---

## 2. Why Use Functions?

### Benefits:

1. **Code Reusability**: Write once, use multiple times
2. **Modularity**: Break complex problems into smaller, manageable pieces
3. **Maintainability**: Easier to update and debug
4. **Abstraction**: Hide complex implementation details
5. **Organization**: Better code structure

### Programming Example:

```javascript
// Without function (repetitive code)
console.log("Welcome, John!");
console.log("Welcome, Sarah!");
console.log("Welcome, Mike!");

// With function (reusable)
function welcomeUser(name) {
    console.log(`Welcome, ${name}!`);
}

welcomeUser("John");
welcomeUser("Sarah");
welcomeUser("Mike");
```

### Real-Life Example:

Think of a function like a **coffee machine**:
- **Input**: Coffee beans, water (parameters)
- **Process**: Brewing (function logic)
- **Output**: Fresh coffee (return value)

```javascript
function makeCoffee(beans, water) {
    const coffee = `Coffee made with ${beans} beans and ${water}ml water`;
    return coffee;
}

const myCoffee = makeCoffee("Arabica", 200);
console.log(myCoffee); // Output: Coffee made with Arabica beans and 200ml water
```

---

## 3. Function Scope

Scope determines the accessibility (visibility) of variables.

### Types of Scope:

#### 3.1 Global Scope
Variables declared outside any function are in the global scope.

```javascript
let globalVar = "I'm global";

function showGlobal() {
    console.log(globalVar); // Accessible
}

showGlobal(); // Output: I'm global
console.log(globalVar); // Output: I'm global
```

#### 3.2 Function Scope (Local Scope)
Variables declared inside a function are only accessible within that function.

```javascript
function myFunction() {
    let localVar = "I'm local";
    console.log(localVar); // Accessible
}

myFunction(); // Output: I'm local
console.log(localVar); // Error: localVar is not defined
```

#### 3.3 Block Scope
Variables declared with `let` and `const` inside `{}` are block-scoped.

```javascript
if (true) {
    let blockVar = "I'm block-scoped";
    var functionVar = "I'm function-scoped";
    console.log(blockVar); // Accessible
}

console.log(functionVar); // Output: I'm function-scoped
console.log(blockVar); // Error: blockVar is not defined
```

#### 3.4 Lexical Scope
Inner functions have access to variables of outer functions.

```javascript
function outer() {
    let outerVar = "Outer";
    
    function inner() {
        console.log(outerVar); // Can access outer variable
    }
    
    inner();
}

outer(); // Output: Outer
```

---

## 4. Function Syntax

### Basic Syntax:

```javascript
function functionName(parameter1, parameter2, ...) {
    // Function body
    // Code to be executed
    return value; // Optional
}
```

### Components:

- **`function` keyword**: Declares a function
- **Function name**: Identifier for the function
- **Parameters**: Input values (optional)
- **Function body**: Code block `{}`
- **`return` statement**: Output value (optional)

### Example:

```javascript
function calculateSum(a, b) {
    let sum = a + b;
    return sum;
}

let result = calculateSum(5, 3);
console.log(result); // Output: 8
```

---

## 5. Types of Functions

### 5.1 Named Function

A function with a specific name.

```javascript
function add(a, b) {
    return a + b;
}

console.log(add(2, 3)); // Output: 5
```

### 5.2 Anonymous Function

A function without a name, typically assigned to a variable.

```javascript
const multiply = function(a, b) {
    return a * b;
};

console.log(multiply(4, 5)); // Output: 20
```

### 5.3 Arrow Function (ES6)

Shorter syntax for writing functions.

```javascript
const subtract = (a, b) => a - b;

console.log(subtract(10, 4)); // Output: 6

// With multiple statements
const greet = (name) => {
    let message = `Hello, ${name}!`;
    return message;
};

console.log(greet("Alice")); // Output: Hello, Alice!
```

### 5.4 IIFE (Immediately Invoked Function Expression)

A function that runs as soon as it's defined.

```javascript
(function() {
    console.log("I run immediately!");
})();
// Output: I run immediately!

// With parameters
(function(name) {
    console.log(`Hello, ${name}!`);
})("John");
// Output: Hello, John!

// Arrow function IIFE
(() => {
    console.log("Arrow IIFE!");
})();
// Output: Arrow IIFE!
```

**Use Cases**:
- Avoid polluting global scope
- Create private variables
- Module pattern

```javascript
const counter = (function() {
    let count = 0; // Private variable
    
    return {
        increment: function() {
            count++;
            return count;
        },
        decrement: function() {
            count--;
            return count;
        },
        getCount: function() {
            return count;
        }
    };
})();

console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.getCount()); // 2
console.log(counter.count); // undefined (private)
```

### 5.5 Constructor Function

Used to create objects (before ES6 classes).

```javascript
function Person(name, age) {
    this.name = name;
    this.age = age;
    this.greet = function() {
        console.log(`Hi, I'm ${this.name}`);
    };
}

const person1 = new Person("John", 30);
person1.greet(); // Output: Hi, I'm John
```

### 5.6 Generator Function

Can pause and resume execution.

```javascript
function* numberGenerator() {
    yield 1;
    yield 2;
    yield 3;
}

const gen = numberGenerator();
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
console.log(gen.next().value); // 3
```

### 5.7 Async Function

Handles asynchronous operations.

```javascript
async function fetchData() {
    try {
        const response = await fetch('https://api.example.com/data');
        const data = await response.json();
        return data;
    } catch (error) {
        console.error("Error:", error);
    }
}
```

---

## 6. Function Declaration Methods

### Method 1: Function Declaration

```javascript
function sayHello() {
    console.log("Hello!");
}
```

**Characteristics**:
- Hoisted (can be called before declaration)
- Has a name
- Creates a function in the current scope

### Method 2: Function Expression

```javascript
const sayGoodbye = function() {
    console.log("Goodbye!");
};
```

**Characteristics**:
- Not hoisted
- Can be anonymous or named
- Assigned to a variable

### Method 3: Arrow Function Expression

```javascript
const greet = (name) => {
    return `Hello, ${name}!`;
};

// Shorthand for single expression
const greetShort = name => `Hello, ${name}!`;
```

### Method 4: Function Constructor (Not Recommended)

```javascript
const sum = new Function('a', 'b', 'return a + b');
console.log(sum(2, 3)); // Output: 5
```

**Note**: Avoid this method due to security and performance issues.

### Method 5: Method Definition (in Objects)

```javascript
const person = {
    name: "John",
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    },
    // ES6 shorthand
    introduce() {
        console.log(`My name is ${this.name}`);
    }
};

person.greet(); // Output: Hello, I'm John
person.introduce(); // Output: My name is John
```

---

## 7. Calling Functions

### 7.1 Standard Function Call

Use parentheses `()` to invoke a function.

```javascript
function sayHello() {
    console.log("Hello!");
}

sayHello(); // Output: Hello!
```

### 7.2 Function with Return Value

```javascript
function add(a, b) {
    return a + b;
}

let result = add(5, 3);
console.log(result); // Output: 8
```

### 7.3 Function Without Return Value

Functions without a `return` statement return `undefined`.

```javascript
function noReturn() {
    console.log("No return here");
}

let result = noReturn(); // Output: No return here
console.log(result); // Output: undefined
```

### 7.4 Calling vs Referencing a Function

```javascript
function greet() {
    return "Hello!";
}

// Calling the function (with parentheses)
console.log(greet()); // Output: Hello!

// Referencing the function (without parentheses)
console.log(greet); // Output: [Function: greet]

// Useful for passing functions as arguments
function executeFunction(func) {
    return func();
}

console.log(executeFunction(greet)); // Output: Hello!
```

**Key Difference**:
- `functionName()` → Executes the function
- `functionName` → References the function object

---

## 8. Hoisting Behavior

**Hoisting** is JavaScript's behavior of moving declarations to the top of their scope during compilation.

### Function Declarations are Hoisted

```javascript
// This works!
greet(); // Output: Hello!

function greet() {
    console.log("Hello!");
}
```

**Explanation**: Function declarations are fully hoisted, meaning they can be called before they appear in the code.

### Function Expressions are NOT Hoisted

```javascript
// This causes an error!
sayGoodbye(); // Error: Cannot access 'sayGoodbye' before initialization

const sayGoodbye = function() {
    console.log("Goodbye!");
};
```

**Explanation**: 
- The variable `sayGoodbye` is hoisted but not initialized
- It remains in the "temporal dead zone" until the line where it's assigned
- Only the variable declaration is hoisted, not the function assignment

### Comparison:

```javascript
console.log(typeof funcDeclaration); // function
console.log(typeof funcExpression);  // undefined

function funcDeclaration() {
    return "I'm hoisted!";
}

var funcExpression = function() {
    return "I'm not hoisted!";
};
```

### Best Practice:
Declare functions before using them to avoid confusion and potential errors.

---

## 9. Parameters and Arguments

### 9.1 What are Parameters?

**Parameters** are variables listed in the function definition.

```javascript
function greet(name) { // 'name' is a parameter
    console.log(`Hello, ${name}!`);
}
```

### 9.2 What are Arguments?

**Arguments** are actual values passed to the function when called.

```javascript
greet("Alice"); // 'Alice' is an argument
```

### 9.3 Single Parameter

```javascript
function square(num) {
    return num * num;
}

console.log(square(5)); // Output: 25
```

### 9.4 Multiple Parameters

```javascript
function calculateArea(length, width) {
    return length * width;
}

console.log(calculateArea(5, 3)); // Output: 15
```

### 9.5 Default Parameters (ES6)

```javascript
function greet(name = "Guest") {
    console.log(`Hello, ${name}!`);
}

greet(); // Output: Hello, Guest!
greet("John"); // Output: Hello, John!

// Multiple default parameters
function createUser(name = "Anonymous", role = "User") {
    return { name, role };
}

console.log(createUser()); // { name: 'Anonymous', role: 'User' }
console.log(createUser("Alice")); // { name: 'Alice', role: 'User' }
console.log(createUser("Bob", "Admin")); // { name: 'Bob', role: 'Admin' }
```

### 9.6 Parameters vs Arguments

| **Parameters** | **Arguments** |
|----------------|---------------|
| Variables in function definition | Actual values passed to function |
| Placeholders | Real data |
| Defined when creating function | Provided when calling function |

```javascript
function add(a, b) { // a, b are parameters
    return a + b;
}

add(5, 3); // 5, 3 are arguments
```

### 9.7 Rest Parameters (`...`)

Collects multiple arguments into an array.

```javascript
function sum(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

console.log(sum(1, 2, 3)); // Output: 6
console.log(sum(1, 2, 3, 4, 5)); // Output: 15

// With other parameters
function introduce(greeting, ...names) {
    console.log(`${greeting}, ${names.join(" and ")}!`);
}

introduce("Hello", "Alice", "Bob", "Charlie");
// Output: Hello, Alice and Bob and Charlie!
```

### 9.8 Spread Operator (`...`)

Expands an array into individual elements.

```javascript
function multiply(a, b, c) {
    return a * b * c;
}

const numbers = [2, 3, 4];
console.log(multiply(...numbers)); // Output: 24

// Copying arrays
const arr1 = [1, 2, 3];
const arr2 = [...arr1];
console.log(arr2); // [1, 2, 3]

// Merging arrays
const arr3 = [4, 5, 6];
const merged = [...arr1, ...arr3];
console.log(merged); // [1, 2, 3, 4, 5, 6]
```

### 9.9 Rest vs Spread Operator

| **Rest Operator** | **Spread Operator** |
|-------------------|---------------------|
| Used in function parameters | Used in function calls/arrays |
| Collects items into an array | Expands array into individual items |
| `function sum(...args)` | `func(...array)` |

```javascript
// REST: Collecting arguments
function logAll(...items) {
    console.log(items); // Array of all arguments
}

logAll(1, 2, 3); // [1, 2, 3]

// SPREAD: Expanding array
const nums = [1, 2, 3];
console.log(...nums); // 1 2 3 (individual values)
```

---

## 10. The `this` Keyword

The `this` keyword refers to the object that is executing the current function.

### 10.1 Global Context

```javascript
console.log(this); // In browser: Window object
                   // In Node.js: global object
```

### 10.2 Object Method

`this` refers to the object that owns the method.

```javascript
const person = {
    name: "John",
    age: 30,
    greet: function() {
        console.log(`Hi, I'm ${this.name}`);
    }
};

person.greet(); // Output: Hi, I'm John
```

### 10.3 Regular Function

In regular functions, `this` depends on how the function is called.

```javascript
function showThis() {
    console.log(this);
}

showThis(); // In browser: Window (in strict mode: undefined)

const obj = {
    method: showThis
};

obj.method(); // Output: obj object
```

### 10.4 Arrow Functions

Arrow functions don't have their own `this`; they inherit it from the parent scope.

```javascript
const person = {
    name: "Alice",
    regularFunc: function() {
        console.log(this.name); // Alice
    },
    arrowFunc: () => {
        console.log(this.name); // undefined (this refers to global)
    }
};

person.regularFunc(); // Output: Alice
person.arrowFunc(); // Output: undefined
```

### 10.5 Event Handlers

In event handlers, `this` refers to the element that received the event.

```javascript
document.querySelector('button').addEventListener('click', function() {
    console.log(this); // The button element
});

// Arrow function
document.querySelector('button').addEventListener('click', () => {
    console.log(this); // Window object (not the button)
});
```

### 10.6 Constructor Functions

`this` refers to the newly created object.

```javascript
function Car(model) {
    this.model = model;
    this.start = function() {
        console.log(`${this.model} is starting`);
    };
}

const myCar = new Car("Tesla");
myCar.start(); // Output: Tesla is starting
```

---

## 11. Function Context Manipulation

### 11.1 `call()` Method

Calls a function with a given `this` value and arguments provided individually.

```javascript
function greet(greeting, punctuation) {
    console.log(`${greeting}, ${this.name}${punctuation}`);
}

const person = { name: "John" };

greet.call(person, "Hello", "!"); 
// Output: Hello, John!
```

**Syntax**: `function.call(thisArg, arg1, arg2, ...)`

### 11.2 `apply()` Method

Similar to `call()`, but arguments are passed as an array.

```javascript
function introduce(greeting, age) {
    console.log(`${greeting}, I'm ${this.name} and I'm ${age} years old`);
}

const person = { name: "Alice" };

introduce.apply(person, ["Hi", 25]);
// Output: Hi, I'm Alice and I'm 25 years old
```

**Syntax**: `function.apply(thisArg, [argsArray])`

### 11.3 `bind()` Method

Creates a new function with a fixed `this` value (doesn't call immediately).

```javascript
const person = {
    name: "Bob",
    greet: function() {
        console.log(`Hello, I'm ${this.name}`);
    }
};

const greetFunction = person.greet;
greetFunction(); // Output: Hello, I'm undefined (this is lost)

const boundGreet = person.greet.bind(person);
boundGreet(); // Output: Hello, I'm Bob
```

**Syntax**: `function.bind(thisArg, arg1, arg2, ...)`

### 11.4 Comparison: call vs apply vs bind

| Method | Executes Immediately | Arguments Format |
|--------|---------------------|------------------|
| `call()` | Yes | Individual arguments |
| `apply()` | Yes | Array of arguments |
| `bind()` | No (returns new function) | Individual arguments |

```javascript
function sum(a, b, c) {
    return a + b + c;
}

// call
console.log(sum.call(null, 1, 2, 3)); // 6

// apply
console.log(sum.apply(null, [1, 2, 3])); // 6

// bind
const boundSum = sum.bind(null, 1, 2, 3);
console.log(boundSum()); // 6
```

### 11.5 Practical Examples

```javascript
// Finding max value in array
const numbers = [5, 6, 2, 3, 7];
const max = Math.max.apply(null, numbers);
console.log(max); // 7

// Borrowing methods
const person1 = {
    name: "John",
    greet: function() {
        console.log(`Hi, I'm ${this.name}`);
    }
};

const person2 = { name: "Jane" };

person1.greet.call(person2); // Output: Hi, I'm Jane

// Partial application with bind
function multiply(a, b) {
    return a * b;
}

const double = multiply.bind(null, 2);
console.log(double(5)); // 10
console.log(double(10)); // 20
```

---

## 12. Closures

A **closure** is a function that has access to variables in its outer (enclosing) function's scope, even after the outer function has returned.

### 12.1 Basic Closure

```javascript
function outer() {
    let counter = 0;
    
    function inner() {
        counter++;
        console.log(counter);
    }
    
    return inner;
}

const increment = outer();
increment(); // 1
increment(); // 2
increment(); // 3
```

### 12.2 How Closures Work

```javascript
function createGreeter(greeting) {
    return function(name) {
        console.log(`${greeting}, ${name}!`);
    };
}

const sayHello = createGreeter("Hello");
const sayHi = createGreeter("Hi");

sayHello("Alice"); // Hello, Alice!
sayHi("Bob"); // Hi, Bob!
```

### 12.3 Private Variables

```javascript
function bankAccount(initialBalance) {
    let balance = initialBalance; // Private variable
    
    return {
        deposit: function(amount) {
            balance += amount;
            return balance;
        },
        withdraw: function(amount) {
            if (amount <= balance) {
                balance -= amount;
                return balance;
            } else {
                console.log("Insufficient funds");
            }
        },
        getBalance: function() {
            return balance;
        }
    };
}

const myAccount = bankAccount(1000);
console.log(myAccount.getBalance()); // 1000
myAccount.deposit(500); // 1500
myAccount.withdraw(200); // 1300
console.log(myAccount.balance); // undefined (private)
```

### 12.4 Closures in Loops (Common Pitfall)

**Problem**:

```javascript
for (var i = 1; i <= 3; i++) {
    setTimeout(function() {
        console.log(i);
    }, 1000);
}
// Output: 4, 4, 4 (not 1, 2, 3)
```

**Solution 1: Using `let`**:

```javascript
for (let i = 1; i <= 3; i++) {
    setTimeout(function() {
        console.log(i);
    }, 1000);
}
// Output: 1, 2, 3
```

**Solution 2: IIFE Closure**:

```javascript
for (var i = 1; i <= 3; i++) {
    (function(j) {
        setTimeout(function() {
            console.log(j);
        }, 1000);
    })(i);
}
// Output: 1, 2, 3
```

### 12.5 Practical Uses

**Memoization**:

```javascript
function memoize(fn) {
    const cache = {};
    return function(...args) {
        const key = JSON.stringify(args);
        if (cache[key]) {
            console.log("From cache");
            return cache[key];
        }
        const result = fn(...args);
        cache[key] = result;
        return result;
    };
}

const expensiveFunction = memoize(function(n) {
    console.log("Computing...");
    return n * n;
});

console.log(expensiveFunction(5)); // Computing... 25
console.log(expensiveFunction(5)); // From cache 25
```

---

## 13. Currying

**Currying** is a technique of transforming a function with multiple arguments into a sequence of functions, each taking a single argument.

### 13.1 Basic Currying

```javascript
// Regular function
function add(a, b, c) {
    return a + b + c;
}

console.log(add(1, 2, 3)); // 6

// Curried function
function curriedAdd(a) {
    return function(b) {
        return function(c) {
            return a + b + c;
        };
    };
}

console.log(curriedAdd(1)(2)(3)); // 6

// Arrow function syntax
const curriedAddArrow = a => b => c => a + b + c;
console.log(curriedAddArrow(1)(2)(3)); // 6
```

### 13.2 Partial Application

```javascript
function multiply(a) {
    return function(b) {
        return a * b;
    };
}

const double = multiply(2);
const triple = multiply(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15
```

### 13.3 Practical Examples

**Configuration Function**:

```javascript
const log = level => message => timestamp => {
    console.log(`[${timestamp}] [${level}] ${message}`);
};

const errorLog = log("ERROR");
const infoLog = log("INFO");

errorLog("System failure")(new Date().toISOString());
// [2024-01-01T12:00:00.000Z] [ERROR] System failure

infoLog("User logged in")(new Date().toISOString());
// [2024-01-01T12:00:00.000Z] [INFO] User logged in
```

**Discount Calculator**:

```javascript
const discount = discountPercent => price => {
    return price - (price * discountPercent / 100);
};

const tenPercentOff = discount(10);
const twentyPercentOff = discount(20);

console.log(tenPercentOff(100)); // 90
console.log(twentyPercentOff(100)); // 80
```

### 13.4 Generic Curry Function

```javascript
function curry(fn) {
    return function curried(...args) {
        if (args.length >= fn.length) {
            return fn.apply(this, args);
        } else {
            return function(...nextArgs) {
                return curried.apply(this, args.concat(nextArgs));
            };
        }
    };
}

function sum(a, b, c) {
    return a + b + c;
}

const curriedSum = curry(sum);

console.log(curriedSum(1)(2)(3)); // 6
console.log(curriedSum(1, 2)(3)); // 6
console.log(curriedSum(1)(2, 3)); // 6
console.log(curriedSum(1, 2, 3)); // 6
```

### 13.5 Benefits of Currying

- **Reusability**: Create specialized functions from general ones
- **Composition**: Easier function composition
- **Readability**: More declarative code
- **Partial Application**: Pre-configure functions with some arguments

---

## 14. Arrow Functions

Arrow functions provide a shorter syntax and lexical `this` binding.

### 14.1 Basic Syntax

```javascript
// Traditional function
const add = function(a, b) {
    return a + b;
};

// Arrow function
const addArrow = (a, b) => {
    return a + b;
};

// Concise arrow function (implicit return)
const addConcise = (a, b) => a + b;

console.log(addConcise(2, 3)); // 5
```

### 14.2 Syntax Variations

```javascript
// No parameters
const greet = () => console.log("Hello!");

// Single parameter (parentheses optional)
const square = x => x * x;
const squareWithParens = (x) => x * x;

// Multiple parameters
const multiply = (a, b) => a * b;

// Multiple statements (requires braces and explicit return)
const calculate = (a, b) => {
    const sum = a + b;
    const product = a * b;
    return { sum, product };
};

// Returning object literal (wrap in parentheses)
const createPerson = (name, age) => ({ name, age });
console.log(createPerson("John", 30)); // { name: 'John', age: 30 }
```

### 14.3 Lexical `this` Binding

```javascript
const person = {
    name: "Alice",
    hobbies: ["reading", "coding"],
    
    // Regular function
    showHobbiesRegular: function() {
        this.hobbies.forEach(function(hobby) {
            console.log(`${this.name} likes ${hobby}`);
            // 'this' is undefined in strict mode
        });
    },
    
    // Arrow function
    showHobbiesArrow: function() {
        this.hobbies.forEach(hobby => {
            console.log(`${this.name} likes ${hobby}`);
            // 'this' refers to person object
        });
    }
};

person.showHobbiesArrow();
// Alice likes reading
// Alice likes coding
```

### 14.4 Limitations

```javascript
// Cannot be used as constructors
const Person = (name) => {
    this.name = name;
};
// const p = new Person("John"); // Error!

// No 'arguments' object
const sum = () => {
    console.log(arguments); // ReferenceError
};

// Use rest parameters instead
const sumRest = (...args) => {
    return args.reduce((total, num) => total + num, 0);
};
console.log(sumRest(1, 2, 3, 4)); // 10

// Cannot be used as methods (loses context)
const obj = {
    value: 10,
    increment: () => {
        this.value++; // 'this' doesn't refer to obj
    }
};
```

---

## 15. Higher-Order Functions

A **higher-order function** is a function that either takes one or more functions as arguments or returns a function.

### 15.1 Functions as Arguments

```javascript
function calculate(operation, a, b) {
    return operation(a, b);
}

const add = (x, y) => x + y;
const multiply = (x, y) => x * y;

console.log(calculate(add, 5, 3)); // 8
console.log(calculate(multiply, 5, 3)); // 15
```

### 15.2 Functions Returning Functions

```javascript
function createMultiplier(multiplier) {
    return function(number) {
        return number * multiplier;
    };
}

const double = createMultiplier(2);
const triple = createMultiplier(3);

console.log(double(5)); // 10
console.log(triple(5)); // 15
```

### 15.3 Built-in Higher-Order Functions

**Array Methods**:

```javascript
const numbers = [1, 2, 3, 4, 5];

// map - Transform each element
const doubled = numbers.map(num => num * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter - Select elements that pass a test
const evenNumbers = numbers.filter(num => num % 2 === 0);
console.log(evenNumbers); // [2, 4]

// reduce - Reduce array to single value
const sum = numbers.reduce((total, num) => total + num, 0);
console.log(sum); // 15

// forEach - Execute function for each element
numbers.forEach(num => console.log(num * 2));

// find - Find first element that matches
const firstEven = numbers.find(num => num % 2 === 0);
console.log(firstEven); // 2

// some - Check if at least one element matches
const hasEven = numbers.some(num => num % 2 === 0);
console.log(hasEven); // true

// every - Check if all elements match
const allPositive = numbers.every(num => num > 0);
console.log(allPositive); // true
```

### 15.4 Function Composition

```javascript
const add5 = x => x + 5;
const multiply3 = x => x * 3;
const subtract2 = x => x - 2;

// Manual composition
const result = subtract2(multiply3(add5(10)));
console.log(result); // 43

// Compose function
const compose = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x);

const calculate = compose(subtract2, multiply3, add5);
console.log(calculate(10)); // 43

// Pipe function (left to right)
const pipe = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);

const calculatePipe = pipe(add5, multiply3, subtract2);
console.log(calculatePipe(10)); // 43
```

---

## 16. Callback Functions

A **callback function** is a function passed as an argument to another function and executed later.

### 16.1 Synchronous Callbacks

```javascript
function greet(name, callback) {
    console.log(`Hello, ${name}!`);
    callback();
}

function sayGoodbye() {
    console.log("Goodbye!");
}

greet("Alice", sayGoodbye);
// Output:
// Hello, Alice!
// Goodbye!
```

### 16.2 Asynchronous Callbacks

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timeout callback");
}, 2000);

console.log("End");

// Output:
// Start
// End
// Timeout callback (after 2 seconds)
```

### 16.3 Array Methods with Callbacks

```javascript
const numbers = [1, 2, 3, 4, 5];

numbers.forEach(function(num, index) {
    console.log(`Index ${index}: ${num}`);
});

const squared = numbers.map(num => num ** 2);
console.log(squared); // [1, 4, 9, 16, 25]
```

### 16.4 Event Listeners

```javascript
// Browser environment
document.getElementById('myButton').addEventListener('click', function() {
    console.log("Button clicked!");
});

// Arrow function callback
document.getElementById('myButton').addEventListener('click', () => {
    console.log("Button clicked with arrow function!");
});
```

### 16.5 Callback Hell (Anti-pattern)

```javascript
// Nested callbacks - hard to read and maintain
getData(function(a) {
    getMoreData(a, function(b) {
        getMoreData(b, function(c) {
            getMoreData(c, function(d) {
                console.log(d);
            });
        });
    });
});

// Better approach: Promises or async/await
async function fetchData() {
    const a = await getData();
    const b = await getMoreData(a);
    const c = await getMoreData(b);
    const d = await getMoreData(c);
    console.log(d);
}
```

---

## 17. Best Practices

### 17.1 Naming Conventions

```javascript
// Use descriptive names
// Bad
function f(x, y) { return x + y; }

// Good
function calculateSum(num1, num2) { return num1 + num2; }

// Use verb for function names
function getUserData() { /* ... */ }
function validateEmail() { /* ... */ }
function sendNotification() { /* ... */ }
```

### 17.2 Single Responsibility

```javascript
// Bad - function does too much
function processUser(user) {
    validateUser(user);
    saveToDatabase(user);
    sendWelcomeEmail(user);
    logActivity(user);
}

// Good - separate concerns
function processUser(user) {
    if (!isValidUser(user)) return false;
    const savedUser = saveUser(user);
    notifyUser(savedUser);
    return savedUser;
}

function isValidUser(user) { /* ... */ }
function saveUser(user) { /* ... */ }
function notifyUser(user) { /* ... */ }
```

### 17.3 Avoid Side Effects

```javascript
// Bad - modifies external state
let total = 0;
function addToTotal(num) {
    total += num; // Side effect
}

// Good - pure function
function add(a, b) {
    return a + b; // No side effects
}
```

### 17.4 Use Default Parameters

```javascript
// Bad
function greet(name) {
    name = name || "Guest";
    console.log(`Hello, ${name}!`);
}

// Good
function greet(name = "Guest") {
    console.log(`Hello, ${name}!`);
}
```

### 17.5 Keep Functions Small

```javascript
// A function should do one thing well
// Aim for 20-30 lines maximum
function calculateTotalPrice(items) {
    return items.reduce((total, item) => total + item.price, 0);
}
```

### 17.6 Use Arrow Functions Appropriately

```javascript
// Good for callbacks and functional programming
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);

// Avoid for methods needing 'this'
const obj = {
    value: 10,
    // Bad
    incrementArrow: () => this.value++,
    // Good
    increment: function() { this.value++; }
};
```

### 17.7 Document Complex Functions

```javascript
/**
 * Calculates the compound interest
 * @param {number} principal - Initial amount
 * @param {number} rate - Interest rate (as decimal)
 * @param {number} time - Time period in years
 * @returns {number} Final amount with compound interest
 */
function calculateCompoundInterest(principal, rate, time) {
    return principal * Math.pow((1 + rate), time);
}
```

### 17.8 Error Handling

```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }
    return a / b;
}

try {
    console.log(divide(10, 0));
} catch (error) {
    console.error(error.message);
}
```

---

## Summary

JavaScript functions are powerful and versatile:

1. **Functions** encapsulate reusable code blocks
2. **Scope** determines variable accessibility
3. **Different types**: Named, anonymous, arrow, IIFE, async, etc.
4. **Hoisting** affects function availability
5. **Parameters & Arguments** enable flexible inputs
6. **`this` keyword** provides context
7. **call/apply/bind** manipulate function context
8. **Closures** enable private data and state persistence
9. **Currying** transforms multi-argument functions
10. **Higher-order functions** enable functional programming
11. **Callbacks** handle asynchronous operations

Master these concepts to write clean, efficient, and maintainable JavaScript code!

---

## Additional Resources

- [MDN Web Docs - Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [JavaScript.info - Functions](https://javascript.info/function-basics)
- [W3Schools JavaScript - Functions](https://www.w3schools.com/)

---


## 🤝 Contributing

Contributions are welcome! If you find any errors or want to add more examples:

1. Fork the repository
2. Create your feature branch (git checkout -b feature/AmazingFeature)
3. Commit your changes (git commit -m 'Add some AmazingFeature')
4. Push to the branch (git push origin feature/AmazingFeature)
5. Open a Pull Request

---

## 🌟 Show Your Support

If you found this guide helpful, please give it a ⭐️!

---

## 📞 Connect

- *GitHub:* [Piyash Hasan](https://github.com/Piyashhasan)
- *LinkedIn:* [Piyash Hasan](https://www.linkedin.com/in/piyashhasan/)

---

<div align="center">
  <strong>Happy Coding! 🚀</strong>
  <br>
  Made with ❤️ by JavaScript Developers
</div>