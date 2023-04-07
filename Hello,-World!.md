Every language has a hello world program, and so does mine. This is how it looks.

```py
# comments are done like this.
extern "printf"; # We extern printf from the C standard library.

void main() # the main function can have any type. 
{
    printf("Hello, World!\n");
}

```
<p>
The language has a simple to use CLI.
The way to compile a file to an exe is as follows.
</p>
<p>
<code> lf main.lf -o main.exe </code> If no exe file is provided the default is a.exe.
</p>