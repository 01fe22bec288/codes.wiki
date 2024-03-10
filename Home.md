1.Check if the person is eligible to vote

#include<stdio.h>

main()

{
int age;

printf("enter the age\n");

scanf("%d", &age);

if(age>=18)
{

printf("the person is eligible for voting");

}

}

2.Find the area of the circle

#include<stdio.h>
main()

{

float radius,area;

printf("enter the values of radius\n");

scanf("%f",&radius);

area=3.14*pow(radius,2);

printf("area of circle = %f",area);

}
3.Check if the number is divisible by 3 and 5

#include<stdio.h>

main()

{

int num;

printf("enter a number\n");

scanf("%d",&num);

if(num%3==0&&num%5==0)

{

printf("%d is divisible by both 3 and 5",num);

}

else

{

printf("%d is not divisible by both 3 and 5",num);

}

}

4.Check if the number is even and positive

#include<stdio.h>

main()
{

int num;

printf("enter a number\n");

scanf("%d",&num);

if(num>=0&&num%2==0)

{

printf("the number is even and positive");

}

else

printf("the number is odd and negative");

}

5.Find if the number is armstrong number or not

#include<stdio.h>

main()

{

void armstrong(int n);

int n;

printf("enter a number");

scanf("%d",&n);

armstrong(n);

}

void armstrong(int n)

{

int dig,s=0,t=n;

while(n!=0)

{

dig=n%10;

s=s+dig*dig*dig;

n=n/10;

}

if(t==s)

{printf("the number is armstrong");}

else

{

printf("the number is not armstrong");

}

}

6.Find the average marks of the class

#include<stdio.h>

main()

{

int n;

float avg;

float cls_avg(int n);

printf("enter the number of students\n");

scanf("%d",&n);

avg=cls_avg(n);

printf("average marks=%d",avg);

}

float cls_avg(int n)

{

int i,sum=0,marks;

float average;

for(i=1;i<=n;i++)

{

printf("enter marks\n");

scanf("%d",&marks);

sum=sum+i;

}

average=(float)sum/n;

return(average);

}

7.Calculator

#include<stdio.h>

main()

{

int n1,n2,ch,sum,sub,mul,div;

printf("enter n1,n2,choice\n");

scanf("%d%d%d",&n1,&n2,&ch);

if(ch==1)

{

sum=n1+n1;

printf("sum=%d\n",sum);

}

else if (ch==2)

{

sub=n1-n2;

printf("sub=%d\n",sub);

}

else if (ch==3)

{

mul=n1*n2;

printf("product=%d\n",mul);

}

else if (ch==4)

{

div=n1/n2;

printf("div=%d\n",div);

}

else

{

printf("invalid choice");

}

}

8.Find the factorial of the number

#include<stdio.h>

main()

{

int i,n,p=1;

printf("enter the number\n");

scanf("%d",&n);

i=1;

while(i<=n)

{

p=p*1;

}

printf("the factorial of number is =%d",p)

}

9.Fibonacci

#include<stdio.h>

main()

{

int i,f1=0,f2=1,f3,n;

printf("enter the number\n");

scanf("%d",&n);

if(n==1)

{

printf("%d",f1);

}

else if(n==2)

{

printf("%d %d ",f1,f2);

}

else

{

printf("%d %d ",f1,f2);

i=3;

while(i<=n){

f3=f1+f2;

printf("%d",f3);

f1=f2;

f2=f3;

i++;

}

}

}

10.Check if the number is palindromic number

#include<stdio.h>

main()

{

void palindrome(int n);

int r ,n;

printf("enter a number");

scanf("%d",&n);

palindrome( n);

}

void palindrome(int n)

{

int dig,rev=0,t=n;

while(n!=0)

{

dig=n%10;

rev=rev*10+dig;

n=n/10;

}

if(rev==t)

printf("the number is palindrome");

else

printf("the number is not palindrome");

}

11.Find the sum of harmonic progression

#include <stdio.h>

#include <string.h>

#include <math.h>

#include <stdlib.h>



 main() {

int n;

scanf("%d",&n);

void harmonic(int n);

if(n>0)

{

harmonic(n);

}

else

{

printf("Invalid input");

}

}

void harmonic(int n)

