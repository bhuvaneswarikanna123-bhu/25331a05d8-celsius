# 25331a05d8-celsius
#include <stdio.h>
int main() {
int celsius,farenheit,cf,fc;
printf("Enter the temp in celsius:\n");
scanf("%d", &celsius);
printf("Enter the temp in farenheit:\n");
scanf("%d", &farenheit);
cf = (celsius * 9 / 5) + 32;
fc = (farenheit - 32) * 5 / 9;
printf("temp in farenheit:%d", cf);
printf("temp in celsius:%d", fc);
return 0;
}
