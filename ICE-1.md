## Stating a few differences between Python 2 and Python 3 versions.

### * _print_ function:  
There is a small change in the syntax of _print_ function form Python 2 to Python 3.  
In Python 2, _print_ function may or may not use parentheses. It will still work the same.  

For example,  
print 'Hello, World!'  
print('Hello, World!')  

Both of these statements give the same output  
Hello, World!  
Hello, World!  

When it comes to Python 3, Parentheses are a must. Else it would raise a _SyntaxError_  

### * _input_ function