{

double i;

double sum=0;

for(i=1;i<=n;i++);

{
sum=sum+(1/i);

}

printf("Harmonic progression is %lf",sum);

}

12.Read the elements of array

#include<stdio.h>

void read_print(int n)

{

int x[n];

int i;

printf("enter the element of array\n");

for(i=0;i<n;i++)

scanf("%d",&x[i]);

for(i=0;i<n;i++)

printf("%d",x[i]);

}

int main()

{

int n,i;

int x[i];

printf("enter the limit\n");

scanf("%d",x[i]);

read_print(n);

return 0;

}

13.Print the prime numbers in an array

#include<stdio.h>

int a[50],i;

main()

{

int n;

void read_array(int n);

void display_array(int n);

void prime_array(int n);

printf("enter how many elements\n");

scanf("%d",&n);

if(n>=1 && n<=50)

 {

 read_array(n);

display_array(n);

prime_array(n);

}

else

   {

printf("max you can enter 50 elements\n");

   }



 }


void read_array(int n)
 
{

for(i=0;i<n;i++)

{

scanf("%d",&a[i]);
}

 }



void display_array(int n)

{

int j;

printf("the elements in the array are\n");

for(i=0;i<n;i++)

{

printf("%d ",a[i]);

}

}


void prime_array(int n)

{

int j,prime;

printf("the prime elements are\n");

for(i=0;i<n;i++)

{

prime=1;

for(j=2;j<=a[i]/2;j++)

{

if(a[i]%j==0)

{

prime=0;

break;

}

}

if(prime==1)

printf("%d ",a[i]);

}

}

14.find the average of the class using array

#include<stdio.h>

main()

{

int a[30][40],N,M;

    void read_array(int a[30][40],int N,int M);

    void display_array(int a[30][40],int N,int M);

    void avg_array(int a[30][40],int N,int M);

    printf("enter no of students and courses\n");

    scanf("%d%d",&N,&M);

    if((N>=1 && N<=30) && (M>=1 && M<=40))

    {

read_array(a,N,M);

display_array(a,N,M);
 
avg_array(a,N,M);
 
   }
 
   else
 
       {
 
printf("invalid students count/courses count\n");
 
        }


}



void read_array(int a[30][40],int N,int M)
{

int i,j;
 
printf("enter the marks\n");
 
for(i=0;i<N;i++)
 
{
 
for(j=0;j<M;j++)
 
{
 
scanf("%d",&a[i][j]);
 
}
 
}
}


void display_array(int a[30][40],int N,int M)
{
     int i,j;
     printf("the marks sheet is\n");
     for(i=0;i<N;i++)
     {
         for(j=0;j<M;j++)
         {
            printf("%d ",a[i][j]);
         }
        printf("\n");
     }
}

void avg_array(int a[30][40],int N,int M)

{

int sum=0,i,j;

float avg;

for(i=0;i<N;i++)

{

for(j=0;j<M;j++)

{

sum=sum+a[i][j];

}

}

avg=(float)sum/(N*M);

 printf("average of the class=%f\n",avg);

}

15.Linear search in array
#include<stdio.h>

main()
{
    int arr[50];
    int n,key;
   void read_array(int arr[50],int n);
   void display_array(int arr[50],int n);
   void linear_search(int arr[50],int n,int key);

   printf("enter no of elements in array\n");
   scanf("%d",&n);
   if(n>=1 && n<=50)
   {
        read_array(arr,n);
        display_array(arr,n);
        printf("enter the key to search\n");
        scanf("%d",&key);
        linear_search(arr,n,key);
   }
   else
    {
          printf("invalid number\n");
    }
}
 void read_array(int arr[50],int n)
 {
 int i;
    printf("enter array elements\n");
    for(i=0;i<n;i++)
    {
       scanf("%d",&arr[i]);
    }
 }

 void display_array(int arr[50],int n)
 {
 int i;
    printf("the array elements\n");
    for(i=0;i<n;i++)
    {
       printf("%d\n",arr[i]);
    }
 }

 void linear_search(int arr[50],int n,int key)
 {
     int i,j,f=0,c=0;

          for(i=0;i<n;i++)
          {
             if(arr[i]==key)
             {

               f=1;
               c++;
             }
          }
          if(f==1)
         printf("key found %d times\n",c);
         else
            printf("key not found\n");

 }
