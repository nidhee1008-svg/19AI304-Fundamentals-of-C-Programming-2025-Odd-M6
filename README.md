# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
## 11. Implementation of the concept of pointer to function.
## 12. Implementation of programs using structure and union.
## 13. Implementation of programs for different storage classes.
# Ex.No:26
  Develop a C program using static storage class in function with parameter and without return to display the incremental float values as indicated in the following output.
| Input | Output                                       |
|-------|----------------------------------------------|
| 1     | 101.25&nbsp;&nbsp;201.50&nbsp;&nbsp;301.75&nbsp;&nbsp;402.00&nbsp;&nbsp;502.75 |
# Date : 
# Aim:
To develop a C program using the static storage class in a function with a parameter and without a return value to display the required output.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  a. Declare an integer variable `input` to store the user’s number.  
  b. Inside the function `display(int n)`, declare a static float variable `base` and initialize it to 100.25.
### Step 4:
  Read an integer from the user and store it in `input`.
### Step 5:
  Call the function `display(input)` five times.
### Step 6:
  Inside the `display` function, for each call:  
  a. Calculate the sum of `base` and `n`.  
  b. Display the value.  
  c. Increase the value of `base` by 100.25.
### Step 7:
  Repeat Step 6 for all function calls.
### Step 8:
  Stop
# Program:

```c
#include <stdio.h>

void display(int n) {
    static float base = 100.25f;
    printf("%.2f", base + n);
    base += 100.25f;
}

int main(void) {
    int input;
    printf("Enter an integer: ");
    if (scanf("%d", &input) != 1) return 1;
    for (int i = 0; i < 5; ++i) {
        if (i) printf("  ");
        display(input);
    }
    putchar('\n');
    return 0;
}
```

# Output:

Sample input

```text
1
```

Program output

```text
Enter an integer: 101.25  201.50  301.75  402.00  502.25
```

# Result:

Demonstrated that a static variable retains its value between function calls. The stated increment of 100.25 produces 502.25 on the fifth call for input 1; the exercise table lists 502.75.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:27
  Implement a C program to perform arithmetic operations (addition, subtraction, multiplication, division) on two integers using function pointers. The user should input two numbers and select the desired operation from a menu.
# Date : 
# Aim:
  To implement a C program that uses function pointers to perform arithmetic operations (add, subtract, multiply, divide) on two integers based on user choice.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Declare four functions to perform arithmetic operations:  
  - `add(int a, int b)`  
  - `subtract(int a, int b)`  
  - `multiply(int a, int b)`  
  - `divide(int a, int b)`
### Step 4:
  Declare a function pointer `int (*operation)(int, int)` to point to any of the arithmetic functions.
### Step 5:
  Input two integers from the user (`num1` and `num2`).
### Step 6:
  Display a menu for the user to choose an operation:  
  - Add  
  - Subtract  
  - Multiply  
  - Divide
### Step 7:
  Read the user’s choice.
### Step 8:
  Use a switch statement to assign the function pointer `operation` to the appropriate function based on the user’s choice.  
  - **Step 8.1:** If the choice is 4 (divide), check if the second number is zero. If yes, display an error and terminate.  
  - **Step 8.2:** If the choice is invalid, display an error and terminate.
### Step 9:
  Call the function using the function pointer and store the result in a variable `result`.
### Step 10:
  Display the result.
### Step 11:
  Stop
# Program:

```c
#include <stdio.h>

long long add(int a, int b) { return (long long)a + b; }
long long subtract(int a, int b) { return (long long)a - b; }
long long multiply(int a, int b) { return (long long)a * b; }
long long divide(int a, int b) { return (long long)a / b; }

int main(void) {
    int a, b, choice;
    long long (*operation)(int, int);
    printf("Enter two integers: ");
    if (scanf("%d%d", &a, &b) != 2) return 1;
    puts("1. Add\n2. Subtract\n3. Multiply\n4. Divide");
    printf("Enter choice: ");
    if (scanf("%d", &choice) != 1) return 1;
    switch (choice) {
        case 1: operation = add; break;
        case 2: operation = subtract; break;
        case 3: operation = multiply; break;
        case 4:
            if (b == 0) { puts("Division by zero."); return 1; }
            operation = divide; break;
        default: puts("Invalid choice."); return 1;
    }
    printf("Result = %lld\n", operation(a, b));
    return 0;
}
```

