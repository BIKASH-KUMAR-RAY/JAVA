# TypeScript Notes

## 1. Interface

An `interface` is used to define the structure of an object.

```typescript
interface Person {
    name: string;
    age: number;
    gender: string;
    aadhar?: number; // this question mark makes the object property optional
                     // either we can give the value or we can leave it
}

let obj: Person = {
    name: "rohit",
    age: 20,
    gender: "Male",
};
```

### Optional Property `?`

The `?` makes a property **optional**.

```typescript
interface Person {
    name: string;
    age: number;
    gender: string;
    aadhar?: number;
}
```

So both of these are valid:

```typescript
let person1: Person = {
    name: "Rohit",
    age: 20,
    gender: "Male",
};

let person2: Person = {
    name: "Rohit",
    age: 20,
    gender: "Male",
    aadhar: 123456789,
};
```

---

# 2. Utility Types

TypeScript provides some useful **utility types** that can modify existing types/interfaces.

## Partial

### Latest Example

```typescript
interface Person {
    name: string;
    age: number;
    gender: string;
}

let obj: Partial<Person> = {
    name: "rohit",
    age: 20,
    gender: "Male",
};
```

### `Partial`

**All properties become optional.**

For example:

```typescript
let obj: Partial<Person> = {
    name: "Rohit",
};
```

This is valid because all properties of `Person` become optional.

---

## Required

`Required` makes all optional properties **mandatory**.

```typescript
interface Person {
    name: string;
    age?: number;
}

let obj: Required<Person> = {
    name: "Rohit",
    age: 20,
};
```

Here, `age` was optional in the original interface, but after using `Required<Person>`, it becomes compulsory.

### In short:

```text
Partial  → All properties become optional
Required → All properties should be filled
```

---

## Readonly

`Readonly` makes properties read-only.

**The property can only be read; write option is not available.**

```typescript
interface Person {
    name: string;
    age: number;
}

let obj: Readonly<Person> = {
    name: "Rohit",
    age: 20,
};

console.log(obj.name);

// obj.age = 25; // Error
```

Once the object is created, its properties cannot be changed.

---

# 3. Function in TypeScript

We can specify the type of parameters and the return type of a function.

```typescript
function greet(msg: string, a: number): number {
    console.log(msg, a);
    return a + 5;
}

console.log(greet("anushka", 10));
```

### Output

```text
anushka 10
15
```

### Syntax

```typescript
function functionName(parameter: type): returnType {
    // code
}
```

The return type is **optional** because TypeScript can often infer it automatically.

For example:

```typescript
function add(a: number, b: number) {
    return a + b;
}
```

TypeScript automatically understands that the return type is `number`.

---

# 4. Arrow Function

An arrow function is another way of writing a function.

```typescript
const sum = (a: number, b: number): number => {
    return a + b;
};

console.log(sum(3, 4));
```

### Output

```text
7
```

We can also write the same function in a shorter way:

```typescript
const sum = (a: number, b: number): number => a + b;

console.log(sum(3, 4));
```

---

# 5. Callback Function

A **callback function** is a function that is passed as an argument to another function.

First, we can define a function type:

```typescript
type chill = (amount: number) => void;
```

Here:

```text
chill
  ↓
A function which takes a number
and returns nothing (void)
```

Then we can use this type:

```typescript
function placeOrder(order: number, callback: chill): void {
    const amount: number = order + 10;
    callback(amount);
}

placeOrder(10, (amount) => {
    console.log(amount);
});
```

### Output

```text
20
```

### How it works

```text
placeOrder(10, callback)
        ↓
order = 10
        ↓
amount = order + 10
        ↓
amount = 20
        ↓
callback(20)
        ↓
console.log(20)
```

The function passed inside `placeOrder()` is the **callback function**.

---

# 6. Rest Parameter

A rest parameter allows a function to accept **multiple values** as arguments.

```typescript
function total(...arr: number[]) {
    let ans: number = 0;

    arr.forEach((val: number) => ans += val);

    console.log(ans);
}

total(2, 3, 4, 1, 4, 123, 1, 12, 10);
```

### Explanation

```typescript
...arr: number[]
```

means that the function can accept any number of `number` arguments.

Inside the function, `arr` behaves like an array:

```typescript
arr = [2, 3, 4, 1, 4, 123, 1, 12, 10]
```

### Another Example

```typescript
function total(...arr: number[]): number {
    let ans: number = 0;

    arr.forEach((val: number) => {
        ans += val;
    });

    return ans;
}

console.log(total(10, 20, 30));
```

### Output

```text
60
```

---

# 7. `extends` Keyword

The `extends` keyword is used when one interface wants to inherit properties from another interface.

```typescript
interface human {
    name: string;
    age: number;
}
```

Since `Teacher` is also a human, we can take the properties of the `human` interface.

```typescript
interface Teacher extends human {
    salary: string;
    id: number;
}
```

Now `Teacher` contains:

```text
name
age
salary
id
```

Therefore, we can create an object like this:

```typescript
const obj8: Teacher = {
    name: "Rohit",
    age: 20,
    salary: "chillar",
    id: 10
};
```

### Important

`Teacher extends human` means:

```text
human
 ├── name
 └── age

Teacher extends human
 ├── name
 ├── age
 ├── salary
 └── id
```

So `Teacher` gets all properties of `human` and can also have its own properties.

---

# 8. Classes in TypeScript

### Class

A **class is a blueprint of an object** from which we can create our objects.

### Constructor

