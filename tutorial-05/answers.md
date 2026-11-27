# Tutorial 05 — Answers
TIANG XIN YUAN 24082911

### Question 1
Write statements for each of the following

#### a. Declare an array that used to store 12 floating point numbers.
``` 
float[] pointNum = new float [12];
```
#### b. Initialize an array that used to store the value of A to E.
``` 
char[] letters = {'A', 'B', 'C', 'D', 'E'};
```
#### c. Declare an array that used to store 100 students name.
``` 
String[] name = new String[100];
```
#### d. Declare an array for a table with 6 rows 2 columns that used to store integer value.
``` 
int[][] num = new int[6][2];
```
#### e. Initialize an array with the following value:
```
int[][] num = {
                {6 , 9},
                {2 , 5},
                {4 , 6},
                };
```
#### f. After initialize the array, modify the value of the above array to
```
num[1][1] = 4;
num[0][2] = 3;
num[2][1] = 7;
```
#### g. Display all the values of an array name contact in separate lines.
```
for (int i = 0; i < contact/length; i++){
    System.out.println(contact[i]);
```

### Question 2
Correct the error for the following statements.

#### a.
``` 
error: 
String[] code = {'AAA', 'AAB', 'AAC', 'AAD'};

corrected:
String[] code = {"AAA", "AAB", "AAC", "AAD"};
```
#### b.
```
error:
int[] num = new num[10];
for(int k=0; k<=num.length(); k++)
sum+=num;

corrected:
int[] num = new num[10];
for(int k = 0; k < num.length; k++){
    sum += num[k];
    }
```
#### c. 
```
error: 
int [][]t = new int[3][];
t[1][2] = 5;

corrected: 
int[][] t = new int[3][];
t[1] = new int [3];
t[1][2] = 5;
```
#### d.
``` 
error:
int i=4;
int []score = new int[5];
score [1] = 78;
score[++i] = 100;

corrected:
int i = 4;
int[] score[] = new int[5];
score [1] = 78;
score [i] = 100;
```

### Question 3
Determine the values of each element of array marks. Assume the array was declared as:

        int[] marks = new int[5];
        int i = 0, j = 1;
        marks[i] = 12;
        marks[j] = marks[i] + 19;
        marks[j-1] = marks[j] * marks [j];
        marks[j*3] = marks[i+1];
        marks[++j] = marks[i]%5;
        marks[2*j] = marks[j-1];

``` 
marks = {961, 31, 1, 31, 31}
```

### 4. 
Write the statements that display the number of occurrence of the word "the" (case 
sensitive) in a string array name sentence.
```
int count = 0;

for (int i = 0; i < sentence.length; i++){
    String[] words = sentence[i],split("\\W+");
    
    for (int j = 0; j < words.length; j++){
        if (words[j].equals("the")){
            count++;
            }
        }
    }
     
```

### Question 5
Write the statements that display the string array name sentence in reverse order.
Each string element must be displayed in reverse order as well.
``` 
for (int i = sentence.length - 1; i >= 0; i--) {

    for (int j = sentence[i].length() - 1; j >= 0; j--) {

        System.out.print(sentence[i].charAt(j));
    }

    System.out.println();
}

```

### Question 6
Write the statements that generate 1 random integer within 0 – 255. Convert the 
number to binary and store the bit into an 8 bit array. Then, display the binary
number.
``` 
Random num = new Random();
int number = random.nextInt(256);

int[] binary = new int[8];

for (int i = 7; i >=0; i--){
    binary[i] = number % 2;
    
    number = number /2;
    }
    
for (int i = 0; i < binary.length; i++){
    System.out.print(binary[i]);
    }
```
