# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M1
# IAPR-1- Module 1 - FoC
## 1. Implementation of basic C programs using Literals,Consonants, Variables, Data types.
## 2. Implementation of different categories of operators.
# Ex.No:1
  Build a C program to demonstrate the usage of different types of literals: integer, float, character, and string.  
# Date : 
# Aim:
To build a C program that prints integer, float,character, and string literals on the console using the printf() function.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside the main() function, use printf() to display each literal along with its size in bytes using sizeof() :
  
   3.1 Integer literal (e.g., 10) using `%d`
   
   3.2 Float literal (e.g., 3.14) using `%f`
   
   3.3 Character literal (e.g., 'A') using `%c`
   
   3.4 String literal (e.g., "Hello C") using `%s`
   
### Step 4: 
   Stop
# Program:
#include <stdio.h>

int main(void) {
    int year = 2026;              // Integer literal
    double pi = 3.14159;          // Floating-point literal
    char grade = 'A';             // Character literal
    const char *msg = "Hello, C"; // String literal

    printf("Integer: %d\n", year);
    printf("Float:   %.5f\n", pi);
    printf("Char:    %c\n", grade);
    printf("String:  %s\n", msg);

    return 0;
}
# Output:
<img width="213" height="129" alt="Screenshot 2026-12-20 124207" src="https://github.com/user-attachments/assets/d2ea555c-8c18-4c1c-9c5a-8e278894af46" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:2
  Build a C program to display the value of a macro constant and a constant variable.
# Date : 
# Aim:
  To build a C program that demonstrates the use of macro constants and constant variables.
# Algorithm:
### Step 1:
  Start  
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Define a macro constant `PI` with value `3.14159` using `#define`.
### Step 4: 
   Inside `main()`:
   
   4.1 Declare a constant integer variable `DAYS`
   
   4.2 Initialize it with the value `7`
   
### Step 5:  
  Use `printf()` to display the values of `PI` and `DAYS`.     
### Step 6:  
  Stop
# Program:
#include <stdio.h>

#define MAX_USERS 100   // Macro constant (preprocessor)

int main(void) {
    const int LIMIT = 50; // Constant variable (typed)

    printf("Macro constant:    %d\n", MAX_USERS);
    printf("Constant variable: %d\n", LIMIT);

    return 0;
}
# Output:
<img width="283" height="77" alt="Screenshot 2026-12-20 124333" src="https://github.com/user-attachments/assets/114ba37a-674f-4e85-a49b-591d2a8795e7" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:3
  Build a C program to demonstrate the use of different data types such as int, float, double, and char, and display their values using printf().
# Date : 
# Aim:
  To build a C program that declares variables of various data types—integer, float, double, and character—initializes them, and prints their values on the screen.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Inside main(), declare and initialize variables of types int, float, double, and char.
### Step 4: 
   Display their values using printf().
### Step 5:    
   Stop
# Program:
#include <stdio.h>

int main(void) {
    int age = 21;                        // Integer data type
    float temp = 36.6f;                  // Single-precision floating-point
    double precise_pi = 3.14159265359;   // Double-precision floating-point
    char initial = 'S';                  // Character data type

    printf("int:    %d\n", age);
    printf("float:  %.2f\n", temp);
    printf("double: %.10lf\n", precise_pi);
    printf("char:   %c\n", initial);

    return 0;
}
# Output:
<img width="279" height="139" alt="Screenshot 2026-12-20 124559" src="https://github.com/user-attachments/assets/9d572e01-3ec2-4dfe-8af1-1d6b380d4e41" />

# Result: 

# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:4
  Build a C program to perform arithmetic and bitwise operations on two integers entered by the user. The program should display: Arithmetic operations: addition, subtraction, multiplication, division, and remainder. Bitwise operations: AND, OR, XOR, left shift, right shift, and NOT.
# Date : 
# Aim:
  To build a C program that takes two integers as input and demonstrates the arithmetic and bitwise operations, displaying the results of each operation.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two integer variables a and b.
### Step 4: 
   Prompt the user to enter two integers and read the input using scanf().
