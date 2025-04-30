This is my program

#Importing the time 
import time 

score = 0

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
    score += 1
    print("Correct!")
    print("score: ", score)
else: 
    print("Incorrect. The Correct answer is Peter Jackson")
    print("score: ", score)

#Delay of 2 seconds before the next question
time.sleep(2)

#Question 2 
print()
print("Question 2, Who directed the movie 'Whale Rider'?")
print()
Answer_2 = input("A. Martin Campbell B. Roger Donaldson C. Niki Caro D. Vincent Ward ")

if Answer_2.strip().lower() == "c".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Niki Caro")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 3
print()
print("Question 3, Which 2016 film directed by Taika Waititi centers on the relationship between a troubled boy and his foster uncle in the wilderness of New Zealand? ''?")
print()
Answer_3 = input("A. Jojo Rabbit B. Boy C. Hunt for the wilderpeople  D. What we do in the shadows ")

if Answer_3.strip().lower() == "a".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Jojo Rabbit")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 4
print()
print("Question 4, Which New Zealand director is known for the films Heavenly Creatures (1994) and The Piano (1993)?")
print()
Answer_4 = input("A. Peter Jackson B. Lee Tamahori C. Jane Campion D. Taika Waititi ")

if Answer_4.strip().lower() == "c".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Jane Campion")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 5
print()
print("Question 5, Which New Zealand filmmaker is known for his work on the Fast and Furious franchise, specifically directing Furious 7?")
print()
Answer_5 = input("A. James Wan B. Peter Jackson C. Geoff Murphy  D. Vincent Ward ")

if Answer_5.strip().lower() == "a".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is James Wan")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 6
print()
print("Question 6, Who directed the 2005 film King Kong, a remake of the 1933 classic, filmed in New Zealand?")
print()
Answer_6 = input("A. James Wan B. Peter Jackson C. Geoff Murphy  D. Lee Tamahori ")

if Answer_6.strip().lower() == "b".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Peter Jackson")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 7
print()
print("Question 7, Who directed The Piano, which won three Academy Awards in 1994?")
print()
Answer_7 = input("A. James Wan B. Jane Campion C. Roger Donaldson D. Lee Tamahori ")

if Answer_7.strip().lower() == "b".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Jane Campion")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 8
print()
print("Question 8, Which director is best known for Once Were Warriors?")
print()
Answer_8 = input("A. James Wan B. Jane Campion C. Roger Donaldson D. Lee Tamahori ")

if Answer_8.strip().lower() == "d".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Lee Tamahori")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 9
print()
print("Question 9, What genre is What We Do in the Shadows?")
print()
Answer_9 = input("A. Action B. Romantic Drama C. Comedy/Horror D. Documentary ")

if Answer_9.strip().lower() == "c".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Comedy/Horror")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 10
print()
print("Question 10,In Hunt for the Wilderpeople, who plays the grumpy uncle 'Hec'?")
print()
Answer_10 = input("A. Sam Neill B. Taika Waititi C. Julian Dennison D. Cliff Curtis ")

if Answer_10.strip().lower() == "a".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Sam Neill")
    print("score: ", score)
    
    
#Final Message
print("")
if score <= 1:
    print("Your total score is:", score, "- You Suck!")
elif score == 2:
    print("Your total score is:", score, "- You did ok.")
elif score == 3:
    print("Your total score is:", score, "- Your getting there")
elif score == 4:
    print("Your total score is:", score, "- Almost %50 keep going!")
elif score == 5:
    print("Your total score is:", score, "- %50! Your halfway there")
elif score == 6:
    print("Your total score is:", score, "- Your on fire! Just a few more to go!")
elif score == 7:
    print("Yout total score is:", score, "- So close! You're almost there!")
elif score == 8:
    print("Your total score is:", score, "- Excellent work! Two more and you've nailed it!")
elif score == 9:
    print("Your total score is:", score, "- Almost perfect! Just one more for a perfect score!")
elif score == 10:
    print("Your total score is:", score, "- Perfect! You nailed it! Well done!")



UPDATED VERSION:
#Importing the time 
import time 

#Importing the score
score = 0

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

#Boundary Test - Valid Input
while Answer_1 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_1 = input("A. Jane Campion B. Peter Jackson C. Andrew Adamson D. Russell Crowe ").strip().lower()

if Answer_1.strip().lower() == "b".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else: 
    print("Incorrect. The Correct answer is Peter Jackson")
    print("score: ", score)

#Delay of 2 seconds before the next question
time.sleep(2)

#Question 2 
print()
print("Question 2, Who directed the movie 'Whale Rider'?")
print()
Answer_2 = input("A. Martin Campbell B. Roger Donaldson C. Niki Caro D. Vincent Ward ")

#Boundary Test - Valid Input
while Answer_2 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_2 = input("A. Martin Campbell B. Roger Donaldson C. Niki Caro D. Vincent Ward ").strip().lower()

