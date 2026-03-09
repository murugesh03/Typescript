# 📘 TypeScript — Complete Concepts Guide

> A comprehensive, beginner-to-advanced reference covering every TypeScript concept with detailed explanations, syntax, and real code examples. TypeScript is a **strongly-typed superset of JavaScript** that compiles to plain JavaScript.

---

## 📚 Table of Contents

1. [Introduction to TypeScript](#1-introduction-to-typescript)
2. [Basic Types](#2-basic-types)
3. [Type Annotations & Inference](#3-type-annotations--type-inference)
4. [Interfaces](#4-interfaces)
5. [Type Aliases](#5-type-aliases)
6. [Functions in TypeScript](#6-functions-in-typescript)
7. [Arrays & Tuples](#7-arrays--tuples)
8. [Objects & Object Types](#8-objects--object-types)
9. [Union & Intersection Types](#9-union--intersection-types)
10. [Literal Types & Template Literal Types](#10-literal-types--template-literal-types)
11. [Enums](#11-enums)
12. [Classes in TypeScript](#12-classes-in-typescript)
13. [Generics](#13-generics)
14. [Utility Types](#14-utility-types)
15. [Conditional Types](#15-conditional-types)
16. [Mapped Types](#16-mapped-types)
17. [Type Guards & Narrowing](#17-type-guards--narrowing)
18. [Keyof, Typeof & Indexed Access Types](#18-keyof-typeof--indexed-access-types)
19. [Modules & Namespaces](#19-modules--namespaces)
20. [Declaration Files & @types](#20-declaration-files--types)
21. [Decorators](#21-decorators)
22. [Advanced Function Types](#22-advanced-function-types)
23. [Error Handling in TypeScript](#23-error-handling-in-typescript)
24. [Async / Await & Promises in TypeScript](#24-async--await--promises-in-typescript)
25. [DOM Manipulation in TypeScript](#25-dom-manipulation-in-typescript)
26. [Generics — Advanced Patterns](#26-generics--advanced-patterns)
27. [Discriminated Unions & Exhaustiveness Checking](#27-discriminated-unions--exhaustiveness-checking)
28. [Infer Keyword & Type Extraction](#28-infer-keyword--type-extraction)
29. [Recursive Types](#29-recursive-types)
30. [TypeScript with React (TSX)](#30-typescript-with-react-tsx)
31. [Configuration: tsconfig.json](#31-configuration-tsconfigjson)
32. [TypeScript Best Practices](#32-typescript-best-practices)
33. [Design Patterns in TypeScript](#33-design-patterns-in-typescript)
34. [TypeScript Compiler API & Advanced Tools](#34-typescript-compiler-api--advanced-tools)
35. [Migration: JS to TS](#35-migration-js-to-ts)

---

## 1. Introduction to TypeScript

### What is TypeScript?

TypeScript is an **open-source, strongly-typed programming language** developed and maintained by Microsoft. It is a strict **syntactical superset of JavaScript** — meaning every valid JavaScript program is also a valid TypeScript program.

```
JavaScript Code
      ↓
+ Type Annotations
+ Interfaces
+ Generics
+ Enums
+ Decorators
      ↓
TypeScript Code (.ts / .tsx)
      ↓
TypeScript Compiler (tsc)
      ↓
Plain JavaScript (.js) — runs anywhere JS runs
```

### Why Use TypeScript?

| Feature | JavaScript | TypeScript |
|---|---|---|
| Type Safety | ❌ Dynamic | ✅ Static |
| IDE Support | Basic | Excellent (autocomplete, refactoring) |
| Catch Errors | At runtime | At compile time |
| Refactoring | Risky | Safe |
| Self-documenting | No | Yes (types as docs) |
| Large Codebases | Hard | Manageable |

### Installation & Setup

```bash
# Install TypeScript globally:
npm install -g typescript

# Check version:
tsc --version

# Initialize a TypeScript project:
mkdir my-ts-project && cd my-ts-project
npm init -y
npm install --save-dev typescript

# Create tsconfig.json:
npx tsc --init

# Compile a file:
tsc app.ts          # produces app.js
tsc app.ts --watch  # watch mode (recompile on changes)

# Compile entire project (uses tsconfig.json):
tsc
tsc --watch
```

### Your First TypeScript Program

```typescript
// hello.ts

// Type annotation — TypeScript-specific syntax
function greet(name: string): string {
  return `Hello, ${name}!`;
}

// TypeScript catches type errors at COMPILE TIME:
console.log(greet("Alice"));     // ✅ "Hello, Alice!"
// console.log(greet(42));       // ❌ Compile error: Argument of type 'number'
                                  //    is not assignable to parameter of type 'string'

// Type inference — TypeScript figures out the type:
let message = greet("World");    // TypeScript knows: message: string
// message = 100;                // ❌ Error: Type 'number' not assignable to 'string'

// Interface:
interface User {
  id: number;
  name: string;
  email: string;
  isAdmin?: boolean;  // optional property
}

const user: User = {
  id: 1,
  name: "Alice",
  email: "alice@example.com"
};

// Generic function:
function firstElement<T>(arr: T[]): T | undefined {
  return arr[0];
}

const firstNum  = firstElement([1, 2, 3]);    // type: number | undefined
const firstStr  = firstElement(["a", "b"]);   // type: string | undefined
```

---

## 2. Basic Types

### Primitive Types

```typescript
// ─── Number ───────────────────────────────────────────────
let age: number         = 30;
let price: number       = 9.99;
let hex: number         = 0xff;
let binary: number      = 0b1010;
let octal: number       = 0o744;
let bigNum: number      = 1_000_000;    // underscores allowed

// ─── String ───────────────────────────────────────────────
let firstName: string   = "Alice";
let greeting: string    = `Hello, ${firstName}!`;
let multiline: string   = `
  Line 1
  Line 2
`;

// ─── Boolean ──────────────────────────────────────────────
let isActive: boolean   = true;
let hasError: boolean   = false;

// ─── BigInt ───────────────────────────────────────────────
let huge: bigint        = 9007199254740991n;
let bigCalc: bigint     = BigInt("12345678901234567890");

// ─── Symbol ───────────────────────────────────────────────
let sym1: symbol        = Symbol("id");
let uniqueKey: unique symbol = Symbol("key"); // unique symbol — more precise
```

### Special Types

```typescript
// ─── null & undefined ─────────────────────────────────────
let nothing: null       = null;
let missing: undefined  = undefined;

// With strictNullChecks: true (recommended):
let name: string        = "Alice";
// name = null;                        // ❌ Error!

// To allow null:
let maybeNull: string | null = null;   // ✅
maybeNull = "Alice";                   // ✅

// ─── void ─────────────────────────────────────────────────
// Used for functions that return nothing:
function log(msg: string): void {
  console.log(msg);
  // return 42; // ❌ Error: Type 'number' is not assignable to 'void'
}

// ─── never ────────────────────────────────────────────────
// Functions that NEVER return (throw or infinite loop):
function throwError(msg: string): never {
  throw new Error(msg);
  // Code after throw is unreachable — TypeScript knows this
}

function infiniteLoop(): never {
  while (true) {}
}

// Useful in exhaustive checks (see Discriminated Unions section):
function assertNever(x: never): never {
  throw new Error("Unexpected value: " + x);
}

// ─── unknown ──────────────────────────────────────────────
// Type-safe alternative to 'any' — must narrow before use:
let input: unknown = getUserInput();

// console.log(input.toUpperCase()); // ❌ Error: Object is of type 'unknown'

// Must narrow first:
if (typeof input === "string") {
  console.log(input.toUpperCase()); // ✅ TypeScript knows it's a string here
}

// ─── any ──────────────────────────────────────────────────
// Opts OUT of type checking — use sparingly!
let flexible: any = "hello";
flexible = 42;          // ✅ no error
flexible = { x: 1 };   // ✅ no error
flexible.toUpperCase(); // ✅ no error — but may crash at runtime!

// ─── object ───────────────────────────────────────────────
let obj: object = { x: 1 };
// obj.x; // ❌ Error: Property 'x' does not exist on type 'object'
// Use interfaces or type aliases instead!

// ─── Array Types ──────────────────────────────────────────
let numbers: number[]     = [1, 2, 3];
let strings: Array<string> = ["a", "b"];  // generic syntax
let matrix: number[][]    = [[1,2],[3,4]]; // 2D array

// ─── Tuple ────────────────────────────────────────────────
let pair: [string, number] = ["Alice", 30];
let rgb:  [number, number, number] = [255, 128, 0];
```

### Type Assertions

```typescript
// Tell TypeScript "trust me, I know the type"
// Does NOT convert the value — only affects compile-time checking

// Syntax 1: as keyword (preferred, works in JSX too):
const input = document.getElementById("myInput") as HTMLInputElement;
input.value = "Hello"; // ✅ TypeScript knows it's an input

// Syntax 2: angle bracket (does NOT work in .tsx files):
const input2 = <HTMLInputElement>document.getElementById("myInput");

// Double assertion (use with extreme caution!):
const x = "hello" as unknown as number; // force any type conversion

// const assertion — makes object deeply readonly with literal types:
const config = {
  host: "localhost",
  port: 3000
} as const;
// config.host = "other"; // ❌ Error: Cannot assign to 'host' (readonly)
// type: { readonly host: "localhost"; readonly port: 3000 }

// Non-null assertion operator (!) — assert not null/undefined:
const element = document.getElementById("app")!; // guaranteed to exist
element.style.color = "red"; // no null check needed
// ⚠️ Use carefully — will throw at runtime if actually null!
```

---

## 3. Type Annotations & Type Inference

### Explicit Type Annotations

```typescript
// Variables:
let count: number = 0;
const PI: number  = 3.14159;
let name: string  = "Alice";

// Function parameters and return type:
function add(a: number, b: number): number {
  return a + b;
}

// Arrow function:
const multiply = (a: number, b: number): number => a * b;

// Object:
let user: { name: string; age: number; email?: string } = {
  name: "Alice",
  age: 30
};

// Array:
let ids: number[] = [1, 2, 3];

// Function type:
let operation: (a: number, b: number) => number;
operation = add;      // ✅
operation = multiply; // ✅
// operation = (s: string) => s; // ❌ wrong signature
```

### Type Inference

```typescript
// TypeScript automatically infers types from values:

// Variable initialization:
let n = 42;          // inferred: number
let s = "hello";     // inferred: string
let b = true;        // inferred: boolean
let arr = [1, 2, 3]; // inferred: number[]

// Function return type inference:
function double(x: number) {    // return type inferred: number
  return x * 2;
}

// Object type inference:
const point = { x: 10, y: 20 }; // inferred: { x: number; y: number }

// Array inference:
const mixed = [1, "hello", true]; // inferred: (string | number | boolean)[]

// Best common type — TypeScript finds the most specific shared type:
const animals = [new Dog(), new Cat(), new Bird()];
// inferred: (Dog | Cat | Bird)[]

// Contextual typing — infers from usage context:
const numbers = [1, 2, 3];
numbers.forEach(n => {          // n inferred as number (from array type)
  console.log(n.toFixed(2));   // ✅ TypeScript knows n is number
});

// When to annotate vs. infer:
// ✅ Annotate: function parameters, return types for public APIs, complex types
// ✅ Infer: local variables, simple assignments, obvious types

// Type widening — TypeScript widens let to base type:
let x = 3;     // widened to: number (not literal 3)
const y = 3;   // narrowed to: 3 (literal type — const can't change)
```

---

## 4. Interfaces

### Defining Interfaces

```typescript
// Interface defines the SHAPE of an object

// Basic interface:
interface User {
  id: number;
  name: string;
  email: string;
}

// Optional properties (?):
interface Config {
  host: string;
  port: number;
  timeout?: number;       // optional — may or may not exist
  debug?: boolean;
}

// Readonly properties:
interface Point {
  readonly x: number;     // cannot be modified after creation
  readonly y: number;
}
const p: Point = { x: 10, y: 20 };
// p.x = 100; // ❌ Error: Cannot assign to 'x' because it is a read-only property

// Index signatures (dynamic keys):
interface StringMap {
  [key: string]: string;  // any string key → string value
}
const headers: StringMap = {
  "Content-Type": "application/json",
  "Authorization": "Bearer token123"
};

interface NumberMap {
  [index: number]: string; // numeric index → string value
}

// Function signature in interface:
interface MathOperation {
  (a: number, b: number): number;
}
const add: MathOperation = (a, b) => a + b;
```

### Interface Methods

```typescript
interface Animal {
  name: string;
  age: number;

  // Method signatures:
  speak(): string;
  move(distance: number): void;

  // Optional method:
  swim?(): void;

  // Overloaded method signatures:
  describe(): string;
  describe(verbose: boolean): string;
}

// Implementing an interface:
class Dog implements Animal {
  constructor(
    public name: string,
    public age: number
  ) {}

  speak(): string {
    return `${this.name} barks!`;
  }

  move(distance: number): void {
    console.log(`${this.name} runs ${distance}m`);
  }

  describe(): string;
  describe(verbose?: boolean): string {
    if (verbose) return `Dog: ${this.name}, age ${this.age}`;
    return this.name;
  }
}
```

### Interface Extension (Inheritance)

```typescript
interface Shape {
  color: string;
  area(): number;
}

interface Stroke {
  strokeWidth: number;
  strokeColor: string;
}

// Single extension:
interface Circle extends Shape {
  radius: number;
}

// Multiple extension:
interface StyledCircle extends Shape, Stroke {
  radius: number;
}

const c: StyledCircle = {
  color: "red",
  radius: 5,
  strokeWidth: 2,
  strokeColor: "black",
  area() { return Math.PI * this.radius ** 2; }
};

// Interface extends class (inherits types, not implementation):
class Control {
  private state: string = "idle";
}

interface SelectableControl extends Control {
  select(): void;
}
```

### Declaration Merging

```typescript
// Interfaces with the same name get MERGED automatically:

interface Window {
  title: string;
}

interface Window {
  version: string;
  // title: number; // ❌ Error: conflicting types for same property!
}

// Resulting merged interface:
// interface Window {
//   title: string;
//   version: string;
// }

// Useful for extending third-party types:
// In your custom types file:
interface Request {
  user?: { id: string; role: string }; // add to Express Request
}
```

---

## 5. Type Aliases

### Defining Type Aliases

```typescript
// Type aliases create a new NAME for any type

// Primitive alias:
type ID      = string | number;
type Callback = () => void;
type Matrix  = number[][];

// Object type alias:
type User = {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
};

// Function type alias:
type Transformer<T, U> = (input: T) => U;
type Predicate<T>       = (value: T) => boolean;
type EventHandler       = (event: Event) => void;

// Usage:
const userId: ID       = "user_123";   // or = 42
const toNumber: Transformer<string, number> = (s) => Number(s);
const isEven: Predicate<number>            = (n) => n % 2 === 0;
```

### Interface vs. Type Alias

```typescript
// ─── Both can describe object shapes: ─────────────────────

interface IUser {
  name: string;
  age: number;
}

type TUser = {
  name: string;
  age: number;
};

// ─── Key Differences: ─────────────────────────────────────

// 1. Extension syntax:
interface IAdmin extends IUser { role: string; }         // interface extends
type TAdmin = TUser & { role: string; };                  // type intersection

// 2. Declaration merging — ONLY interfaces support it:
interface IUser { email: string; } // merges with previous IUser ✅
// type TUser = { email: string; }; // ❌ Error: Duplicate identifier 'TUser'

// 3. Type aliases can describe more types:
type ID = string | number;             // union — ✅ type alias
type Pair<T> = [T, T];                 // tuple — ✅ type alias
type Func = () => void;               // function — ✅ both
// interface can NOT describe: unions, tuples, primitive aliases

// 4. Error messages — interfaces often give cleaner errors

// ─── When to use which: ───────────────────────────────────
// ✅ Use interface for: object shapes, class contracts, extendable types
// ✅ Use type for: unions, intersections, tuples, complex computed types
// 💡 Team convention matters most — pick one and be consistent
```

---

## 6. Functions in TypeScript

### Function Signatures

```typescript
// ─── Function Declaration ─────────────────────────────────
function greet(name: string): string {
  return `Hello, ${name}!`;
}

// ─── Function Expression ──────────────────────────────────
const double: (n: number) => number = (n) => n * 2;

// Separate type alias:
type Doubler = (n: number) => number;
const double2: Doubler = (n) => n * 2;

// ─── Optional Parameters ──────────────────────────────────
function buildURL(host: string, path?: string, port?: number): string {
  const p = port ? `:${port}` : "";
  const r = path ?? "/";
  return `https://${host}${p}${r}`;
}
buildURL("example.com");           // ✅ "https://example.com/"
buildURL("example.com", "/api");   // ✅ "https://example.com/api"
buildURL("example.com", "/api", 8080); // ✅ "https://example.com:8080/api"

// ─── Default Parameters ───────────────────────────────────
function repeat(text: string, times: number = 3): string {
  return text.repeat(times);
}
repeat("ha");    // "hahaha"
repeat("ha", 2); // "haha"

// ─── Rest Parameters ──────────────────────────────────────
function sum(...numbers: number[]): number {
  return numbers.reduce((acc, n) => acc + n, 0);
}
sum(1, 2, 3, 4, 5); // 15

// Typed rest with specific types:
function log(level: "info" | "warn" | "error", ...messages: string[]): void {
  console.log(`[${level.toUpperCase()}]`, ...messages);
}
```

### Function Overloads

```typescript
// TypeScript allows multiple signatures for a single function

// Overload signatures (type declarations):
function format(value: string): string;
function format(value: number): string;
function format(value: Date): string;
function format(value: boolean): string;

// Implementation signature (must be compatible with all overloads):
function format(value: string | number | Date | boolean): string {
  if (typeof value === "string")  return value;
  if (typeof value === "number")  return value.toLocaleString();
  if (value instanceof Date)      return value.toISOString();
  return String(value);
}

// TypeScript uses overload signatures for type checking:
format("hello");       // ✅ returns string
format(42);            // ✅ returns string
format(new Date());    // ✅ returns string
// format({});         // ❌ no matching overload

// Method overloads in classes:
class EventEmitter {
  on(event: "click", handler: (e: MouseEvent) => void): void;
  on(event: "keydown", handler: (e: KeyboardEvent) => void): void;
  on(event: "resize", handler: (e: UIEvent) => void): void;
  on(event: string, handler: (e: Event) => void): void {
    // implementation
  }
}
```

### `this` Parameter

```typescript
// Declare 'this' as a parameter to type it (removed at compile time):

interface EventBus {
  listeners: Map<string, Function[]>;
  emit(event: string, data: unknown): void;
}

function emit(this: EventBus, event: string, data: unknown): void {
  const handlers = this.listeners.get(event) ?? [];
  handlers.forEach(h => h(data));
}

// Disallow 'this' with 'this: void':
class Button {
  label: string = "Click me";

  onClick(this: void): void {
    // 'this' is void — cannot use this.label here
    console.log("Button clicked");
  }
}

// NoThisAlias with arrow functions:
class Timer {
  seconds: number = 0;

  start(): void {
    // Arrow function captures lexical 'this' correctly:
    setInterval(() => {
      this.seconds++;  // ✅ 'this' is Timer
    }, 1000);
  }
}
```

### Function Type Utilities

```typescript
// Extract parameter and return types from a function type:

function createUser(name: string, age: number, admin: boolean): { id: string; name: string } {
  return { id: crypto.randomUUID(), name };
}

// Parameters<T> — extract parameter types as tuple:
type CreateUserParams = Parameters<typeof createUser>;
// → [name: string, age: number, admin: boolean]

// ReturnType<T> — extract return type:
type CreateUserReturn = ReturnType<typeof createUser>;
// → { id: string; name: string }

// Practical usage:
function callWith<F extends (...args: any[]) => any>(
  fn: F,
  args: Parameters<F>
): ReturnType<F> {
  return fn(...args);
}

callWith(createUser, ["Alice", 30, false]); // fully type-safe!
```

---

## 7. Arrays & Tuples

### Typed Arrays

```typescript
// Syntax options:
let numbers: number[]       = [1, 2, 3, 4, 5];
let strings: Array<string>  = ["a", "b", "c"];
let bools:   boolean[]      = [true, false, true];

// Complex element types:
let users:      Array<{ id: number; name: string }> = [];
let callbacks:  Array<() => void>                   = [];
let matrix:     number[][]                          = [[1, 2], [3, 4]];
let tensor:     number[][][]                        = [[[1, 2], [3, 4]]];

// Readonly arrays:
const readonlyNums: ReadonlyArray<number> = [1, 2, 3];
const readonlyNums2: readonly number[]    = [1, 2, 3];
// readonlyNums.push(4);   // ❌ Error: Property 'push' does not exist on ReadonlyArray
// readonlyNums[0] = 99;   // ❌ Error: Index signature is readonly

// All array methods work but mutation methods are excluded:
readonlyNums.map(n => n * 2);    // ✅
readonlyNums.filter(n => n > 1); // ✅
readonlyNums.includes(2);        // ✅

// Using as const for literal array types:
const directions = ["north", "south", "east", "west"] as const;
// type: readonly ["north", "south", "east", "west"]
type Direction = typeof directions[number]; // "north" | "south" | "east" | "west"
```

### Tuples

```typescript
// Tuples are fixed-length arrays with specific types per position

// Basic tuple:
let pair:    [string, number]          = ["Alice", 30];
let rgb:     [number, number, number]  = [255, 128, 0];
let entry:   [string, boolean, number] = ["admin", true, 1];

// Access:
const [name, age]     = pair;  // destructure
const nameOnly = pair[0];       // "Alice" — type: string
const ageOnly  = pair[1];       // 30 — type: number
// pair[2];                     // ❌ Error: Tuple type has no element at index 2

// Named tuple elements (TypeScript 4.0+):
type RGB = [red: number, green: number, blue: number];
type Range = [start: number, end: number, step?: number];

const color: RGB = [255, 0, 128];

// Optional tuple elements:
type Coordinate = [x: number, y: number, z?: number];
const pos2D: Coordinate = [10, 20];     // ✅
const pos3D: Coordinate = [10, 20, 30]; // ✅

// Rest elements in tuples:
type StringsThenNumber = [...string[], number];
const a: StringsThenNumber = [42];           // ✅
const b: StringsThenNumber = ["a", "b", 42]; // ✅

type LeadingRest = [number, ...string[]];
const c: LeadingRest = [1, "a", "b", "c"]; // ✅

// Readonly tuple:
const point: readonly [number, number] = [10, 20];
// point[0] = 99; // ❌ Error

// Practical: function returning multiple values:
function useState<T>(initial: T): [T, (newVal: T) => void] {
  let value = initial;
  const setValue = (newVal: T) => { value = newVal; };
  return [value, setValue];
}

const [count, setCount] = useState(0);    // count: number, setCount: (newVal: number) => void
const [text, setText]   = useState("");   // text: string
```

---

## 8. Objects & Object Types

### Inline Object Types

```typescript
// Inline annotation:
let person: { name: string; age: number; city?: string } = {
  name: "Alice",
  age: 30
};

// Nested objects:
let employee: {
  id: number;
  name: string;
  address: {
    street: string;
    city: string;
    zip: string;
    country?: string;
  };
  skills: string[];
} = {
  id: 1,
  name: "Alice",
  address: {
    street: "123 Main St",
    city: "New York",
    zip: "10001"
  },
  skills: ["TypeScript", "React"]
};
```

### Readonly & Optional Properties

```typescript
type Config = {
  readonly apiKey: string;       // can't be changed after creation
  readonly baseUrl: string;
  timeout?: number;              // optional — may not exist
  retries?: number;
  debug?: boolean;
};

const config: Config = {
  apiKey: "secret-key-123",
  baseUrl: "https://api.example.com",
  timeout: 5000
};

// config.apiKey = "new-key"; // ❌ Error: Cannot assign to 'apiKey' (readonly)
config.timeout = 3000;         // ✅ timeout is NOT readonly

// Accessing optional properties safely:
console.log(config.debug);          // boolean | undefined
console.log(config.debug ?? false); // boolean (with fallback)
console.log(config.retries?.toFixed()); // optional chaining
```

### Index Signatures

```typescript
// When you don't know all property names ahead of time:

interface Dictionary {
  [key: string]: string;
}

interface Cache<T> {
  [key: string]: T;
}

const cache: Cache<number> = {};
cache["result1"] = 42;
cache["result2"] = 99;

// Mixed: known properties + index signature:
interface FlexibleConfig {
  required: string;               // known property
  [key: string]: string | number; // index signature — must be compatible!
}

// Numeric index:
interface StringArray {
  [index: number]: string;
}
const words: StringArray = ["hello", "world"];
words[0]; // "hello" — type: string

// Readonly index:
interface ReadonlyStringArray {
  readonly [index: number]: string;
}
```

### Record Type

```typescript
// Record<Keys, Type> — creates an object type with specific keys:

// Basic record:
type Scores = Record<string, number>;
const playerScores: Scores = {
  alice: 95,
  bob: 87,
  carol: 92
};

// With literal key types:
type DayOfWeek = "Mon" | "Tue" | "Wed" | "Thu" | "Fri";
type WorkSchedule = Record<DayOfWeek, number>; // hours per day

const schedule: WorkSchedule = {
  Mon: 8, Tue: 8, Wed: 7, Thu: 8, Fri: 6
};

// Record with object values:
type UserMap = Record<string, { name: string; email: string }>;

// Mapped type equivalent (see later section):
// Record<K, V> is equivalent to: { [P in K]: V }
```

---

## 9. Union & Intersection Types

### Union Types (|)

```typescript
// A value that can be one of several types:

type ID = string | number;
type Nullable<T> = T | null;
type Optional<T> = T | null | undefined;

let userId: ID = "user_42";
userId = 42;          // ✅ also valid
// userId = true;     // ❌ Error: not string or number

// Union of object types:
type Circle   = { kind: "circle";   radius: number };
type Rectangle = { kind: "rect";    width: number; height: number };
type Triangle  = { kind: "triangle"; base: number; height: number };
type Shape = Circle | Rectangle | Triangle;

// Functions with union parameters:
function printId(id: string | number): void {
  // Must handle both types:
  if (typeof id === "string") {
    console.log(id.toUpperCase());  // ✅ TypeScript narrows to string
  } else {
    console.log(id.toFixed(0));     // ✅ TypeScript narrows to number
  }
}

// Only common properties are accessible without narrowing:
function getLength(value: string | string[]): number {
  return value.length; // ✅ both string and array have .length
  // value.toUpperCase(); // ❌ array doesn't have toUpperCase
}
```

### Intersection Types (&)

```typescript
// Combines multiple types into one — object must satisfy ALL types:

type HasId       = { id: string };
type HasName     = { name: string };
type HasEmail    = { email: string };
type HasTimestamps = { createdAt: Date; updatedAt: Date };

// Intersection — has ALL properties:
type User = HasId & HasName & HasEmail & HasTimestamps;

const user: User = {
  id: "abc123",
  name: "Alice",
  email: "alice@mail.com",
  createdAt: new Date(),
  updatedAt: new Date()
};

// Merging object types:
type BaseComponent = {
  id: string;
  className?: string;
};

type ButtonProps = BaseComponent & {
  label: string;
  onClick: () => void;
  disabled?: boolean;
  variant?: "primary" | "secondary" | "danger";
};

// Intersection with conflicting property types:
type A = { x: string };
type B = { x: number };
type C = A & B; // x: string & number = never (impossible!)
// This is useful for catching mistakes

// Practical: function mixing:
type Serializable = {
  serialize(): string;
  deserialize(data: string): void;
};

type Loggable = {
  log(message: string): void;
};

type Service = Serializable & Loggable;
```

---

## 10. Literal Types & Template Literal Types

### Literal Types

```typescript
// A type that represents EXACTLY one value (not a general type)

// String literals:
type Direction  = "north" | "south" | "east" | "west";
type HttpMethod = "GET" | "POST" | "PUT" | "PATCH" | "DELETE";
type Status     = "pending" | "active" | "inactive" | "deleted";

let dir: Direction = "north"; // ✅
// dir = "up";                // ❌ "up" is not Direction

// Number literals:
type DiceRoll   = 1 | 2 | 3 | 4 | 5 | 6;
type StatusCode = 200 | 201 | 400 | 401 | 403 | 404 | 500;

let roll: DiceRoll = 4;  // ✅
// roll = 7;              // ❌

// Boolean literals:
type AlwaysTrue  = true;
type AlwaysFalse = false;

// Mixed literal union:
type Falsy = false | 0 | "" | null | undefined;

// Literal in function signatures:
function setAlignment(align: "left" | "center" | "right"): void {
  console.log(align);
}

// Literal inference with const:
const method = "GET";           // type: "GET" (literal — const)
let method2  = "GET";           // type: string (widened — let)

// Force literal type on let with explicit annotation:
let method3: HttpMethod = "GET"; // type: HttpMethod
```

### Template Literal Types

```typescript
// TypeScript 4.1+ — string types built from template literals

type EventName = "click" | "focus" | "blur" | "change";

// Create "on" prefixed event handler names:
type EventHandler = `on${Capitalize<EventName>}`;
// → "onClick" | "onFocus" | "onBlur" | "onChange"

// CSS property pattern:
type CSSUnit = "px" | "em" | "rem" | "%" | "vh" | "vw";
type CSSValue = `${number}${CSSUnit}`;
// → `${number}px` | `${number}em` | ... (unlimited combinations)

// Route patterns:
type ApiRoute = `/api/${"users" | "posts" | "comments"}/${"list" | "detail"}`;
// → "/api/users/list" | "/api/users/detail" | ...

// Utility types with template literals:
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
type Setters<T> = {
  [K in keyof T as `set${Capitalize<string & K>}`]: (value: T[K]) => void;
};

interface User { name: string; age: number; email: string; }

type UserGetters = Getters<User>;
// → { getName: () => string; getAge: () => number; getEmail: () => string }

// Deep property path:
type Path<T, Key extends keyof T = keyof T> =
  Key extends string
    ? T[Key] extends Record<string, any>
      ? `${Key}` | `${Key}.${Path<T[Key]>}`
      : `${Key}`
    : never;

interface Config {
  db: { host: string; port: number };
  app: { name: string; debug: boolean };
}

type ConfigPath = Path<Config>;
// → "db" | "app" | "db.host" | "db.port" | "app.name" | "app.debug"
```

### String Manipulation Types

```typescript
// Built-in TypeScript string manipulation utility types:

type Lower  = Lowercase<"HELLO WORLD">;   // "hello world"
type Upper  = Uppercase<"hello world">;   // "HELLO WORLD"
type Cap    = Capitalize<"hello world">;  // "Hello world"
type Uncap  = Uncapitalize<"Hello World">; // "hello World"

// Practical: create event names from model names:
type ModelName = "user" | "product" | "order";
type CreateEvent  = `${Capitalize<ModelName>}Created`;   // "UserCreated" | ...
type UpdateEvent  = `${Capitalize<ModelName>}Updated`;   // "UserUpdated" | ...
type DeleteEvent  = `${Capitalize<ModelName>}Deleted`;   // "UserDeleted" | ...
type ModelEvent   = CreateEvent | UpdateEvent | DeleteEvent;
```

---

## 11. Enums

### Numeric Enums

```typescript
// Default: starts at 0, auto-increments

enum Direction {
  Up,      // 0
  Down,    // 1
  Left,    // 2
  Right    // 3
}

let dir: Direction = Direction.Up;   // 0
console.log(dir);                    // 0
console.log(Direction[0]);           // "Up" (reverse mapping!)

// Custom starting value:
enum StatusCode {
  OK           = 200,
  Created      = 201,
  BadRequest   = 400,
  Unauthorized = 401,
  NotFound     = 404,
  ServerError  = 500
}

// Computed enum values:
enum FileAccess {
  None,
  Read    = 1 << 0,  // 1
  Write   = 1 << 1,  // 2
  ReadWrite = Read | Write, // 3
  G = "123".length    // computed: 3
}
```

### String Enums

```typescript
// String enums — no reverse mapping but more readable

enum Direction {
  Up    = "UP",
  Down  = "DOWN",
  Left  = "LEFT",
  Right = "RIGHT"
}

enum LogLevel {
  Debug   = "DEBUG",
  Info    = "INFO",
  Warn    = "WARN",
  Error   = "ERROR",
  Fatal   = "FATAL"
}

function log(level: LogLevel, message: string): void {
  console.log(`[${level}] ${message}`);
}

log(LogLevel.Info, "Server started");
// [INFO] Server started

// String enums are safer — no numeric coercion issues:
// Direction.Up = "UP" is explicit and debuggable
```

### Const Enums

```typescript
// const enum — inlined at compile time (no runtime overhead)

const enum Color {
  Red   = "RED",
  Green = "GREEN",
  Blue  = "BLUE"
}

const favorite: Color = Color.Blue;
// Compiles to: const favorite = "BLUE";
// The Color object doesn't exist at runtime!

// ⚠️ Cannot be used with computed values
// ⚠️ Cannot be reverse-mapped
// ✅ More performant — zero overhead
```

### Enum as Flags (Bitmask)

```typescript
// Bitwise flags — combine multiple options:

const enum Permission {
  None    = 0,
  Read    = 1 << 0,  // 1  (0001)
  Write   = 1 << 1,  // 2  (0010)
  Execute = 1 << 2,  // 4  (0100)
  Delete  = 1 << 3,  // 8  (1000)

  // Combined:
  ReadWrite = Read | Write,             // 3
  All       = Read | Write | Execute | Delete // 15
}

let userPerms: Permission = Permission.Read | Permission.Write;
// Check if permission is set:
const canRead    = (userPerms & Permission.Read)    !== 0; // true
const canExecute = (userPerms & Permission.Execute) !== 0; // false
// Add permission:
userPerms |= Permission.Execute;
// Remove permission:
userPerms &= ~Permission.Write;
```

### Enum Alternatives (Modern Approach)

```typescript
// Many TypeScript experts prefer object + as const over enums:

// ❌ Enum approach:
enum Direction { Up, Down, Left, Right }

// ✅ Object + as const approach:
const Direction = {
  Up:    "UP",
  Down:  "DOWN",
  Left:  "LEFT",
  Right: "RIGHT"
} as const;

type Direction = typeof Direction[keyof typeof Direction];
// → "UP" | "DOWN" | "LEFT" | "RIGHT"

// Benefits:
// ✅ No special TypeScript syntax — just JavaScript
// ✅ Works in .js files too
// ✅ Tree-shakeable
// ✅ More predictable compiled output
```

---

## 12. Classes in TypeScript

### Class Basics with Types

```typescript
class Person {
  // Property declarations (required in TypeScript):
  name:  string;
  age:   number;
  email: string;

  constructor(name: string, age: number, email: string) {
    this.name  = name;
    this.age   = age;
    this.email = email;
  }

  greet(): string {
    return `Hi, I'm ${this.name}`;
  }

  toString(): string {
    return `Person(${this.name}, ${this.age})`;
  }
}

const alice = new Person("Alice", 30, "alice@mail.com");
console.log(alice.greet()); // "Hi, I'm Alice"
```

### Access Modifiers

```typescript
class BankAccount {
  public  owner:   string;    // accessible everywhere (default)
  private balance: number;    // only inside this class
  protected id:    string;    // inside this class + subclasses
  readonly accountNumber: string; // cannot be changed after init

  // Shorthand constructor (auto-creates and assigns properties):
  constructor(
    public  owner: string,
    private balance: number = 0,
    public readonly accountNumber: string = generateId()
  ) {}

  // Private method:
  private validate(amount: number): void {
    if (amount <= 0) throw new Error("Amount must be positive");
    if (amount > this.balance) throw new Error("Insufficient funds");
  }

  deposit(amount: number): this {  // return 'this' for chaining
    if (amount <= 0) throw new Error("Amount must be positive");
    this.balance += amount;
    return this;
  }

  withdraw(amount: number): this {
    this.validate(amount);
    this.balance -= amount;
    return this;
  }

  get currentBalance(): number {
    return this.balance;
  }
}

const account = new BankAccount("Alice");
account.deposit(1000).deposit(500).withdraw(200);
console.log(account.currentBalance); // 1300
// account.balance;                   // ❌ private
```

### Inheritance in TypeScript

```typescript
abstract class Shape {
  abstract color: string;

  // Abstract method — MUST be implemented by subclasses:
  abstract area(): number;
  abstract perimeter(): number;

  // Concrete method (shared by all):
  describe(): string {
    return `A ${this.color} shape with area ${this.area().toFixed(2)}`;
  }

  toString(): string {
    return this.describe();
  }
}

class Circle extends Shape {
  color: string;
  radius: number;

  constructor(color: string, radius: number) {
    super(); // MUST call super() first
    this.color  = color;
    this.radius = radius;
  }

  area():      number { return Math.PI * this.radius ** 2; }
  perimeter(): number { return 2 * Math.PI * this.radius; }
}

class Rectangle extends Shape {
  constructor(
    public color:  string,
    public width:  number,
    public height: number
  ) { super(); }

  area():      number { return this.width * this.height; }
  perimeter(): number { return 2 * (this.width + this.height); }
}

// const s = new Shape();  // ❌ Cannot instantiate abstract class
const c = new Circle("red", 5);
const r = new Rectangle("blue", 10, 4);

console.log(c.describe()); // "A red shape with area 78.54"
console.log(r.describe()); // "A blue shape with area 40.00"

// instanceof:
console.log(c instanceof Circle);  // true
console.log(c instanceof Shape);   // true
```

### Implementing Interfaces

```typescript
interface Serializable {
  serialize(): string;
  deserialize(data: string): void;
}

interface Comparable<T> {
  compareTo(other: T): -1 | 0 | 1;
}

interface Cloneable<T> {
  clone(): T;
}

class Product
  implements Serializable, Comparable<Product>, Cloneable<Product>
{
  constructor(
    public id:    string,
    public name:  string,
    public price: number
  ) {}

  serialize(): string {
    return JSON.stringify({ id: this.id, name: this.name, price: this.price });
  }

  deserialize(data: string): void {
    const parsed = JSON.parse(data);
    this.id    = parsed.id;
    this.name  = parsed.name;
    this.price = parsed.price;
  }

  compareTo(other: Product): -1 | 0 | 1 {
    if (this.price < other.price) return -1;
    if (this.price > other.price) return  1;
    return 0;
  }

  clone(): Product {
    return new Product(this.id, this.name, this.price);
  }
}
```

### Static Members

```typescript
class Registry<T> {
  // Static property — shared across all instances:
  private static instances: Map<string, any> = new Map();
  private static count: number = 0;

  private id: string;

  constructor(private name: string) {
    Registry.count++;
    this.id = `${name}_${Registry.count}`;
    Registry.instances.set(this.id, this);
  }

  // Static method:
  static getCount(): number {
    return Registry.count;
  }

  static findById<T>(id: string): T | undefined {
    return Registry.instances.get(id);
  }

  static clear(): void {
    Registry.instances.clear();
    Registry.count = 0;
  }

  // Instance method accessing static:
  register(): string {
    return `Registered as ${this.id} (total: ${Registry.count})`;
  }
}

const a = new Registry("user");
const b = new Registry("product");
console.log(Registry.getCount()); // 2
```

### Private Class Fields (ES2022)

```typescript
class Counter {
  // Private field — truly private (not accessible even with bracket notation):
  #count: number = 0;
  #step:  number;

  constructor(step: number = 1) {
    this.#step = step;
  }

  increment(): void { this.#count += this.#step; }
  decrement(): void { this.#count -= this.#step; }
  reset():     void { this.#count = 0; }

  get value(): number { return this.#count; }

  // Static private field:
  static #instances: number = 0;

  static getInstanceCount(): number {
    return Counter.#instances;
  }
}

const c = new Counter(5);
c.increment(); c.increment();
console.log(c.value);  // 10
// console.log(c.#count); // ❌ SyntaxError: private field
```

---

## 13. Generics

### Generic Functions

```typescript
// Generics = type parameters that become concrete when used

// Without generics — loses type information:
function identity_bad(arg: any): any { return arg; }
const s = identity_bad("hello"); // type: any — lost string type!

// With generics — preserves type:
function identity<T>(arg: T): T { return arg; }
const s2 = identity("hello"); // type: string ✅ — inferred!
const n  = identity(42);       // type: number ✅
const b  = identity(true);     // type: boolean ✅

// Explicit type argument (when inference doesn't work):
const arr = identity<number[]>([1, 2, 3]); // type: number[]

// Multiple type parameters:
function pair<T, U>(first: T, second: U): [T, U] {
  return [first, second];
}
const p = pair("Alice", 30); // type: [string, number]

// Generic with constraint:
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { name: "Alice", age: 30, email: "alice@mail.com" };
getProperty(user, "name");  // ✅ returns string
getProperty(user, "age");   // ✅ returns number
// getProperty(user, "xyz"); // ❌ "xyz" not a key of user
```

### Generic Interfaces & Types

```typescript
// Generic interface:
interface Repository<T> {
  findById(id: string): Promise<T | null>;
  findAll(filter?: Partial<T>): Promise<T[]>;
  create(data: Omit<T, "id" | "createdAt">): Promise<T>;
  update(id: string, data: Partial<T>): Promise<T | null>;
  delete(id: string): Promise<boolean>;
}

// Generic type alias:
type Result<T, E = Error> =
  | { success: true;  data: T }
  | { success: false; error: E };

type ApiResponse<T> = {
  data: T;
  status: number;
  message: string;
  timestamp: string;
};

type PaginatedResponse<T> = ApiResponse<{
  items: T[];
  total: number;
  page: number;
  perPage: number;
  hasMore: boolean;
}>;

// Usage:
async function fetchUsers(): Promise<PaginatedResponse<User>> {
  const response = await fetch("/api/users");
  return response.json();
}
```

### Generic Classes

```typescript
// Generic Stack:
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items.at(-1);
  }

  get size(): number {
    return this.items.length;
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }

  toArray(): T[] {
    return [...this.items];
  }
}

const numStack = new Stack<number>();
numStack.push(1); numStack.push(2); numStack.push(3);
const top = numStack.pop(); // type: number | undefined

const strStack = new Stack<string>();
strStack.push("hello");

// Generic with constraint:
class SortedList<T extends { compareTo(other: T): number }> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
    this.items.sort((a, b) => a.compareTo(b));
  }

  getAll(): T[] { return [...this.items]; }
}
```

### Generic Constraints

```typescript
// Constrain what types T can be:

// Constraint: must have a length property:
function getLength<T extends { length: number }>(arg: T): number {
  return arg.length;
}
getLength("hello");       // ✅ string has length
getLength([1, 2, 3]);     // ✅ array has length
getLength({ length: 5 }); // ✅ object with length property
// getLength(42);          // ❌ number has no length

// Constraint: must be a key of another type:
function pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K> {
  const result = {} as Pick<T, K>;
  keys.forEach(key => { result[key] = obj[key]; });
  return result;
}

const user = { id: 1, name: "Alice", email: "a@mail.com", age: 30 };
const picked = pick(user, ["name", "email"]); // { name: string; email: string }

// Constraint: must be a constructor:
function createInstance<T>(Ctor: new () => T): T {
  return new Ctor();
}

// Constraint: must be serializable:
interface Serializable {
  serialize(): string;
}
function save<T extends Serializable>(item: T): string {
  return item.serialize();
}

// Multiple constraints:
function merge<T extends object, U extends object>(obj1: T, obj2: U): T & U {
  return { ...obj1, ...obj2 };
}

// Default type parameter (TypeScript 2.3+):
interface Container<T = string> {
  value: T;
  label: string;
}
const c1: Container        = { value: "hello", label: "default string" };
const c2: Container<number> = { value: 42,     label: "number" };
```

---

## 14. Utility Types

### Partial, Required, Readonly

```typescript
interface User {
  id:        string;
  name:      string;
  email:     string;
  age:       number;
  address?:  string;
  isAdmin:   boolean;
}

// Partial<T> — makes ALL properties optional:
type PartialUser = Partial<User>;
// → { id?: string; name?: string; email?: string; ... }

function updateUser(id: string, updates: Partial<User>): void {
  // Can update any subset of User properties
}
updateUser("123", { name: "Bob" });             // ✅
updateUser("123", { email: "bob@mail.com" });   // ✅
updateUser("123", { name: "Bob", age: 25 });    // ✅

// Required<T> — makes ALL properties required (removes optional):
type RequiredUser = Required<User>;
// → { id: string; name: string; ...; address: string; isAdmin: boolean }
// address is now required!

// Readonly<T> — makes ALL properties readonly:
type ReadonlyUser = Readonly<User>;
const readonlyUser: ReadonlyUser = { id: "1", name: "Alice", email: "a@mail.com", age: 30, isAdmin: false };
// readonlyUser.name = "Bob"; // ❌ Error: readonly
```

### Pick, Omit, Extract, Exclude

```typescript
interface User {
  id: string; name: string; email: string; age: number;
  password: string; createdAt: Date; isAdmin: boolean;
}

// Pick<T, K> — keep ONLY specified properties:
type PublicUser = Pick<User, "id" | "name" | "email">;
// → { id: string; name: string; email: string }

// Omit<T, K> — remove specified properties:
type SafeUser = Omit<User, "password">;
// → { id: string; name: string; email: string; age: number; createdAt: Date; isAdmin: boolean }

type CreateUserInput = Omit<User, "id" | "createdAt">;
// Remove auto-generated fields when creating a user

// Exclude<T, U> — remove types from UNION that are assignable to U:
type Primitive = string | number | boolean | null | undefined;
type NonNullable2 = Exclude<Primitive, null | undefined>;
// → string | number | boolean

type NumberOrString = Exclude<string | number | boolean, boolean>;
// → string | number

// Extract<T, U> — keep types from UNION that ARE assignable to U:
type JustStrings = Extract<string | number | boolean, string>;
// → string

type Shapes = Circle | Rectangle | Triangle;
type Circles = Extract<Shapes, { kind: "circle" }>;
// → Circle

// NonNullable<T> — removes null and undefined:
type MaybeString = string | null | undefined;
type DefiniteString = NonNullable<MaybeString>;
// → string
```

### Record, ReturnType, Parameters

```typescript
// Record<Keys, Type> — object type with specific key-value types:
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type Handler = (req: Request, res: Response) => void;
type Router = Record<HttpMethod, Handler>;

// ReturnType<T> — extract return type of a function:
function createUser(name: string, age: number) {
  return { id: crypto.randomUUID(), name, age, createdAt: new Date() };
}
type CreatedUser = ReturnType<typeof createUser>;
// → { id: string; name: string; age: number; createdAt: Date }

// Parameters<T> — extract parameter types as tuple:
type CreateParams = Parameters<typeof createUser>;
// → [name: string, age: number]

// InstanceType<T> — get instance type of a constructor:
class Database {
  query(sql: string): unknown[] { return []; }
}
type DBInstance = InstanceType<typeof Database>;
// → Database

// ConstructorParameters<T> — constructor parameter types:
class HttpClient {
  constructor(
    private baseUrl: string,
    private timeout: number = 5000
  ) {}
}
type ClientParams = ConstructorParameters<typeof HttpClient>;
// → [baseUrl: string, timeout?: number]
```

### Awaited, ThisType

```typescript
// Awaited<T> — unwrap Promise type (TypeScript 4.5+):
type P1 = Promise<string>;
type P2 = Promise<Promise<number>>;

type U1 = Awaited<P1>; // string
type U2 = Awaited<P2>; // number (recursively unwrapped!)

async function fetchData(): Promise<{ users: User[] }> {
  return { users: [] };
}
type FetchResult = Awaited<ReturnType<typeof fetchData>>;
// → { users: User[] }

// ThisType<T> — set 'this' context for an object literal:
interface PluginOptions<T> {
  data: T;
  methods: ThisType<{ data: T } & PluginOptions<T>["methods"]> & {
    [key: string]: (...args: any[]) => any;
  };
}
```

---

## 15. Conditional Types

### Basic Conditional Types

```typescript
// Syntax: T extends U ? TypeIfTrue : TypeIfFalse

// Simple conditional:
type IsString<T> = T extends string ? true : false;

type Test1 = IsString<string>;  // true
type Test2 = IsString<number>;  // false
type Test3 = IsString<"hello">; // true (string literal extends string)

// NonNullable implemented with conditional:
type MyNonNullable<T> = T extends null | undefined ? never : T;
type Safe = MyNonNullable<string | null | undefined>; // string

// Flatten array type:
type Flatten<T> = T extends any[] ? T[number] : T;
type Str   = Flatten<string[]>; // string
type Num   = Flatten<number[]>; // number
type NoArr = Flatten<string>;   // string (not array)

// Conditional with infer:
type UnpackPromise<T> = T extends Promise<infer U> ? U : T;
type Result1 = UnpackPromise<Promise<string>>;   // string
type Result2 = UnpackPromise<Promise<number[]>>; // number[]
type Result3 = UnpackPromise<string>;            // string (not a promise)
```

### Distributive Conditional Types

```typescript
// When T is a union, conditional types distribute over each member:

type ToArray<T> = T extends any ? T[] : never;

type StrOrNum   = ToArray<string | number>;
// Distributes: (string extends any ? string[] : never) | (number extends any ? number[] : never)
// → string[] | number[]

type IsArray<T> = T extends any[] ? true : false;
type Test = IsArray<string[] | number>; // true | false = boolean

// Prevent distribution with wrapping in []:
type NoDistribute<T> = [T] extends [any] ? T[] : never;
type Test2 = NoDistribute<string | number>; // (string | number)[]

// Filter union types:
type Filter<T, U> = T extends U ? T : never;
type OnlyStrings = Filter<string | number | boolean | null, string>;
// → string

type OnlyObjects = Filter<string | { a: 1 } | number | { b: 2 }, object>;
// → { a: 1 } | { b: 2 }
```

---

## 16. Mapped Types

### Basic Mapped Types

```typescript
// Mapped types transform all properties of a type

// Syntax: { [K in keyof T]: TransformedType }

// Make all properties optional (like Partial<T>):
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

// Make all properties required (like Required<T>):
type MyRequired<T> = {
  [K in keyof T]-?: T[K]; // -? removes optional modifier
};

// Make all properties readonly:
type MyReadonly<T> = {
  readonly [K in keyof T]: T[K];
};

// Remove readonly:
type Mutable<T> = {
  -readonly [K in keyof T]: T[K]; // -readonly removes the modifier
};

// Nullify all properties:
type Nullish<T> = {
  [K in keyof T]: T[K] | null;
};

// Stringify all properties:
type Stringify<T> = {
  [K in keyof T]: string;
};

interface User {
  id: number;
  name: string;
  email: string;
}
type StringUser = Stringify<User>;
// → { id: string; name: string; email: string }
```

### Key Remapping (TypeScript 4.1+)

```typescript
// Remap keys using 'as' clause in mapped types:

// Rename all keys to getter names:
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person { name: string; age: number; }
type PersonGetters = Getters<Person>;
// → { getName: () => string; getAge: () => number }

// Filter keys (exclude certain keys using never):
type OmitFunctions<T> = {
  [K in keyof T as T[K] extends Function ? never : K]: T[K];
};

interface Mixed {
  name: string;
  age: number;
  greet(): void;
  serialize(): string;
}
type DataOnly = OmitFunctions<Mixed>;
// → { name: string; age: number }

// Create event map from types:
type EventMap<T> = {
  [K in keyof T as `on${Capitalize<string & K>}Change`]: (
    newValue: T[K],
    oldValue: T[K]
  ) => void;
};
type UserEventMap = EventMap<Person>;
// → { onNameChange: (n: string, o: string) => void; onAgeChange: ... }
```

---

## 17. Type Guards & Narrowing

### typeof & instanceof Guards

```typescript
// typeof narrow — works with primitive types:
function processInput(input: string | number | boolean): string {
  if (typeof input === "string") {
    return input.toUpperCase();       // ✅ string
  } else if (typeof input === "number") {
    return input.toFixed(2);          // ✅ number
  } else {
    return String(input);             // ✅ boolean
  }
}

// instanceof narrow — works with class instances:
class Dog  { bark()  { return "Woof!"; } }
class Cat  { meow()  { return "Meow!"; } }
class Fish { swim()  { return "Splash!"; } }

type Pet = Dog | Cat | Fish;

function makeSound(pet: Pet): string {
  if (pet instanceof Dog)  return pet.bark();
  if (pet instanceof Cat)  return pet.meow();
  return pet.swim(); // TypeScript knows it's Fish here
}

// Combining type guards:
function formatValue(value: string | number | Date | null): string {
  if (value === null)           return "null";
  if (typeof value === "string") return `"${value}"`;
  if (typeof value === "number") return value.toString();
  if (value instanceof Date)    return value.toISOString();
  return String(value);
}
```

### Custom Type Guards (Type Predicates)

```typescript
// Syntax: function isX(x: unknown): x is X { ... }

interface Cat { kind: "cat"; meow(): void; }
interface Dog { kind: "dog"; bark(): void; }

// Type predicate function:
function isCat(animal: Cat | Dog): animal is Cat {
  return animal.kind === "cat";
}

function handleAnimal(animal: Cat | Dog): void {
  if (isCat(animal)) {
    animal.meow(); // ✅ TypeScript knows it's Cat
  } else {
    animal.bark(); // ✅ TypeScript knows it's Dog
  }
}

// Generic type guard:
function isNotNull<T>(value: T | null | undefined): value is T {
  return value !== null && value !== undefined;
}

const items: (string | null | undefined)[] = ["a", null, "b", undefined, "c"];
const defined: string[] = items.filter(isNotNull); // ✅ properly typed

// Runtime validation type guard:
interface User {
  id: string;
  name: string;
  email: string;
}

function isUser(obj: unknown): obj is User {
  return (
    typeof obj === "object" &&
    obj !== null &&
    "id" in obj &&
    "name" in obj &&
    "email" in obj &&
    typeof (obj as User).id === "string" &&
    typeof (obj as User).name === "string" &&
    typeof (obj as User).email === "string"
  );
}

// Usage with API responses:
const response = await fetch("/api/user");
const data: unknown = await response.json();

if (isUser(data)) {
  console.log(data.name); // ✅ TypeScript knows it's User
}
```

### Discriminated Unions & Type Narrowing

```typescript
// A discriminated union has a common literal property (discriminant):

type SuccessResponse = {
  status: "success";
  data: unknown;
  timestamp: string;
};

type ErrorResponse = {
  status: "error";
  code: number;
  message: string;
};

type LoadingResponse = {
  status: "loading";
  progress: number;
};

type ApiResponse = SuccessResponse | ErrorResponse | LoadingResponse;

function handleResponse(response: ApiResponse): void {
  switch (response.status) {
    case "success":
      console.log(response.data);      // ✅ SuccessResponse
      break;
    case "error":
      console.log(response.message);   // ✅ ErrorResponse
      break;
    case "loading":
      console.log(response.progress);  // ✅ LoadingResponse
      break;
  }
}

// 'in' operator narrowing:
type Admin = { role: "admin"; permissions: string[] };
type Guest = { role: "guest"; sessionId: string };

function handleUser(user: Admin | Guest): void {
  if ("permissions" in user) {
    console.log(user.permissions); // ✅ Admin
  } else {
    console.log(user.sessionId);   // ✅ Guest
  }
}
```

### Assertion Functions

```typescript
// Assert functions — throw if condition isn't met, narrow type after:

function assert(condition: unknown, message: string): asserts condition {
  if (!condition) throw new Error(message);
}

function assertIsString(val: unknown): asserts val is string {
  if (typeof val !== "string") {
    throw new Error(`Expected string, got ${typeof val}`);
  }
}

function assertDefined<T>(val: T | null | undefined): asserts val is T {
  if (val === null || val === undefined) {
    throw new Error("Value is null or undefined");
  }
}

// Usage:
function processName(name: unknown): void {
  assertIsString(name);
  // TypeScript now knows: name is string
  console.log(name.toUpperCase()); // ✅
}

const user: User | null = findUser(id);
assertDefined(user);
// TypeScript now knows: user is User (not null)
console.log(user.name); // ✅
```

---

## 18. Keyof, Typeof & Indexed Access Types

### keyof Operator

```typescript
// keyof T — creates a union of all keys of type T

interface User {
  id: number;
  name: string;
  email: string;
  age: number;
}

type UserKeys = keyof User;
// → "id" | "name" | "email" | "age"

// Practical: type-safe property accessor:
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user: User = { id: 1, name: "Alice", email: "a@mail.com", age: 30 };
const name  = getProperty(user, "name");  // type: string
const age   = getProperty(user, "age");   // type: number
// getProperty(user, "xyz");               // ❌ not a key of User

// Type-safe property setter:
function setProperty<T, K extends keyof T>(obj: T, key: K, value: T[K]): void {
  obj[key] = value;
}
setProperty(user, "name", "Bob"); // ✅
// setProperty(user, "name", 42); // ❌ number not assignable to string

// keyof with index signatures:
interface StringMap { [key: string]: string; }
type StrMapKeys = keyof StringMap; // string | number

interface NumberMap { [key: number]: string; }
type NumMapKeys = keyof NumberMap; // number
```

### typeof Operator (Type Context)

```typescript
// typeof in type context — gets the TYPE of a value

const config = {
  host:    "localhost",
  port:    3000,
  debug:   false,
  timeout: 5000
};

type Config = typeof config;
// → { host: string; port: number; debug: boolean; timeout: number }

// typeof with functions:
function createUser(name: string, age: number) {
  return { id: crypto.randomUUID(), name, age };
}

type CreateUser      = typeof createUser;
// → (name: string, age: number) => { id: string; name: string; age: number }

type UserData        = ReturnType<typeof createUser>;
// → { id: string; name: string; age: number }

// Enum-like pattern with typeof:
const Colors = {
  Red:   "#FF0000",
  Green: "#00FF00",
  Blue:  "#0000FF"
} as const;

type Color = typeof Colors[keyof typeof Colors];
// → "#FF0000" | "#00FF00" | "#0000FF"

// Class type with typeof:
class Singleton {
  private constructor() {}
  static instance: Singleton | null = null;
  static getInstance(): Singleton {
    if (!Singleton.instance) Singleton.instance = new Singleton();
    return Singleton.instance;
  }
}

type SingletonClass    = typeof Singleton;     // the class itself
type SingletonInstance = InstanceType<typeof Singleton>; // the instance
```

### Indexed Access Types

```typescript
// T[K] — get the type of property K in type T

interface User {
  id:      number;
  name:    string;
  address: {
    street: string;
    city:   string;
    zip:    string;
  };
  hobbies: string[];
}

type UserId      = User["id"];      // number
type UserName    = User["name"];    // string
type UserAddress = User["address"]; // { street: string; city: string; zip: string }
type UserCity    = User["address"]["city"]; // string (nested access!)
type UserHobbies = User["hobbies"];  // string[]
type Hobby       = User["hobbies"][number]; // string (element type)

// Union of property types:
type StringOrNumber = User["id" | "name"]; // number | string

// Tuple element access:
type Pair  = [string, number, boolean];
type First  = Pair[0]; // string
type Second = Pair[1]; // number
type Third  = Pair[2]; // boolean
type AnyElement = Pair[number]; // string | number | boolean

// Practical: deeply typed path getter:
type NestedValue<T, Path extends string> =
  Path extends `${infer Key}.${infer Rest}`
    ? Key extends keyof T
      ? NestedValue<T[Key], Rest>
      : never
    : Path extends keyof T
      ? T[Path]
      : never;

type CityType = NestedValue<User, "address.city">; // string
```


---

## 19. Modules & Namespaces

### ES Modules in TypeScript

```typescript
// ─── math.ts ──────────────────────────────────────────────

// Named exports:
export const PI: number = 3.14159;

export function add(a: number, b: number): number {
  return a + b;
}

export interface MathOperation {
  (a: number, b: number): number;
}

export type Numeric = number | bigint;

// Default export (one per file):
export default class Calculator {
  private history: number[] = [];

  calculate(op: MathOperation, a: number, b: number): number {
    const result = op(a, b);
    this.history.push(result);
    return result;
  }

  getHistory(): readonly number[] {
    return this.history;
  }
}

// ─── app.ts ───────────────────────────────────────────────

// Import named:
import { PI, add, MathOperation, Numeric } from "./math";

// Import default:
import Calculator from "./math";

// Import default + named together:
import Calculator, { PI, add } from "./math";

// Import all as namespace:
import * as MathLib from "./math";
MathLib.add(1, 2);
MathLib.PI;

// Rename on import:
import { add as sum } from "./math";

// Type-only imports (TypeScript 3.8+):
import type { MathOperation, Numeric } from "./math";
// Removed at compile time — zero runtime cost

// Inline type import:
import { add, type MathOperation } from "./math";

// Re-export:
export { PI, add } from "./math";
export type { MathOperation } from "./math";
export * from "./math";                      // re-export everything
export * as MathUtils from "./math";         // re-export as namespace
```

### Namespaces (Legacy / Ambient)

```typescript
// Namespaces organize code in a single file or across files
// Mostly used for global declarations and .d.ts files today

namespace Validation {
  export interface StringValidator {
    isAcceptable(s: string): boolean;
  }

  const lettersRegexp = /^[A-Za-z]+$/;
  const numberRegexp  = /^[0-9]+$/;

  export class LettersOnlyValidator implements StringValidator {
    isAcceptable(s: string): boolean {
      return lettersRegexp.test(s);
    }
  }

  export class ZipCodeValidator implements StringValidator {
    isAcceptable(s: string): boolean {
      return s.length === 5 && numberRegexp.test(s);
    }
  }
}

// Usage:
const validators: Validation.StringValidator[] = [
  new Validation.LettersOnlyValidator(),
  new Validation.ZipCodeValidator()
];

// Nested namespaces:
namespace App {
  export namespace Utils {
    export function formatDate(date: Date): string {
      return date.toISOString();
    }
  }

  export namespace Models {
    export interface User { id: string; name: string; }
  }
}

const formatted = App.Utils.formatDate(new Date());
```

### Module Augmentation

```typescript
// Extend existing module types without modifying source:

// Augment an npm package:
// In your types/express/index.d.ts:
declare module "express" {
  interface Request {
    user?: {
      id: string;
      role: "admin" | "user";
      email: string;
    };
    requestId?: string;
  }
}

// Now in your Express routes:
app.get("/profile", (req, res) => {
  console.log(req.user?.id);       // ✅ TypeScript knows user is here
  console.log(req.requestId);     // ✅
});

// Augment global types:
declare global {
  interface Window {
    myApp: {
      version: string;
      config: Record<string, unknown>;
    };
  }

  interface Array<T> {
    last(): T | undefined;
    isEmpty(): boolean;
  }
}

// Implement the augmented methods:
Array.prototype.last = function<T>(this: T[]): T | undefined {
  return this.at(-1);
};
```

---

## 20. Declaration Files & @types

### Writing Declaration Files (.d.ts)

```typescript
// Declaration files describe the TYPE SHAPE of JavaScript code
// They don't contain any implementation — only type info

// ─── my-library.d.ts ──────────────────────────────────────

// Declare module:
declare module "my-library" {

  // Export an interface:
  export interface Options {
    timeout?: number;
    retries?: number;
    debug?: boolean;
  }

  // Export a function:
  export function connect(url: string, options?: Options): Promise<Connection>;

  // Export a class:
  export class Connection {
    isConnected: boolean;
    query(sql: string): Promise<unknown[]>;
    disconnect(): void;
  }

  // Default export:
  export default function init(config: Options): void;
}

// ─── Ambient declarations ─────────────────────────────────

// Declare a global variable (from a script tag):
declare const __VERSION__: string;
declare const __DEV__: boolean;

// Declare a global function:
declare function require(module: string): unknown;

// Declare a global class:
declare class Analytics {
  track(event: string, data?: object): void;
  identify(userId: string): void;
}

// Declare a namespace (jQuery-like):
declare namespace $ {
  function ajax(url: string, options?: object): Promise<unknown>;
  function get(url: string): Promise<unknown>;
  interface AjaxOptions {
    method?: string;
    data?: unknown;
    headers?: Record<string, string>;
  }
}
```

### Using @types packages

```bash
# Install type definitions for popular packages:
npm install --save-dev @types/node         # Node.js types
npm install --save-dev @types/express      # Express types
npm install --save-dev @types/lodash       # Lodash types
npm install --save-dev @types/jest         # Jest types
npm install --save-dev @types/react        # React types
npm install --save-dev @types/react-dom   # React DOM types
```

```typescript
// After installing @types/node:
import { readFile, writeFile } from "fs/promises";
import { join, resolve }       from "path";
import { createServer }        from "http";

const content = await readFile(join(__dirname, "config.json"), "utf-8");
const config  = JSON.parse(content);

// After installing @types/express:
import express, { Request, Response, NextFunction } from "express";

const app = express();

app.get("/users", async (req: Request, res: Response): Promise<void> => {
  const users = await db.findAll();
  res.json(users);
});

// Error handler:
app.use((err: Error, req: Request, res: Response, next: NextFunction) => {
  console.error(err.stack);
  res.status(500).json({ error: err.message });
});
```

---

## 21. Decorators

### Property & Method Decorators (TypeScript 5.0+)

```typescript
// Decorators are functions that modify classes, methods, or properties
// Enable with: "experimentalDecorators": true in tsconfig

// ─── Method Decorator ─────────────────────────────────────

function Log(
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
): PropertyDescriptor {
  const originalMethod = descriptor.value;

  descriptor.value = function (...args: any[]) {
    console.log(`Calling ${propertyKey} with:`, args);
    const result = originalMethod.apply(this, args);
    console.log(`${propertyKey} returned:`, result);
    return result;
  };

  return descriptor;
}

function Memoize(
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
): PropertyDescriptor {
  const original = descriptor.value;
  const cache = new Map<string, any>();

  descriptor.value = function (...args: any[]) {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      console.log(`[Cache hit] ${propertyKey}`);
      return cache.get(key);
    }
    const result = original.apply(this, args);
    cache.set(key, result);
    return result;
  };

  return descriptor;
}

// ─── Class Decorator ──────────────────────────────────────

function Singleton<T extends new (...args: any[]) => any>(Ctor: T): T {
  let instance: InstanceType<T>;
  return class extends Ctor {
    constructor(...args: any[]) {
      if (instance) return instance;
      super(...args);
      instance = this as InstanceType<T>;
    }
  };
}

function Injectable(target: Function): void {
  Reflect.defineMetadata("injectable", true, target);
}

// ─── Property Decorator ───────────────────────────────────

function Required(target: any, propertyKey: string): void {
  let value: any;
  Object.defineProperty(target, propertyKey, {
    get: () => value,
    set: (newVal: any) => {
      if (newVal === null || newVal === undefined) {
        throw new Error(`${propertyKey} is required`);
      }
      value = newVal;
    }
  });
}

function MinLength(min: number) {
  return function (target: any, propertyKey: string): void {
    let value: string;
    Object.defineProperty(target, propertyKey, {
      get: () => value,
      set: (newVal: string) => {
        if (newVal.length < min) {
          throw new Error(`${propertyKey} must be at least ${min} chars`);
        }
        value = newVal;
      }
    });
  };
}

// ─── Parameter Decorator ──────────────────────────────────

function Validate(
  target: any,
  methodName: string,
  paramIndex: number
): void {
  const key = `validate_${methodName}_${paramIndex}`;
  Reflect.defineMetadata(key, true, target);
}

// ─── Usage ────────────────────────────────────────────────

@Singleton
@Injectable
class UserService {
  @Required
  @MinLength(3)
  private adminEmail: string = "";

  @Log
  @Memoize
  getUser(id: string): { id: string; name: string } {
    // expensive operation
    return { id, name: "Alice" };
  }

  register(@Validate email: string, password: string): void {
    // email parameter is validated
  }
}
```

### Decorator Factory Pattern

```typescript
// Decorators that accept configuration:

function Timeout(ms: number) {
  return function(
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ): PropertyDescriptor {
    const original = descriptor.value;
    descriptor.value = async function(...args: any[]) {
      const timeoutPromise = new Promise<never>((_, reject) =>
        setTimeout(() => reject(new Error(`${key} timed out after ${ms}ms`)), ms)
      );
      return Promise.race([original.apply(this, args), timeoutPromise]);
    };
    return descriptor;
  };
}

function Retry(times: number, delay: number = 0) {
  return function(
    target: any,
    key: string,
    descriptor: PropertyDescriptor
  ): PropertyDescriptor {
    const original = descriptor.value;
    descriptor.value = async function(...args: any[]) {
      for (let attempt = 1; attempt <= times; attempt++) {
        try {
          return await original.apply(this, args);
        } catch (error) {
          if (attempt === times) throw error;
          if (delay > 0) await new Promise(r => setTimeout(r, delay));
          console.log(`Retry ${attempt}/${times} for ${key}`);
        }
      }
    };
    return descriptor;
  };
}

class ApiService {
  @Timeout(5000)
  @Retry(3, 1000)
  async fetchData(url: string): Promise<unknown> {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json();
  }
}
```

---

## 22. Advanced Function Types

### Overloaded Functions & Function Composition

```typescript
// Function with conditional return types:
function parse(value: string): number;
function parse(value: string[]): number[];
function parse(value: string | string[]): number | number[] {
  if (Array.isArray(value)) {
    return value.map(Number);
  }
  return Number(value);
}

const n = parse("42");          // type: number
const arr = parse(["1","2"]);   // type: number[]

// Callable types and interfaces:
interface Formatter {
  (value: string): string;        // call signature
  locale: string;                  // property
  format(n: number): string;       // method
}

// Constructor types:
interface Constructor<T> {
  new (...args: any[]): T;
}

interface TypedConstructor<T, Args extends any[] = any[]> {
  new (...args: Args): T;
}

function create<T>(Ctor: Constructor<T>): T {
  return new Ctor();
}

// Variadic tuple types (TypeScript 4.0+):
type Concat<T extends unknown[], U extends unknown[]> = [...T, ...U];
type PairToArray<T extends [unknown, unknown]> = [...T, ...T];

type Numbers   = Concat<[1, 2], [3, 4]>;   // [1, 2, 3, 4]
type Doubled   = PairToArray<[string, number]>; // [string, number, string, number]

// Function chaining with builder pattern types:
interface QueryBuilder<T> {
  select<K extends keyof T>(...fields: K[]): QueryBuilder<Pick<T, K>>;
  where(condition: Partial<T>): QueryBuilder<T>;
  limit(n: number): QueryBuilder<T>;
  offset(n: number): QueryBuilder<T>;
  orderBy<K extends keyof T>(field: K, direction?: "ASC" | "DESC"): QueryBuilder<T>;
  execute(): Promise<T[]>;
}
```

### Higher-Order Function Types

```typescript
// Curry type:
type Curry<F> = F extends (a: infer A, b: infer B) => infer R
  ? (a: A) => (b: B) => R
  : F extends (a: infer A, b: infer B, c: infer C) => infer R
    ? (a: A) => (b: B) => (c: C) => R
    : never;

// Compose type (right-to-left):
type Compose<A, B, C> = (f: (b: B) => C) => (g: (a: A) => B) => (a: A) => C;

// Memoize return type:
type Memoized<F extends (...args: any[]) => any> = F & {
  cache: Map<string, ReturnType<F>>;
  clear(): void;
};

function memoize<F extends (...args: any[]) => any>(fn: F): Memoized<F> {
  const cache = new Map<string, ReturnType<F>>();

  const memoized = function(this: unknown, ...args: Parameters<F>): ReturnType<F> {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key)!;
    const result = fn.apply(this, args) as ReturnType<F>;
    cache.set(key, result);
    return result;
  } as Memoized<F>;

  memoized.cache = cache;
  memoized.clear = () => cache.clear();

  return memoized;
}

const expensiveCalc = memoize((n: number): number => {
  return n ** 2; // expensive
});

expensiveCalc(5);          // computed
expensiveCalc(5);          // from cache
expensiveCalc.cache.size;  // 1
expensiveCalc.clear();     // clear cache
```

---

## 23. Error Handling in TypeScript

### Typed Errors

```typescript
// Custom error hierarchy with full type support:

class AppError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly statusCode: number = 500,
    public readonly context?: Record<string, unknown>
  ) {
    super(message);
    this.name = this.constructor.name;
    Object.setPrototypeOf(this, new.target.prototype);
  }

  toJSON(): Record<string, unknown> {
    return {
      name:       this.name,
      message:    this.message,
      code:       this.code,
      statusCode: this.statusCode,
      context:    this.context
    };
  }
}

class ValidationError extends AppError {
  constructor(
    message: string,
    public readonly fields: Record<string, string[]>
  ) {
    super(message, "VALIDATION_ERROR", 400, { fields });
  }
}

class NotFoundError extends AppError {
  constructor(resource: string, id: string | number) {
    super(`${resource} with id ${id} not found`, "NOT_FOUND", 404, { resource, id });
  }
}

class UnauthorizedError extends AppError {
  constructor(message: string = "Unauthorized") {
    super(message, "UNAUTHORIZED", 401);
  }
}

class DatabaseError extends AppError {
  constructor(
    message: string,
    public readonly query?: string
  ) {
    super(message, "DATABASE_ERROR", 500, { query });
  }
}
```

### Result Type Pattern

```typescript
// Functional error handling without exceptions:

type Result<T, E extends Error = Error> =
  | { ok: true;  value: T }
  | { ok: false; error: E };

// Constructors:
const Ok  = <T>(value: T):           Result<T, never>  => ({ ok: true,  value });
const Err = <E extends Error>(error: E): Result<never, E> => ({ ok: false, error });

// Async variant:
type AsyncResult<T, E extends Error = Error> = Promise<Result<T, E>>;

// Example usage:
async function findUser(id: string): AsyncResult<User, NotFoundError> {
  try {
    const user = await db.users.findById(id);
    if (!user) return Err(new NotFoundError("User", id));
    return Ok(user);
  } catch (e) {
    return Err(new DatabaseError("Failed to query user", `SELECT * FROM users WHERE id = '${id}'`));
  }
}

// Consuming:
const result = await findUser("123");
if (result.ok) {
  console.log(result.value.name); // ✅ TypeScript knows it's User
} else {
  console.error(result.error.message); // ✅ TypeScript knows it's Error
}

// Chain results:
function mapResult<T, U, E extends Error>(
  result: Result<T, E>,
  fn: (value: T) => U
): Result<U, E> {
  if (result.ok) return Ok(fn(result.value));
  return result;
}

// Unwrap helpers:
function unwrapOr<T, E extends Error>(result: Result<T, E>, fallback: T): T {
  return result.ok ? result.value : fallback;
}

function unwrap<T, E extends Error>(result: Result<T, E>): T {
  if (result.ok) return result.value;
  throw result.error;
}
```

### Error Type Narrowing

```typescript
// TypeScript 4.0+ — catch clause error type is 'unknown':
try {
  dangerousOperation();
} catch (e: unknown) {
  // Must narrow 'e' before using:
  if (e instanceof ValidationError) {
    console.log("Validation:", e.fields);     // ✅ typed
  } else if (e instanceof NotFoundError) {
    console.log("Not found:", e.code);        // ✅ typed
  } else if (e instanceof AppError) {
    console.log("App error:", e.statusCode);  // ✅ typed
  } else if (e instanceof Error) {
    console.log("Generic error:", e.message); // ✅
  } else {
    console.log("Unknown:", String(e));        // fallback
  }
}

// Helper for error handling:
function isError(e: unknown): e is Error {
  return e instanceof Error;
}

function getErrorMessage(e: unknown): string {
  if (e instanceof Error) return e.message;
  if (typeof e === "string") return e;
  return JSON.stringify(e);
}
```

---

## 24. Async / Await & Promises in TypeScript

### Typed Promises

```typescript
// Promise<T> — T is the resolved value type:

async function fetchUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) {
    throw new NotFoundError("User", id);
  }
  return response.json() as Promise<User>;
}

// Generic async function:
async function httpGet<T>(url: string): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json() as Promise<T>;
}

const user = await httpGet<User>("/api/users/1");     // User
const posts = await httpGet<Post[]>("/api/posts");    // Post[]

// Async function return type is always Promise:
async function getCount(): Promise<number> {
  return 42; // auto-wrapped in Promise.resolve(42)
}

// Type-safe Promise.all:
const [user, posts, settings] = await Promise.all([
  fetchUser("123"),          // User
  fetchPosts("123"),         // Post[]
  fetchSettings()            // Settings
]);
// user: User, posts: Post[], settings: Settings — all fully typed!
```

### Async Generators with Types

```typescript
// Typed async generator:
async function* paginate<T>(
  fetchPage: (page: number) => Promise<{ items: T[]; hasMore: boolean }>
): AsyncGenerator<T[], void, undefined> {
  let page = 1;
  while (true) {
    const result = await fetchPage(page);
    yield result.items;
    if (!result.hasMore) break;
    page++;
  }
}

// Usage:
for await (const usersPage of paginate(page => fetchUsersPage(page))) {
  usersPage.forEach(user => console.log(user.name));
}

// Observable-like typed stream:
async function* streamEvents<T>(
  url: string
): AsyncGenerator<T, void, undefined> {
  const response = await fetch(url);
  const reader = response.body!.getReader();
  const decoder = new TextDecoder();

  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    const text = decoder.decode(value);
    yield JSON.parse(text) as T;
  }
}
```

### Promise Utilities

```typescript
// Typed Promise.allSettled results:
type SettledResult<T> = PromiseFulfilledResult<T> | PromiseRejectedResult;

async function fetchAll<T>(promises: Promise<T>[]): Promise<{
  fulfilled: T[];
  rejected: Error[];
}> {
  const results = await Promise.allSettled(promises);
  const fulfilled: T[] = [];
  const rejected: Error[] = [];

  for (const result of results) {
    if (result.status === "fulfilled") {
      fulfilled.push(result.value);
    } else {
      rejected.push(result.reason instanceof Error
        ? result.reason
        : new Error(String(result.reason))
      );
    }
  }

  return { fulfilled, rejected };
}

// Timeout wrapper:
function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
  const timeout = new Promise<never>((_, reject) =>
    setTimeout(() => reject(new Error(`Timed out after ${ms}ms`)), ms)
  );
  return Promise.race([promise, timeout]);
}

// Retry with typed errors:
async function retry<T>(
  fn: () => Promise<T>,
  options: { times: number; delay?: number; shouldRetry?: (error: Error) => boolean }
): Promise<T> {
  const { times, delay = 0, shouldRetry = () => true } = options;

  for (let attempt = 1; attempt <= times; attempt++) {
    try {
      return await fn();
    } catch (error) {
      const err = error instanceof Error ? error : new Error(String(error));
      if (attempt === times || !shouldRetry(err)) throw err;
      if (delay > 0) await new Promise(r => setTimeout(r, delay * attempt));
    }
  }
  throw new Error("Retry failed"); // unreachable but satisfies TypeScript
}
```

---

## 25. DOM Manipulation in TypeScript

### Typed DOM Queries

```typescript
// TypeScript knows the type of DOM elements:

// getElementById — returns HTMLElement | null:
const app = document.getElementById("app");
// app is HTMLElement | null — must check!

// querySelector — returns Element | null (less specific):
const div     = document.querySelector("div");         // HTMLDivElement | null
const input   = document.querySelector("input");       // HTMLInputElement | null
const button  = document.querySelector(".btn");        // Element | null (less specific)

// With type assertion for specific types:
const nameInput = document.getElementById("name") as HTMLInputElement;
nameInput.value = "Alice"; // ✅ HTMLInputElement has .value

// Generic querySelector:
function getElement<T extends Element>(selector: string): T {
  const el = document.querySelector<T>(selector);
  if (!el) throw new Error(`Element not found: ${selector}`);
  return el;
}

const form   = getElement<HTMLFormElement>("#my-form");
const input2 = getElement<HTMLInputElement>("#name-input");
const canvas = getElement<HTMLCanvasElement>("#myCanvas");

// querySelectorAll — returns NodeList<Element>:
const listItems = document.querySelectorAll<HTMLLIElement>("li");
listItems.forEach(item => {
  item.textContent = item.textContent?.toUpperCase() ?? "";
});
```

### Typed Event Handling

```typescript
// Events are strongly typed:

const button = document.querySelector<HTMLButtonElement>("#submit")!;

// click event → MouseEvent:
button.addEventListener("click", (event: MouseEvent) => {
  event.clientX;     // number
  event.shiftKey;    // boolean
  event.target;      // EventTarget | null
  (event.target as HTMLButtonElement).disabled = true;
});

// input event → Event (use InputEvent for more detail):
const input = document.querySelector<HTMLInputElement>("#search")!;
input.addEventListener("input", (event: Event) => {
  const target = event.target as HTMLInputElement;
  console.log(target.value); // string
});

// keydown event → KeyboardEvent:
document.addEventListener("keydown", (event: KeyboardEvent) => {
  event.key;     // "Enter", "a", "ArrowUp", etc.
  event.code;    // "Enter", "KeyA", etc.
  event.ctrlKey; // boolean
  event.altKey;  // boolean
});

// submit event → SubmitEvent:
const form = document.querySelector<HTMLFormElement>("#my-form")!;
form.addEventListener("submit", (event: SubmitEvent) => {
  event.preventDefault();
  const data = new FormData(event.target as HTMLFormElement);
  const values = Object.fromEntries(data.entries());
  console.log(values); // { field1: "value1", ... }
});

// Custom event with typed detail:
interface MyEventDetail {
  userId: string;
  action: "login" | "logout";
}

const customEvent = new CustomEvent<MyEventDetail>("auth-change", {
  detail: { userId: "123", action: "login" }
});

document.addEventListener("auth-change", (event: CustomEvent<MyEventDetail>) => {
  console.log(event.detail.userId);  // ✅ string
  console.log(event.detail.action);  // ✅ "login" | "logout"
});
```

### Canvas & Other Typed APIs

```typescript
// Canvas API:
const canvas = document.querySelector<HTMLCanvasElement>("#myCanvas")!;
const ctx = canvas.getContext("2d")!; // CanvasRenderingContext2D

ctx.fillStyle   = "#FF0000";
ctx.fillRect(10, 10, 100, 100);
ctx.beginPath();
ctx.arc(75, 75, 50, 0, Math.PI * 2);
ctx.stroke();

// Intersection Observer:
const observer = new IntersectionObserver(
  (entries: IntersectionObserverEntry[]) => {
    entries.forEach(entry => {
      const target = entry.target as HTMLImageElement;
      if (entry.isIntersecting) {
        target.src = target.dataset.src ?? "";
      }
    });
  },
  { threshold: 0.1, rootMargin: "50px" }
);

// MutationObserver:
const mutationObserver = new MutationObserver((mutations: MutationRecord[]) => {
  mutations.forEach(mutation => {
    if (mutation.type === "childList") {
      console.log("Children changed");
    }
    if (mutation.type === "attributes") {
      console.log("Attribute changed:", mutation.attributeName);
    }
  });
});
```

---

## 26. Generics — Advanced Patterns

### Generic Constraints with Multiple Types

```typescript
// Constrain to object with specific shape:
function deepMerge<T extends object, U extends object>(
  target: T,
  source: U
): T & U {
  const result = { ...target } as T & U;
  for (const key in source) {
    if (key in target) {
      const t = (target as any)[key];
      const s = (source as any)[key];
      if (typeof t === "object" && typeof s === "object") {
        (result as any)[key] = deepMerge(t, s);
      } else {
        (result as any)[key] = s;
      }
    } else {
      (result as any)[key] = (source as any)[key];
    }
  }
  return result;
}

// Generic with default + constraint:
interface Pageable<T extends object = object> {
  items: T[];
  page: number;
  total: number;
  hasMore: boolean;
  metadata?: Record<string, unknown>;
}

// Fluent generic builder:
class Builder<T extends object = {}> {
  private data: Partial<T> = {};

  set<K extends keyof T>(key: K, value: T[K]): Builder<T> {
    this.data[key] = value;
    return this;
  }

  build(): T {
    return this.data as T;
  }
}

const user = new Builder<User>()
  .set("id", "1")
  .set("name", "Alice")
  .set("email", "alice@mail.com")
  .build();
```

### Conditional Generics

```typescript
// Generic type that changes based on conditions:

type DeepReadonly<T> =
  T extends (infer U)[]        ? DeepReadonlyArray<U> :
  T extends Function           ? T :
  T extends object             ? DeepReadonlyObject<T> :
  T;

type DeepReadonlyArray<T>  = ReadonlyArray<DeepReadonly<T>>;
type DeepReadonlyObject<T> = { readonly [K in keyof T]: DeepReadonly<T[K]> };

// Usage:
const config: DeepReadonly<{
  db: { host: string; port: number };
  features: string[];
}> = {
  db: { host: "localhost", port: 3000 },
  features: ["auth", "logging"]
};
// config.db.host = "other"; // ❌ deeply readonly!
// config.features.push("x"); // ❌ readonly array!

// Generic type narrowing:
type IsNever<T> = [T] extends [never] ? true : false;
type IsAny<T>   = 0 extends (1 & T) ? true : false;
type IsUnion<T> = IsNever<T> extends true ? false
  : T extends any ? IsNever<Exclude<T, T>> extends true ? false : true
  : false;

// Unwrap nested generics:
type Awaited2<T> = T extends PromiseLike<infer U> ? Awaited2<U> : T;

type UnboxPromise = Awaited2<Promise<Promise<Promise<string>>>>; // string
```

---

## 27. Discriminated Unions & Exhaustiveness Checking

### Discriminated Unions

```typescript
// Every member has a common literal property (the "discriminant"):

// ─── Shape example ────────────────────────────────────────
type Circle    = { kind: "circle";    radius: number };
type Rectangle = { kind: "rectangle"; width: number; height: number };
type Triangle  = { kind: "triangle";  base: number; height: number };
type Ellipse   = { kind: "ellipse";   radiusX: number; radiusY: number };

type Shape = Circle | Rectangle | Triangle | Ellipse;

function getArea(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rectangle":
      return shape.width * shape.height;
    case "triangle":
      return 0.5 * shape.base * shape.height;
    case "ellipse":
      return Math.PI * shape.radiusX * shape.radiusY;
    // No default needed — TypeScript knows all cases are covered!
  }
}

// ─── State machine example ────────────────────────────────
type IdleState    = { status: "idle" };
type LoadingState = { status: "loading"; progress: number };
type SuccessState<T> = { status: "success"; data: T };
type ErrorState   = { status: "error"; error: Error; canRetry: boolean };

type AsyncState<T> = IdleState | LoadingState | SuccessState<T> | ErrorState;

function renderState<T>(state: AsyncState<T>): string {
  switch (state.status) {
    case "idle":    return "Ready";
    case "loading": return `Loading... ${state.progress}%`;
    case "success": return `Done: ${JSON.stringify(state.data)}`;
    case "error":   return `Error: ${state.error.message}`;
  }
}
```

### Exhaustiveness Checking

```typescript
// Ensure ALL union members are handled — TypeScript catches missing cases:

function assertNever(value: never, message?: string): never {
  throw new Error(message ?? `Unhandled case: ${JSON.stringify(value)}`);
}

type Color = "red" | "green" | "blue" | "yellow"; // Add "yellow"!

function getHex(color: Color): string {
  switch (color) {
    case "red":   return "#FF0000";
    case "green": return "#00FF00";
    case "blue":  return "#0000FF";
    // ❌ TypeScript error: "yellow" is not assignable to never
    // Adding assertNever catches this at compile time:
    default: return assertNever(color, `Unknown color: ${color}`);
  }
}
// If you add "yellow" to Color but forget to handle it → COMPILE ERROR ✅

// Exhaustive with if/else:
type Action =
  | { type: "INCREMENT"; amount: number }
  | { type: "DECREMENT"; amount: number }
  | { type: "RESET" };

function reducer(state: number, action: Action): number {
  if (action.type === "INCREMENT") return state + action.amount;
  if (action.type === "DECREMENT") return state - action.amount;
  if (action.type === "RESET")     return 0;
  return assertNever(action); // ensures all cases are handled
}
```

---

## 28. Infer Keyword & Type Extraction

### Using Infer

```typescript
// 'infer' declares a type variable to be inferred within a conditional type

// Extract return type:
type GetReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type Str = GetReturnType<() => string>;            // string
type Num = GetReturnType<(x: number) => number>;   // number
type Nev = GetReturnType<string>;                  // never

// Extract element type from array:
type ElementType<T> = T extends (infer E)[] ? E : never;
type StrElem  = ElementType<string[]>; // string
type NumElem  = ElementType<number[]>; // number

// Extract Promise value:
type UnPromise<T> = T extends Promise<infer V> ? UnPromise<V> : T;

// Extract function argument types:
type FirstArg<T> = T extends (first: infer A, ...rest: any[]) => any ? A : never;
type LastArg<T>  = T extends (...args: [...any[], infer L]) => any ? L : never;

// Extract constructor parameters:
type CtorParams<T> = T extends new (...args: infer P) => any ? P : never;

// Multiple infer in one type:
type FunctionParts<T> =
  T extends (...args: infer P) => infer R
    ? { params: P; returnType: R }
    : never;

type Parts = FunctionParts<(name: string, age: number) => boolean>;
// → { params: [name: string, age: number]; returnType: boolean }
```

### Advanced Infer Patterns

```typescript
// Extract generic type argument:
type UnwrapArray<T>    = T extends Array<infer U>   ? U : T;
type UnwrapPromise<T>  = T extends Promise<infer U> ? U : T;
type UnwrapMaybe<T>    = T extends (infer U) | null | undefined ? U : T;

// Deep extraction:
type DeepUnwrap<T> =
  T extends Promise<infer U>  ? DeepUnwrap<U> :
  T extends (infer U)[]       ? DeepUnwrap<U>[] :
  T;

type Test = DeepUnwrap<Promise<Array<Promise<string>>>>;
// → string[]

// Pattern matching with infer:
type ParseQueryString<S extends string> =
  S extends `${infer Key}=${infer Value}&${infer Rest}`
    ? { [K in Key]: Value } & ParseQueryString<Rest>
    : S extends `${infer Key}=${infer Value}`
      ? { [K in Key]: Value }
      : {};

type Parsed = ParseQueryString<"name=Alice&age=30&role=admin">;
// → { name: "Alice" } & { age: "30" } & { role: "admin" }

// Tail of tuple:
type Tail<T extends any[]> = T extends [any, ...infer Rest] ? Rest : never;
type T1 = Tail<[1, 2, 3, 4]>; // [2, 3, 4]
type T2 = Tail<[string]>;      // []
```

---

## 29. Recursive Types

### Recursive Type Definitions

```typescript
// Types that reference themselves:

// JSON type (recursive):
type JSONPrimitive = string | number | boolean | null;
type JSONArray     = JSONValue[];
type JSONObject    = { [key: string]: JSONValue };
type JSONValue     = JSONPrimitive | JSONArray | JSONObject;

const data: JSONValue = {
  name: "Alice",
  age: 30,
  address: {
    city: "NYC",
    zip: "10001"
  },
  hobbies: ["reading", "coding"],
  active: true,
  score: null
};

// Tree structure:
type TreeNode<T> = {
  value: T;
  left?:  TreeNode<T>;
  right?: TreeNode<T>;
};

const bst: TreeNode<number> = {
  value: 10,
  left:  { value: 5, left: { value: 3 }, right: { value: 7 } },
  right: { value: 15, left: { value: 12 }, right: { value: 20 } }
};

// Linked list:
type LinkedList<T> = {
  head: T;
  tail: LinkedList<T> | null;
};

// Deeply nested object (file system):
type FileSystemEntry = {
  name: string;
  type: "file" | "directory";
  size?: number;
  children?: FileSystemEntry[];
};
```

### Recursive Utility Types

```typescript
// Deep Partial:
type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K];
};

// Deep Required:
type DeepRequired<T> = {
  [K in keyof T]-?: T[K] extends object ? DeepRequired<T[K]> : T[K];
};

// Flatten nested array type:
type FlatArray<T> =
  T extends (infer U)[]
    ? U extends any[]
      ? FlatArray<U>
      : U
    : T;

type Flat1 = FlatArray<string[]>;          // string
type Flat2 = FlatArray<string[][]>;        // string
type Flat3 = FlatArray<string[][][]>;      // string

// Deep path type (for lodash.get-style access):
type Paths<T, D extends number = 10> = [D] extends [0] ? never :
  T extends object
    ? { [K in keyof T]-?:
        K extends string | number
          ? T[K] extends object
            ? K | `${K}.${Paths<T[K], Prev[D]>}`
            : K
          : never
      }[keyof T]
    : never;

type Prev = [never, 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
```

---

## 30. TypeScript with React (TSX)

### Component Types

```typescript
import React, {
  FC,
  ReactNode,
  ReactElement,
  CSSProperties,
  MouseEvent,
  ChangeEvent,
  KeyboardEvent,
  FormEvent,
  useRef,
  useState,
  useEffect,
  useCallback,
  useMemo,
  useContext,
  createContext
} from "react";

// ─── Functional Component ─────────────────────────────────

interface ButtonProps {
  label:     string;
  onClick:   (event: MouseEvent<HTMLButtonElement>) => void;
  variant?:  "primary" | "secondary" | "danger";
  disabled?: boolean;
  loading?:  boolean;
  className?: string;
  children?: ReactNode;
}

const Button: FC<ButtonProps> = ({
  label,
  onClick,
  variant = "primary",
  disabled = false,
  loading = false,
  className,
  children
}) => {
  return (
    <button
      className={`btn btn-${variant} ${className ?? ""}`}
      onClick={onClick}
      disabled={disabled || loading}
    >
      {loading ? <span className="spinner" /> : null}
      {label}
      {children}
    </button>
  );
};

// ─── Component with children type ─────────────────────────

interface ContainerProps {
  children: ReactNode;       // any renderable content
  // OR:
  children: ReactElement;    // single React element only
  // OR:
  children: ReactElement | ReactElement[]; // one or more elements
  style?:   CSSProperties;
}
```

### Typed Hooks

```typescript
// useState — type inferred or explicit:
const [count,   setCount]   = useState(0);           // number
const [name,    setName]    = useState("");           // string
const [user,    setUser]    = useState<User | null>(null); // explicit
const [items,   setItems]   = useState<string[]>([]);

// useRef:
const inputRef   = useRef<HTMLInputElement>(null);   // DOM ref
const timerRef   = useRef<ReturnType<typeof setInterval>>(); // timer ref
const countRef   = useRef<number>(0);                // mutable value

// Access ref:
inputRef.current?.focus();

// useEffect:
useEffect(() => {
  // cleanup returns void or () => void:
  const subscription = subscribe(userId);
  return () => subscription.unsubscribe(); // cleanup
}, [userId]);

// useCallback:
const handleClick = useCallback(
  (event: MouseEvent<HTMLButtonElement>): void => {
    console.log(event.target);
  },
  [] // deps
);

// useMemo:
const expensiveValue = useMemo(
  (): number => computeExpensiveValue(a, b),
  [a, b]
);

// useContext with typed context:
interface ThemeContextType {
  theme:     "light" | "dark";
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

function useTheme(): ThemeContextType {
  const context = useContext(ThemeContext);
  if (!context) throw new Error("useTheme must be inside ThemeProvider");
  return context;
}
```

### Generic Components

```typescript
// Generic list component:
interface ListProps<T> {
  items:       T[];
  renderItem:  (item: T, index: number) => ReactNode;
  keyExtractor:(item: T) => string;
  emptyMessage?: string;
}

function List<T>({ items, renderItem, keyExtractor, emptyMessage }: ListProps<T>): ReactElement {
  if (items.length === 0) {
    return <p>{emptyMessage ?? "No items"}</p>;
  }
  return (
    <ul>
      {items.map((item, index) => (
        <li key={keyExtractor(item)}>
          {renderItem(item, index)}
        </li>
      ))}
    </ul>
  );
}

// Usage — fully type-safe:
<List<User>
  items={users}
  renderItem={(user) => <span>{user.name}</span>}  // user: User ✅
  keyExtractor={(user) => user.id}
/>

// Generic form field:
interface FieldProps<T extends string | number | boolean> {
  name:     string;
  value:    T;
  onChange: (value: T) => void;
  label?:   string;
}

// Higher-order component type:
function withAuth<P extends object>(
  Component: React.ComponentType<P>
): React.FC<P & { requireRole?: string }> {
  return function WithAuth({ requireRole, ...props }) {
    const user = useAuth();
    if (!user) return <Navigate to="/login" />;
    if (requireRole && user.role !== requireRole) return <Forbidden />;
    return <Component {...(props as P)} />;
  };
}
```

---

## 31. Configuration: tsconfig.json

### Complete tsconfig.json Reference

```json
{
  "compilerOptions": {

    // ─── Target & Output ──────────────────────────────────
    "target": "ES2022",          // JavaScript version to output
                                  // Options: ES5, ES6/ES2015, ES2017, ES2020, ES2022, ESNext
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
                                  // Type definitions to include
    "module": "ESNext",           // Module system: CommonJS, ESNext, AMD, UMD...
    "moduleResolution": "bundler", // How imports are resolved: node, bundler, classic
    "outDir": "./dist",           // Output directory for compiled JS
    "rootDir": "./src",           // Root of source files
    "declaration": true,          // Generate .d.ts declaration files
    "declarationMap": true,       // Generate source maps for .d.ts
    "sourceMap": true,            // Generate .js.map files for debugging
    "removeComments": false,      // Keep comments in output
    "noEmit": false,              // Don't emit files (type-check only)
    "emitDeclarationOnly": false, // Only emit .d.ts, not .js

    // ─── Strictness ───────────────────────────────────────
    "strict": true,               // Enable ALL strict checks (recommended!)
                                  // This enables all options below:
    "noImplicitAny": true,        // Error on implicit 'any' type
    "strictNullChecks": true,     // null/undefined require explicit handling
    "strictFunctionTypes": true,  // Strict function parameter checking
    "strictBindCallApply": true,  // Strict bind/call/apply checks
    "strictPropertyInitialization": true, // Properties must be initialized
    "noImplicitThis": true,       // Error on implicit 'any' this
    "useUnknownInCatchVariables": true, // catch clause 'e' is 'unknown' not 'any'
    "alwaysStrict": true,         // Emit 'use strict' in all files

    // ─── Additional Checks ────────────────────────────────
    "noUnusedLocals": true,       // Error on unused local variables
    "noUnusedParameters": true,   // Error on unused parameters
    "noImplicitReturns": true,    // Error if not all code paths return
    "noFallthroughCasesInSwitch": true, // Error on switch fallthrough
    "noUncheckedIndexedAccess": true,   // Add undefined to index signatures
    "noImplicitOverride": true,   // Require 'override' keyword
    "exactOptionalPropertyTypes": true, // Stricter optional property checking

    // ─── Module Resolution ────────────────────────────────
    "baseUrl": "./src",           // Base for relative module imports
    "paths": {                    // Path aliases:
      "@/*":       ["*"],
      "@components/*": ["components/*"],
      "@utils/*":  ["utils/*"],
      "@types/*":  ["types/*"]
    },
    "esModuleInterop": true,      // CJS default import interop
    "allowSyntheticDefaultImports": true, // Allow default import from CJS
    "resolveJsonModule": true,    // Import JSON files
    "allowJs": false,             // Allow .js files in project
    "checkJs": false,             // Type-check .js files

    // ─── Advanced ─────────────────────────────────────────
    "skipLibCheck": true,         // Skip type checking of .d.ts files
    "forceConsistentCasingInFileNames": true,
    "allowImportingTsExtensions": false,
    "verbatimModuleSyntax": true, // Preserve import type/export type

    // Decorators:
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,

    // JSX (for React):
    "jsx": "react-jsx",           // react, react-jsx, react-jsxdev, preserve
    "jsxImportSource": "react"
  },

  "include": [
    "src/**/*",            // Include all files in src
    "types/**/*.d.ts"      // Include type declarations
  ],

  "exclude": [
    "node_modules",        // Always exclude node_modules!
    "dist",                // Exclude output directory
    "**/*.spec.ts",        // Exclude test files (if using separate config)
    "**/*.test.ts"
  ],

  "references": [
    { "path": "./tsconfig.build.json" }  // Project references
  ]
}
```

### Multiple tsconfig Setup

```json
// tsconfig.base.json — shared settings:
{
  "compilerOptions": {
    "target": "ES2022",
    "strict": true,
    "moduleResolution": "bundler",
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}

// tsconfig.json — development:
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "module": "ESNext",
    "sourceMap": true,
    "noEmit": true
  },
  "include": ["src/**/*", "tests/**/*"]
}

// tsconfig.build.json — production build:
{
  "extends": "./tsconfig.base.json",
  "compilerOptions": {
    "module": "CommonJS",
    "outDir": "./dist",
    "declaration": true,
    "removeComments": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true
  },
  "include": ["src/**/*"],
  "exclude": ["src/**/*.test.ts", "src/**/*.spec.ts"]
}
```

---

## 32. TypeScript Best Practices

### Type Safety Guidelines

```typescript
// ─── 1. Prefer unknown over any ───────────────────────────

// ❌ any loses all type safety:
function parseData(data: any) {
  return data.nonExistentProperty; // no error — will crash!
}

// ✅ unknown forces you to narrow:
function parseData(data: unknown) {
  if (typeof data === "object" && data !== null && "value" in data) {
    return (data as { value: unknown }).value;
  }
  return null;
}

// ─── 2. Use type predicates for runtime validation ─────────

// ❌ Unsafe cast:
const user = JSON.parse(apiResponse) as User;
user.name.toUpperCase(); // might crash if name is missing!

// ✅ Validate first:
function isUser(obj: unknown): obj is User {
  return (
    typeof obj === "object" && obj !== null &&
    typeof (obj as User).name === "string"
  );
}
const parsed = JSON.parse(apiResponse);
if (isUser(parsed)) {
  parsed.name.toUpperCase(); // ✅ safe
}

// ─── 3. Avoid type assertions when possible ───────────────

// ❌ Blind assertion:
const input = document.getElementById("name") as HTMLInputElement;

// ✅ Check first:
const el = document.getElementById("name");
if (el instanceof HTMLInputElement) {
  el.value = "Alice"; // ✅ properly narrowed
}

// ─── 4. Use strict null checks ────────────────────────────

// In tsconfig: "strictNullChecks": true

function getUser(id: string): User | null {
  return db.find(id) ?? null;
}

const user = getUser("123");
// user.name; // ❌ Error: Object is possibly null — caught!
user?.name;  // ✅ optional chaining
if (user) {
  user.name; // ✅ narrowed to User
}

// ─── 5. Use readonly for immutable data ───────────────────

interface Config {
  readonly apiKey: string;
  readonly endpoints: readonly string[]; // readonly array too!
}

function processItems(items: readonly string[]): void {
  // items.push("new"); // ❌ Error — cannot modify readonly
  items.forEach(item => console.log(item)); // ✅
}

// ─── 6. Prefer interfaces for public API ──────────────────

// ✅ Interface for what external code interacts with:
export interface UserRepository {
  findById(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
  delete(id: string): Promise<void>;
}

// ✅ Type alias for implementation details:
type UserMap = Map<string, User>;
type QueryResult = { rows: User[]; count: number };
```

### Avoiding Common Pitfalls

```typescript
// ─── 1. Don't use enums — use const objects ───────────────

// ❌ Numeric enum (fragile, unexpected behavior):
enum Status { Active, Inactive, Pending }
// Status.Active === 0 — relies on position!

// ✅ Const object (explicit, self-documenting):
const Status = {
  Active:   "ACTIVE",
  Inactive: "INACTIVE",
  Pending:  "PENDING"
} as const;
type Status = typeof Status[keyof typeof Status];

// ─── 2. Avoid optional chaining in types ──────────────────

// ❌ Unclear — is this expected to be undefined?
interface Props { onClick?: () => void; }
// ✅ Explicit — required OR has default:
interface Props {
  onClick: (() => void) | undefined; // required, can be undefined
  onHover?: () => void;              // truly optional — may not be present
}

// ─── 3. Use satisfies operator (TypeScript 4.9+) ──────────

type Config = {
  host:    string;
  port:    number;
  debug?:  boolean;
};

// ❌ Loses specific types:
const config: Config = {
  host: "localhost",
  port: 3000
};
// config.host is string — lost "localhost" literal!

// ✅ satisfies checks shape but preserves literal types:
const config2 = {
  host: "localhost",
  port: 3000
} satisfies Config;
// config2.host is "localhost" — kept literal! ✅

// ─── 4. Leverage template literal types for APIs ──────────

type EventName   = "click" | "focus" | "blur";
type HandlerName = `on${Capitalize<EventName>}`;
// → "onClick" | "onFocus" | "onBlur"

type ComponentProps = {
  [K in HandlerName]?: (event: Event) => void;
};

// ─── 5. Use branded types for type-level validation ────────

// Branded type prevents mixing up similar primitive types:
type UserId    = string & { readonly _brand: "UserId" };
type ProductId = string & { readonly _brand: "ProductId" };

function asUserId(id: string): UserId {
  // Validate format here
  if (!id.startsWith("user_")) throw new Error("Invalid user ID");
  return id as UserId;
}

function getUser(id: UserId): User { /* ... */ return {} as User; }

const userId    = asUserId("user_123");
const productId = "prod_456" as ProductId;

getUser(userId);    // ✅
// getUser(productId); // ❌ Error: ProductId not assignable to UserId!
// getUser("raw-string"); // ❌ Error: string not assignable to UserId!
```

---

## 33. Design Patterns in TypeScript

### Repository Pattern

```typescript
// Full type-safe repository pattern:

interface Repository<T, ID = string> {
  findById(id: ID): Promise<T | null>;
  findAll(filter?: Partial<T>): Promise<T[]>;
  create(data: Omit<T, "id" | "createdAt" | "updatedAt">): Promise<T>;
  update(id: ID, data: Partial<Omit<T, "id" | "createdAt">>): Promise<T | null>;
  delete(id: ID): Promise<boolean>;
  count(filter?: Partial<T>): Promise<number>;
}

// Base entity type:
interface BaseEntity {
  id:        string;
  createdAt: Date;
  updatedAt: Date;
}

interface User extends BaseEntity {
  name:    string;
  email:   string;
  role:    "admin" | "user";
}

// Generic in-memory implementation:
class InMemoryRepository<T extends BaseEntity> implements Repository<T> {
  private store: Map<string, T> = new Map();

  async findById(id: string): Promise<T | null> {
    return this.store.get(id) ?? null;
  }

  async findAll(filter?: Partial<T>): Promise<T[]> {
    const all = Array.from(this.store.values());
    if (!filter) return all;
    return all.filter(item =>
      Object.entries(filter).every(([k, v]) => (item as any)[k] === v)
    );
  }

  async create(data: Omit<T, "id" | "createdAt" | "updatedAt">): Promise<T> {
    const entity = {
      ...data,
      id:        crypto.randomUUID(),
      createdAt: new Date(),
      updatedAt: new Date()
    } as T;
    this.store.set(entity.id, entity);
    return entity;
  }

  async update(id: string, data: Partial<T>): Promise<T | null> {
    const existing = this.store.get(id);
    if (!existing) return null;
    const updated = { ...existing, ...data, id, updatedAt: new Date() };
    this.store.set(id, updated);
    return updated;
  }

  async delete(id: string): Promise<boolean> {
    return this.store.delete(id);
  }

  async count(filter?: Partial<T>): Promise<number> {
    return (await this.findAll(filter)).length;
  }
}
```

### Observer Pattern (Typed Event System)

```typescript
// Strongly-typed event emitter:

type EventMap = Record<string, unknown>;

type EventKey<T extends EventMap>     = string & keyof T;
type EventPayload<T extends EventMap, K extends EventKey<T>> = T[K];
type EventListener<T>                 = (payload: T) => void;

class TypedEventEmitter<Events extends EventMap> {
  private listeners = new Map<string, Set<EventListener<any>>>();

  on<K extends EventKey<Events>>(
    event: K,
    listener: EventListener<EventPayload<Events, K>>
  ): () => void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(listener);
    return () => this.off(event, listener);
  }

  once<K extends EventKey<Events>>(
    event: K,
    listener: EventListener<EventPayload<Events, K>>
  ): void {
    const wrapper: EventListener<EventPayload<Events, K>> = (payload) => {
      listener(payload);
      this.off(event, wrapper);
    };
    this.on(event, wrapper);
  }

  off<K extends EventKey<Events>>(
    event: K,
    listener: EventListener<EventPayload<Events, K>>
  ): void {
    this.listeners.get(event)?.delete(listener);
  }

  emit<K extends EventKey<Events>>(
    event: K,
    payload: EventPayload<Events, K>
  ): void {
    this.listeners.get(event)?.forEach(listener => listener(payload));
  }
}

// Usage:
interface AppEvents {
  "user:login":  { userId: string; timestamp: Date };
  "user:logout": { userId: string };
  "error":       { code: string; message: string };
  "data:update": { key: string; value: unknown };
}

const emitter = new TypedEventEmitter<AppEvents>();

// Fully type-safe — TypeScript auto-completes event names and payloads:
const unsubscribe = emitter.on("user:login", ({ userId, timestamp }) => {
  console.log(`User ${userId} logged in at ${timestamp}`);
  // userId: string ✅, timestamp: Date ✅
});

emitter.emit("user:login", { userId: "123", timestamp: new Date() }); // ✅
// emitter.emit("user:login", { userId: 123 }); // ❌ userId must be string!
```

### Dependency Injection Pattern

```typescript
// Type-safe DI container:

type Constructor<T = any> = new (...args: any[]) => T;
type Token<T>             = string | Symbol | Constructor<T>;

class Container {
  private bindings = new Map<Token<any>, () => any>();
  private singletons = new Map<Token<any>, any>();

  bind<T>(token: Token<T>, factory: () => T): void {
    this.bindings.set(token, factory);
  }

  bindSingleton<T>(token: Token<T>, factory: () => T): void {
    this.bindings.set(token, () => {
      if (!this.singletons.has(token)) {
        this.singletons.set(token, factory());
      }
      return this.singletons.get(token);
    });
  }

  get<T>(token: Token<T>): T {
    const factory = this.bindings.get(token);
    if (!factory) throw new Error(`No binding found for ${String(token)}`);
    return factory();
  }
}

// Define service tokens:
const TOKENS = {
  Logger:     Symbol("Logger"),
  Database:   Symbol("Database"),
  UserRepo:   Symbol("UserRepo"),
  UserService: Symbol("UserService")
} as const;

// Register services:
const container = new Container();

container.bindSingleton<Logger>(TOKENS.Logger, () => new ConsoleLogger());
container.bindSingleton<Database>(TOKENS.Database, () =>
  new PostgresDatabase(process.env.DATABASE_URL!)
);
container.bind<UserRepository>(TOKENS.UserRepo, () =>
  new UserRepositoryImpl(container.get<Database>(TOKENS.Database))
);
container.bind<UserService>(TOKENS.UserService, () =>
  new UserServiceImpl(
    container.get<UserRepository>(TOKENS.UserRepo),
    container.get<Logger>(TOKENS.Logger)
  )
);

// Resolve:
const userService = container.get<UserService>(TOKENS.UserService);
```

---

## 34. TypeScript Compiler API & Advanced Tools

### Useful Compiler Flags

```bash
# Type-check only (no emit):
tsc --noEmit

# Watch mode:
tsc --watch

# Show detailed diagnostics:
tsc --diagnostics

# Trace resolution:
tsc --traceResolution

# List all files:
tsc --listFiles

# Show type information for a symbol:
# In tsserver / IDE: hover over symbol

# Generate type declaration files only:
tsc --emitDeclarationOnly --declaration

# Strict mode check without config:
tsc --strict --noEmit file.ts
```

### Type Checking with tsc API

```typescript
import ts from "typescript";

// Simple type checker:
const filename = "test.ts";
const program  = ts.createProgram([filename], {
  target:  ts.ScriptTarget.ES2022,
  strict:  true,
  noEmit:  true
});

const diagnostics = [
  ...program.getSemanticDiagnostics(),
  ...program.getSyntacticDiagnostics()
];

if (diagnostics.length > 0) {
  diagnostics.forEach(d => {
    const msg = ts.flattenDiagnosticMessageText(d.messageText, "\n");
    console.error(`TS${d.code}: ${msg}`);
  });
}
```

### ESLint with TypeScript

```json
// .eslintrc.json
{
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "project": "./tsconfig.json",
    "ecmaVersion": 2022
  },
  "plugins": ["@typescript-eslint"],
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:@typescript-eslint/recommended-requiring-type-checking"
  ],
  "rules": {
    "@typescript-eslint/no-explicit-any":          "error",
    "@typescript-eslint/no-unused-vars":           "error",
    "@typescript-eslint/explicit-function-return-type": "warn",
    "@typescript-eslint/no-floating-promises":     "error",
    "@typescript-eslint/await-thenable":           "error",
    "@typescript-eslint/no-unsafe-assignment":     "warn",
    "@typescript-eslint/prefer-nullish-coalescing": "error",
    "@typescript-eslint/prefer-optional-chain":    "error",
    "@typescript-eslint/no-non-null-assertion":    "warn"
  }
}
```

---

## 35. Migration: JS to TS

### Step-by-Step Migration

```typescript
// ─── Step 1: Add TypeScript to project ────────────────────
// npm install --save-dev typescript @types/node

// ─── Step 2: Create minimal tsconfig.json ─────────────────
// {
//   "compilerOptions": {
//     "allowJs": true,       ← allow .js files
//     "checkJs": false,      ← don't check .js yet
//     "strict": false,       ← start lenient
//     "outDir": "./dist",
//     "target": "ES2022"
//   },
//   "include": ["src/**/*"]
// }

// ─── Step 3: Rename .js to .ts incrementally ──────────────

// Before (user.js):
function getUser(id) {
  return fetch(`/api/users/${id}`).then(r => r.json());
}

// After (user.ts) — start with explicit any:
function getUser(id: any): Promise<any> {
  return fetch(`/api/users/${id}`).then(r => r.json());
}

// ─── Step 4: Replace any with proper types ────────────────

interface User {
  id:    string;
  name:  string;
  email: string;
}

async function getUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json() as Promise<User>;
}

// ─── Step 5: Enable strict mode gradually ─────────────────
// "strict": true  — you'll get errors to fix one by one

// Common strict mode fixes:

// Fix 1: null checks
function getLength(str: string | null): number {
  // Before strict: str.length (runtime crash risk)
  // After:
  return str?.length ?? 0;
}

// Fix 2: type parameters
const items: unknown[] = [];
// items.push(...) now requires type-safe adds

// Fix 3: implicit any in callbacks
// Before:
["a", "b"].forEach(item => item.toUpperCase());
// After strict — item is inferred as string ✅

// ─── Step 6: Add declaration files for untyped deps ───────
// If a package has no @types:
// Create: src/types/untyped-package.d.ts
declare module "untyped-package" {
  export function doSomething(x: string): number;
  export default class MyClass {
    constructor(options: object);
    method(): void;
  }
}

// ─── Step 7: Increase strictness ──────────────────────────
// "noImplicitAny": true
// "strictNullChecks": true
// "noUnusedLocals": true
// etc.
```

### Common Migration Patterns

```typescript
// ─── Converting callbacks to typed versions ────────────────

// Before:
router.get("/user/:id", (req, res) => {
  const id = req.params.id;     // any
  res.json({ user: getUser(id) });
});

// After (with @types/express):
import { Request, Response } from "express";

router.get("/user/:id", async (req: Request, res: Response): Promise<void> => {
  const { id } = req.params;    // string
  const user    = await getUser(id);
  res.json({ user });
});

// ─── Converting class-based code ──────────────────────────

// Before (JavaScript class):
class EventBus {
  constructor() {
    this.listeners = {};
  }
  on(event, handler) {
    if (!this.listeners[event]) this.listeners[event] = [];
    this.listeners[event].push(handler);
  }
  emit(event, data) {
    (this.listeners[event] || []).forEach(h => h(data));
  }
}

// After (TypeScript class):
type Handler<T = unknown> = (data: T) => void;

class EventBus {
  private listeners: Record<string, Handler[]> = {};

  on<T>(event: string, handler: Handler<T>): () => void {
    if (!this.listeners[event]) this.listeners[event] = [];
    this.listeners[event].push(handler as Handler);
    return () => this.off(event, handler as Handler);
  }

  off(event: string, handler: Handler): void {
    this.listeners[event] = (this.listeners[event] ?? [])
      .filter(h => h !== handler);
  }

  emit<T>(event: string, data: T): void {
    (this.listeners[event] ?? []).forEach(h => h(data));
  }
}
```

---

## 📊 Quick Reference Cheat Sheet

```
BASIC TYPES:      number | string | boolean | null | undefined | symbol | bigint
SPECIAL TYPES:    any | unknown | never | void | object
TYPE MODIFIERS:   readonly | optional(?) | required(-?)
TYPE OPERATORS:   | (union) | & (intersection) | keyof | typeof | infer
ASSERTIONS:       as Type | Type! (non-null) | satisfies Type
GENERICS:         <T> | <T extends Constraint> | <T = Default>

UTILITY TYPES:
  Partial<T>       all props optional
  Required<T>      all props required
  Readonly<T>      all props readonly
  Pick<T, K>       keep only K keys
  Omit<T, K>       remove K keys
  Exclude<T, U>    remove U from union T
  Extract<T, U>    keep U in union T
  NonNullable<T>   remove null/undefined
  Record<K, V>     object with K keys and V values
  ReturnType<F>    return type of function
  Parameters<F>    parameter types of function
  InstanceType<C>  instance type of constructor
  Awaited<T>       unwrapped Promise type

CONDITIONAL:      T extends U ? A : B
MAPPED:           { [K in keyof T]: ... }
TEMPLATE:         `${string}${OtherType}`
INFER:            T extends Array<infer U> ? U : never

CLASSES:
  public / private / protected / readonly
  abstract class / abstract method
  implements Interface
  extends BaseClass
  static members
  #privateField (ES2022)

ACCESS MODIFIERS: public (default) | private | protected | readonly
```

---

*📘 TypeScript Complete Reference — ES5 through TypeScript 5.x+*
*Happy Type-Safe Coding! 🚀*
