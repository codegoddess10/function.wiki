Welcome to the function wiki!
#include <stdio.h>
void hr()
{
    printf("=======\n");
}
void hr1()
{
    printf("----------------\n");
}
void hr2()
{
    printf("\n_________________________.\n");
}
void hr3()
{
    
    printf("_________________________\n");

}
int main()
{
    printf("INVOICE\n");
    hr();
    printf("Date: 24-6-2024\n\n");
    hr1();
    printf("No.Invoice:4775\n\n");                         printf("\t\t\t\t\t\tPayment Method:\n");
    hr1();
    printf("Bill No:2024@11\n\n");                         printf("\t\t\t\t\t\tBank Name: Borcelle Bank\n");
    hr1();
    printf("123 Anywhere St.Any City,ST 12345\n");      printf("\t\t\t\t\t\tAccount Number:0123 4567 89");
    hr2();
    printf("Date      |  item Description    |      Price     |  Qty  |  Total   | \n");
    
    printf("21/6/24   |  dinning table       |      5699      |   1   |  5699    | \n");
    
    printf("22/4/24   |  chairs              |      1500      |   2   |  3000    | \n");
    
    printf("24/4/24   |  telivision          |      50000     |   1   |  50000   | \n");
    hr3();
    printf("........  |  ..........          |      .....     |   ..  |  58699   | \n");
    hr3();
    
    printf("\n\n * THANK YOU! *\n\n");
    return 0;
}