# Output:

Sample input

```text
12 4
4
```

Program output

```text
Enter two integers: 1. Add
2. Subtract
3. Multiply
4. Divide
Enter choice: Result = 3
```

# Result:

Performed the selected arithmetic operation using a function pointer.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:28
  Develop a C program to store details of n employees (employee number, name, and salary) using structures, and display the employee(s) with the highest salary.
# Date : 
# Aim:
  To develop and implement a C program that uses a structure to store employee details (employee number, name, and salary) and determine the employee(s) with the highest salary.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure `employee` with the following members:  
  - `eno` (employee number)  
  - `ename` (employee name)  
  - `salary` (employee salary)
### Step 4:
  Declare an array of structures to store details of multiple employees.
### Step 5:
  Input the number of employees, `n`.
### Step 6:
  For each employee (`i = 0` to `n-1`), do the following:  
  - **Step 6.1:** Input employee number.  
  - **Step 6.2:** Input employee name (allow spaces).  
  - **Step 6.3:** Input employee salary.  
  - **Step 6.4 (Optional):** Print the entered details for verification.
### Step 7:
  Initialize a variable `high` with the salary of the first employee.
### Step 8:
  For each employee (`i = 1` to `n-1`), do the following:  
  - **Step 8.1:** Compare employee salary with `high`.  
  - **Step 8.2:** If the salary is greater than `high`, update `high` with this salary.
### Step 9:
  Print the details of employee(s) whose salary matches `high`:  
  - **Step 9.1:** Loop through all employees.  
  - **Step 9.2:** If employee salary equals `high`, print employee number, name, and salary.
### Step 10:
  Stop
# Program:

```c
#include <stdio.h>
#include <string.h>

struct employee {
    int number;
    char name[80];
    double salary;
};

int main(void) {
    struct employee staff[100];
    int n;
    printf("Enter number of employees: ");
    if (scanf("%d", &n) != 1 || n < 1 || n > 100) return 1;
    for (int i = 0; i < n; ++i) {
        printf("Employee number: ");
        if (scanf("%d", &staff[i].number) != 1) return 1;
        printf("Name: ");
        int ch;
        while ((ch = getchar()) != '\n' && ch != EOF) {}
        if (!fgets(staff[i].name, sizeof staff[i].name, stdin)) return 1;
        staff[i].name[strcspn(staff[i].name, "\n")] = '\0';
        printf("Salary: ");
        if (scanf("%lf", &staff[i].salary) != 1 ||
            !(staff[i].salary >= 0)) return 1;
    }
    double high = staff[0].salary;
    for (int i = 1; i < n; ++i)
        if (staff[i].salary > high) high = staff[i].salary;
    puts("Highest salary employee(s):");
    for (int i = 0; i < n; ++i)
        if (staff[i].salary == high)
            printf("%d  %s  %.2f\n", staff[i].number,
                   staff[i].name, staff[i].salary);
    return 0;
}
```

# Output:

Sample input

```text
3
101
Anita Rao
50000
102
Ravi Shah
62000
103
Meera Sen
62000
```

Program output

```text
Enter number of employees: Employee number: Name: Salary: Employee number: Name: Salary: Employee number: Name: Salary: Highest salary employee(s):
102  Ravi Shah  62000.00
103  Meera Sen  62000.00
```

# Result:

Stored employee details and displayed every employee tied for the highest salary.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:29
  Create the C program to calculate the present age of a person by passing structure as a reference.
# Date : 
# Aim:
  To create a C program that uses a structure to store the current date and birth date, and to calculate the person’s present age in years, months, and days by passing the structure as a reference.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a structure named `date` with members to store:  
  - Current date (`c_date`, `c_month`, `c_year`)  
  - Birth date (`b_date`, `b_month`, `b_year`)  
  - Calculated age (`cal_date`, `cal_month`, `cal_year`)
### Step 4:
  Initialize a structure variable with the current date and birth date values.
### Step 5:
  Pass the structure variable to a function `findAge()` by reference.
### Step 6:
  Inside `findAge()`:  
  - a. Declare an integer array `month[]` to store the number of days in each month.  
  - b. If the birth date is greater than the current date:  
     - Add the number of days of the previous month to the current date.  
     - Decrease the current month by 1.  
  - c. If the birth month is greater than the current month:  
     - Decrease the current year by 1.  
     - Add 12 to the current month.  
  - d. Calculate the age in days, months, and years by subtracting the corresponding birth values from the current values.
