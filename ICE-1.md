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

### * _input_ function:  
There is a difference in the method of taking input from the user from Python 2 to Python 3.  
In Python 2, we make use of the command _raw_input_  

num1String = raw_input('Enter a number: ')  

Whereas in Python 3, we make use of the command _input_  

num1String = input('Enter a number: ')  

### * Integer division:  
Python 2 treats numbers that are typed without any digits after the decimal point as integers.  
For the expression 3/2 in Python 2 code, the result of the evaluation will be 1 and not 1.5.  
This is because Python 2 assumes that we want the result of the division to be an integer, so it rounds the calculation down to the nearest whole number.  
In order to get the result 1.5, the expression must be written as 3.0/2.0 to tell Python that we want it to return a float, that is, to include digits after the decimal point in the result.  

Python 3 evaluates 3/2 as 1.5 by default.