#include <stdio.h>
#include <string.h>

#define MAX 100

// Shared tariff rates
double slabRate[4] = {3.0, 4.5, 6.0, 7.5};
double fixedCharge = 50.0;
double taxRate = 0.05;

typedef union
{
    int digitalId;
    char oldId[12];
} MeterId;

typedef struct
{
    int id;
    char name[50];
    char address[100];
    char phone[15];
    char meterType;
    MeterId mid;
} Consumer;

typedef struct
{
    int consumerId;
    int previousReading;
    int currentReading;
    int units;
} MeterReading;

typedef struct
{
    int consumerId;
    double energyCharge;
    double fixedCharge;
    double tax;
    double total;
} ElectricityBill;

Consumer consumers[MAX];
MeterReading readings[MAX];
ElectricityBill bills[MAX];

int count = 0;
int readingCount = 0;

static int billCount = 0;

// Register Consumer
void registerConsumer()
{
    if (count >= MAX)
    {
        printf("Consumer limit reached!\n");
        return;
    }

    Consumer *c = &consumers[count];

    c->id = count + 1;

    printf("Enter consumer name: ");
    scanf(" %[^\n]", c->name);

    printf("Enter address: ");
    scanf(" %[^\n]", c->address);

    printf("Enter phone number: ");
    scanf("%14s", c->phone);

    printf("Meter type (D-Digital, C-Conventional): ");
    scanf(" %c", &c->meterType);

    if (c->meterType == 'D' || c->meterType == 'd')
    {
        printf("Enter digital meter ID: ");
        scanf("%d", &c->mid.digitalId);
        c->meterType = 'D';
    }
    else
    {
        printf("Enter conventional meter ID: ");
        scanf("%11s", c->mid.oldId);
        c->meterType = 'C';
    }

    count++;

    printf("\nConsumer registered successfully!\n");
    printf("Consumer ID: %d\n", c->id);
}

// Calculate Units
int calculateUnits(int previous, int current)
{
    if (current < previous)
        return -1;

    return current - previous;
}

// Meter Reading
void enterReading()
{
    int id, previous, current;

    printf("Enter consumer ID: ");
    scanf("%d", &id);

    if (id < 1 || id > count)
    {
        printf("Invalid consumer ID!\n");
        return;
    }

    printf("Enter previous reading: ");
    scanf("%d", &previous);

    printf("Enter current reading: ");
    scanf("%d", &current);

    int units = calculateUnits(previous, current);

    if (units < 0)
    {
        printf("Invalid meter reading!\n");
        return;
    }

    readings[readingCount].consumerId = id;
    readings[readingCount].previousReading = previous;
    readings[readingCount].currentReading = current;
    readings[readingCount].units = units;

    readingCount++;

    printf("Units consumed: %d\n", units);
}

// Calculate Bill
double calculateBill(int units)
{
    double energy = 0;
    int remaining = units;
    int slab;

    for (slab = 0; slab < 3; slab++)
    {
        int used = remaining > 100 ? 100 : remaining;

        energy += used * slabRate[slab];
        remaining -= used;

        if (remaining <= 0)
            break;
    }

    if (remaining > 0)
        energy += remaining * slabRate[3];

    return energy;
}

// Generate Bill
void generateBill()
{
    int id, units;
    double energy, tax, total;

    printf("Enter consumer ID: ");
    scanf("%d", &id);

    if (id < 1 || id > count)
    {
        printf("Invalid consumer ID!\n");
        return;
    }

    int found = 0;

    for (int i = readingCount - 1; i >= 0; i--)
    {
        if (readings[i].consumerId == id)
        {
            units = readings[i].units;
            found = 1;
            break;
        }
    }

    if (!found)
    {
        printf("No meter reading found!\n");
        return;
    }

    energy = calculateBill(units);
    tax = (energy + fixedCharge) * taxRate;
    total = energy + fixedCharge + tax;

    bills[billCount].consumerId = id;
    bills[billCount].energyCharge = energy;
    bills[billCount].fixedCharge = fixedCharge;
    bills[billCount].tax = tax;
    bills[billCount].total = total;

    billCount++;

    printf("\n========== ELECTRICITY BILL ==========\n");
    printf("Consumer Name : %s\n", consumers[id - 1].name);
    printf("Consumer ID   : %d\n", id);
    printf("Units Used    : %d\n", units);
    printf("Energy Charge : Rs. %.2f\n", energy);
    printf("Fixed Charge  : Rs. %.2f\n", fixedCharge);
    printf("Tax (5%%)      : Rs. %.2f\n", tax);
    printf("Total Bill    : Rs. %.2f\n", total);

    if (units > 250)
    {
        printf("\nHIGH CONSUMPTION ALERT!\n");
        printf("Tip: Use LED lights and switch off unused appliances.\n");
    }

    printf("======================================\n");
}

// Generate Report
void generateReport()
{
    printf("\n========== CONSUMER REPORT ==========\n");

    for (int i = 0; i < count; i++)
    {
        printf("ID: %d | Name: %s | Meter: %c\n",
               consumers[i].id,
               consumers[i].name,
               consumers[i].meterType);
    }

    printf("Total Consumers: %d\n", count);
    printf("Total Bills Generated: %d\n", billCount);

    printf("=====================================\n");
}

// Save Data to File
void saveData()
{
    FILE *fp = fopen("consumers.dat", "wb");

    if (fp == NULL)
    {
        printf("File error!\n");
        return;
    }

    fwrite(&count, sizeof(int), 1, fp);
    fwrite(consumers, sizeof(Consumer), count, fp);

    fclose(fp);

    fp = fopen("readings.dat", "wb");

    if (fp != NULL)
    {
        fwrite(&readingCount, sizeof(int), 1, fp);
        fwrite(readings, sizeof(MeterReading), readingCount, fp);
        fclose(fp);
    }

    printf("Data saved successfully!\n");
}

// Load Saved Data
void loadData()
{
    FILE *fp = fopen("consumers.dat", "rb");

    if (fp != NULL)
    {
        fread(&count, sizeof(int), 1, fp);

        if (count < 0 || count > MAX)
            count = 0;
        else
            fread(consumers, sizeof(Consumer), count, fp);

        fclose(fp);
    }

    fp = fopen("readings.dat", "rb");

    if (fp != NULL)
    {
        fread(&readingCount, sizeof(int), 1, fp);

        if (readingCount < 0 || readingCount > MAX)
            readingCount = 0;
        else
            fread(readings, sizeof(MeterReading), readingCount, fp);

        fclose(fp);
    }
}

// Main Menu
int main()
{
    int choice;

    loadData();

    do
    {
        printf("\n===== ELECTRICITY BILLING SYSTEM =====\n");
        printf("1. Register Consumer\n");
        printf("2. Enter Meter Reading\n");
        printf("3. Generate Electricity Bill\n");
        printf("4. Generate Report\n");
        printf("5. Save and Exit\n");
        printf("Enter your choice: ");

        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                registerConsumer();
                break;

            case 2:
                enterReading();
                break;

            case 3:
                generateBill();
                break;

            case 4:
                generateReport();
                break;

            case 5:
                saveData();
                printf("Thank you!\n");
                break;

            default:
                printf("Invalid choice!\n");
        }

    } while (choice != 5);

    return 0;
}# Electricity-billing-system