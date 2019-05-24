# Linked Lists

- A Linked List is a sequence of Nodes that are connected/linked to each other

**Singly** - Each node in the list references the next node

**Doubly** - Each node in the list references the next node and the previous node

- Each node within the linked list has a **next** property that references the next node in the list 
- The next property is how you traverse through the list. **Not using for loops** 
    - The best way to use the next property is with a **while loop** where you checking to see if is next node is not null

- When traversing the list the **current** node is the most important as it lets you know where you currently are

`
const linkedList = {
  value: 1,
  next: {
    value: 2,
    next: {
      value: 3,
      next: {
        null
      }
    }
  }
}
`

