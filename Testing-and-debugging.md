User inputs a letter. Computer asks for letters to be A B C D | Multiple choice boundary test | 1.input ‘e’ 2.input ‘b’ | 1.program shows invalid input 2. program shows valid input | 1. Pass 2. Invalid input, please enter A B C D

After user enters answer to question, the program then goes into a countdown and delays before progressing into the next question | Testing import time (Time Sleep) | I enter an input and expect to see a delay | I expect to see a delay in the program before proceeding to the next question | Fail

When the user gets a question correct or incorrect if it corrects the score will be added by +1 If incorrect the score will stay the same | Scoring number | I tested by inputting either a correct or incorrect if correct then score +1 if incorrect then no change | If user gets it correct print score = 1 which means +1, if user get it incorrect print incorrect no score added | Pass

Test if all the 10 questions go without any problems | Question boundary 1-10 | Make sure all 10 questions go clean without any problems without any failures | It is expected to go through all 10 questions without any  problem | Pass
-- | -- | -- | -- | --
User inputs uppercase answers or lowercase answers | Ensure both “B” and “b” are treated the exact same | Enter “B” or “b” for a correct answer | Accepts input and scores correctly | Pass


