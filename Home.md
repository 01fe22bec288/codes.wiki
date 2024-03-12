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

  }          }
  
        if(f==1)
  
       printf("key found %d times\n",c);
  
       else
  
          printf("key not found\n");


 }


16.Addition of two matrix

#include<stdio.h>

main()

{

    int a[30][40],b[30][40],arow,acol,brow,bcol;

    void read_array(int a[30][40],int row,int col);

    void display_array(int a[30][40],int row,int col);

    void add_matrix(int a[30][40],int b[30][40],int row,int col);


    printf("enter no of rows and col of matrix A\n");

    scanf("%d%d",&arow,&acol);

    printf("enter no of rows and col of matrix B\n");

    scanf("%d%d",&brow,&bcol);

    if(arow==brow && acol==bcol)

    {

         read_array(a,arow,acol);

         read_array(b,brow,bcol);

       display_array(a,arow,acol);

       display_array(b,brow,bcol);

      add_matrix(a,b,arow,acol);

    }

    else

        {

              printf("matrix are not same: cant add the matrix\n");

         }

}

void read_array(int a[30][40],int row,int col)

{

     int i,j;

     printf("enter the array elements\n");

     for(i=0;i<row;i++)

     {

         for(j=0;j<col;j++)

         {

            scanf("%d",&a[i][j]);
         }
     }
}

void display_array(int a[30][40],int row,int col)

{

     int i,j;

     printf("the array elements are\n");

     for(i=0;i<row;i++)
  
   {
  
       for(j=0;j<col;j++)
  
       {
  
          printf("%d ",a[i][j]);
         }
  
      printf("\n");
  
   }
}



void add_matrix(int a[30][40],int b[30][40],int row,int col)

{

    int c[30][40];

    int i,j;

    printf("the sum array is\n");

    for(i=0;i<row;i++)

    {

        for(j=0;j<col;j++)

        {

            c[i][j]=a[i][j]+b[i][j];


        }

    }

    display_array(c,row,col);

}

17.Calculate the average of 2D array

#include<stdio.h>

main()

{

    int a[30][40],row,col;

    void read_array(int a[30][40],int row,int col);

    void display_array(int a[30][40],int row,int col);

    void avg_array(int a[30][40],int row,int col);

    printf("enter no of rows and col\n");

    scanf("%d%d",&row,&col);

    if((row>=1 && row<=30) && (col>=1 && col<=40))

    {

         read_array(a,row,col);

       display_array(a,row,col);

       avg_array(a,row,col);

    }

    else

        {

              printf("invalid row/col values\n");

         }

}

void read_array(int a[30][40],int row,int col)

{

     int i,j;

     printf("enter the array elements\n");

     for(i=0;i<row;i++)

     {

         for(j=0;j<col;j++)

         {

            scanf("%d",&a[i][j]);

         }

     }

}



void display_array(int a[30][40],int row,int col)

{

     int i,j;

     printf("the array elements are\n");

     for(i=0;i<row;i++)

     {

         for(j=0;j<col;j++)

         {

            printf("%d ",a[i][j]);

         }

        printf("\n");

     }

}



void avg_array(int a[30][40],int row,int col)

{

    int sum=0,i,j;

    float avg;

     for(i=0;i<row;i++)

     {

         for(j=0;j<col;j++)

         {

           sum=sum+a[i][j];

         }

     }



     avg=(float)sum/(row*col);

     printf("avg=%f\n",avg);

}

18.Read the student details using  singly linked list 

