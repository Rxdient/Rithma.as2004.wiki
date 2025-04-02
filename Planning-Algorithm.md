This is my code so far

print("Welcome to my quiz about movie directors in NZ")
print("You will be asked 10 questions")

print("Question 1, Who directed 'Lord of the rings?'")
Answer_1 = input("A. Jane Campion B. Peter Jackson C. Andrew Adamson ")

# Make the question
if Answer_1.strip().lower() == "peter jackson".lower():
    print("Correct!")
else:
    print("Incorrect. The correct answer is Peter Jackson.")