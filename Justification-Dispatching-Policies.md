Our goal is twofold; 
- Provide each student with a fair opportunity for his or her justifications to be seen, and therefore potentially liked, by their peers.
- Provide each student with a portion of justifications that have potential to be of higher-than-average quality.

To this end, we fix the maximum number of justifications that will be shown during step2 to each student for each of the available alternatives: max_justifications. 

Out of these, max_fair of these justifications will be selected accordingly to our first goal. The remainder will be selected according to our second goal. For this second selection policy, multiple possibilities have been considered.
We detail below the algorithms used for each selection.

# Justification grouping

On step #2, when student fetches the quiz, we show for each question and each option of MCQ a set of justifications given by other students. It means, that justifications are implicitly grouped by (question_id, option_id) and these sets are disjoint (let m be number of such groups). One such group represents a set of justification, candidates to be selected and showed to the current student. Let the size of such group be n_i, i in [0, m). In current implementation, number of justifications that should be selected for question and option is given as configuration parameter in database (Quiz table). Let this size be k. Justification policy defines a selection of k justifications from n_i possible for each i in [0, m). 

Further we refer to each position [0, k) as to **slot** which justification should be selected.

# Combinators

Justification policy is built with combined policy builders. These builders return selection functions of signature justifications → slot_id → num_slots → justification. Here some of builders and policies:

1. Terminals
* j_random policy - selects one random from given justifications 
* TODO: add here smart and useful terminal 
2. Slot-based builders
* j_slot_group_till - splits slots onto two groups, one till given edge_id_excluded and other after it. For each group then given sub-builders are applied
3. Seen-based builders
* j_not_seen - splits justifications onto two groups - one which were not seen given number of times and other which were. Then it applies sub-builders
* j_least_seen - pick least seen justifications and apply sub-builder on these candidates
4. Fitness-based builders
* j_e_greedy - e% number of times picks best justification based on given fitness
* j_softmax - selects justification based on softmax probability 
* j_fitness_proportional - no parameter
* j_tournament - picks k justifications at random and then best from them. 

When builder selects the justification for some slot i from [0, k), the justification is picked from set without replacement. It means that same justification could not be picked twice for same (student_id, quiz_id, question_id, option_id 

# Goal 1 - Fair Dispatching

To achieve first goal we use j_slot_group_till builder to allocate first l slots from k to be populated with j_least_seen.
Number l is another configuration parameter that we should preserve.

# Goal 2 - Quality Dispatching - Random

This policy does not help us achieve our second goal but represents a baseline approach whereby the selection process is random. 
We expect any meaningful selection, based on the quality of the justifications, to be superior to this one. 

This policy is achieved when j_slot_group_till picks j_random for slots [l+1, k)


# Goal 2 - Quality Dispatching - author skill + K-Tournament

Just an example of one of the policies that should allow us to reach goal 2. 
Author's skill is defined as the initial scores obtained on the various questions of this quiz by the author of a justification.
The justification gets a score proportional to the skills demonstrated by its author in selecting the correct answer when working alone.

The policy is achieved with j_tournament for slots [l+1, k) in j_slot_group_till. Tournament size parameter is another one that should be put into configuration and considered carefully. If size is big, close to n_i, it leads to elitism for this group. It makes sense to specify size as % from n_i. 

Here test run for tournament of 7 (fixed) and l=1, k=3
![](https://user-images.githubusercontent.com/8459523/168329586-827d579c-c4a5-41e1-8d95-8dbb002886ac.png)
This is bar-chart, where each justification is presented with bar. Justifications are sorted by quality value (x-axis).
X-axis represents fitness of justification used in tournament. Y axis represents number of times justification was picked. _Currently fitness of justification is defined as author score on step1_. Better student performs, more reliable their justification. **Likes** should be considered in later stages to make distribution dynamic and more fair. It makes sense that well performed student does not always provide good explanation. Likes define quality of explanation in justification and should be considered later. 

Here test run for tournament of 7 (fixed) and l=2, k=3
![](https://user-images.githubusercontent.com/8459523/168329613-adb04f66-4606-47c0-80e3-1a8651dfaf33.png)

Additional details on implementation and testing results is in [issue #53](https://github.com/cereal-lab/EvoPIE/issues/53)