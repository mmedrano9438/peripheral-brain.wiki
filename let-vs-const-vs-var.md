*  var declarations are globally scoped or function/locally scoped.
* if declared outside a function block then it is available for use in the whole window
* var is function scoped when it is declared within a function.

var tester = "hey hi";
//gloablly scoped
    
    function newFunction() {
        var hello = "hello"; 
        //function scoped, not available outside this function
    }
    console.log(hello); // error: hello is not defined


* var variables can be re-declared and updated:
var greeter = "hey hi";
    var greeter = "say Hello instead";
// or the following is also valid:
var greeter = "hey hi";
    greeter = "say Hello instead";

