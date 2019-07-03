# Hash Tables

- **Hashtables are a data structure that utilize key value pairs. This means every Node or Bucket has both a key, and a value**

_Terminology_:

1. **Hash** - A hash is the result of some algorithm taking an incoming string and converting it into a value that could be used for either security or some other purpose. In the case of a hashtable, it is used to determine the index of the array

2. **Buckets** - A bucket is what is contained in each index of the array of the hashtable. Each indicie is a bucket. An indicie could potentially contain multiple key/value pairs if a collision occurs

3. **Collisions** - A collision is what happens when more than one key gets hashed to the same location of the hashtable

Example:
`["Greenwood:98103", "Downtown:98101", "Alki Beach:98116", "Bainbridge Island:98110", ...]
`

- Because of being able to hash our key and determine the exact location where our value is stored, a lookup is **O(1) time complexity**

### Hashing
- A hash code will turn the key into an integer
- Integer must be **deterministic (The same key should always produce the same hash code)** 

## Creating a Hash
1. Generally started from an Array. Size 1024 is optional but preferred
2. Do logic to turn each key in Array into a numeric number value
example: 
```
// 1. Add or multiply all the ASCII values together
// 2. Multiply it by a prime number such as 599
// 3. Use modulo to get the remainder of the result, when divided by the total size of the array
// 4. Insert into the array at that index.
```

### Collisions
- A collision occurs when more than one key hashes to the same index in an array

- Collisions are solved by changing the initial state of the buckets. Instead of starting them as null, we can initialize a LinkedList in each one. Now, if two keys resolve to the same index in the array the their key/value pairs can be stored as a node in a linked list.
* Each index in the array is called a **bucket**