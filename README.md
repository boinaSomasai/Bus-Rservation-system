#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define TOTAL_SEATS 20

// Function prototypes
void displaySeats(int *seatMap);
void bookSeat(int *seatMap);
void viewTickets();

int main() {
    // 1. Seat map array initialized to 0 (0 = Available, 1 = Booked)
    int seatMap[TOTAL_SEATS] = {0};
    int choice;

    // Load previously booked seats from file if it exists
    FILE *fp = fopen("tickets.txt", "r");
    if (fp != NULL) {
        int sNum;
        char name[50];
        while (fscanf(fp, "Seat: %d | Passenger: %[^\n]\n", &sNum, name) != EOF) {
            if (sNum >= 1 && sNum <= TOTAL_SEATS) {
                *(seatMap + (sNum - 1)) = 1; // Update array using pointer arithmetic
            }
        }
        fclose(fp);
    }

    while (1) {
        printf("\n=== BUS RESERVATION SYSTEM ===\n");
        printf("1. View Seat Map\n");
        printf("2. Book a Seat\n");
        printf("3. View Saved Tickets\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                displaySeats(seatMap);
                break;
            case 2:
                bookSeat(seatMap);
                break;
            case 3:
                viewTickets();
                break;
            case 4:
                printf("Exiting system. Safe travels!\n");
                exit(0);
            default:
                printf("Invalid choice! Please try again.\n");
        }
    }

    return 0;
}

// 2. Pointer traversal to display the seat map
void displaySeats(int *seatMap) {
    int *ptr = seatMap; // Pointer pointing to the first element of the array
    printf("\n--- Bus Seat Map ([O] = Available, [X] = Booked) ---\n");
    
    for (int i = 0; i < TOTAL_SEATS; i++) {
        // Dereferencing pointer to check seat status
        if (*ptr == 0) {
            printf("Seat %2d: [O]\t", i + 1);
        } else {
            printf("Seat %2d: [X]\t", i + 1);
        }

        // Format into 4 seats per row
        if ((i + 1) % 4 == 0) {
            printf("\n");
        }
        
        ptr++; // Move pointer to the next seat in memory
    }
}

// 3. Book a seat and save the ticket to a file
void bookSeat(int *seatMap) {
    int seatNum;
    char passengerName[50];

    printf("\nEnter seat number to book (1-%d): ", TOTAL_SEATS);
    scanf("%d", &seatNum);

    if (seatNum < 1 || seatNum > TOTAL_SEATS) {
        printf("Invalid seat number!\n");
        return;
    }

    // Check availability using pointer offset
    int *targetSeat = seatMap + (seatNum - 1);

    if (*targetSeat == 1) {
        printf("Sorry, Seat %d is already booked!\n", seatNum);
    } else {
        printf("Enter passenger name: ");
        scanf(" %[^\n]", passengerName); // Reads full name including spaces

        // Mark seat as booked via pointer
        *targetSeat = 1;

        // Write ticket details to ticket file
        FILE *fp = fopen("tickets.txt", "a");
        if (fp == NULL) {
            printf("Error opening ticket file!\n");
            return;
        }
        fprintf(fp, "Seat: %d | Passenger: %s\n", seatNum, passengerName);
        fclose(fp);

        printf("Success! Ticket booked for %s (Seat %d) and saved to tickets.txt.\n", passengerName, seatNum);
    }
}

// Read and display all booked tickets from the file
void viewTickets() {
    FILE *fp = fopen("tickets.txt", "r");
    char ch;

    printf("\n--- Booked Tickets (from tickets.txt) ---\n");
    if (fp == NULL) {
        printf("No tickets booked yet.\n");
        return;
    }

    while ((ch = fgetc(fp)) != EOF) {
        putchar(ch);
    }
    fclose(fp);
}
