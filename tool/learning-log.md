# Tool Learning Log

## Tool: **Math and Typescript**

## Project: **Make #1 -- > #2 using math.**

---
### Week 1
* Had difficulties getting math js to work at all. Ended up copy and pasting script source from [here](https://jsbin.com/devacu/edit?html,output)
* Learned to use math.evaluate()
1. Uses lower case 'math' unlike actual java where you need uppercase. Ex. `Math.ceil()`
2. Takes in an expression and returns output. The input has to be a string or array which doesn't make a lot of sense but oh well.
* Made a simple function that finds if prompted expression equals the number one.
``` js
    function equal_one(num){
        return num == 1
    }
    var expression = prompt("Type an expression you believe to be equal to one!")
    document.write(equal_one(math.evaluate(expression)))
```
## Week 2 + 3
* Tried out math.chain() where it allowed you to chain math symbols after one another by following up math.chain with `.add(num)`,`.subtract(num)`, etc. Used the exaple on the website example to help me. [Here](https://mathjs.org/).
    * Example:
    ``` js
    math.chain(3) // 3 is start
    .add(5) // add 5
    .multiple(8) // multiple by 8
    .divide(2) // divide by 2
    .done() // Finish the chain, Not needed just reminder.
    ```
* Tested out math.evaluate()'s ability to use imaginary numbers. Although very similair to normal sqrt, `Math.sqrt(4) //2` , it can now return imaginary numbers aswell. `math.sqrt(-4) // 2i`. (All that is changed is a lowercase 'm' in 'math'.)
    * Using booleans, I compared the 2i to a normal number like 2 out of curiosity.
    ``` js
    if(math.sqrt(-4) > 2){
        document.write("yes")
    }else if(math.sqrt(-4) < 2){
        document.write("no")
     }else{
         document.write("maybe") // It returned maybe.
    }
    ```
## Week 4
* Learn how to use 'scope()' via looking at examples of other bigger topics (scope was uesd on the side). Assigns values to variables that can be called upon in later equations
    * Ex.
    ``` js
    var scope = {
        a: 3,
        b: 4
    }
    math.evaluate('a+b',scope) //7
    ```
* In the example, I had to specify which scope I used because you can have a differnt values for the same variable if you make multiple scopes. An example is seem below of two scopes being used:
    * Ex.
    ``` js
    var scope = {
        a: 3,
        b: 4
    }
    var scope2 = {
        a: 5,
        b: 10
    }
    math.evaluate('a+b',scope2) // Now will be 15
    ```
    This can probably be used for figuring which set of numbers you want to use for this problem even if the variables are the same.
* You can also change a value of a variable like that of a list. For a list, you would do: `lst[0] = "new value"`. On the otherhand, for a scope, you would place the variable name of the scope, following by a '.' then the vairable you wish to change equal to its new value. Ex:
    * 
    ```js 
    var scope = {
        a: 5
    }
    scope.a = 8
    math.evaluate('a*a',scope) // 64 instead of 25
    ```
## Week 5
`scope()` has many more functions than just using it to assign variables. Using [here](https://mathjs.org/examples/expressions.js.html), I learned more properties of scope.
* Scope can be used to return a variable within an equation if isolated. Ex:

```js
var scope_test2 = math.evaluate('c = 10 + 30',scope) 
console.log(scope.c) // 40
```
    * I also learned that the 'c' needs to be infront or else the scope doesn't work. I tried to write a nomral equation where the 'c' was at the end but it never outputted.
* One of the more interesting things I learned about scope was how you can use it as a function. This was definetly one of the more confusing topics but shown below is an example.
``` js
let scope = { // Empty for now
}
scope.color = function(color){//function stored in scope
    return 'color:' + color}
var a = math.evaluate('color("blue")', scope) // assigned 'a' our argument
document.write(a) // prints 'color: blue'
```
* The function was stored inside the scope meaning we could place arguments in it.
## Week 6
This week, I decided to learn how to apply units to the math. I see this useful to maybe challenge the user and test their understanding of more than just normal math.
I used this link [here](https://mathjs.org/docs/datatypes/units.html) to learn about using units in math js.
Using `math.unit(num, units)` , were able to give a number with units. Ex:
``` js
var num = math.unit(45, 'cm') //45 cm
```
Another way to write units is without using the ',' and placing everything in quotations. Ex:
``` js
var num = math.unit('10 cm') //10 cm
```
Very similair but still different in certian aspects. <br>
You can also convert units by using the following syntax: `var.to('unit')`
Ex. 
``` js
var unit = math.unit('1000 cm') /// 1000 cm
var unit2 = unit.to('m') /// 10 m
```
if you add `toNumber` instead of `to`, it will only return the number not the new unit alongside it.
## Week 7
Another very important part of math as a whole is fractions. Math Js uses `math.fraction('value')` as a way to represent functions. Using `math.config()`, something else thats pretty cool, we can also make it so everytime we use `math.evaluate()` it will normalize to a fraction.
``` js
math.config({
  number: 'Fraction'
})
math.evaluate('.5 + .25') // 3/4
```
When using math.config, I actually ran into a problem where I had to use AI to figure out what to do. When I tried to console.log evaluation, it actually return in a weird way using n-suffix. Shown below:
![alt text](image-1.png)

I learned that the the 'd' stands for denominator, 'n' for numerator and 's' for sign (+/-). In this case it would stand for '+3/4'. If I want to see the proper '3/4' I need to turn it into a string but if I acutally use it in any equation, js will treat it as 3/4.
<!-- 
* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
