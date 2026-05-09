// Trust Bank System
// Mini Project using C Language
// Developed by Seemashree

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Account
{
    int number;
    char holder[30];
    int age;
    char city[20];
    float money;
};

FILE *fp;

void menu();
int login();

void createData();
void showData();
void findData();
void updateData();
void removeData();
void statistics();

int main()
{
    int choice;

    // login verification
    if(login() == 0)
    {
        printf("\nLogin Failed\n");
        return 0;
    }

    while(1)
    {
        menu();

        printf("\n1. Create Account");
        printf("\n2. View Records");
        printf("\n3. Search Record");
        printf("\n4. Update Balance");
        printf("\n5. Delete Record");
        printf("\n6. Statistics");
        printf("\n7. Exit");

        printf("\n\nEnter Choice : ");
        scanf("%d",&choice);

        switch(choice)
        {
            case 1:
                createData();
                break;

            case 2:
                showData();
                break;

            case 3:
                findData();
                break;

            case 4:
                updateData();
                break;

            case 5:
                removeData();
                break;

            case 6:
                statistics();
                break;

            case 7:
                printf("\nThank You\n");
                exit(0);

            default:
                printf("\nInvalid Input\n");
        }
    }

    return 0;
}

// display heading
void menu()
{
    printf("\n\n================================");
    printf("\n       TRUST BANK SYSTEM");
    printf("\n================================\n");
}

// login function
int login()
{
    char user[20];
    char pass[20];

    printf("\n========== LOGIN ==========\n");

    printf("Username : ");
    scanf("%s",user);

    printf("Password : ");
    scanf("%s",pass);

    // checking username and password
    if(strcmp(user,"seemashree")==0 &&
       strcmp(pass,"trust2026")==0)
    {
        return 1;
    }

    return 0;
}

// creating account details
void createData()
{
    struct Account a;

    fp = fopen("trustdata.dat","ab");

    if(fp == NULL)
    {
        printf("\nFile Error\n");
        return;
    }

    printf("\nEnter Account Number : ");
    scanf("%d",&a.number);

    printf("Enter Holder Name : ");
    scanf("%s",a.holder);

    printf("Enter Age : ");
    scanf("%d",&a.age);

    printf("Enter City : ");
    scanf("%s",a.city);

    printf("Enter Balance : ");
    scanf("%f",&a.money);

    fwrite(&a,sizeof(a),1,fp);

    fclose(fp);

    printf("\nRecord Saved Successfully\n");
}

// viewing all records
void showData()
{
    struct Account a;

    fp = fopen("trustdata.dat","rb");

    if(fp == NULL)
    {
        printf("\nNo Data Available\n");
        return;
    }

    printf("\n====================================================");
    printf("\nACCNO\tNAME\tAGE\tCITY\tBALANCE");
    printf("\n====================================================\n");

    while(fread(&a,sizeof(a),1,fp))
    {
        printf("%d\t%s\t%d\t%s\t%.2f\n",
               a.number,
               a.holder,
               a.age,
               a.city,
               a.money);
    }

    fclose(fp);
}

// searching account record
void findData()
{
    struct Account a;

    int num;
    int found = 0;

    fp = fopen("trustdata.dat","rb");

    if(fp == NULL)
    {
        printf("\nFile Error\n");
        return;
    }

    printf("\nEnter Account Number : ");
    scanf("%d",&num);

    while(fread(&a,sizeof(a),1,fp))
    {
        if(a.number == num)
        {
            printf("\nRecord Found\n");

            printf("\nAccount Number : %d",a.number);
            printf("\nHolder Name    : %s",a.holder);
            printf("\nAge            : %d",a.age);
            printf("\nCity           : %s",a.city);
            printf("\nBalance        : %.2f\n",a.money);

            found = 1;
            break;
        }
    }

    if(found == 0)
    {
        printf("\nNo Record Found\n");
    }

    fclose(fp);
}

// updating balance amount
void updateData()
{
    struct Account a;

    FILE *temp;

    int num;
    int found = 0;

    float value;

    fp = fopen("trustdata.dat","rb");
    temp = fopen("temp.dat","wb");

    if(fp == NULL || temp == NULL)
    {
        printf("\nFile Error\n");
        return;
    }

    printf("\nEnter Account Number : ");
    scanf("%d",&num);

    while(fread(&a,sizeof(a),1,fp))
    {
        if(a.number == num)
        {
            found = 1;

            printf("\nCurrent Balance : %.2f",a.money);

            printf("\nEnter Amount");
            printf("\n(+ value = Deposit)");
            printf("\n(- value = Withdraw)");
            printf("\nAmount : ");
            scanf("%f",&value);

            // checking low balance
            if(a.money + value < 0)
            {
                printf("\nBalance Too Low\n");
            }
            else
            {
                a.money = a.money + value;

                printf("\nUpdated Balance : %.2f\n",a.money);
            }
        }

        fwrite(&a,sizeof(a),1,temp);
    }

    fclose(fp);
    fclose(temp);

    remove("trustdata.dat");
    rename("temp.dat","trustdata.dat");

    if(found == 0)
    {
        printf("\nAccount Not Found\n");
    }
}

// deleting account record
void removeData()
{
    struct Account a;

    FILE *temp;

    int num;
    int found = 0;

    fp = fopen("trustdata.dat","rb");
    temp = fopen("temp.dat","wb");

    if(fp == NULL || temp == NULL)
    {
        printf("\nFile Error\n");
        return;
    }

    printf("\nEnter Account Number to Delete : ");
    scanf("%d",&num);

    while(fread(&a,sizeof(a),1,fp))
    {
        if(a.number == num)
        {
            found = 1;
        }
        else
        {
            fwrite(&a,sizeof(a),1,temp);
        }
    }

    fclose(fp);
    fclose(temp);

    remove("trustdata.dat");
    rename("temp.dat","trustdata.dat");

    if(found == 1)
    {
        printf("\nRecord Deleted Successfully\n");
    }
    else
    {
        printf("\nRecord Not Found\n");
    }
}

// showing account statistics
void statistics()
{
    struct Account a;

    int count = 0;
    float total = 0;

    fp = fopen("trustdata.dat","rb");

    if(fp == NULL)
    {
        printf("\nNo Data Available\n");
        return;
    }

    while(fread(&a,sizeof(a),1,fp))
    {
        count++;
        total += a.money;
    }

    fclose(fp);

    printf("\n========== STATISTICS ==========");

    printf("\nTotal Accounts : %d",count);
    printf("\nTotal Balance  : %.2f\n",total);
}