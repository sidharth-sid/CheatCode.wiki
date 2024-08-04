
Reference: _https://rmolinamir.github.io/typescript-cheatsheet/_

Purpose:
* Catch errors during development phase rather than at runtime
* Uses "type Annotations" to analyze our code
* No performance optmisations 
* Typescript compiler convert to plain and check for type issues

## Enums
By default, any enum will begin numbering their members starting at 0. You can change this by manually setting the value of one of its members. For example, we can modify the Green value to 100, the next will be 101, then set Yellow back to 2.
  enum Color {
    Gray, // 0
    Red, // 1
    Green = 100, // 100
    Blue, // 101
    Yellow = 2 // 2
  }

  const myColor: Color = Color.Green
  console.log(myColor); // Prints: 100
## Void
The type void is a little like the opposite of any: the absence of having any type at all. You may commonly see this as the return type of functions that do not return a value:
```
 function sayHello(): void {
    console.log('Hello!');
    // return myName; // Not possible because the function can't return anything due to the void assigned type (more on this below).
  }
```
Declaring variables of type void is not useful because you can only assign undefined or null to them:

  let unusable: void = undefined;