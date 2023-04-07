# Variables.
All variables are allocated on the stack.
All variables are declared within the scope of a function.
Variables are declared with a type and a name, and an optional initializer.
```py

void main()
{
 int x = 0;
 # or
 int y;
}
```
# Pointers
All variables can be pointers.
```py
void main()
{
 char* n = "Hello, world!";
}
```

# Strings
Although strings act as char* they arent the same.
all strings are allocated statically, and cannot be changed
their contents can be modified but where they point cannot, unless its to a new string literal, or string variable's contents.
```py
void main()
{
 string x = "Hello, world!"; # acting as a pointer, but cannot modify where it points to non-static memory.
}
```
