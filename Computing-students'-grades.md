This page is meant to clarify how various components of the students' grade are computed.

# Computing the participation grade

For a given quiz with Q questions, with A_q alternatives per question q, we have a total of A = sum for all q of A_q alternatives available to the student.
Each of these alternatives will be shown, during step2, along with a variable number of justifications J_a for alternative a, with the total number of such justifications being J = sum for all a of J_a.

Limiting Factor: LF = parameter set by the instructor as a percentage representing the number of likes desired from each users to consider that they have participated fully. 

Maximum Likes available to give: MaxLikes = J 

Participation Threshold: PT = LF * MaxLikes

If a student provides a number of likes in the range [ PT * .8 : PT ] - change: [ round(PT * .8) : PT ] - they get full participation credit.




# Computing the justifications grade

First, we compute the score for each student s, in a given quiz:

score = For all other students k:  Likes(k,s) * min( PT / likes(k) , 1 )

where: 
- Likes(k,s) is the number of likes given by student k to one of student s justifications (in this quiz) - change: Likes(k,s) is the number of likes given by k to s (in this quiz)
- Likes(k) is the total number of likes given by student k (in this quiz)

The grade is then assigned based on the quartile in which the student's score places them, compared to their peers:
- [0 : 25%] --> 1 point
- (25% : 50%] --> 3 points
- (50% : 75%] --> 5 points
- (75% : 100%] --> 10 points
The above are parameters that may be set differently for each quiz by the instructor.



# Computing Total Grade


The total grade is simply a weighted sum of the following: 
- Initial Correctness Grade: 1 point per question correctly answered by the student during step 1 of the quiz 
- Revised Correctness Grade: 1 point per question correctly answered by the student during step 2 of the quiz
- Participation Grade: see previous section
- Justifications Grade: see previous section
The weights are parameters that may be set differently for each quiz by the instructor.
