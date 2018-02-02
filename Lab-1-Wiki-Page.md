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

def PasswordRequirements ():
    # This function explains the requirements for the password.
    print ("Password requirements are the following:",
           "1)The password length should have a range of 6-16 characters.",
           "2)Should have at least one number.",
           "3)Should have one of the follow special characters: $, @, !, or *",
           "4)Should have one lowercase and one uppercase character", sep="\n")

def EnterPassword ():
    # This function asks the user to enter a password.
    global password
    password = input('Enter Password Here:')

def CheckPasswordLength ():
    # This fuction determines the length of the password.
    global length
    length = len(password)

def CheckForNumber(s):
    # This function checks that there is at least one number in the password.
    return any(i.isdigit() for i in s)

def CheckForCharacter (s):
    # This function checks to see that the password contains at least one special character.
    chars = set('[$@!*]')
    return any((c in chars) for c in s)

def CheckForCase (s):
    # This function checks to see that there is at least one upper case and one lower case letter in the password.
    return s.isupper()

# State the password requirements
PasswordRequirements ()

i = 0
while i < 1:
    # User enters password.
    EnterPassword()
    # Determine the length of the password
    CheckPasswordLength()
    # If the length is between 6 to 16 then check the next requirement.
    if ( 6 <= length <= 16):
        # If the password has at least one number then check the next requirement.
        if CheckForNumber(password) == True:
            # If the password has at least one special character then check the next requirement.
            if CheckForCharacter(password) == True:
                # If the password has at least one upper case and one lower case then check the next requirement.
                if (CheckForCase(password) != True):
                    i = 1
                # If the length isn't between 6 to 16 then tell the user the password doesn't meet the length req.
                else:
                    print("Password does not contain one lowercase and one uppercase character.",
                          "The password must have one lowercase and one uppercase character.", sep="\n")
            # If the password doesn't contain a special character then tell the user.
            else:
                print("Password does not contain a special character.",
                      "The password must have one of the follow special characters: $, @, !, or *.", sep="\n")
        # If the password doesn't have at least one number then tell the user.
        else:
            print("Password does not contain a number.",
                  "The password must contain at least one number.", sep="\n")
    # If the length isn't between 6 to 16 then tell the user the password doesn't meet the length requirements.
    else:
        print("Password does not meet length requirements.",
              "The password length should have a range of 6-16 characters.", sep="\n")


Question 2: Write a Python function that accepts a sentence of words from user and display the following:


        a)  Middle word
        b)  Longest word in the sentence
        c)  Reverse all the words in sentence

Question 3: Given a list of n number, write a Python program to find triplets in the list which gives the sum of zero.

Question 4: Consider the following scenario. You have a list of students who are attending class “Python” and another list of students who are attending class “Web Application”. Find the list of students who are attending both the classes. Also find the list of students who are not common in both the classes. Print it.

**Input/output (screenshots):**

Question 1:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%201/Question%201%20-%20Password%20Check%20Screenshot%204.JPG

Question 2:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%202/Question%202%20-%20Password%20Check%20Screenshot%203.JPG

Question 3:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%203/Question%203%20-%20Password%20Check%20Screenshot%203.JPG

Question 4:

https://github.com/plfoley10/UMKC-CSEE-5590---Labs/blob/master/Lab1/Documentation/Question%204/Question%204%20-%20Password%20Check%20Screenshot%203.JPG

**Explain the implementation including code snippet**


**Explain about the deployment**


**Limitation**