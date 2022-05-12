Our goal is twofold; 
- Provide each student with a fair opportunity for his or her justifications to be seen, and therefore potentially liked, by their peers.
- Provide each student with a portion of justifications that have potential to be of higher-than-average quality.

To this end, we fix the maximum number of justifications that will be shown during step2 to each student for each of the available alternatives: max_justifications. 

Out of these, max_fair of these justifications will be selected accordingly to our first goal. The remainder will be selected according to our second goal. For this second selection policy, multiple possibilities have been considered.
We detail below the algorithms used for each selection.




# Goal 1 - Fair Dispatching

TODO - provide algorithm 




# Goal 2 - Quality Dispatching - Random

This policy does not help us achieve our second goal but represents a baseline approach whereby the selection process is random. 
We expect any meaningful selection, based on the quality of the justifications, to be superior to this one. 

TODO - provide algorithm




# Goal 2 - Quality Dispatching - author skill + K-Tournament

Just an example of one of the policies that should allow us to reach goal 2. 
Author's skill is defined as the initial scores obtained on the various questions of this quiz by the author of a justification.
The justification gets a score proportional to the skills demonstrated by its author in selecting the correct answer when working alone.

TODO - finish this one up, add more policies if more are considered.