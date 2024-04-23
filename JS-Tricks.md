[Daily Learn Quiz](https://javascriptquiz.com/)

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