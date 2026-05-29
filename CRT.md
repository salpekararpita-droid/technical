**ARRAY: sorted data, homogeneous, finite**

A] **ONE DIMENSIONAL ARRAY**

1] to add elements in array:

\#include <stdio.h>

int main()

{

&#x20;   int arr\[10],i,sum=0;

&#x20;   for(i=0;i<10;i++)

&#x20;   {

&#x20;       printf("enter the value for arr\[%d]:",i);

&#x20;       scanf("%d",\&arr\[i]);

&#x20;       sum+=arr\[i];

&#x20;   }

&#x20;   printf("sum=%d",sum);

return 0;

}



2] to find even odd in array:

\#include <stdio.h>

int main()

{

&#x20;   int arr\[10],i,even=0,odd=0;

&#x20;   for(i=1;i<=10;i++)

&#x20;   {

&#x20;       printf("enter the value for arr\[%d]:",i);

&#x20;       scanf("%d",\&arr\[i]);

&#x20;       if(arr\[i]%2==0)

&#x20;       {

&#x20;          even++;

&#x20;       }

&#x20;       else

&#x20;       {

&#x20;          odd++;

&#x20;       }

&#x20;   }

&#x20;   printf("even=%d and odd=%d",even,odd);

&#x20;   return 0;

}



3]input values into array and display:

\#include<stdio.h>

int main()

{

&#x20;   int arr\[5],i;

&#x20;   for(i=0;i<5;i++)

&#x20;   {

&#x20;       printf("enter the value of array arr\[%d]:",i);

&#x20;       scanf("%d",\&arr\[i]);

&#x20;   }

&#x20;   printf("the array element are:");

&#x20;   for(i=0;i<5;i++)

&#x20;   {

&#x20;       printf("%d\\t",arr\[i]);

&#x20;   }

&#x20;   return 0;

}



4] find smallest and largest:

\#include<stdio.h>

int main()

{

&#x20;   int arr\[10]={2,3,11,1,4,12,33,7,2,5};

&#x20;   int small,large,i;

&#x20;   small=large=arr\[0];

&#x20;   for(i=0;i<10;i++)

&#x20;   {

&#x20;       if(arr\[i]<small)

&#x20;       small=arr\[i];

&#x20;       if(arr\[i]>large)

&#x20;       large=arr\[i];

&#x20;   }

&#x20;       printf("small=%d and large=%d",small,large);

&#x20;       return 0;

}



B] **TWO DIMENSIONAL ARRAY**

1]#include<stdio.h>

int main()

{

&#x20;  int i,j;

&#x20;  for(int i=1;i<=3;i++)

&#x20;  {

&#x20;      for(int j=1;j<=3;j++)

&#x20;      {

&#x20;          printf("%d",i);

&#x20;      }

&#x20;      printf("\\n");

&#x20;  }

&#x20;  return 0;

}

&#x20;o/p-> 111

222

&#x20;      333



2] initialize 2D array and display:

\#include<stdio.h>

int main()

{

&#x20;  int i,j;

&#x20;  int matrix\[4]\[3]={ {1,2,3},

&#x20;                     {4,5,6},

&#x20;                     {7,8,9},

&#x20;                     {10,11,12}

&#x20;                   };

&#x20;  for(int i=0;i<4;i++)

&#x20;  {

&#x20;      for(int j=0;j<3;j++)

&#x20;      {

&#x20;         //printf("%d",i);

&#x20;          printf("%d\\t",matrix\[i]\[j]);

&#x20;      }

&#x20;      printf("\\n");

&#x20;  }

&#x20;  return 0;

}



**MCQ TYPE QUES.: WHAT IS THE OUTPUT?**

1]#include <stdio.h>

int main()

{

&#x20;   int a =32000;

&#x20;   long v=56000;

&#x20;   char ch='A';

&#x20;   float fl=3.14;

&#x20;   double d=12.1544;

&#x20;   printf("\\n%d",a);

&#x20;   printf("\\n%ld",v);

&#x20;   printf("\\n%c",ch);

&#x20;   printf("\\n%f",fl);

&#x20;   printf("\\n%lf",d);

&#x20;   return 0;

}



2]#include <stdio.h>

int main()