### Step 7:
  Return the structure pointer containing the calculated age.
### Step 8:
  Display the calculated age (years, months, and days) in the `main` function.
### Step 9:
  Stop
# Program:

```c
#include <stdio.h>

typedef struct {
    int day, month, year;
} Date;

typedef struct {
    Date current, birth;
    int years, months, days;
} Age;

int monthDays(int month, int year) {
    int days[] = {31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31};
    if (month == 2 && (year % 400 == 0 ||
        (year % 4 == 0 && year % 100 != 0))) return 29;
    return days[month - 1];
}

int valid(Date d) {
    return d.year >= 1 && d.year <= 9999 && d.month >= 1 &&
           d.month <= 12 && d.day >= 1 &&
           d.day <= monthDays(d.month, d.year);
}

int before(Date a, Date b) {
    if (a.year != b.year) return a.year < b.year;
    if (a.month != b.month) return a.month < b.month;
    return a.day < b.day;
}

Date addMonths(Date d, int n) {
    int total = (d.year - 1) * 12 + d.month - 1 + n;
    Date r = {d.day, total % 12 + 1, total / 12 + 1};
    int last = monthDays(r.month, r.year);
    if (r.day > last) r.day = last;
    return r;
}

void findAge(Age *a) {
    int months = (a->current.year - a->birth.year) * 12 +
                 a->current.month - a->birth.month;
    Date cursor = addMonths(a->birth, months);
    if (before(a->current, cursor)) cursor = addMonths(a->birth, --months);
    a->years = months / 12;
    a->months = months % 12;
    a->days = 0;
    while (before(cursor, a->current)) {
        ++a->days;
        if (++cursor.day > monthDays(cursor.month, cursor.year)) {
            cursor.day = 1;
            if (++cursor.month > 12) { cursor.month = 1; ++cursor.year; }
        }
    }
}

int main(void) {
    Age age;
    printf("Enter birth date (DD/MM/YYYY): ");
    if (scanf("%d/%d/%d", &age.birth.day, &age.birth.month,
              &age.birth.year) != 3) return 1;
    printf("Enter current date (DD/MM/YYYY): ");
    if (scanf("%d/%d/%d", &age.current.day, &age.current.month,
              &age.current.year) != 3) return 1;
    if (!valid(age.birth) || !valid(age.current) ||
        before(age.current, age.birth)) {
        puts("Invalid dates."); return 1;
    }
    findAge(&age);
    printf("Age = %d years, %d months, %d days\n",
           age.years, age.months, age.days);
    return 0;
}
```

# Output:

Sample input

```text
15/08/2000
19/12/2026
```

Program output

```text
Enter birth date (DD/MM/YYYY): Enter current date (DD/MM/YYYY): Age = 26 years, 4 months, 4 days
```

# Result:

Calculated age in years, months and days by passing a structure pointer to a function.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M6
# IAPR-6- Module 6 - FoC
# Ex.No:30
  Build a C program to demonstrate the use of a pointer to a union. Store an integer value in a union, access it using a union pointer, and display it as both an integer and a character.
# Date : 
# Aim:
  To build a program in C that uses a pointer to a union to store an integer value and display it in both integer and character format.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3:
  Define a union `abc` with the following members:  
  - `int a`  
  - `char b`
### Step 4:
  Declare a union variable `var` of type `abc`.
### Step 5:
  Declare a pointer `ptr` of type `union abc*`.
### Step 6:
  Assign the address of `var` to `ptr`.
### Step 7:
  Store an integer value (e.g., 90) in `var.a`.
### Step 8:
  Access and print the value of `a` using the pointer `ptr` in integer format.
### Step 9:
  Access and print the same value using the pointer `ptr` in character format.
### Step 10:
  Stop
# Program:

```c
#include <stdio.h>

union abc {
    int a;
    char b;
};

int main(void) {
    union abc var;
    union abc *ptr = &var;
    ptr->a = 90;
    printf("Integer = %d\n", ptr->a);
    printf("Character = %c\n", (char)ptr->a);
    return 0;
}
```

# Output:

Program output

```text
Integer = 90
Character = Z
```

# Result:

Stored an integer in a union and displayed it through a union pointer as an integer and as a converted character.

