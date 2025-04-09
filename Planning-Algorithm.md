This is my code so far

#Importing the time 
import time 

#Introduction
print("Welcome to my quiz about movie/ movie directors in NZ")
print("You will be asked 10 questions")

#Delay of 2 seconds before next question
time.sleep(2)

# Question 1
print()
print("Question 1, Who directed 'Lord of the rings?'")
print()
Answer_1 = input("A. Jane Campion B. Peter Jackson C. Andrew Adamson D. Russell Crowe ")

if Answer_1.strip().lower() == "b".lower():
    print("Correct!")
else: 
    print("Incorrect. The Correct answer is Peter Jackson")
 

#Delay of 2 seconds before the next question
time.sleep(2)

#Question 2 
print()
print("Question 2, Who directed the movie 'Whale Rider'?")
print()
Answer_2 = input("A. Martin Campbell B. Roger Donaldson C. Niki Caro D. Vincent Ward ")

if Answer_2.strip().lower() == "c".lower():
    print("Correct!")
else:
    print("Incorrect. The Correct answer is Niki Caro")
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 3
print()
print("Question 3, Which 2016 film directed by Taika Waititi centers on the relationship between a troubled boy and his foster uncle in the wilderness of New Zealand? ''?")
print()
Answer_3 = input("A. Jojo Rabbit B. Boy C. Hunt for the wilderpeople  D. What we do in the shadows ")

if Answer_3.strip().lower() == "a".lower():
    print("Correct!")
else:
    print("Incorrect. The Correct answer is Jojo Rabbit")
    
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 4
print()
print("Question 4, Which New Zealand director is known for the films Heavenly Creatures (1994) and The Piano (1993)?")
print()
Answer_4 = input("A. Peter Jackson B. Lee Tamahori C. Jane Campion D. Taika Waititi ")

if Answer_4.strip().lower() == "c".lower():
    print("Correct!")
else:
    print("Incorrect. The Correct answer is Jane Campion")
    
    
    #Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 5
print()
print("Question 5, Which New Zealand filmmaker is known for his work on the Fast and Furious franchise, specifically directing Furious 7?")
print()
Answer_5 = input("A. James Wan B. Peter Jackson C. Geoff Murphy  D. Vincent Ward ")

if Answer_5.strip().lower() == "a".lower():
    print("Correct!")
else:
    print("Incorrect. The Correct answer is James Wan")