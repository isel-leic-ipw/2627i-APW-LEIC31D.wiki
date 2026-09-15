**Lessons:**
* _08-09-2025_ - [Lesson 01 - APQ intro; Web Architecture Overview; Technologies](#lesson-01)
* _09-09-2025_ - [Lesson 02 - Javascript Type System](#lesson-02)
* _15-09-2025_ - [Lesson 03 - Javascript Functions; Arrays;](#lesson-03)

***

## <a name="lesson-01">Lesson 01 - APW intro; Web Architecture Overview; Technologies</a>

* Introduction to the Web Programming and Architecture (APW) course
* Assessment rules
* Overview of Web architecture: Client, Server, and the HTTP protocol.
* **Technologies:**
  * **Client:** HTML, CSS, JavaScript
  * **Protocol:** HTTP
  * **Server:** There are several programmable technology options available, using most programming languages, **including JavaScript**.
* **Historical evolution of JavaScript**:
  * from its inception in 1995, initially as a *scripting* language for the **browser**,
  * to its execution in the **Node.js** environment.

## <a name="lesson-02">Lesson 02 - Javascript Type System</a>

* Analysis of the characteristics of the JavaScript programming language, such as **dynamic**, **untyped**, and **interpreted**.
* **Dynamic** — Properties can be added and removed at runtime:
  * `obj.new_prop` — add a property that does not exist.
  * `delete obj.prop` — remove an existing property.
* **Development environment:**
  * Strict mode: `"use strict"`
  * Editor, e.g., Visual Studio Code
* **Scopes:**
  * `let` and `const` — variables that **cannot be accessed outside the block**
    in which they were declared. They are also subject to the *Temporal Dead
    Zone (TDZ)*.
  * `var` — function-scoped variable. **Not recommended** for use.
* **ECMAScript type system:** `Object` and **Primitives** (all types that are not `Object`).
* **Primitive types:** `Undefined`, `Null`, `Boolean`, `Number`, `String`.
* `typeof` and `instanceof` operators: 
  * `typeof` - returns a string describing the type of a value.
  * `instanceof` -  checks whether an object is of a particular type.
* **Object literal:** `{ prop1: value1, prop: value2, … }`
* **Properties** are members of an object that store values.
  * A property that stores a function is called a **method**.
* Property accessors provide access to an object's properties:
  * dot notation e.g. `obj.propName`
  * bracket notation e.g. `obj["propName"]`

## <a name="lesson-03">Lesson 03 - Javascript Functions; Arrays;</a>

* **Functions** are **first-class objects** — functions have many of the same capabilities as other JavaScript objects:
  * They can be assigned to variables.
  * They can be passed as arguments.
  * They can have properties defined by the programmer (fields or methods).
* **Functions** have an additional capability compared with ordinary objects: they can be **invoked**.
* **Object introspection in JavaScript:**
  * Enumerating an object's property names — `for (let key in objRef)`
  * Accessing a **property** whose name is given by an expression — `obj[exp]`
  * Calling a method whose name is given by an expression — `obj[exp]()`
* **Arrays — Basics:**
  * Array literal e.g. `[10, 20, 30]`
  * May contain values of **different types**: `let values = [10, "hello", true, null]`
  * `numbers.push(40)` — adds an element to the end.
  * `numbers.unshift(5)` — adds an element to the beginning.
  * `numbers.pop()` — removes the last element.
  * `numbers.shift()` — removes the first element.
  * Iterating over an array: `for (let value of numbers) { ... }`
