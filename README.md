# MODULE-7

EXP NO:1 C PROGRAM FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE.

## Aim: To write a C program for array of structure to check eligibility for the vaccine person age above 6 years of age.

## Algorithm:

Declare structure eligible with age (integer) and n (character array)
Declare variable e of type eligible
Input age and name using scanf, store in e
If e.age <= 6
Print "Vaccine Eligibility: No" Else
Print "Vaccine Eligibility: Yes"
Print details (e.age, e.n)
Return 0
## Program:
#include <stdio.h>

struct eligible {
    char n[50];
    int age;
};

int main() {
    int i, num;
    struct eligible e[100];  // array of structure

    printf("Enter number of persons: ");
    scanf("%d", &num);

    for (i = 0; i < num; i++) {
        printf("\nEnter name of person %d: ", i + 1);
        scanf("%s", e[i].n);

        printf("Enter age of %s: ", e[i].n);
        scanf("%d", &e[i].age);

        printf("\n--- Person %d Details ---\n", i + 1);
        printf("Name: %s\n", e[i].n);
        printf("Age : %d\n", e[i].age);

        if (e[i].age <= 6)
            printf("Vaccine Eligibility: No\n");
        else
            printf("Vaccine Eligibility: Yes\n");
    }

    return 0;
}


## Output:

<img width="1881" height="695" alt="image" src="https://github.com/user-attachments/assets/c61f74da-2678-4c15-a7fe-5c76d2a0a15e" />


Result: Thus, the program is verified successfully.

EXP NO:2 C PROGRAM FOR PASSING STRUCTURES AS FUNCTION ARGUMENTS AND RETURNING A STRUCTURE FROM A FUNCTION Aim: To write a C program for passing structure as function and returning a structure from a function

## Algorithm:

Define structure numbers with members a and b.
Declare variable n of type numbers.
Prompt the user to enter values for a and b.
Input values for a and b into n using scanf.
Call the add function with n as an argument.
Print the result returned by the add function.
Return 0
## Program:

#include <stdio.h>

// Define structure
struct numbers {
    int a;
    int b;
};

// Function to add two numbers using structure
struct numbers add(struct numbers n) {
    struct numbers res;  // result structure
    res.a = n.a + n.b;   // store sum in res.a
    return res;
}

int main() {
    struct numbers n, result;

    // Input values
    printf("Enter value for a: ");
    scanf("%d", &n.a);
    printf("Enter value for b: ");
    scanf("%d", &n.b);

    // Call function
    result = add(n);

    // Print result
    printf("Sum = %d\n", result.a);

    return 0;
}

## Output:

<img width="1893" height="684" alt="image" src="https://github.com/user-attachments/assets/15c8a5dd-b32c-4648-8676-8356cefb71fa" />


Result: Thus, the program is verified successfully

## EXP.NO:3 C PROGRAM TO READ A FILE NAME FROM USER AND WRITE THAT FILE USING FOPEN()

## Aim: To write a C program to read a file name from user

## Algorithm:

Include the necessary header file stdio.h.
Begin the main function.
Declare a file pointer p. Declare a character array name to store the file name.
Prompt the user to enter a file name. Use scanf to input the file name into the name array.
Print a message indicating that the file with the specified name has been created successfully.
Use fopen to open a file with the name provided by the user in write mode ("w").
If successful, continue to the next step.
If unsuccessful, print an error message and exit the program with a non-zero status.
Print a message indicating that the file has been opened successfully.
Use fclose to close the file.
Print a message indicating that the file has been closed.
End the main function.
Return 0 to indicate successful program execution.
## Program:

#include <stdio.h>

int main() {
    FILE *p;
    char name[50];

    // Input file name
    printf("Enter the file name: ");
    scanf("%s", name);

    // Open file in write mode
    p = fopen(name, "w");

    if (p == NULL) {
        printf("Error! Could not create the file.\n");
        return 1; // Exit with error
    }

    printf("File '%s' created successfully.\n", name);

    // Close file
    fclose(p);
    printf("File '%s' closed successfully.\n", name);

    return 0;
}


## Output:

<img width="1730" height="703" alt="image" src="https://github.com/user-attachments/assets/ca718eee-57b9-4270-8189-14acabe5c7cb" />


