score = 0

import answer
while True:
    answer = input(question 1 a (a/b/c/d)).lower()
    if answer in ['a', 'b', 'c', 'd']:
        break
    print("Invalid")
    
    if Answer_2.strip().lower() == "c".lower():
    score += 1
    print("Correct!")
    print("score: ", score)
else:
    print("Incorrect. The Correct answer is Niki Caro")
    print("score: ", score)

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