The language is very similar to the C programming language.

# Functions
Functions are declared with a type, a name brackets with arguments inside, and brackets around the code.

Here's an example.

```py
void foo(int x)
{
}
```
# Return
If you wanted to return something its very simple.
```
int add(int a, int b)
{
 a = a + b;
 return a;
}
```
As you can see, every line ends in a semi colon ';'.
This is a common convention from most C-like languages that I really like.
# Function call
Functions are great , but what about calling them?
It's done exactly like any other language.
```py
int add(int a , int b)
{
 a = a + b;
 return a;
}
int subtract(int a, int b)
{
 a = add(a, -b);
 return a;
}
```
The arguments are placed inside of the '(' ')'.
One thing to note, if you do extern any function from C either standard library or not, the arguments must be provided in reverse.
This is due to how C handles the stack.

