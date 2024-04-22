## slice() Method
It extracts a part of the string based on the given stating-index and ending-index and returns a new string.
```
// Define a string variable 
let A = 'Geeks for Geeks';

// Use the slice() method to extract a substring
let b = A.slice(0, 5);
let c = A.slice(6, 9);
let d = A.slice(10);

// Output the value of variable
console.log(b); //Geeks
console.log(c); //for
console.log(d); //Geeks
```
## substring() Method
It returns the part of the given string from the start index to the end index. Indexing starts from zero (0).
```
// Define a string variable
let str = "Mind, Power, Soul";
// Use the substring() method to extract a substring 
let part = str.substring(6, 11);
// Output the value of variable
console.log(part); //Power
```
## substr() Method
This method returns the specified number of characters from the specified index from the given string. It extracts a part of the original string.
```
// Define a string variable 'str'
let str = "Mind, Power, Soul";

// Use the substr() method to extract a substring f
let part = str.substr(6, 5);

// Output the value of variable
console.log(part); //Power
```
##  replace()
```
// Define a string variable 'str' 
let str = "Mind, Power, Soul";

// Use the replace() method to replace the substring
let part = str.replace("Power", "Space");

// Output the resulting string after replacement
console.log(part); //Mind, Space, Soul

```
##  replaceAll() Method
It returns a new string after replacing all the matches of a string with a specified string or a regular expression. The original string is left unchanged after this operation.
```
// Define a string variable 'str'
let str = "Mind, Power, Power, Soul";

// Use the replaceAll() method to replace all occurrences
//of "Power" with "Space" in the string 'str'
let part = str.replaceAll("Power", "Space");

// Output the resulting string after replacement
console.log(part); // Mind, Space, Space, Soul
```
## toUpperCase()
converts all the characters present in the String to upper case and returns a new String with all characters in upper case. This method accepts single parameter stringVariable string that you want to convert in upper case.

```
// Define a string variable
let gfg = 'GFG ';

// Define another string variable 
let geeks = 'stands-for-GeeksforGeeks';

// Convert the string 'geeks' to uppercase using the toUpperCase() method
console.log(geeks.toUpperCase()); //STANDS-FOR-GEEKSFORGEEKS
```
## toLowerCase()
Converts all the characters present in the so lowercase and returns a new string with all the characters in lowercase.
```
// Define a string variable
let gfg = 'GFG ';

// Define a string variable 
let geeks = 'stands-for-GeeksforGeeks';

// Convert the string 'geeks' to lowercase using the toLowerCase() method
console.log(geeks.toLowerCase()); //stands-for-geeksforgeeks
```

## concat() Method
Method combines the text of two strings and returns a new combined or joined string. To concatenate two strings, we use the concat() method on one object of string and send another object of string as a parameter. This method accepts one argument. The variable contains text in double quotes or single quotes.

```
let gfg = 'GFG ';
let geeks = 'stands for GeeksforGeeks';

// Accessing concat method on an object
// of String passing another object 
// as a parameter
console.log(gfg.concat(geeks)); //GFG stands for GeeksforGeeks
```
## trim() Method
Used to remove either white spaces from the given string. This method returns a new string with removed white spaces. This method is called on a String object. This method doesn’t accept any parameter.
```
let gfg = 'GFG    ';
let geeks = 'stands-for-GeeksforGeeks';

// Storing new object of string
// with removed white spaces
let newGfg = gfg.trim();

// Old length
console.log(gfg.length); // 7

// New length
console.log(newGfg.length) // 3
```
##  trimStart() Method
Removes whitespace from the beginning of a string. The value of the string is not modified in any manner, including any whitespace present after the string.
```
// Define a string variable 
let str = "  Soul";

// Use the trimStart() method to remove leading whitespace from the string 'str'
let part = str.trimStart();

// Output the resulting string after removing leading whitespace
console.log(part); //Soul

```

## trimEnd() Method
Removes white space from the end of a string. The value of the string is not modified in any manner, including any white-space present before the string.
```
// Define a string variable 
let str = "Soul  ";

// Use the trimEnd() method to remove trailing whitespace from the string 'str'
let part = str.trimEnd();

// Output the resulting string after removing trailing whitespace
console.log(part); //Soul
```
## charAt() Method
Returns the character at the specified index. String in JavaScript has zero-based indexing.
```
let geeks = 'GfG is the best platform to learn and\n'+
'experience Computer Science.';
console.log(geeks.charAt(5)); //s
```
## charCodeAt() Method
returns a number that represents the Unicode value of the character at the specified index. This method accepts one argument.
```
let gfg = 'GeeksforGeeks';
console.log(geeks.charCodeAt(5)); //115
```
## split() Method
The method is used to reduce the array to a single value and executes a provided function for each value of the array (from left to right) and the return value of the function is stored in an accumulator.
```
let geeks = 'stands-for-GeeksforGeeks'

// Split string on '-'. 
console.log(geeks.split('-')); //[ 'stands', 'for', 'GeeksforGeeks' ]
```
## String.prototype.search()
The search() method of values executes a search for a match between a regular expression and this string, returning the index of the first match in the string.

```
search(regexp)

const paragraph = "I think Ruth's dog is cuter than your dog!";

// Anything not a word character, whitespace or apostrophe
const regex = /[^\w\s']/g;

console.log(paragraph.search(regex));
// Expected output: 41

console.log(paragraph[paragraph.search(regex)]);
// Expected output: "!"

```
## String.prototype.replace()
The replace() method values returns a new string with one, some, or all matches of a pattern replaced by a replacement. The pattern can be a string or a RegExp, and the replacement can be a string or a function called for each match. If pattern is a string, only the first occurrence will be replaced. The original string is left unchanged.
```
const paragraph = "I think Ruth's dog is cuter than your dog!";

console.log(paragraph.replace("Ruth's", 'my'));
// Expected output: "I think my dog is cuter than your dog!"

const regex = /Dog/i;
console.log(paragraph.replace(regex, 'ferret'));
// Expected output: "I think Ruth's ferret is cuter than your dog!"
```
## String.prototype.replaceAll()
replaceAll(pattern, replacement)

The replaceAll() method  values returns a new string with all matches of a pattern replaced by a replacement. The pattern can be a string or a RegExp, and the replacement can be a string or a function to be called for each match. The original string is left unchanged.
```
The replaceAll() method of [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) values returns a new string with all matches of a pattern replaced by a replacement. The pattern can be a string or a [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp), and the replacement can be a string or a function to be called for each match. The original string is left unchanged.
```
