**Author:** Patricia Foley

**Objective:** This report describes the four different solutions. The first solution checks a password to make sure it complies with the requirements, the second solution displays the middle word, the longest word, and reverses a sentence, the third solution takes a list of numbers and determines various 3 numbers that sum to zero, and the final solution determines which students are in the same class and which students are only in one class.


**Features:** The source codes utilizes lists and functions related to lists such as len(), append(), isdigit(), isupper(), split(), etc. In addition if loops and the functions input() and print() were also utilized.



**Configuration:** 
Question 1: For any web application login, the user password need to be validated against database rules. For My UMKC web application following are the criteria for valid password:


        a)  The password length should be in range 6-16 characters
        b)  Should have atleast one number
        c)  Should have atleast  one special character in [$@!*]
        d)  Should have atleast  one lowercase and atleast  one uppercase character

Use loops to write a python program for the above scenario.

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Source/Question%201%20-%20Password%20Check.py


Question 2: Write a Python function that accepts a sentence of words from user and display the following:


        a)  Middle word
        b)  Longest word in the sentence
        c)  Reverse all the words in sentence

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Source/Question%202%20-%20Displaying%20Words.py

Question 3: Given a list of n number, write a Python program to find triplets in the list which gives the sum of zero.

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Source/Question%203%20-%20Triplet%20Sum%20of%20Zero.py

Question 4: Consider the following scenario. You have a list of students who are attending class “Python” and another list of students who are attending class “Web Application”. Find the list of students who are attending both the classes. Also find the list of students who are not common in both the classes. Print it.

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Source/Question%204%20-%20Class%20List.py

**Input/output (screenshots):**

Question 1:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%201/Question%201%20-%20Password%20Check%20Screenshot%204.JPG

Question 2:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%202/Question%202%20-%20Password%20Check%20Screenshot%203.JPG

Question 3:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%203/Question%203%20-%20Password%20Check%20Screenshot%203.JPG

Question 4:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%204/Question%204%20-%20Password%20Check%20Screenshot%203.JPG

**Explain the implementation including code snippet:**

Question 1: To be able to check if the password meets all requirements, nested if loops were used. In this program the if the password meets the requirement the statement is "true" which allows the program to continue to the next step. The following is an example of one of the if statements utilized:

if CheckForNumber(password) == True:

If the result is false the user is prompted to enter the password again.

Question 2: There are three portions of the program. The first portion determines the number of words in a sentence by using the length function for a list. The following is an example of using the length function:

numberofelements = len(SentenceList)

The number of words is then divided by 2 to determine the middle. After this process an if statement is used to determine what the middle word is. If the sentence has 2 or less word than all words are displayed, if the sentence has an odd number than there is only one middle word, and if the sentence has an even number of words than two words are displayed.

The second part of the code determines the longest word in the sentence. To do this the program finds the length of each individual word. If the word length is longer than the previous word, the list that stores the longest word(s) is updated with the current word. However, if the length is the same then the current word is added to the end of the list. To add the word to the end of the list the follow code was used:

longwords.append(s)

Question 3:This program looks for groups of 3 numbers that sum to zero. To do this while loops were implemented. This allows the program to cycle while change one element at a time. The following is an example of a while loop used:

while x < (length -(numbingroup-1)):

To select the 3 different numbers. The first is selected and held till all possible variations of the second and third number are determined. The second number is held till all possible variations of the third number are selected. Once all three numbers are determined, the numbers are added together. If the sum is equal to zero the set of numbers are saved to a list. 

Question 4: The code determines if a student is attending two classes or is only attending one. To do this an if loop was used with following statement:

if (PythonClassList[i] in WebAppClassList) == True:

If the outcome of the above code is true then the student attends both classes. Therefore, the student's name is saved in a list. If the outcome is false then the student only attends a single class. Therefore, the student's name is saved to a different list. The if loop needs to be implemented twice to make sure if a student only attends the second class then their name will be added to the second list. 

**Explain about the deployment:**

The programs are written in python. To be able to use the programs the user will need to have python 3. After installing the program three of the four programs will require user inputs. 

**Limitation:**

For Question 1 the special characters is limited to a select few. The characters are $, @, !, or *.If the user does not read the instruction thoroughly this could confuse the user.

For Question 2 the program does not check for valid sentence. For example a user can enter all numbers and the program will still work. However, that is not what the program was intended to search for the longest word, the middle word, and reverse the sentence.

For Question 3 the program does not prompt a user to enter numbers. The numbers can be changed but must be changed in the program.

For Question 4 the program prompts the user to enter a name of the student and then asks the user if there are more students. The program will only ask for additional student names if the user enters "yes." If there was a typo the program will not recognize the mistake and will not allow for additional student names to be entered for that particular class. 