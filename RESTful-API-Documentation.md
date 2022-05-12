Disclaimer: we do not have a full REST API available in the sense that it would be difficult to write a single page application that would interact with our server via such an API. 
While some key methods are still missing, we have already a solid foundation that enabled us to make the current flask-based application more asynchronous.

| Model | route | method | notes|
|-------|-------|--------|------|		
|question | /questions | GET | get list of all available questions, with all their distractors |
|         |            | POST | submit new question |
|         | /questions/x | GET | get question with all its distractors|
|         |              | PUT | update existing question, does NOT include updating its distractors |
|         |              | DEL | when this happens, we need to delete also all its related distractors. May be safer to simply mark the question as deleted instead + date of deletion + who deleted it; that or we may just garbage collect once in a while to delete all distractors without questions. |
| distractor | /questions/x/distractors | GET | read all distractors for a given question |
|            |                          | POST | submit new distractor for question; ensure that the distractor is unique for that question |
|            | /distractors/x           | GET  | Get the distractor. For these routes, distractors are identified by their ID primary keys values; it's up to the originator of the request to sort out what it is. |
|            |                          | PUT  | Modify the answer for this distractor |
|            |                          | DEL  | delete the distractor |
| quiz_question | /quizquestions | POST | create a new QuizQuestion by submitting a ref to question + 5 distractors; |
|               |                | GET  | returns list of all QuizQuestions; not sure we needed this one beyond for debugging purposes |
|               | /quizquestions/x | GET | Get a question, with pre-selected distractors, that needs to be answered by students|
|               |                  | PUT | modify the question or the distractors assigned to this QuizQuestion |
|               |                  | DEL | delete the whole QuizQuestion |
| quiz          | /quizzes         | POST | compose a new quiz by adding a title / course / author / dates assigned / variable-size set of QuizQuestions selected from available pool |
|               | /quizzes/x       | GET | get quiz; e.g., when instructors are trying to edit it |
|               |                  | PUT | modify the quiz |
|               |                  | DEL | delete the whole quiz |
|               | /quizzes/x/take  | GET | Depending on quiz status, allows to get QuizQuestions with (STEP2) or without (STEP1) Justifications |
|               |                  | POST | Depending on quiz status, allows to submit answer + justification (STEP1) or answer (STEP2) |
|               | /quizzes/x/responses | GET | get all responses, for both step #1 and step #2 (whatever is available right now), as well as from all students, for that particular quiz |
|               | /quizzes/x/status | GET | get the status of a quiz; HIDDEN, STEP1, or STEP2 |
|               |                   | PUT | set the status of a quiz |

