#include <stdio.h>

int main() {
    int choice, quantity;
    float total = 0;

    while (1) {
        printf("\n===== RESTAURANT MENU =====\n");
        printf("1. Burger      - $5.00\n");
        printf("2. Pizza       - $8.00\n");
        printf("3. Sandwich    - $4.00\n");
        printf("4. Coffee      - $2.00\n");
        printf("5. Exit & Print Bill\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        if (choice == 5)
            break;

        printf("Enter quantity: ");
        scanf("%d", &quantity);

        switch (choice) {
            case 1:
                total += quantity * 5.00;
                break;
            case 2:
                total += quantity * 8.00;
                break;
            case 3:
                total += quantity * 4.00;
                break;
            case 4:
                total += quantity * 2.00;
                break;
            default:
                printf("Invalid choice!\n");
        }
    }

    printf("\n=============================\n");
    printf("      RESTAURANT BILL\n");
    printf("=============================\n");
    printf("Total Amount = $%.2f\n", total);
    printf("Thank You! Visit Again.\n");

    return 0;
}
