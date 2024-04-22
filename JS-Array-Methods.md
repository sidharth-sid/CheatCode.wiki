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
## some() Method
Check whether at least one of the elements of the array satisfies the condition checked by the argument function.
True/False -Output
```
array.some(callback(element, index, array), thisArg);

function isGreaterThan5(element, index, array) {
    return element > 5;
}


// Driver code
// Original array
let array = [2, 5, 8, 1, 4];

// Checking for the condition in array
let value = array.some(isGreaterThan5);

console.log(value);

//output
true
```
## reduce() Method
The method is used to reduce the array to a single value and executes a provided function for each value of the array (from left to right) and the return value of the function is stored in an accumulator.

```
array.reduce(callback(accumulator, currentValue, index, array), initialValue);

// Original array
let arr = [88, 50, 25, 10];

// Perform reduce method
let sub = arr.reduce(geeks);

function geeks(total, num) {
    return total - num;
}

console.log(sub);

//output
3
```
## map() Method
It creates an array by calling a specific function on each element present in the parent array. It is a non-mutating method. This method iterates over an array and calls the function on every element of an array.

```
array.map(callback(currentValue, index, array), thisArg);

// Original array
let arr = [4, 9, 16, 25];

// Performing map method
let sub = arr.map(geeks);

function geeks() {
    return arr.map(Math.sqrt);
}

console.log(sub);

//Output
[ [ 2, 3, 4, 5 ], [ 2, 3, 4, 5 ], [ 2, 3, 4, 5 ], [ 2, 3, 4, 5 ] ]
```
## Array.prototype.at()
The at() method of [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) instances takes an integer value and returns the item at that index, allowing for positive and negative integers. Negative integers count back from the last item in the array.
```
at(index)

const array1 = [5, 12, 8, 130, 44];

let index = 2;

console.log(`An index of ${index} returns ${array1.at(index)}`);
// Expected output: "An index of 2 returns 8"

index = -2;

console.log(`An index of ${index} returns ${array1.at(index)}`);
// Expected output: "An index of -2 returns 130"
```
## Array.prototype.entries()

```
entries();

const array1 = ['a', 'b', 'c'];
const iterator1 = array1.entries();

console.log(iterator1.next().value);
// Expected output: Array [0, "a"]

console.log(iterator1.next().value);
// Expected output: Array [1, "b"]
```

## Array.prototype.every()
The every() method of [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) instances tests whether all elements in the array pass the test implemented by the provided function. It returns a Boolean value.
```
every(callbackFn, thisArg)

const isBelowThreshold = (currentValue) => currentValue < 40;
const array1 = [1, 30, 39, 29, 10, 13];
console.log(array1.every(isBelowThreshold));
// Expected output: true
```
## Array.prototype.fill()
The fill() method instances changes all elements within a range of indices in an array to a static value. It returns the modified array.
```
fill(value, start, end)

const array1 = [1, 2, 3, 4];
// Fill with 0 from position 2 until position 4
console.log(array1.fill(0, 2, 4));
// Expected output: Array [1, 2, 0, 0]

// Fill with 5 from position 1
console.log(array1.fill(5, 1));
// Expected output: Array [1, 5, 5, 5]

console.log(array1.fill(6));
// Expected output: Array [6, 6, 6, 6]
```
filter(callbackFn, thisArg);

## Array.prototype.filter()
The filter() method instances creates a [shallow copy](https://developer.mozilla.org/en-US/docs/Glossary/Shallow_copy) of a portion of a given array, filtered down to just the elements from the given array that pass the test implemented by the provided function.
```
const words = ['spray', 'elite', 'exuberant', 'destruction', 'present'];

const result = words.filter((word) => word.length > 6);

console.log(result);
// Expected output: Array ["exuberant", "destruction", "present"]

```
## Array.prototype.find()
The find() method instances return the first element in the provided array that satisfies the provided testing function. If no values satisfy the testing function, is returned.
```
find(callbackFn, thisArg);

const array1 = [5, 12, 8, 130, 44];

const found = array1.find((element) => element > 10);

console.log(found);
// Expected output: 12
```
## Array.prototype.findIndex()
The findIndex() method instances returns the index of the first element in an array that satisfies the provided testing function. If no elements satisfy the testing function, -1 is returned.

```
findIndex(callbackFn, thisArg)

const array1 = [5, 12, 8, 130, 44];
const isLargeNumber = (element) => element > 13;
console.log(array1.findIndex(isLargeNumber));
// Expected output: 3
```

## Array.prototype.includes()
The includes() method instances determines whether an array includes a certain value among its entries, returning true or false as appropriate.
```
includes(searchElement, fromIndex)

const array1 = [1, 2, 3];
console.log(array1.includes(2));
// Expected output: true
const pets = ['cat', 'dog', 'bat'];
console.log(pets.includes('cat'));
// Expected output: true
console.log(pets.includes('at'));
// Expected output: false
```

## Array.isArray()
The Array.isArray() static method determines whether the passed value is an array
```
Array.isArray(value)
``

## Array.prototype.reverse()
The reverse() method instances reverses an array and returns the reference to the same array, the first array element now becoming the last, and the last array element becoming the first. In other words, elements order in the array will be turned towards the direction opposite to that previously stated.
```
reverse()
```

## Array.prototype.sort()
The sort() method  instances sorts the elements of an array [in place](https://en.wikipedia.org/wiki/In-place_algorithm) and returns the reference to the same array, now sorted. The default sort order is ascending, built upon converting the elements into strings, then comparing their sequences of UTF-16 code units values.

```
sort(compareFn)
```
