# CSCI124-CH02PEXS
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik
## CH02PE02 Instructions
You are trying to make ASCII art. Write a program that produces the following output:

```
CCCCCCCCC       ++              ++
CC              ++              ++
CC        ++++++++++++++  +++++++++++++++
CC        ++++++++++++++  +++++++++++++++
CC              ++              ++
CCCCCCCCC       ++              ++
```
Note: The letter **C** in the output must be uppercase. There is one column of space between the "C" and the first plus symbol and two columns of space between the two plus symbols.  
### CH02PE02 Test
**Input:** 
none  
**Output:** 
C++ exactly as shown above  
## CH02PE04 Instructions

Consider the following program segment:

```cpp
//include statement(s)
//using namespace statement

int main()
{
//variable declaration

//executable statements

//return statement
}
```

1. Write a C++ statement that includes the `iostream` header file, and allows you to use cin, cout, and endl without the prefix `std::`.
2. Write C++ statements that declare the following variables: `num1`, `num2`, `num3` , and `average` of type **double**.  
3. Write C++ statements that store 75.35 into `num1`, -35.56 into `num2`, and 15.76 into `num3`.
4. Write a C++ statement that stores the average of `num1`, `num2`, and `num3` as the variable `average`.
5. Write C++ statement(s) that output the values of `num1`, `num2`, `num3`, and `average`.  

### CH02PE04 Test
**Input:**  
none  
**Output:**  
num1 = 75.35  
num2 = -35.56  
num3 = 15.76  
average = 18.5167  

## CH02PE06 Instructions
Consider the following program segment:
```cpp
//include statement(s)
//using namespace statement

int main()
{
	//variable declaration

	//executable statements

	//return statement
}
```
1. Write C++ statements that include the `iostream` and `string` header files.
2. Write a C++ statement that allows you to use `cin`, `cout`, and `endl` without the prefix `std::`.
3. Write the C++ statements that declare the following variables: `name` of type `string` and `studyHours` of type `double`.
4. Write the C++ statements that prompts the user for input. Store a string into variable `name` and a `double` value into the `studyHours` variable.
5. Write a C++ statement that outputs the values of `name` and `studyHours` with the appropriate variable value and required text.  

### CH02PE06 Test
**Input:**  
John  
5    
**Output:**  
Hello, John! On Saturday, you need to study 5 hours for the exam.  

## CH02PE10 Instructions
1. Write a program that prompts the user to input five decimal numbers. 
2. Add the five decimal numbers together and convert the sum to the nearest integer, and print the result.
### CH02PE10 Test
**Input:**  
1.2 2.4 -4.6 6.8 8.1  
**Output:** 
The sum of the numbers to the nearest integer = 14

## CH02PE12 Instructions
Write a C++ program that:
1. Prompts the user to input the elapsed time for an event in seconds.
2. Outputs the elapsed time in hours, minutes, and seconds. 

(For example, if the elapsed time is **9,630** seconds, then the output format is **2:40:30**.) 

### CH02PE12 Test 1
**Input:**  
9630  
**Output:**  
The equivalent time in hours:minutes:seconds = 2:40:30  

### CH02PE12 Test 2
**Input:**  
1234567  
**Output:**  
The equivalent time in hours:minutes:seconds = 342:56:7  

## CH02PE14 Instructions
If you buy a 40 GB hard drive, then chances are that the actual storage on the hard drive is not 40 GB. This is due to the fact that, typically, a manufacturer uses 1,000 bytes as the value of 1kilobyte(KB), 1,000 KB as the value of 1 megabyte(MB), 1,000 MB as the value of 1 gigbyte(GB). Therefore, a 40 GB hard drive contains 40,000,000,000 bytes. 

However, in computer memory, as given in *Table 1-1 (Chapter 1)*, 1 KB is equal to 1,024 bytes, and so on. So the actual storage on a 40 GB hard drive is approximately 37.25 GB. (You might like to read the fine print next time you buy a hard drive.)

Write a program that:
1. Prompts the user to enter the size of the hard drive in GB as specified by the manufacturer.You can get this information from the hard drive box.
2. Outputs the actual storage capacity of the hard drive in GB based on the above information.

### CH02PE14 Test
**Input:**  
40  
**Output:**  
Hard drive size = 40 GB  
Actual hard drive storage capacity = 37.2529 GB  

## CH02EX22 Instructions
One metric ton is approximately 2,205 pounds. 

Write a program that prompts the user to input:
1. The amount of rice, in pounds, a bag can hold.

The program outputs:
1. The number of bags needed to store one metric ton of rice.

### CH02PE22 Test
**Input:**  
50  
**Output:**  
The number of bags needed to hold a metric ton of rice is approximately 44  

## CH02PE24 Instructions
A piece of wire is to be bent in the form of a rectangle to put around a picture frame. The length of the picture frame is 1.5 times the width.

Write a program that prompts the user to input:
1. The length of the wire.

The program then outputs:
1. The length and width of the picture frame.
### CH02PE24 Test 1
**Input:**  
12  
**Output:**  
Frame length: 3.6  
Frame width: 2.4  
### CH02PE24 Test 2
**Input:**  
5  
**Output:**   
Frame length: 1.5  
Frame width: 1  