# Node Ecosystem

- Node.JS is asynchronous event driven JavaScript runtime that is designed to build scalable network applications

### Modules
In Node, whenever you want to use a package or any built-in functionality you must require it. This is done using CommonJS. 

Generally, this is done at the top of the file.

`const fs = require('fs');
 const someFunction = require('./scripts/otherJsFile');
`

Before requiring the package/functionality, you must put it inside of the modules.exports object. 

`modules.exports = {
   someFunction: function() {
      console.log('Something');
   }
}`

or 

`exports.someFunction = function() {
   console.log('something');
}`
