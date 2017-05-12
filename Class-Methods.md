## Enumerator
A class which allows both internal and external iteration.

#Next
Returns the next object in the enumerator. Works for valid charCodes [a-b/A-B] and sequences such as days of the week and months of the year.

'a'.next() // 'b'
'AB'.next() // 'C'

To call next() on a Number, the Number must be wrapped in parenthesis 

// bugs:
// 10 -> 1
// 88 -> 9
// only works for Strings
// √ should work for Strings and Numbers
// √ should work for names of days and names of months
// √ should check for valid inputs
// √ should disregard everything in charcode that is not a valid string