### Step 5:    
   Perform arithmetic operations on a and b:
   #### Sum (a + b)
   #### Difference (a - b)
   #### Product (a * b)
   #### Quotient (a / b)
   #### Remainder (a % b)
### Step 6: 
  Perform bitwise operations on a and b:
  #### AND (a &amp; b)
  #### OR (a | b)
  #### XOR (a ^ b)
  #### Left shift (a << b)
  #### Right shift (a >> b)
  #### Bitwise NOT of a (~a) and b (~b)
### Step 7:   
  Display the results of all operations using printf().
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main(void) {
    int a, b;

    printf("Enter two integers: ");
    if (scanf("%d %d", &a, &b) != 2) {
        printf("Invalid input.\n");
        return 1;
    }

    // Arithmetic operations
    printf("\n--- Arithmetic Operations ---\n");
    printf("Addition (a + b):       %d\n", a + b);
    printf("Subtraction (a - b):    %d\n", a - b);
    printf("Multiplication (a * b): %d\n", a * b);
    if (b != 0) {
        printf("Division (a / b):       %d\n", a / b);
        printf("Remainder (a %% b):      %d\n", a % b);
    } else {
        printf("Division / Remainder:   undefined (division by zero)\n");
    }

    // Bitwise operations (cast to unsigned for safe shifts/display)
    unsigned int ua = (unsigned int)a;
    printf("\n--- Bitwise Operations ---\n");
    printf("AND (a & b):            %d\n", a & b);
    printf("OR (a | b):             %d\n", a | b);
    printf("XOR (a ^ b):            %d\n", a ^ b);
    printf("NOT (~a):               %d\n", ~a);

    if (b >= 0 && b < (int)(sizeof(unsigned int) * 8)) {
        printf("Left shift (a << b):    %u\n", ua << b);
        printf("Right shift (a >> b):   %u\n", ua >> b);
    } else {
        printf("Shifts: skipped (b must be between 0 and %zu)\n",
               sizeof(unsigned int) * 8 - 1);
    }

    return 0;
}
# Output:
<img width="300" height="457" alt="Screenshot 2026-12-20 124744" src="https://github.com/user-attachments/assets/6ae34961-6393-4528-90ba-9ef981582ef0" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd
# IAPR-1- Module 1 - FoC
# Ex.No:5
  Develop a C program to check whether a given character is a vowel, consonant, digit, or special symbol using the ternary operator.
# Date : 
# Aim:
  To develop and implement a C program that classifies a character as a vowel, consonant, digit, or special symbol using the ternary operator.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Input a character ch from the user.
### Step 4: 
   Check if ch is a digit ('0' to '9').
   
   If true → Print "Digit" → Go to Step 8.
   
   If false → Go to Step 5.
   
### Step 5:    
   Check if ch is an alphabet letter ('A' - 'Z' or 'a' – 'z').
   
   If true → Go to Step 6.
   
   If false → Go to Step 7.
   
### Step 6: 
   Check if ch is a vowel (a, e, i, o, u or A, E, I, O, U).
   
   If true → Print "Vowel" → Go to Step 8.
   
   If false → Print "Consonant" → Go to Step 8.
   
### Step 7:   
   Print "Special Symbol".
### Step 8:   
  Stop
# Program:
#include <stdio.h>

int main(void) {
    char ch;

    printf("Enter a character: ");
    if (scanf(" %c", &ch) != 1) {
        printf("Invalid input.\n");
        return 1;
    }

    const char *category =
        (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u' ||
         ch == 'A' || ch == 'E' || ch == 'I' || ch == 'O' || ch == 'U')
            ? "Vowel"
            : (((ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z'))
                   ? "Consonant"
                   : ((ch >= '0' && ch <= '9') ? "Digit" : "Special symbol"));

    printf("'%c' is a %s.\n", ch, category);

    return 0;
}


# Output:
<img width="363" height="91" alt="Screenshot 2026-12-20 124925" src="https://github.com/user-attachments/assets/f1db2f76-a287-4643-bc62-4eb7b0bf1266" />

# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


