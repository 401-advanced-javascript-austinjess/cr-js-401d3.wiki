# REACT.JS

## JSX
- A syntax extension of JavaScript
- This means you can use anything in JSX that you use with JavaScript

- **In React, you must always return one element. However, that element can have multiple children**

Example:
`const element = <h1>Hello, world!</h1>;`

### Embedded Expressions
- How we use variables within JSX expressions

Example:
`const name = 'Joe';
 const element = <h1>Hello, {name}</h1>;
`

### Attributes In JSX
- Declaring attributes in JSX is very similar to how we do it in HTML.

Example:
`const element = <img src={user.avatarUrl}></img>;`

* **Instead of using** `class` **to add a css class, we use** `className`

## Rendering
- In order to render JSX within React, you must have a 'root' DOM node.
`<div id="root"></div>`

- To render a React element into a root DOM node, pass both to `ReactDOM.render()`
`const element = <h1>Hello, world</h1>;
ReactDOM.render(element, document.getElementById('root'));
`