#include<stdio.h>
#define NULL 0
struct student
{
  char name[30];
  int rno;
  float ht;
  struct student *link;
};
main()
{
struct student *head,*start,*ptr;

head=NULL;
int ch,pos,count,r,h;
char n[30];
struct student* insert_at_front(struct student*,struct student *);
struct student* insert_at_end(struct student*,struct student *);
struct student* delete_at_front(struct student*);
struct student* delete_at_end(struct student*);
void display_SLL(struct student*);
int count_node(struct student *head);
struct student* insert_at_pos(struct student *head, struct student *ptr,int pos);
struct student* delete_at_pos(struct student*,int pos);
struct student* search_roll_no(struct student* head);
struct student* search_height(struct student* head);
struct student* search_name(struct student* head);
struct student* insert_after_node(struct student *);
do
{
   printf("1--INSERT A NODE AT FRONT\n");
   printf("2--INSERT A NODE AT END\n");
   printf("3--DELETE A NODE AT FRONT\n");
   printf("4--DELETE A NODE AT END\n");
   printf("5--DISPLAY LINKED LIST\n");
   printf("6--COUNT THE NODES\n");
   printf("7--INSERT A NODE AT POSITION\n");
   printf("8--delete at a position\n");
   printf("9--search the given roll no\n");
   printf("10--search the given height no\n");
   printf("11--search the given name\n");
   printf("12--INSERT A NODE AFTER A GIVEN NODE\N");
   printf("13--EXIT\n");

   printf("enter your choice\n");
   scanf("%d",&ch);

   switch(ch)
   {
     case 1:ptr=(struct student*)malloc(sizeof(struct student));
            printf("enter name rollno and height of student\n");
            scanf("%s%d%f",&ptr->name,&ptr->rno,&ptr->ht);
            head=insert_at_front(head,ptr);
            break;
     case 2:ptr=(struct student*)malloc(sizeof(struct student));
            printf("enter name rollno and height of student\n");
            scanf("%s%d%f",&ptr->name,&ptr->rno,&ptr->ht);
            head=insert_at_end(head,ptr);
            break;
    case 3: if(head==NULL)
            printf("SLL is empty\n");
            else
            {
               head=delete_at_front(head);
            }
            break;
    case 4:if(head==NULL)
            printf("SLL is empty\n");
            else
            {
               head=delete_at_end(head);
            }
            break;
    case 5: if(head==NULL)
            printf("SLL is empty\n");
            else
            {
              display_SLL(head);
            }
            break;
    case 6: count=count_node(head);
                    printf("number of node=%d\n",count);
                    break;
    case 7: printf("enter the position\n");
                     scanf("%d",&pos);
                     if(pos<1 || pos>count_node(head)+1)
                        printf("invalid position\n");
                     else
                     {
                         ptr=(struct student*)malloc(sizeof(struct student));
                        printf("enter name roll no and height of student\n");
                        scanf("%s%d%f",&ptr->name,&ptr->rno,&ptr->ht);
                          if(pos==1)
                         {
                             head=insert_at_front(head,ptr);
                         }
                         else if(pos==count_node(head)+1)
                         {
                             head=insert_at_end(head,ptr);
                         }
                         else
                         {
                             head=insert_at_pos(head,ptr,pos);
                         }
                     }
                     break;
case 8:printf("enter the position\n");
                     scanf("%d",&pos);
                     if(pos<1 || pos>count_node(head))
                        printf("invalid position\n");
                     else
                     {

                          if(pos==1)
                         {
                             head=delete_at_front(head);
                         }
                         else if(pos==count_node(head))
                         {
                             head=delete_at_end(head);
                         }
                         else
                         {
                             head=delete_at_pos(head,pos);
                         }
                     }
                     break;
    case 9:
    if(head==NULL)
    {

        printf("SLL is empty");
    }
    else
    {
       head= search_roll_no(head);
    }
    break;
    case 10:
    if(head==NULL)
    {

        printf("SLL is empty");
    }
    else
    {
       head= search_height(head);
    }
    break;
     case 11:
    if(head==NULL)
    {

        printf("SLL is empty");
    }
    else
    {
       head= search_name(head);
    }
    break;
    case 12:
    if(head==NULL)
    {
        printf("SLL is empty\n");
    }

    else
    {
        head=insert_after_node(head);
    }
    break;
    case 13: exit(0);break;
    default:printf("Invalid choice\n");break;
   }
}while(ch!=13);
}

