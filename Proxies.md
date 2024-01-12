The Proxy object enables you to create a 'proxy' for another object, which can intercept and redefine fundamental operations for that object. Basically like a copy of that object that can perform same tasks(access same data as original).

`const target = {
  message1: "hello",
  message2: "everyone",
};

const handler1 = {};

const proxy1 = new Proxy(target, handler1);
`
`console.log(proxy1.message1); // hello
console.log(proxy1.message2); // everyone
`