{

&#x20;   int i=5;

&#x20;   int a=++i + ++i;

&#x20;   printf("%d",a);

&#x20;   return 0;

}



3]#include <stdio.h>

int main()

{

&#x20;   int i=0,j=0;

&#x20;   if(i++==j++)

&#x20;   printf("%d%d",i--,j--);

&#x20;   else

&#x20;   printf("%d%d",i,j);

&#x20;   return 0;

}

o/p-> 1 1



4]#include <stdio.h>

int main()

{

&#x20;   char str\[8]="if block";

&#x20;   if(str=="if block")

&#x20;   printf("if block executed");

&#x20;   else

&#x20;   printf("else block executed");

&#x20;   return 0;

} 

o/p-> else block executed



5]#include <stdio.h>

int main()

{

&#x20;   char str\[]="\\0";

&#x20;   if(printf("%s,"str))

&#x20;   printf("inside if block");

&#x20;   else

&#x20;   printf("inside else block");

&#x20;   return 0;

}

o/p-> inside else block

\#the printf statement or expression inside if block prints nothing. So the expression return 0 and else block is executed.



6]#include <stdio.h>

int main()

{

&#x20;   char str\[]="ashish \\n";

&#x20;   if(printf("%s",str))

&#x20;   printf("inside if block");

&#x20;   else

&#x20;   printf("inside else block");

&#x20;   return 0;

} 

o/p-> ashish

\#yaha pe input diya h jo if statement m store hua h isliye ashish print hoga



7]#include <stdio.h>

int main()

{

&#x20;   int i=5,j=4;

&#x20;   if(!printf(""))

&#x20;   printf("%d%d",i,j);

&#x20;   else

&#x20;   printf("%d%d",i++,++j);

&#x20;   return 0;

} 

o/p-> 5 4



8]#include <stdio.h>

int main()

{

&#x20;   int i=5,j=0;

&#x20;   if(i--==j)

&#x20;   printf("i=%d",--i);

&#x20;   else

&#x20;   printf("j=%d",++j);

&#x20;   return 0;

}

o/p-> 1

\#as the condition is not satisfied it will jump to else block which contains ++j means pre-increment i.e 0->1 that's why o/p is 1.



9]#include <stdio.h>

int main()

{

&#x20;   int i=5,j=0;

&#x20;   if(i==j)

&#x20;   printf("equal");

&#x20;   else

&#x20;   printf("not equal");

&#x20;   return 0;

}

o/p-> error 

\#else ke pehele if nai h



10]#include <stdio.h>

int main()

{

&#x20;   int i=25;

&#x20;   if(i==25);

&#x20;       i=50;

&#x20;   if(i==25)

&#x20;       i=i+1;

&#x20;   else

&#x20;       i=i+1;

&#x20;   printf("%d"i);

&#x20;   return 0;

} 

o/p-> 51



11]#include <stdio.h>

int main()

{

&#x20;   int i=2

&#x20;   if(i==(1,2))

&#x20;   printf("hello ashish");

&#x20;   else

&#x20;   printf("hello prashant");

&#x20;   return 0;

}

o/p-> hello ashish

\#condition is satisfied as the values in bracket starts with right to left that's why 2=2 so if block  will execute.



12]#include <stdio.h>

int main()

{

&#x20;   int i=5;

&#x20;   if(i==3,4)

&#x20;   printf("hello");

&#x20;   else

&#x20;   printf("hi");

&#x20;   return 0;

} 

o/p-> hello

\#if(expression1==expression2), exp1 is a direct non zero value and exp2 has a, operator acts as a separate expression and returns 1 so the condition is true and if blocks gets executed.



13]#include <stdio.h>

int main()

{

&#x20;   if(sizeof(0))

&#x20;   printf("hi");

&#x20;   else

&#x20;   printf("hello");

&#x20;   return 0;

}

o/p-> hi

\#sizeof means it returns the size of variable, here 0 is integer and its size is 2/4 bytes that means condition is satisfied 



14]#include <stdio.h>

int main()

{

&#x20;   if(sizeof('\\0'))

&#x20;   printf("hi");

&#x20;   else

&#x20;   printf("hello");

&#x20;   return 0;

} 

o/p-> hi

\#as the size of null character is 1 byte. So the condition is true means 1.







