# 3 Types of Prototypal Inheritance

### 1. Delegation / Differential Inheritance
- A delegate prototype is an object that serves as a base for another object
- **Good for preserving memory** because all you need is one copy of each method

### 2. Concatenative Inheritance / Cloning / Mixins
- Concatenative inheritance is the process of copying the properties from one object to another, without retaining a reference between the two objects
- `Object.assign()` is normally used in this type of situation

### 3. Functional Inheritance
- Functions created for the purpose of extending existing objects are commonly referred to as functional mixins
- Uses a **closure** to achieve this