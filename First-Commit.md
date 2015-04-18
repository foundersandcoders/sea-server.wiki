C doesn't have a string type. Instead, it uses arrays of chars: ```const char [] = "Hello World"```

```puts()``` is just one way of writing to console.

Functions need to be typed with their return type: ```int main ()``` ... ``` return 0;```.

All lines should end with semi-colons.

The first line ```#include <stdio.h>``` is how to load extra functions/modules/libraries.

Files are written in .c files and compiled using ```make <filename>```. ```make clean``` should delete the compiled files so they can be recompiled. 