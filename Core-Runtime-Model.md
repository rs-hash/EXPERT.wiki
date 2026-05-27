# 1. [ Execution Model](https://github.com/rs-hash/EXPERT/wiki/Execution-Model)

> JavaScript executes synchronously on a single call stack. Concurrency is achieved by delegating long-running operations to the host environment, such as browser Web APIs or Node.js native APIs. Once those operations complete, their callbacks are queued. The event loop coordinates execution by moving queued tasks onto the call stack only when the stack is empty. Microtasks, primarily Promise continuations, are prioritized and drained before macrotasks, which has important implications for execution ordering, rendering, and performance.
> The JavaScript execution model is the foundational architecture dictating how code is evaluated and executed. 

* **Single-Threaded:** JavaScript runs on a single main thread, meaning it can execute only one command at a time. It possesses a single Call Stack.
* **Event Loop & Concurrency:** To prevent blocking the main thread during time-consuming operations (like network requests or timers), JavaScript utilizes an asynchronous execution model. This is managed via the **Event Loop**, **Task Queue (Macrotasks)**, and **Microtask Queue** (e.g., Promises).
* **Non-Blocking I/O:** Asynchronous operations are delegated to the browser APIs (or Node.js C++ APIs). Once complete, their callbacks are pushed to the queues to be processed back on the main thread when the Call Stack is empty.

---

# 2. Execution Context
> ## Executive Summary: Execution Context At-A-Glance
> * **What It Is:** The physical memory container and wrapper environment created by the engine to compile, scope, and run a block of code.
> * **The Three Types:** Global Context (one per script), Functional Context (one created dynamically per function invocation), and Eval Context.
> * **Internal Anatomy:** Contains a **Lexical Environment** (key-value storage ledger for variables/functions plus a link to the parent scope chain) and a **Dynamic `this` Binding** property evaluated at call-time.
> * **The Two Phases:** 1. *Creation Phase:* Pre-parses code, registers functions, hoists `var` as `undefined`, and enforces the Temporal Dead Zone (TDZ) for `let`/`const`.
>     2. *Execution Phase:* Runs the compiled bytecode line-by-line and assigns actual values.
> * **Real-World Application:** Misunderstanding how lexical execution contexts freeze references inside variables leads directly to **Stale Closures** in asynchronous code and React hooks (e.g., `useEffect`), which can be remediated using functional state update architecture.


An Execution Context is an abstract environment created by the JS engine to evaluate and execute code. Think of it as the "scope wrap" of currently executing code.

There are three types of Execution Contexts:
1.  **Global Execution Context (GEC):** The default context. It creates the global object (`window` or `global`) and sets the `this` value to it.
2.  **Functional Execution Context (FEC):** Created whenever a function is invoked. Each function has its own context.
3.  **Eval Execution Context:** Created inside an `eval()` function (highly discouraged in production).

Every Execution Context has two distinct phases:
* **Creation Phase:** * Creates the Variable Object/Lexical Environment (stores function declarations and variables initialized as `undefined`—this is **Hoisting**).
    * Establishes the Scope Chain (outer environment references).
    * Determines the value of `this`.
* **Execution Phase:** Code is executed line-by-line, and values are assigned to variables.

---
# 3. Call Stack

The Call Stack is a LIFO (Last In, First Out) data structure used by the JavaScript engine to keep track of function invocations. 

* When a script starts, the engine creates the Global Execution Context and pushes it to the bottom of the Call Stack.
* When a function is called, the engine creates a new Functional Execution Context for it and pushes it to the top of the stack.
* When the function finishes executing, its context is popped off the top of the stack, and execution resumes where it left off in the calling context.
* **Stack Overflow:** Occurs when the stack exceeds its maximum size, typically caused by infinite recursion without a base case.

---

# 4. Memory Architecture (Stack vs. Heap)

The JS engine allocates memory in two distinct areas depending on the data type and lifecycle requirements.

### Stack Memory
* **Purpose:** Used for static memory allocation. It stores primitive values (`Number`, `String`, `Boolean`, `Undefined`, `Null`, `Symbol`, `BigInt`) and references (pointers) to objects.
* **Characteristics:** High-speed access, managed automatically by the operating system/engine via the Call Stack. Execution context variables live here.

### Heap Memory
* **Purpose:** Used for dynamic memory allocation. It stores complex data structures like `Objects`, `Arrays`, and `Functions`.
* **Characteristics:** Unstructured memory pool. Objects stored here do not have a fixed size and can grow dynamically. Accessing heap memory is slower than stack memory because it requires following a reference pointer from the stack.

