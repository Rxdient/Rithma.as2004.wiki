#Importing time
import time

def run_quiz():
    #Importing Score
    score = 0

    # List of questions
    questions = [
        {
            "text": "Who directed 'Lord of the Rings'?",
            "options": "A. Jane Campion B. Peter Jackson C. Andrew Adamson D. Russell Crowe",
            "answer": "b",
            "correct": "Peter Jackson"
        },
        {
            "text": "Who directed the movie 'Whale Rider'?",
            "options": "A. Martin Campbell B. Roger Donaldson C. Niki Caro D. Vincent Ward",
            "answer": "c",
            "correct": "Niki Caro"
        },
        {
            "text": "Which 2016 film directed by Taika Waititi centers on the relationship between a troubled boy and his foster uncle in the wilderness of New Zealand?",
            "options": "A. Jojo Rabbit B. Boy C. Hunt for the wilderpeople D. What we do in the shadows",
            "answer": "c",
            "correct": "Hunt for the Wilderpeople"
        },
        {
            "text": "Which New Zealand director is known for the films Heavenly Creatures (1994) and The Piano (1993)?",
            "options": "A. Peter Jackson B. Lee Tamahori C. Jane Campion D. Taika Waititi",
            "answer": "c",
            "correct": "Jane Campion"
        },
        {
            "text": "Which New Zealand filmmaker is known for his work on the Fast and Furious franchise, specifically directing Furious 7?",
            "options": "A. James Wan B. Peter Jackson C. Geoff Murphy D. Vincent Ward",
            "answer": "a",
            "correct": "James Wan"
        },
        {
            "text": "Who directed the 2005 film King Kong, a remake of the 1933 classic, filmed in New Zealand?",
            "options": "A. James Wan B. Peter Jackson C. Taika Waititi D. Lee Tamahori",
            "answer": "b",
            "correct": "Peter Jackson"
        },
        {
            "text": "Who directed The Piano, which won three Academy Awards in 1994?",
            "options": "A. James Wan B. Jane Campion C. Roger Donaldson D. Lee Tamahori",
            "answer": "b",
            "correct": "Jane Campion"
        },
        {
            "text": "Which director is best known for Once Were Warriors?",
            "options": "A. James Wan B. Peter Jackson C. Roger Donaldson D. Lee Tamahori",
            "answer": "d",
            "correct": "Lee Tamahori"
        },
        {
            "text": "What genre is What We Do in the Shadows?",
            "options": "A. Action B. Romantic Drama C. Comedy/Horror D. Documentary",
            "answer": "c",
            "correct": "Comedy/Horror"
        },
        {
            "text": "In Hunt for the Wilderpeople, who plays the grumpy uncle 'Hec'?",
            "options": "A. Sam Neill B. Taika Waititi C. Julian Dennison D. Cliff Curtis",
            "answer": "a",
            "correct": "Sam Neill"
        }
    ]

    # Start
    print("Welcome to my quiz about movie/ movie directors in NZ")
    print("You will be asked 10 questions")
    time.sleep(2)

    # Question 1
    print("\nQuestion 1,", questions[0]["text"])
    Answer_1 = input(questions[0]["options"] + " ").strip().lower()
    while Answer_1 not in ['a', 'b', 'c', 'd']:
        Answer_1 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_1 == questions[0]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[0]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 2
    print("\nQuestion 2,", questions[1]["text"])
    Answer_2 = input(questions[1]["options"] + " ").strip().lower()
    while Answer_2 not in ['a', 'b', 'c', 'd']:
        Answer_2 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_2 == questions[1]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[1]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 3
    print("\nQuestion 3,", questions[2]["text"])
    Answer_3 = input(questions[2]["options"] + " ").strip().lower()
    while Answer_3 not in ['a', 'b', 'c', 'd']:
        Answer_3 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_3 == questions[2]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[2]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 4
    print("\nQuestion 4,", questions[3]["text"])
    Answer_4 = input(questions[3]["options"] + " ").strip().lower()
    while Answer_4 not in ['a', 'b', 'c', 'd']:
        Answer_4 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_4 == questions[3]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[3]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 5
    print("\nQuestion 5,", questions[4]["text"])
    Answer_5 = input(questions[4]["options"] + " ").strip().lower()
    while Answer_5 not in ['a', 'b', 'c', 'd']:
        Answer_5 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_5 == questions[4]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[4]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 6
    print("\nQuestion 6,", questions[5]["text"])
    Answer_6 = input(questions[5]["options"] + " ").strip().lower()
    while Answer_6 not in ['a', 'b', 'c', 'd']:
        Answer_6 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_6 == questions[5]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[5]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 7
    print("\nQuestion 7,", questions[6]["text"])
    Answer_7 = input(questions[6]["options"] + " ").strip().lower()
    while Answer_7 not in ['a', 'b', 'c', 'd']:
        Answer_7 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_7 == questions[6]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[6]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 8
    print("\nQuestion 8,", questions[7]["text"])
    Answer_8 = input(questions[7]["options"] + " ").strip().lower()
    while Answer_8 not in ['a', 'b', 'c', 'd']:
        Answer_8 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_8 == questions[7]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[7]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 9
    print("\nQuestion 9,", questions[8]["text"])
    Answer_9 = input(questions[8]["options"] + " ").strip().lower()
    while Answer_9 not in ['a', 'b', 'c', 'd']:
        Answer_9 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_9 == questions[8]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[8]["correct"])
    print("score:", score)
    time.sleep(2)

    # Question 10
    print("\nQuestion 10,", questions[9]["text"])
    Answer_10 = input(questions[9]["options"] + " ").strip().lower()
    while Answer_10 not in ['a', 'b', 'c', 'd']:
        Answer_10 = input("Invalid input. Please enter A, B, C, or D: ").strip().lower()
    if Answer_10 == questions[9]["answer"]:
        score += 1
        print("Correct!")
    else:
        print("Incorrect. The Correct answer is", questions[9]["correct"])
    print("score:", score)
    time.sleep(2)

    # Final Message
    print("")
    if score <= 1:
        print("Your total score is:", score, "- You Suck!")
    elif score == 2:
        print("Your total score is:", score, "- You did ok.")
    elif score == 3:
        print("Your total score is:", score, "- You're getting there")
    elif score == 4:
        print("Your total score is:", score, "- Almost 50%, keep going!")
    elif score == 5:
        print("Your total score is:", score, "- 50%! You're halfway there")
    elif score == 6:
        print("Your total score is:", score, "- You're on fire! Just a few more to go!")
    elif score == 7:
        print("Your total score is:", score, "- So close! You're almost there!")
    elif score == 8:
        print("Your total score is:", score, "- Excellent work! Two more and you've nailed it!")
    elif score == 9:
        print("Your total score is:", score, "- Almost perfect! Just one more for a perfect score!")
    elif score == 10:
        print("Your total score is:", score, "- Perfect! You nailed it! Well done!")

# Retry loop
while True:
    run_quiz()
    retry = input("\nDo you want to try the quiz again? (yes/no): ").strip().lower()
    if retry != "yes":
        print("Thanks for playing! Goodbye!")
        break
