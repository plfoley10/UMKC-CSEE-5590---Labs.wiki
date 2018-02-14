Author: Patricia Foley

Objective: This report describes the solutions to four different problems for lab 2. The first solution prompts the user to enter a minimum and maximum value the user wants to spend on a book and outputs the books available in that range. The second solution prompts the user to select 4 different options when dealing with a contact list that is n contacts long. Based on the user selection determines if the contact is displayed based on name or number, if the contact is edited and either the name, number, or email is changed, and finally if the contact list is closed. The third solution deals with create 5 different classes and demonstrating characteristics of classes. The fourth solution generates a random set of integers 0 to 20 and determines which number(s) has the highest frequency. 

Features: The source codes utilize lists, sets, dictionaries, numpy, and classes. Functions used are get(), values(), item(), len(), hasattr(), input(), print(), append(), bincount(), random.randint(), argmax(), etc. In addition if, for and while loops were also utilized.

Configuration:

Question 1: Check a password to make sure it meets the following requirements: a length of 6-16 characters, at least one number, at least one character [$@!*], and at least one lowercase letter and one uppercase letter. Loops should be used to solve the problem.

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Source/Question%201%20-%20Password%20Check.py

Question 2: Create a function that asks for a user to enter a sentence and then displays the middle word(s), the longest word, and reverse each word in the sentence.

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Source/Question%202%20-%20Displaying%20Words.py

Question 3: Determine which sets of 3 numbers sums to zero if given a list of random numbers. The total of random numbers can vary.

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Source/Question%203%20-%20Triplet%20Sum%20of%20Zero.py

Question 4: There are two different classes with a list of students in each class. Determine which student(s) are in both classes and which students are not in both classes. Display the result.

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Source/Question%204%20-%20Class%20List.py

Input/output (screenshots):

Question 1:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%201/Question%201%20-%20Password%20Check%20Screenshot%204.JPG

Question 2:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%202/Question%202%20-%20Password%20Check%20Screenshot%203.JPG

Question 3:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%203/Question%203%20-%20Password%20Check%20Screenshot%203.JPG

Question 4:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%204/Question%204%20-%20Password%20Check%20Screenshot%203.JPG

Explain the implementation including code snippet:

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

Explain about the deployment:

The programs are written in python. To be able to use the programs the user will need to have python 3. After installing the program three of the four programs will require user inputs.

Limitation:

For Question 1 the special characters is limited to a select few. The characters are $, @, !, or *.If the user does not read the instruction thoroughly this could confuse the user.

For Question 2 the program does not check for valid sentence. For example a user can enter all numbers and the program will still work. However, that is not what the program was intended to search for the longest word, the middle word, and reverse the sentence.

For Question 3 the program does not prompt a user to enter numbers. The numbers can be changed but must be changed in the program.

For Question 4 the program prompts the user to enter a name of the student and then asks the user if there are more students. The program will only ask for additional student names if the user enters "yes." If there was a typo the program will not recognize the mistake and will not allow for additional student names to be entered for that particular class.