# Buffers

- The `Buffer` class was introduced as part of the Node.js API to make it possible to manipulate or interact with streams of binary data

### Binary
- The number 12 is equal to `1100` in binary

### Character Set
- Already defined rules of what exact number represents each character
- 76 represents 'L' in unicode

### Streams
- A sequence of data being moved from one point to the other over time
- By using streams, you don't need to wait for all the data to come back for you to start processing it

### Buffer 
- A small physical location in your computer, usually in the RAM, where data are temporally gathered, wait, and are eventually sent out for processing during streaming

example

`// creating a buffer of size 4`
`const buffer = Buffer.alloc(4);`

`// creating a buffer with actual content`
`const buffer1 = Buffer.from("hello buffer");`