struct student* insert_at_front(struct student *head, struct student *ptr)
{
    if(head==NULL)
    {
       head=ptr;
       head->link=NULL;
    }
    else
    {
      ptr->link=head;
      head=ptr;
    }
    return(head);
}

struct student* insert_at_end(struct student *head, struct student *ptr)
{
    struct student *start;
    if(head==NULL)
    {
       head=ptr;
       head->link=NULL;
    }
    else
    {
      start=head;
      while(start->link!=NULL)
      {
         start=start->link;
      }
      start->link=ptr;
      ptr->link=NULL;
    }
    return(head);
}

struct student* delete_at_front(struct student *head)
{
    struct student *cur;
      if(head->link==NULL)
      {
          printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",head->name,head->rno,head->ht);
          free(head);
          head=NULL;
      }
      else
      {
           cur=head;
           head=head->link;
           printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",cur->name,cur->rno,cur->ht);
          free(cur);
      }
      return(head);

}


struct student* delete_at_end(struct student *head)
{
    struct student *start,*cur;
      if(head->link==NULL)
      {
          printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",head->name,head->rno,head->ht);
          free(head);
          head=NULL;
      }
      else
      {
          start=head;
      while(start->link!=NULL)
      {
          cur=start;
         start=start->link;
      }
        printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",start->name,start->rno,start->ht);
          free(start);
          cur->link=NULL;
      }
      return(head);

}

void display_SLL(struct student *head)
{
   struct student *start;
   start=head;
   while(start->link!=NULL)
   {
       printf("name=%s\t rollno=%d\t height=%f\n",start->name,start->rno,start->ht);
       start=start->link;
   }
     printf("name=%s\t rollno=%d\t height=%f\n",start->name,start->rno,start->ht);

}

int count_node(struct student *head)
{
     int c=0;
        struct student *start;
    if(head==NULL)
       return(c);
    else
    {
        start=head;
        {
            c++;
            start=start->link;
        }
        return(c);
    }

}

struct student* insert_at_pos(struct student *head, struct student *ptr,int pos)
{
    int p=1;
    struct student *start,*temp;
    start=head;
    while(p!=pos)
    {
        temp=start;
        start=start->link;
        p++;
    }
    temp->link=ptr;
    ptr->link=start;
    return(head);
}
struct student* delete_at_pos(struct student *head, int pos)
{
    int p=1;
    struct student *start,*temp;
    start=head;
    while(p!=pos)
    {
        temp=start;
        start=start->link;
        p++;
    }


   printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",start->name,start->rno,start->ht);
           temp->link=start->link;
  free(start);

   return(head);
}
struct student* search_roll_no(struct student *head)
{
    struct student *start;
    int r;
printf("enter the roll number\n");
    scanf("%d",&r);
    start=head;
    while(start!=NULL)
    {
        if(start->rno==r)
        {
            printf("student found\n");
            printf("name=%s\troll no=%d\theight=%f\n",start->name,start->rno,start->ht);
            break;
        }
        start=start->link;
    }
    if(start==NULL)
    {
        printf("student not found\n");
    }
    return(head);
}

struct student* search_height(struct student *head)
{
    struct student *start;
    int h;
printf("enter the height\n");
    scanf("%d",&h);
    start=head;
    while(start!=NULL)
    {
        if(start->ht==h)
        {
            printf("student found\n");
            printf("name=%s\troll no=%d\theight=%f\n",start->name,start->rno,start->ht);
            break;
        }
        start=start->link;
    }
    if(start==NULL)
    {
        printf("student not found\n");
    }
    return(head);
}
struct student* search_name(struct student *head)
{
    struct student *start;
    char n[30];
printf("enter the name\n");
    scanf("%s",&n);
    start=head;
    while(start!=NULL)
    {
        if(strcmp(start->name,n)==0)
        {
            printf("student found\n");
            printf("name=%s\troll no=%d\theight=%f\n",start->name,start->rno,start->ht);
            break;
        }
        start=start->link;
    }
    if(start==NULL)
    {
        printf("student not found\n");
    }
    return(head);
}
struct student* insert_after_node(struct student*head)
{
    struct student *ptr,*start,*temp;
    int roll_no;
    printf("enter the roll no\n");
    scanf("%d",&roll_no);
 struct student *temp;
 start=head;
 while(start!=NULL)
 {
    if(start->rno==roll_no)
    {
ptr=(struct student*)malloc(sizeof(struct student));
printf("enter the name roll and height\n");
scanf("%s%d%f",&ptr->name,&ptr->rno,&ptr->ht);
temp=start->link;
start->link=ptr;
ptr->link=temp;
break;
    }
     start=start->link;
 }
}