A **constructor** is used to initialize/add values to the class when an object is created.

```typescript
class Person {
    public name: string;
    private age: number;

    constructor(n1: string, n2: number) {
        this.name = n1;
        this.age = n2;
    }
}

const obj1 = new Person("Rohit", 20);
```

Here:

```typescript
new Person("Rohit", 20)
```

creates a new object of the `Person` class.

The constructor receives:

```text
n1 = "Rohit"
n2 = 20
```

and assigns them to:

```typescript
this.name = n1;
this.age = n2;
```

---

# 9. Public, Private and Protected

Access modifiers control where class properties and methods can be accessed.

## Public

`public` variables can be accessed from outside the class.

```typescript
class Person {
    public name: string;

    constructor(name: string) {
        this.name = name;
    }
}

const obj = new Person("Rohit");

console.log(obj.name);
```

This works because `name` is public.

---

## Private

`private` variables can only be accessed inside the same class.

```typescript
class Person {
    private age: number;

    constructor(age: number) {
        this.age = age;
    }
}

const obj = new Person(20);

// console.log(obj.age); // Error
```

We cannot directly access `age` outside the class.

---

## Protected

`protected` variables can be accessed:

* Inside the same class
* Inside classes that inherit from it

But they cannot be directly accessed from outside the class.

```typescript
class Person {
    protected age: number;

    constructor(age: number) {
        this.age = age;
    }
}

class Student extends Person {
    showAge() {
        console.log(this.age);
    }
}

const student = new Student(20);

student.showAge();

// console.log(student.age); // Error
```

### In short

| Modifier    | Same Class | Child Class | Outside Class |
| ----------- | ---------- | ----------- | ------------- |
| `public`    | Yes        | Yes         | Yes           |
| `protected` | Yes        | Yes         | No            |
| `private`   | Yes        | No          | No            |

Public variables can be accessed outside the class, but protected and private cannot be directly accessed outside the class, so accidental changes can be avoided.

---

# 10. Generics

**Generics = Template**

Generics allow us to create reusable code that works with different data types.

### Problem

Our problem here is that we can only send `number`.

```typescript
function value(a: number): number {
    return a;
}

console.log(value(10));
```

But what if we want to send a `string`, array, or some other type?

We want our function to become **general** so that it can accept different values.

---

## Generic Function

```typescript
function value<T>(a: T): T {
    return a;
}
```

### `T`

`T` means **Type** and is commonly used as a generic type parameter.

It means that whatever value we send, `T` can represent that value's type.

```typescript
console.log(value(10));

console.log(value("ROhit"));

console.log(value([10, 11, 12, 13, 14, 1, 5]));
```

Here:

```text
value(10)
    ↓
T = number

value("ROhit")
    ↓
T = string

value([10, 11, 12, 13, 14, 1, 5])
    ↓
T = number[]
```

So `T` becomes the type of the value we pass.

---

# 11. Generic Interface

Generics can also be used with interfaces.

```typescript
interface Admin<T> {
    name: String;
    age: number;
    aadhar: T;
}
```

Here, the type of `aadhar` is not fixed.

It depends on what type we provide for `T`.

---

## Generic Interface with Number

```typescript
const obj10: Admin<number> = {
    name: "Rohit",
    age: 20,
    aadhar: 123
};
```

Here:

```text
T = number
```

Therefore:

```typescript
aadhar: number
```

---

## Generic Interface with String

```typescript
const obj11: Admin<String> = {
    name: "Rohit",
    age: 20,
    aadhar: "234568"
};
```

Here:

```text
T = String
```

Therefore:

```typescript
aadhar: String
```

> **Note:** In TypeScript, it is generally recommended to use the primitive `string` instead of the wrapper type `String`.

So preferably write:

```typescript
interface Admin<T> {
    name: string;
    age: number;
    aadhar: T;
}

const obj10: Admin<number> = {
    name: "Rohit",
    age: 20,
    aadhar: 123
};

const obj11: Admin<string> = {
    name: "Rohit",
    age: 20,
    aadhar: "234568"
};
```

---

# Quick Revision

## Interface

```typescript
interface Person {
    name: string;
    age: number;
}
```

Defines the structure of an object.

---

## Optional Property

```typescript
aadhar?: number;
```

Property is optional.

---

## Partial

```typescript
Partial<Person>
```

All properties become optional.

---

## Required

```typescript
Required<Person>
```

All properties become required.

---

## Readonly

```typescript
Readonly<Person>
```

Properties cannot be modified after creation.

---

## Function

```typescript
function greet(msg: string, a: number): number {
    return a + 5;
}
```

---

## Arrow Function

```typescript
const sum = (a: number, b: number): number => {
    return a + b;
};
```

---

## Callback

A function passed as an argument to another function.

```typescript
function placeOrder(order: number, callback: (amount: number) => void) {
    callback(order + 10);
}
```

---

## Rest Parameter

```typescript
function total(...arr: number[]) {
    // arr is an array
}
```

Allows multiple arguments.

---

## Extends

```typescript
interface Teacher extends human {
    salary: string;
}
```

Used for interface inheritance.

---

## Class

```typescript
class Person {
    constructor(public name: string) {}
}
```

A blueprint for creating objects.

---

## Access Modifiers

```text
public     → accessible everywhere
protected  → class + child class
private    → only same class
```

---

## Generics

```typescript
function value<T>(a: T): T {
    return a;
}
```

Makes code reusable for different types.

```text
T = number
T = string
T = number[]
T = any other type
```