---

# 5. Garbage Collection (GC)

Because JavaScript is a high-level language, memory management is automated via Garbage Collection. The GC daemon periodically scans memory to release allocated space that is no longer needed.

* **Reachability:** The core concept of modern JS garbage collection. A value is considered reachable if it can be accessed or used somehow from a set of root references (e.g., global variables, active local variables in the Call Stack).
* **Mark-and-Sweep Algorithm:** The standard algorithm used by modern engines (V8, SpiderMonkey):
    1.  **Mark:** The GC starts from the roots and "marks" (flags) all objects reachable from them.
    2.  **Sweep:** The GC scans the heap memory and unallocates/deletes any objects that were *not* marked as reachable.
* **Memory Leaks:** Occurs when objects are no longer needed but remain reachable through accidental references (e.g., forgotten global variables, uncleared `setInterval` timers, detached DOM nodes, unclosed closures).

---

## Comprehensive Question Bank for Technical Interviews

The following compilation represents all standard and edge-case questions frequently utilized in Lead/Senior Frontend engineering loops regarding these topics.

### Category A: Execution Model & Event Loop
1.  Explain how JavaScript handles concurrency despite being a single-threaded language.
2.  What is the difference between the Microtask Queue and the Macrotask (Task) Queue? Provide examples of APIs that populate each.
3.  Given code mixing `setTimeout`, `Promise.resolve`, `process.nextTick` (or `queueMicrotask`), and synchronous code, what is the exact output order?
4.  How does the Event Loop interact with the browser rendering pipeline (e.g., `requestAnimationFrame`)?
5.  What happens to the execution model if a synchronous block of code runs for 10 seconds? How do you remediate thread-blocking tasks in production?
6.  What are Web Workers, and how do they change or circumvent the single-threaded nature of JavaScript?

### Category B: Execution Context & Hoisting
7.  Walk through the lifecycle of an Execution Context. What occurs during the creation phase versus the execution phase?
8.  How does Hoisting work under the hood? Explain the behavioral difference in hoisting between `var`, `let`, `const`, and function declarations.
9.  What is the Temporal Dead Zone (TDZ), and how does the engine enforce it at the execution context level?
10. How is the Scope Chain formed during the creation of an Execution Context?
11. How does the execution context dynamically determine the value of the `this` keyword across implicit, explicit, new, and arrow function bindings?

### Category C: Call Stack & Execution Flow
12. Describe the step-by-step behavior of the Call Stack during a nested function invocation sequence.
13. What is a "Stack Overflow" error, what are its typical causes, and how do you programmatically prevent or debug it?
14. How do asynchronous callbacks (like a resolved network fetch) re-enter the Call Stack?
15. What is Tail Call Optimization (TCO)? Does JavaScript support it natively across all environments?
16. How do modern DevTools reconstruct asynchronous stack traces when debugging?

### Category D: Memory Management (Stack vs. Heap)
17. Contrast Stack memory and Heap memory regarding access speed, structural layout, and data types stored.
18. Explain what happens in memory when an object is assigned to another variable vs. when a primitive is assigned to another variable.
19. What is the difference between "Pass by Value" and "Pass by Reference" in JavaScript? Can you write a function that mutates a reference vs. one that reassigns it?
20. Why are primitive types immutable in JavaScript, and where are their modifications stored if you reassign a primitive variable?
21. How do structural sharing or immutable data structures (like Immutable.js or Immer) impact Stack and Heap memory overhead?

### Category E: Garbage Collection & Performance Opts
22. How does the Mark-and-Sweep algorithm differ from the older Reference-Counting algorithm? What structural flaw did Reference-Counting have?
23. What constitutes a "Root" reference in modern JavaScript Garbage Collection?
24. Identify the four most common types of Memory Leaks in a React or vanilla SPA application and explain how to mitigate them.
25. How do `WeakMap` and `WeakSet` differ from standard `Map` and `Set` concerning Garbage Collection? Give a real-world architectural use case for a `WeakMap`.
26. How do the V8 generational GC spaces (Young Generation / Scavenge vs. Old Generation / Mark-Sweep-Compact) optimize performance?
27. How would you use Chrome DevTools Memory Panel (Heap Snapshots, Allocation Timelines) to diagnose a progressive memory leak in production?