19.Read student details using CSLL
#include<stdio.h>
#define NULL 0
struct student
{
  char name[30];
  int rno;
  float ht;
  struct student *link;
};
struct student *head,*start,*ptr,*temp;
main()
{


head=NULL;
int ch,pos,count,r,h;
char n[30];
struct student* insert_at_front(struct student*,struct student *);
struct student* insert_at_end(struct student*,struct student *);
struct student* delete_at_front(struct student*);
struct student* delete_at_end(struct student*);
void display_SLL(struct student*);
int count_node(struct student *);
struct student* insert_at_pos(struct student *head, struct student *ptr,int pos);
;
do
{
   printf("1--INSERT A NODE AT FRONT\n");
   printf("2--INSERT A NODE AT END\n");
   printf("3--DELETE A NODE AT FRONT\n");
   printf("4--DELETE A NODE AT END\n");
   printf("5--DISPLAY LINKED LIST\n");
   printf("6--COUNT THE NUMBER OF NODES\n");
   printf("7--INSERT AT THE POSITION\n");
   printf("8--EXIT\n");


   printf("enter your choice\n");
   scanf("%d",&ch);

   switch(ch)
   {
     case 1:ptr=(struct student*)malloc(sizeof(struct student));
            printf("enter name rollno and height of student\n");
            scanf("%s%d%f",&ptr->name,&ptr->rno,&ptr->ht);
            head=insert_at_front(head,ptr);
            break;
    case 2: ptr=(struct student*)malloc(sizeof(struct student));
            printf("enter name rollno and height of student\n");
            scanf("%s%d%f",&ptr->name,&ptr->rno,&ptr->ht);
            head=insert_at_end(head,ptr);
            break;
    case 3: if(head==NULL)
            printf("SLL is empty\n");
            else
            {
               head=delete_at_front(head);
            }
            break;
    case 4:if(head==NULL)
            printf("SLL is empty\n");
            else
            {
               head=delete_at_end(head);
            }
            break;
    case 5: if(head==NULL)
            printf("SLL is empty\n");
            else
            {
              display_SLL(head);
            }
            break;
case 6: count=count_node(head);
                    printf("number of node=%d\n",count);
                    break;
case 7: printf("enter the position\n");
                     scanf("%d",&pos);
                     if(pos<1 || pos>count_node(head)+1)
                        printf("invalid position\n");
                     else
                     {
                         ptr=(struct student*)malloc(sizeof(struct student));
                        printf("enter name rollno and height of student\n");
                        scanf("%s%d%f",&ptr->name,&ptr->rno,&ptr->ht);
                          if(pos==1)
                         {
                             head=insert_at_front(head,ptr);
                         }
                         else if(pos==count_node(head)+1)
                         {
                             head=insert_at_end(head,ptr);
                         }
                         else
                         {
                             head=insert_at_pos(head,ptr,pos);
                         }
                     }
                     break;

    case 8: exit(0);break;
    default:printf("Invalid choice\n");break;
   }
}while(ch!=8);
}

struct student* insert_at_front(struct student *head, struct student *ptr)
{
    if(head==NULL)
    {
       head=ptr;
       head->link=head;
    }
    else
    {
    start=head;
    while(start->link!=head)
    {
    start=start->link;
    }
      ptr->link=head;

      head=ptr;
      start->link=head;
    }
    return(head);
}

