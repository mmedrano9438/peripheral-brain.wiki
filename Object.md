The Object() constructor turns the input into an object. Its behavior depends on the input's type. Object() can be called with or without [new], but sometimes with different effects.

`const o = new Object();
o.foo = 42;

console.log(o);
// { foo: 42 }
`