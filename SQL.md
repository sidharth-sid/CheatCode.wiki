# Tips & Tricks


1. CHAR_LENGTH vs LENGTH()

CHAR_LENGTH() is a function that returns the number of characters in a string. It counts each character equally, regardless of whether it's a single-byte character or a multi-byte character. This function is useful when you want to know the number of characters in a string, especially in languages where characters may consist of multiple bytes, such as UTF-8.
LENGTH() is a function that returns the length of a string in bytes.
For single-byte character sets like Latin1, LENGTH() returns the same value as CHAR_LENGTH().
However, for multi-byte character sets like UTF-8, LENGTH() may return a different value from CHAR_LENGTH(). This is because LENGTH() counts bytes, not characters. So, if your string contains multi-byte characters, LENGTH() will count each byte of those characters separately.
Example:

`SELECT CHAR_LENGTH('$Money$');`
`// Outputs: 7`

`SELECT LENGTH('$Money$');`
`//Outputs: 7`