struct student* insert_at_end(struct student *head, struct student *ptr)
{
    struct student *start;
    if(head==NULL)
    {
       head=ptr;
       ptr->link=head;
    }
    else
    {
      start=head;
      while(start->link!=head)
      {
         start=start->link;
      }
      start->link=ptr;
      ptr->link=head;
    }
    return(head);
}

struct student* delete_at_front(struct student *head)
{
    struct student *cur;
      if(head->link==head)
      {
          printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",head->name,head->rno,head->ht);
          free(head);
          head=NULL;
      }
      else
      {
      start=head;
      temp=start;
      while(start->link!=head)
      {

      start=start->link;
      }
       printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",head->name,head->rno,head->ht);
      head=head->link;
      start->link=head;
      free(temp);
      }
      return(head);

}


struct student* delete_at_end(struct student *head)
{
    struct student *start,*cur;
      if(head->link==head)
      {
          printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",head->name,head->rno,head->ht);
          free(head);
          head=NULL;
      }
      else
      {
          start=head;
      while(start->link!=head)
      {
          cur=start;
         start=start->link;
      }
        printf("student deleted is\n");
          printf("name=%s\t rollno=%d\t height=%f\n",start->name,start->rno,start->ht);
          free(start);
          cur->link=head;
      }
      return(head);

}

void display_SLL(struct student *head)
{
   struct student *start;
   start=head;
   while(start->link!=head)
   {
       printf("name=%s\t rollno=%d\t height=%f\n",start->name,start->rno,start->ht);
       start=start->link;
   }
     printf("name=%s\t rollno=%d\t height=%f\n",start->name,start->rno,start->ht);

}
int count_node(struct student *head)
{
     int c=0;
        struct student *start;
    if(head==NULL)
       return(c);
    else
    {
        start=head;
        while(start->link!=head)
        {
            c++;
            start=start->link;
        }
        c=c+1;
        return(c);
    }

}
struct student* insert_at_pos(struct student *head, struct student *ptr,int pos)
{
    int p=1;
    struct student *start,*temp;
    start=head;
    while(p!=pos)
    {
        temp=start;
        start=start->link;
        p++;
    }
    temp->link=ptr;
    ptr->link=start;
    return(head);
}

20.WACP to insert the song in front and end,delete the song and display the songs
 
#include<stdio.h>
struct song
{
   struct song *prev;
   char tit[30];
   char s_name[30];
   float dur;
   struct song *next;
};

struct song* insert_song_front(struct song *,struct song *);
struct song* insert_song_end(struct song *,struct song *);
struct song* delete_song_front(struct song *);
struct song* delete_song_end(struct song *);
void display_song(struct song*);
void display_reverse(struct song *head);

int ch,count;
float d;
char s[30];
struct song *head,*start,*temp,*cur,*ptr;
main()
{
   int ch;
   head=NULL;
   do
   {
   printf("1--insert a song at front\n");
   printf("2--insert a song at end\n");
   printf("3--delete a song at front\n");
   printf("4--delete a song at end\n");
   printf("5--display all songs\n");
   printf("6--display songs in reverse direction\n");


printf("7--EXIT\n");
   printf("enter your choice\n");
   scanf("%d",&ch);
   switch(ch)
   {
      case 1: ptr=(struct song*)malloc(sizeof(struct song));
                     printf("enter title, singer name and duration\n");
                     scanf("%s%s%f",&ptr->tit, &ptr->s_name,&ptr->dur);
                     head=insert_song_front(head,ptr);
                     break;
     case 2: ptr=(struct song*)malloc(sizeof(struct song));
                     printf("enter title, singer name and duration\n");
                     scanf("%s%s%f",&ptr->tit, &ptr->s_name,&ptr->dur);
                     head=insert_song_end(head,ptr);
                     break;
    case 3: if(head==NULL)
                      printf("no songs to delete\n");
                      else
                      {
                          head=delete_song_front(head);
                      }
                      break;
    case 4:  if(head==NULL)
                      printf("no songs to delete\n");
                      else
                      {
                          head=delete_song_end(head);
                      }
                      break;
    case 5: if(head==NULL)
                      printf("no songs to display\n");
                      else
                      {
                          display_song(head);
                      }
                      break;
    case 6:if(head==NULL)
                      printf("no songs to display\n");
                      else
                      {
                          display_reverse(head);
                      }
                      break;





    case 7:exit(0);break;
    default:printf("Invalid choice\n");break;
   }
}while(ch!=7);
}

