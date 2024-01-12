A set is a data structure used for storing data of any length and kind. Sets are iterables that have various special methods that are different from arrays. 

Create a set like this: 
const ids = new Set();

Create a Set with a Value:
const ids = new Set([3,6,9,7]);
console.log(ids); // Set(4) {3,6,9,7}

Can add elements like so: 
const fruits = new Set(['apple'.'mango']);
fruits.add('banana');
console.log(fruits) // Set(3) {'apple'. 'mango', 'banana'}

Set has really cool methods like add, has, delete, clear, entries, values, size, forEach
`const ids = new Set();`