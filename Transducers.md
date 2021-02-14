
Solomonoff is a regular language with many enhancements. 
It compiles to symbolic weighted transducers ([what that means is explained in some of our papers](https://github.com/aleksander-mendoza/SolomonoffLib/tree/master/docs)). 
Just like in UNIX regexes, you can use `* | ? +` and square brackets with ranges like `[a-zA-Z]` or `[0-1 <>\[\]]`. 
Each such range is later compiled to a single state. 
All literal strings have to be enclosed in single quotes, like `'a'`, `'str\ning'` or the empty string `''`. 
Hence the UNIX regex
```
(AA[0-9a-z]BB+)*
```
might be equivalently written in Solomonoff as
```
('AA' ([0-9]|[a-z])'B' 'B'+)*.
```

Every regular expression needs to be defined as a variable
```
x = ('AA' ([0-9]|[a-z])'B' 'B'+)*
```

The fundamental operation characteristic for transducers is the output operator `:`.
This one does not have any equivalent in UNIX regexes but it can be emulated using `replace`
functions in various programming languages
For example writing `'a':'b'` is equivalent to
```
"some input string".replace("^a$","b")
```
This operator is unary, similarly to the minus `-` is in maths. Writing `4-5`
should be read as `4+(-5)`. Similarly here `'a':'b'` should be interpreted as `'a'(:'b')`.
In arithmetics you could write `-5+4`. In Solomonoff you can exchange the two as `:'b' 'a'` without
changing meaning.