struct song* insert_song_front(struct song *head, struct song *ptr)
{
   if(head==NULL)
   {
     head=ptr;
     head->next=NULL;
     head->prev=NULL;
   }
   else
   {
      ptr->next=head;
      head->prev=ptr;
      ptr->prev=NULL;
      head=ptr;
   }
    return(head);
}

struct song* insert_song_end(struct song *head, struct song *ptr)
{

  if(head==NULL)
   {
     head=ptr;
     head->next=NULL;
     head->prev=NULL;
   }

   else
   {
       start=head;
       while(start->next!=NULL)
       {
          start=start->next;
       }

       start->next=ptr;
       ptr->prev=start;
       ptr->next=NULL;

   }
   return(head);
}

struct song* delete_song_front(struct song *head)
{
    if(head->next==NULL)
    {
       printf("song deleted\n");
       printf("title=%s\t singer name=%s\t duration=%f\n",head->tit, head->s_name, head->dur);
       free(head);
       head=NULL;
    }
    else
    {
        cur=head;
        printf("song deleted\n");
       printf("title=%s\t singer name=%s\t duration=%f\n",cur->tit, cur->s_name, cur->dur);
       head=head->next;
       free(cur);
       head->prev=NULL;
    }
    return(head);
}


struct song* delete_song_end(struct song *head)
{
    if(head->next==NULL)
    {
       printf("song deleted\n");
       printf("title=%s\t singer name=%s\t duration=%f\n",head->tit, head->s_name, head->dur);
       free(head);
       head=NULL;
    }

    else
    {
        start=head;
        while(start->next!=NULL)
        {
            start=start->next;
        }
        printf("song deleted\n");
       printf("title=%s\t singer name=%s\t duration=%f\n",start->tit, start->s_name, start->dur);
        start->prev->next=NULL;
        free(start);
    }
    return(head);
}




void display_song(struct song *head)
{
    start=head;
    printf("the songs are\n");
    while(start!=NULL)
    {
         printf("title=%s\t singer name=%s\t duration=%f\n",start->tit, start->s_name, start->dur);
         start=start->next;
    }
}
void display_reverse(struct song *head)
{
start=head;
while(start->next!=NULL)
{
start=start->next;
}
printf("the songs are\n");
while(start!=NULL)
{

 printf("title=%s\t singer name=%s\t duration=%f\n",start->tit, start->s_name, start->dur);
         start=start->prev;
}

}

21.WACP to push ,pop and display the songs
#include<stdio.h>
#define size 5
struct student
{
char name[30];
int rno;
float ht;
};
 struct student stack[size];
main()
{

   int top=-1;
   int push(struct student ele,int top);
   int pop(int top);
   void display(int top);
   int ch;
   struct student ele;

   do
   {
       printf("1--push\n");
       printf("2--pop\n");
       printf("3--display\n");
       printf("4--exit\n");

       printf("enter your choice\n");
       scanf("%d",&ch);

       switch(ch)
       {

          case 1: if(top==size-1)
                         printf("stack it full\n");
                         else
                         {
                             printf("enter the student details to push\n");
                             scanf("%s%d%f",&ele.name,&ele.rno,&ele.ht);
                             top=push(ele,top);
                         }
                         break;
            case 2: if(top==-1)
                           printf("stack is empty\n");
                           else
                           {
                              top=pop(top);
                           }
                           break;
          case 3: if(top==-1)
                           printf("stack is empty\n");
                           else
                           {
                              display(top);
                              }
                              break;
            case 4: exit(0);break;
            default:printf("invalid choice\n");
                            break;



       }
   }while(ch!=4);
}