if Answer_2.strip().lower() == "c".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Niki Caro")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 3
print()
print("Question 3, Which 2016 film directed by Taika Waititi centers on the relationship between a troubled boy and his foster uncle in the wilderness of New Zealand? ''?")
print()
Answer_3 = input("A. Jojo Rabbit B. Boy C. Hunt for the wilderpeople  D. What we do in the shadows ")

#Boundary Test - Valid Input
while Answer_3 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_3 = input("A. Jojo Rabbit B. Boy C. Hunt for the wilderpeople D. What we do in the shadows ").strip().lower()

if Answer_3.strip().lower() == "a".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Jojo Rabbit")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 4
print()
print("Question 4, Which New Zealand director is known for the films Heavenly Creatures (1994) and The Piano (1993)?")
print()
Answer_4 = input("A. Peter Jackson B. Lee Tamahori C. Jane Campion D. Taika Waititi ")

#Boundary Test - Valid Input
while Answer_4 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_4 = input("A. Peter Jackson B. Lee Tamahori C. Jane Campion D. Taika Waititi ").strip().lower()

if Answer_4.strip().lower() == "c".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Jane Campion")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 5
print()
print("Question 5, Which New Zealand filmmaker is known for his work on the Fast and Furious franchise, specifically directing Furious 7?")
print()
Answer_5 = input("A. James Wan B. Peter Jackson C. Geoff Murphy  D. Vincent Ward ")

#Boundary Test - Valid Input
while Answer_5 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_5 = input("A. James Wan B. Peter Jackson C. Geoff Murphy D. Vincent Ward ").strip().lower()

if Answer_5.strip().lower() == "a".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is James Wan")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 6
print()
print("Question 6, Who directed the 2005 film King Kong, a remake of the 1933 classic, filmed in New Zealand?")
print()
Answer_6 = input("A. James Wan B. Peter Jackson C. Taika Waititi  D. Lee Tamahori ")

#Boundary Test - Valid Input
while Answer_6 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_6 = input("A. James Wan B. Peter Jackson C. Taika Waititi D. Lee Tamahori ").strip().lower()

if Answer_6.strip().lower() == "b".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Peter Jackson")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 7
print()
print("Question 7, Who directed The Piano, which won three Academy Awards in 1994?")
print()
Answer_7 = input("A. James Wan B. Jane Campion C. Roger Donaldson D. Lee Tamahori ")

#Boundary Test - Valid Input
while Answer_7 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_7 = input("A. James Wan B. Jane Campion C. Roger Donaldson D. Lee Tamaori ").strip().lower()

if Answer_7.strip().lower() == "b".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Jane Campion")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 8
print()
print("Question 8, Which director is best known for Once Were Warriors?")
print()
Answer_8 = input("A. James Wan B. Peter Jackson C. Roger Donaldson D. Lee Tamahori ")

#Boundary Test - Valid Input
while Answer_8 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_8 = input("A. James Wan B. Peter Jackson C. Roger Donaldson D. Lee Tamahori ").strip().lower()

if Answer_8.strip().lower() == "d".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Lee Tamahori")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 9
print()
print("Question 9, What genre is What We Do in the Shadows?")
print()
Answer_9 = input("A. Action B. Romantic Drama C. Comedy/Horror D. Documentary ")

#Boundary Test - Valid Input
while Answer_9 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_9 = input("A. Action B. Romantic Drama C. Comedy/Horror D. Documentary ").strip().lower()

if Answer_9.strip().lower() == "c".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Comedy/Horror")
    print("score: ", score)
    
#Delay of 2 seconds before the next question
time.sleep(2)
    
#Question 10
print()
print("Question 10,In Hunt for the Wilderpeople, who plays the grumpy uncle 'Hec'?")
print()
Answer_10 = input("A. Sam Neill B. Taika Waititi C. Julian Dennison D. Cliff Curtis ")

#Boundary Test - Valid Input
while Answer_10 not in ['a', 'b', 'c', 'd']:
    print()
    print("Invalid input. Please enter A, B, C, or D.")
    print()
    Answer_10 = input("A. Sam Neill B. Taika Waititi C. Julian Dennison D. Cliff Curtis ").strip().lower()

if Answer_10.strip().lower() == "a".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Sam Neill")
    print("score: ", score)
    
    
#Final Message
print("")
if score <= 1:
    print("Your total score is:", score, "- You Suck!")
elif score == 2:
    print("Your total score is:", score, "- You did ok.")
elif score == 3:
    print("Your total score is:", score, "- Your getting there")
elif score == 4:
    print("Your total score is:", score, "- Almost %50, keep going!")
elif score == 5:
    print("Your total score is:", score, "- %50! Your halfway there")
elif score == 6:
    print("Your total score is:", score, "- Your on fire! Just a few more to go!")
elif score == 7:
    print("Yout total score is:", score, "- So close! You're almost there!")
elif score == 8:
    print("Your total score is:", score, "- Excellent work! Two more and you've nailed it!")
elif score == 9:
    print("Your total score is:", score, "- Almost perfect! Just one more for a perfect score!")
elif score == 10:
    print("Your total score is:", score, "- Perfect! You nailed it! Well done!")