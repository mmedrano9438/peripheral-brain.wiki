The call stack is a data structure in JavaScript that contains the function(s) being executed. This structure is in a last-in-first-out format. Let's see an example:

`function printName() {
  console.log("Dillion")
}

printName()
// Dillion`

At first, the call stack is empty. When printName is declared, the call stack is still empty. When printName() is to be executed, it is added to the call stack:

<img width="338" alt="Screen Shot 2024-01-17 at 2 09 16 PM" src="https://github.com/mmedrano9438/peripheral-brain/assets/123188373/1cebd37a-ae8d-4fe9-a7e1-8f6aee531540">
When the function completes, it is removed from the call stack. Function completion happens when:

* all the lines in the function have been executed OR
* a return statement is encountered in the function