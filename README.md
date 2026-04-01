# 25331A05H1-2D-ARRAY-ELEMENTS-IN-MATRIX-FORM
#include <stdio.h>
int main() 
{
int A[20][20],p,q;
printf("enter no of rows:\n");
scanf("%d",&p);
printf("enter no of cols:\n");
scanf("%d",&q);
for(int i = 0; i < p; i++)
{ 
for(int j = 0; j < q; j++) 
 {
 scanf("%d",&A[i][j]);
  }
}
printf("elements are:\n");
for(int i = 0; i < p; i++) 
{ 
for(int j = 0; j < q; j++)
 {
printf("%d\t",A[i][j]);
   }
printf("\n");
 }
return 0;
}
