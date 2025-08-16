#include <stdio.h>

int main() {
    int number1, number2, sum;

    // Prompt the user to enter two integers
    printf("Enter two integers: ");

    // Read the two integers from the user
    scanf("%d %d", &number1, &number2);

    // Calculate the sum
    sum = number1 + number2;

    // Display the sum
    printf("%d + %d = %d\n", number1, number2, sum);

    return 0; // Indicate successful program execution
}