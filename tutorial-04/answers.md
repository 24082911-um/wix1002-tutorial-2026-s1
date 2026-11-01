# Tutorial 04 — Answers
TIANG XIN YUAN 24082911

### Question 1
Write statements for each of the following

#### a. Find the largest integer n so that n3 is less than 2000.

```

int n = 1;

while((n * n * n) < 2000){
    n++
}

System.out.print("Largest n =" + (n-1)
```

#### b. Display the square number of the first twelve integers starting from 1.

``` 
for (int n = 1; n <= 12; n++){
    System.out.println(n*n);
}
```
#### c. Display a 4-by-5 matrix using random number within 0 to 100.
``` 
for (int row = 1; row <= 4, row++){
    for (int col=5; col <= 5, col++){
        System.out.println("%4d, random.nextInt(101));
    }
    System.out.println();
```
#### d. Compute the sum of numbers from 1 to a given number
``` 
int num; 

Scanner input = new Scanner(System.in);

System.out.print("Enter a number: ");
int num = input.nextInt();

int sum = 0

for (int i = 1; i <= num, i++);
    sum += i;
}

System.out.println("Sum =" + sum);


```
#### e. Compute the sum of the series: 1/25+2/24+3/23 … + 25/1 in two decimal places
``` 
for (int n = 1; n <= 25; n++){
    sum += (double) n/(26-n));
}
```

### Question 2 
Correct the error for the following statements.
#### a.
``` 
error:
for (x = 10; x > 0; x++)
sum += x;

corrected:
for (x = 10; x > 0; x++){
    sum += x;
}

```

#### b.
``` 
error: 
do
 x += 2;
 y += x;
 System.out.println(x + " and " + y);
while (x < 100)

corrected:  
do{
    x += 2;
    y += x;
    System.out.println(x + " and " + y);
}
while (x < 100)
```

#### c.
``` 
error:
for ( x==1, y==20; x < y, x++, y-=2);
 System.out.println(x & " " & y);

corrected: 
for ( x=1, y=20; x < y, x++, y-=2){
    System.out.println(x + " " + y);
}
```

#### d. 
``` 
error:
i =1;
while(i<10) {
 if (i==10)
 System.out.println("Program End");
}

corrected:
i = 1:
while (i<10) {
    if (i==10){
        System.out.println("Program End");
    }
}

```

### Question 3
Write the statements that display the first ten values of the Fibonacci sequence. Given
the formula f1 = 1, f2 =1, fn = fn-1 + fn-2.

``` 
first = 1, second = 1;

System.out.print(first + " " + second);

for( i=3, i <= 10; i++){
    int next = first + second;
    System.out.print(next + " ");
    first = second;
    second = next;
    }

```

### Question 4
Write the statements that display the string in reverse order. (use String.length() to get the length of the string)
``` 
Scanner input = new Scanner (System.in);

System.out.print("Enter a word: ");
String word = input.nextLine();

for (int i = word.length() - 1; i >= 0; i--) {
    System.out.print(word.charAt(i));
}

```