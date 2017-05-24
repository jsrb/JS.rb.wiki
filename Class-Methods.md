## Enumerator
A class which allows both internal and external iteration.

## #Next
Next returns the next object in the enumerator. Works for valid `charCodes` [a-zA-Z] and sequences such as days of the week and months of the year.

example(s)  
`'a'.next() // 'b'`  
`'AB'.next() // 'C'`  
`'monday'.next() // 'tuesday'`  
`'september'.next() // 'october'`  
`'-89'.next() // '-88'`  

To call next() on a Number, the Number must be wrapped in parenthesis 

`(1).next() // 2`  
`(-89).next() // -88`
- ---

## #Class
Class returns the `typeof` a given primitive and of Objects. 

`'a'.class() // "string"`      
`"".class() === 'a'.class() // true`    
`(101).class() // "number"`   
`[].class() // "array"`   
`false.class() // "boolean"`   
`const obj = {}`
`obj.class() // Object {}`   
`const sym = Symbol()`
`sym.class() // Symbol()`

**note:** Calling `class()` on Number will `SyntaxError` if not wrapped in parenthesis.