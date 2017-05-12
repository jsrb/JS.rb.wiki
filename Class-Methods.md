## Enumerator
A class which allows both internal and external iteration.

## #Next
Next returns the next object in the enumerator. Works for valid charCodes [a-b/A-B] and sequences such as days of the week and months of the year.

example(s)  
`'a'.next() // 'b'`  
`'AB'.next() // 'C'`  
`'monday'.next() // 'tuesday'`  
`'september'.next() // 'october'`  
`'-89'.next() // '-88'`  

To call next() on a Number, the Number must be wrapped in parenthesis 

`(1).next() // 2`  
`(-89).next() // -88`
