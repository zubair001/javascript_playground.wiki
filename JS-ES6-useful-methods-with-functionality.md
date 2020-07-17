*** Arrow Function (anonymous): **Simplifies writing, 
var dost= () => {
     console.log("How are you");    
}

*** Map**: helper method, creates a new array from an existiing array and perform some functionality.

let num= [1, 2, 3];

let tableTwo= num.map((n) => n*2);

console.log(twoTable);

**Filter**: helper method, filter values from an existing filter. 

let points= [4,7,10, 13, 15, 50, 40];
let highPoints= points.filter((n) => n > 10)
console.log(highPoints);

* **repeat**: Repeat string
let propose= `i l${"o".repeat(100)} you`;
console.log(propose);

* **startsWith()**
* **endsWith**
* **includs**


* **Class**: Example
class Animal {
constructor(name, age) {
 this.name= name; 
this.age= age;
}

hello() {
console.log(This is ${this.name} and age is ${this.age});
}}

* **Inheritance**: extends example

class Lion extends Animal {
constructor(name, age, color){
super(name, age);
this.color=color;
 
}}

