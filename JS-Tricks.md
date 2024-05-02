[Daily Learn Quiz](https://javascriptquiz.com/)
</br>
[Github - Challenges](https://github.com/rradfar/javascript-coding-challenges)

## Difference Between null and undefined
The only difference between the two is that null is explicit while undefined is implicit. When a variable has not been given a value, undefined is inferred. When null is set as the value we explicitly say that there is no value. When we don’t know there’s no value, undefined is used, and when we know there’s no value, null is used.
```
// This will equal to true
undefined == null

// But this won't
undefined === null

// That's because
typeof undefined  // will be "undefined"
typeof null       // will be "object"

// Hence this will be false as well
typeof undefined == typeof null
```
## Lexical Scope
```
for(var i=0; i<3; i++){
    setTimeout(()=>{
        console.log(i);
    }, 100)
}
// 3 3 3
// 0 1 2
```

## typeof
```
console.log( typeof typeof 1); // string as typeof 1--> 'number', typeof 'number' ---> 'string'
```

## Array
```
let array = [1, 2, 3];
array[6] = 9;
console.log(array[5]);
//undefined
```
## Type Cast
```
console.log(1 +  "2" + "2");
// 122
```
```
console.log("This is a string." instanceof String);
//false
```
```
console.log(('b' + 'a' + + 'a' + 'a').toLowerCase());
// banana
```
```
console.log(3 > 2 > 1);
//false
```

```
const isTrue = true == [];
const isFalse = true == ![];

console.log(isTrue + isFalse); //0
```
```
console.log(String.raw`HelloTwitter\nworld`);
//HelloTwitter\nworld
```

```
console.log(typeof 42); // "number" 
console.log(typeof "Hello"); // "string" 
console.log(typeof true); // "boolean" 
console.log(typeof [1, 2, 3]); // "object" 
console.log(typeof { name: "John", age: 25 }); //"object" 
console.log(typeof null); //"object" 
console.log(typeof undefined); //"undefined" 
console.log(typeof function () {}); //"function"
```


 