int push(struct student ele,int top)
{
     top++;
    strcpy(stack[top].name,ele.name);
    stack[top].rno=ele.rno;
    stack[top].ht=ele.ht;

      return(top);
}

int pop(int top)
{
    printf("name=%s\trollno=%d\theight=%f\n",stack[top].name,stack[top].rno,stack[top].ht);
    top--;

     return(top);
}

void display(int top)
{
    int i;
    printf("the elments of stack are\n");
    for(i=top;i>=0;i--)
    {
      printf("name=%s\trollno=%d\theight=%f",&stack[i].name,&stack[i].rno,&stack[i].ht);
    }

}

22.
#include <stdio.h>

// Function to calculate the discount percentage based on purchase amount
float getDiscount(float amount, char type) {
    if (type == 'T') {
        if (amount <= 1000)
        {
            return 0;
        }
        else if (amount <= 10000)
        {
            return 7;
        }
        else
        {
            return 9;
        }
    }
    else
    {
        if (amount <= 5000)
            {
            return 3;
        }
        else if (amount <= 10000)
            {
            return 8;
            }
        else
         {
            return 15;
        }
    }
}

int main()
{
    char type; // Type of item (T - Toys, C - Clothes)
    int age; // Age group in years
    float amount; // Purchase amount
    float discount; // Discount percentage
    float totalBill; // Total bill to be paid by the customer

    // Input
    printf("Enter type of item (T - Toys, C - Clothes): ");
    scanf("%c", &type);
    printf("Enter age group in years: ");
    scanf("%d", &age);
    printf("Enter purchase amount: ");
    scanf("%f", &amount);

    // Processing
    discount = getDiscount(amount, type);
    totalBill = amount - (amount * discount / 100);

    // Output
    printf("Discount: %.2f%%\n", discount);
    printf("Total bill to be paid: Rs. %.2f\n", totalBill);

    return 0;
}

