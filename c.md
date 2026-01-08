 

## C Programming Fundamentals

### 1. What is C?

C is a general-purpose programming language developed in the early 1970s. It is fast, efficient, and gives the programmer direct control over system resources like memory and hardware. Because of this, C is widely used in operating systems, embedded systems, compilers, and system-level software.

---

### 2. Why C is Important

C is important because:

* It is very fast and efficient
* It gives low-level access to memory
* Many modern languages (C++, Java, Python) are influenced by C
* Operating systems like Unix and Linux are written in C

Learning C helps you understand how computers really work under the hood.

---

### 3. Structure of a C Program

Every C program has a basic structure.

```c
#include <stdio.h>

int main() {
    printf("Hello, World!");
    return 0;
}
```

Explanation:

* `#include <stdio.h>` includes input/output functions
* `main()` is the starting point of the program
* `printf()` prints output to the screen
* `return 0;` ends the program successfully

---

### 4. Variables and Data Types

In C, you must declare a variable’s data type before using it.

```c
int age = 20;
float salary = 4500.50;
char grade = 'A';
```

Common data types:

* `int` – whole numbers
* `float` – decimal numbers
* `double` – more precise decimals
* `char` – single characters

---

### 5. Constants

Constants store values that cannot be changed.

```c
#define PI 3.14
```

or

```c
const int MAX = 100;
```

---

### 6. Input and Output

C uses `scanf()` for input and `printf()` for output.

```c
int age;
scanf("%d", &age);
printf("Age: %d", age);
```

The `&` symbol is used to store input in the variable’s memory address.

---

### 7. Operators

C supports several types of operators:

* Arithmetic: `+ - * / %`
* Relational: `> < >= <= == !=`
* Logical: `&& || !`
* Assignment: `= += -=`

---

### 8. Conditional Statements

C uses `if`, `else if`, and `else` to make decisions.

```c
int age = 18;
if (age >= 18) {
    printf("Adult");
} else {
    printf("Minor");
}
```

---

### 9. Loops

Loops allow repeated execution of code.

**For loop**

```c
for (int i = 0; i < 5; i++) {
    printf("%d", i);
}
```

**While loop**

```c
int i = 0;
while (i < 5) {
    printf("%d", i);
    i++;
}
```

**Do-while loop**

```c
do {
    printf("%d", i);
    i++;
} while (i < 5);
```

---

### 10. Functions

Functions break a program into smaller, reusable parts.

```c
void greet() {
    printf("Hello");
}

int main() {
    greet();
    return 0;
}
```

C does not support nested functions, and function prototypes are important.

---

### 11. Arrays

Arrays store multiple values of the same data type.

```c
int numbers[5] = {1, 2, 3, 4, 5};
```

Array indexing starts at `0`.

---

### 12. Pointers (Core Concept in C)

Pointers store memory addresses.

```c
int x = 10;
int *p = &x;
```

Pointers are powerful but must be used carefully to avoid errors.

---

### Final Note

C programming is about understanding how memory, data, and the CPU interact. It requires more attention than higher-level languages, but it builds strong programming discipline. Once you master C, learning other languages becomes much easier.
 