## Result: Thus, the program is verified successfully

## EXP NO:4 PROGRAM TO READ A FILE NAME FROM USER, WRITE THAT FILE AND INSERT TEXT IN TO THAT FILE Aim: To write a C program to read, a file and insert text in that file Algorithm:

Include the necessary header file stdio.h.
Begin the main function.
Declare a file pointer p. Declare character arrays name and text. Declare an integer variable num.
Prompt the user to enter a file name and the number of strings. Use scanf to input the file name into the name array and the number of strings into the num variable.
Use fopen to open a file with the name provided by the user in write mode ("w").
If successful, continue to the next step.
If unsuccessful, print an error message and exit the program with a non-zero status.
Print a message indicating that the file has been opened successfully.
Use a loop to input strings from the user and write them to the file using fputs.
Use fclose to close the file.
Print a message indicating that data has been added successfully.
End the main function.
Return 0 to indicate successful program execution.
## Program:

#include <stdio.h>

int main() {
    FILE *p;
    char name[50], text[100];
    int num, i;

    // Input file name
    printf("Enter the file name: ");
    scanf("%s", name);

    // Input number of strings
    printf("Enter number of strings to insert: ");
    scanf("%d", &num);

    // Open file in write mode
    p = fopen(name, "w");
    if (p == NULL) {
        printf("Error! Could not create the file.\n");
        return 1;
    }

    printf("File '%s' opened successfully.\n", name);

    // Input and write text
    for (i = 0; i < num; i++) {
        printf("Enter string %d: ", i + 1);
        scanf(" %[^\n]", text);  // read full line including spaces
        fputs(text, p);
        fputs("\n", p); // new line after each string
    }

    // Close file
    fclose(p);
    printf("Data written to '%s' successfully.\n", name);

    return 0;
}


## Output:

<img width="1665" height="727" alt="image" src="https://github.com/user-attachments/assets/62c8a82d-987e-4c76-99fd-ea81e85d18f3" />


## Result: Thus, the program is verified successfully

Ex No 5 : C PROGRAM TO DISPLAY STUDENT DETAILS USING STRUCTURE

## Aim: The aim of this program is to dynamically allocate memory to store information about multiple subjects (name and marks), input the details for each subject, and then display the stored information. Finally, it frees the allocated memory to prevent memory leaks.

## Algorithm: 1.Input the number of subjects.

2.Read the integer value n from the user, which represents the number of subjects.

3.Dynamically allocate memory:

4.Use malloc to allocate memory for n subjects. Each subject has a name (array of characters) and marks (integer).

5.If memory allocation fails (i.e., the pointer s is NULL), display an error message and exit the program.

6.Input the details of each subject

7.Use a for loop to read the name and marks of each subject using scanf. For each subject, store the name as a string and marks as an integer in the dynamically allocated memory.

8.Display the details of each subject

9.Use another for loop to print the name and marks of each subject.

10.Free the allocated memory

11.After all operations are done, call free(s) to release the dynamically allocated memory.

12.Return from the main function

13.End the program by returning 0.

## Program:

#include <stdio.h>
#include <stdlib.h>

// Structure definition
struct subject {
    char name[50];
    int marks;
};

int main() {
    struct subject *s;
    int n, i;

    // Input number of subjects
    printf("Enter the number of subjects: ");
    scanf("%d", &n);

    // Dynamic memory allocation
    s = (struct subject*) malloc(n * sizeof(struct subject));
    if (s == NULL) {
        printf("Memory allocation failed!\n");
        return 1;
    }

    // Input subject details
    for (i = 0; i < n; i++) {
        printf("\nEnter name of subject %d: ", i + 1);
        scanf("%s", s[i].name);
        printf("Enter marks for %s: ", s[i].name);
        scanf("%d", &s[i].marks);
    }

    // Display subject details
    printf("\n--- Subject Details ---\n");
    for (i = 0; i < n; i++) {
        printf("Subject %d: %s, Marks: %d\n", i + 1, s[i].name, s[i].marks);
    }

    // Free memory
    free(s);

    return 0;
}


## Output:
<img width="1902" height="702" alt="image" src="https://github.com/user-attachments/assets/05f82301-3025-4ec0-8986-db93fc664381" />


## Result: Thus, the program is verified successfully