23.
// c program for computing total bill for beverages
/*

#include<stdio.h>
//function prototype
float total_bill_amount(char type,int quality);
int main()
{
    char type;
    int quantity;
    float total_bill;
    printf("Enter type of beverages(in upper case) and quantity\n");
    printf("B-Badam milk\n C-chocolate milk\n S-strawberry milk\n M-Mango\n");
    scanf("%c%d",&type,&quantity);
    if(type=='B'||type=='C'||type=='S'||type=='M')
    {
        //function call
        total_bill =total_bill_amount(type,quantity);
        printf("Total bill %f\n",total_bill);
    }
    else
        printf("Invalid input for type of beverages\n");
        return 0;
}
// function definition
float total_bill_amount(char type,int quantity)
{

    float bill;
    switch(type)
    {
        case 'B':bill=25*quantity+1;
        break;
        case'C':bill=30*quantity+1;
        break;
        case'S':bill=50*quantity+1;
        break;
        case'M':bill=45*quantity+1;
        break;
    }
    return (bill);
}

24.
#include<stdio.h>
// function prototype
float area(float b,float h);
// main function
int main()
{
    float b,h,areal;
    printf("Enter the base and height of the triangle\n");
    scanf("%f%f",&b,&h);
    // function call
    areal=area(b,h);
    printf("area is %0.2f\n",areal);
    return 0;
}//end of main
// function definition
float area(float b,float h)
{
    float area1;
    area1=(0.5)*b*h;
    return area1;
}

25.

#include<stdio.h>
#include<string.h>
#include<stdlib.h>
// structure members
typedef struct computer
{
    char com_name[10],ram[10],storage[10];
    int id;
    float price;

}C;

// Acer 4 56 21546 34567.67  HP 5 8 5854 5797.6879 HP 3 76 56789 576890.7 lenvo  4 5 7687 4500.00 HP 4 67 12345 6789809.89
void read_com(C *cptr,int n)
{
    int i;
    printf("Enter company_name,ram,storage,id,price\n");
    for(i=0;i<n;i++)
    {
        scanf("%s%s%s%d%f",cptr->com_name,cptr->ram,cptr->storage,&cptr->id,&cptr->price);
        cptr++;
    }
}
void display_com(C *cptr,int n)
{
    int i;
    printf("company_name\tram\tstorage\tid\tprice\n");
    for(i=0;i<n;i++)
    {
        printf("%s\t%s\t%s\t%d\t%0.2f\n",cptr->com_name,cptr->ram,cptr->storage,cptr->id,cptr->price);
        cptr++;
    }
}
void display_HP(C *cptr,int n)
{
    int i;
    printf("The details of HP company details\n");
    for(i=0;i<n;i++)
    {
        if(strcmp(cptr->com_name,"HP")==0)
        {
           printf("%s\t%s\t%s\t%d\t%0.2f\n",cptr->com_name,cptr->ram,cptr->storage,cptr->id,cptr->price);
        }


        cptr++;
    }

}

int main()
{
    C *cptr;
    int n;
    printf("Enter the number of computers\n");
    scanf("%d",&n);
    cptr=(C*)malloc(n*sizeof(C));
    read_com(cptr,n);
    display_com(cptr,n);
    display_HP(cptr,n);
    free(cptr);
    return 0;
}

26.
#include <stdio.h>
int main() {
    int num, i;
    printf("Enter a positive integer: ");
    scanf("%d", &num);
    printf("Factors of %d are: ", num);
    for (i = 1; i <= num; ++i) {
        if (num % i == 0) {
            printf("%d ", i);
        }
    }
    return 0;
}

27.
#include <stdio.h>

int main() {

    double num;
    printf("Enter a number: ");
    scanf("%lf", &num);
    if (num <= 0.0) {
        if (num == 0.0)
            printf("You entered 0.");
        else
            printf("You entered a negative number.");
    } 
    else
        printf("You entered a positive number.");

    return 0;
}

28.
#include<stdio.h>
int main()
{
 int n,sum=0,r,temp,c;
 printf("Enter the number\n");
 scanf("%d",&n);
 temp=n;
 while(n>0)
 {
   r=n%10;
   c=r*r*r;
   sum=sum+c;
   n=n/10;
 }
 n=temp;
 if(n==sum)
 {
  printf("Armstrong number\n");
 }
 else
 {
  printf("Not Armstrong\n");
 }
return 0;
}

29.
include <stdio.h>
int main() {
    char c;
    int lowercase_vowel, uppercase_vowel;
    printf("Enter an alphabet: ");
    scanf("%c", &c);

    // evaluates to 1 if variable c is a lowercase vowel
    lowercase_vowel = (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u');

    // evaluates to 1 if variable c is a uppercase vowel
    uppercase_vowel = (c == 'A' || c == 'E' || c == 'I' || c == 'O' || c == 'U');

    // evaluates to 1 (true) if c is a vowel
    if (lowercase_vowel || uppercase_vowel)
        printf("%c is a vowel.", c);
    else
        printf("%c is a consonant.", c);
    return 0;
}

30.
#include<stdio.h>
void swap(int *aptr,int *bptr)
{
    int temp;
  temp=*aptr;
  *aptr=*bptr ;
  *bptr=temp;
}


int main()
{
 int a,b;
 int *aptr,*bptr;
 aptr=& a;
 bptr=& b;
 printf("address of the number is %x and %x\n",aptr,bptr);
 printf("Enter a and b\n");
 scanf("%d%d",aptr,bptr);
 printf("before swaping the numbers are %d and %d\n",a,b);
 swap(aptr,bptr);
 printf("after swapping %d and %d\n",a,b);
 return 0;
}
