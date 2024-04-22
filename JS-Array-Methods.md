## JavaScript Array length
```
Array.length
```
## toString() Method
```
arr.toString()

// Original Array
let courses = ["HTML", "CSS", "JavaScript", "React"];

// Converting array ot String
let str = courses.toString();

console.log(str);
//Output
HTML,CSS,JavaScript,React
```
## join() Method
```
array.join(separator)
// Original Array
let courses = ["HTML", "CSS", "JavaScript", "React"];

// Joining the array elements
console.log(courses.join('|'));

//Output
HTML|CSS|JavaScript|React
```
##  delete Operator
```
delete object
// or
delete object.property
// or
delete object['property']
```
##  concat() Method
```
let newArray = arr.concat()  // or
let newArray = arr1.concat(arr2) // or
let newArray = arr1.concat(arr2, arr3, ...) // or
let newArray = arr1.concat(value0, value1)
```
## flat() Method
Reducing the nesting of the given array using the flat() method.

```
const arr = [['1', '2'], ['3', '4', '5',['6'], '7']];

// Flat the multilevel array
const flatArr= arr.flat(Infinity);
console.log(flatArr);
//output
[
  '1', '2', '3',
  '4', '5', '6',
  '7'
]
```
## push() Method
```
Array.push(item1, item2 …)
```

## unshift() Method
The method is used to add elements to the front of an Array.

```
Array.unshift(item1, item2 …);

let arr1 = [11, 12, 13];

arr1.unshift(10, 20)
console.log(arr1);
//Output
[10, 20, 11, 12, 13] 
```
## pop() Method
The method is used to remove elements from the end of an array. 
```
Array.pop()

let arr1 = [11, 12, 13];

arr1.pop();
console.log(arr1);
//Output
[11, 12] 
```
## shift() Method
The method is used to remove elements from the beginning of an array.
```
Array.shift();

let arr1 = [11, 12, 13];
arr1.shift();
console.log(arr1);
//Output
[12, 13]
```

## splice() Method
The method is used to Insert and Remove elements in between the Array.
```
Array.splice(start, deleteCount, item 1, item 2….) 
// Declare and initialize array
let strArr = ["amit", "sumit", "anil"];

// Delete two elements starting from index 1
// and add three elements.
strArr.splice(1, 2, "Geeks", "Geeks1", "Geeks2");

console.log(strArr);
strArr.splice(1, 2)
console.log(strArr);
//output
["amit", "Geeks", "Geeks1", "Geeks2"] 
["amit", "Geeks2"] 
```
## slice() Method
The Method returns a new array containing a portion of the original array, based on the start and end index provided as arguments.
```
Array.slice(startIndex , endIndex);

const arr = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// Case 1: Extract the first 3 elements of the array
const case1 = arr.slice(0, 3);
console.log("First 3 Array Elements: ", case1);
//output
"First 3 Array Elements: ",  [1, 2, 3] 

// Case 2: Extract the last 3 array elements
const case2 = arr.slice(-3);
console.log("Last 3 Array Elements: ", case2);
//Output
 "Last 3 Array Elements: ",  [8, 9, 10] 

// Case 5: Negative start index
const case5 = arr.slice(-4, 9);
console.log("Case 5: Negative start index: ", case5);
//output
"Case 5: Negative start index: ",  [7, 8, 9] 
```