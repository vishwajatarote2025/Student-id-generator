# Student-id-generator

#include <stdio.h>

int main() {
    char fname[50], lname[50], id[200];
    int z,n;


printf("Enter number of students: ");
    scanf("%d", &n);
    
    for(z=0;z<n;z++){
    int  i = 0, j = 0, len = 0, k = 0;
    printf("\nEnter First Name: ");
    scanf("%s", fname);
    
    printf("Enter Last Name: ");
    scanf("%s", lname);

   
    while (fname[i] != '\0') {
        id[k] = fname[i];
        i++;
        k++;
        len++;
    }

    
    while (lname[j] != '\0') {
        id[k] = lname[j];
        j++;
        k++;
    }

    int temp = len, rev = 0;
    while (temp > 0) {           
        rev = rev * 10 + temp % 10;
        temp /= 10;
    }
    while (rev > 0) {           
        id[k] = (rev % 10) + '0';
        rev /= 10;
        k++;
    }

    
    id[k++] = '_';
    id[k++] = '@';
    id[k++] = 'm';
    id[k++] = 'm';
    id[k++] = 'c';
    id[k++] = 'o';
    id[k++] = 'e';

  
    id[k] = '\0';

    printf("\nGenerated Student ID = %s\n\n\n", id);
}


    return 0;
}
