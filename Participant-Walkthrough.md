This page illustrates how a participant should progress through the program. 
### Consent Page
The participant first encounters a consent page and a series of introductory paragraphs explaining the context of the program (not pictured). 

### Writing Habit Questionnaire
Then, the participants begin interacting with EMPTI by completing a series of writing habit questionnaires, the first of which is shown below. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/questionnaire_1.png" width="950px" height="703px" alt="questionnaire_1">

### Loading
After completing the writing habit questionnaires, a loading page is rendered, which informs the participant that Smart Predictor is using the responses from the previous questionnaires to compute a personalized writing suggestion model. Note: the model is not actually being trained at this stage. The page simply makes the participant wait for 10 seconds. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/loading.png" width="950px" height="703px" alt="loading">

### Tutorial 1
After loading, the participant will encounter the tutorial for one of two conditions: Smart Predictor or CS Predictor. In this example, the tutorial for CS Predictor is presented. The tutorial simply describes the context of the current condition and provides the participant with a sandbox to explore the mechanics of EMPTI. Functionally, the tutorial page is identical to the live data collection page; however, the tutorial page doesn't collect and store any data. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/tutorial_0.png" width="950px" height="1087px" alt="tutorial_0">

### Manipulation Check 1
After completing the tutorial, the participant progresses past a brief transition page to arrive at a manipulation check. This check verifies that the participant understands which condition they are completing in the next session. For this manipulation check, if the participant submits an incorrect answer (in this case the correct answer is CS Predictor), EMPTI will send the participant back to the previous page and have them try again. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/manipulation_check_1.png" width="950px" height="702px" alt="manipulation_check_1">

### Email Set 1
On a successful submission of the previous manipulation check, the participant advances to a series of four live email pages, where EMPTI tracks and stores user behavior data. Since the participant was presented with the tutorial for CS Predictor, the participant will progress through four CS Predictor email pages, each with different text prompts. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/email_0.png" width="950px" height="1058px" alt="email_0">

### Survey Set 1
After completing the first set of four email responses, EMPTI prompts the user to answer a series of survey questions about the particular condition which was completed. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/survey_1.png" width="950px" height="702px" alt="survey_1">

### Break
At this point, the participant has completed all responses under the first condition (CS Predictor). EMPTI allows the participant a 60 second break before progressing to the second condition (Smart Predictor). If no action is taken before the timer runs out, the window will automatically continue to the next page. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/break.png" width="950px" height="702px" alt="break">

### Tutorial 2
This tutorial introduces the second condition of EMPTI (in this case, Smart Predictor). It is identical to [Tutorial 1](#tutorial-1) except for stylistic elements. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/tutorial_1.png" width="950px" height="1213px" alt="tutorial_1">

### Email Set 2
After the second tutorial and a brief transition, the participant continues to a series of four email prompts, identical to [Email Set 1](#Email-Set-1) except for stylistic elements. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/email_1.png" width="950px" height="1142px" alt="email_1">

### Manipulation Check 2
After completing the second set of four emails, a second manipulation check verifies that the participant understands which condition was completed in the previous session. Unlike [Manipulation Check 1](#Manipulation-Check-1), this check occurs after completion of the second email set, not before it. Additionally, the participant is not sent back to the previous page if they answer incorrectly. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/manipulation_check_2.png" width="950px" height="702px" alt="manipulation_check_2">

### Survey Set 2
After completing the second set of four email responses, EMPTI prompts the user to answer a series of survey questions about the particular condition which was completed. The questions are identical to [Survey Set 1](#Survey-Set-1) except for the condition in question. 

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/survey_2.png" width="950px" height="702px" alt="survey_2">

### Survey Set 3
After completing Survey Set 2, the participant has completed all responses under the second condition. Survey Set 3 poses questions surrounding general knowledge of algorithms, participant behavior, and demographics information.

<img src="https://github.com/austinmacmath/EMPTI/blob/master/empti_screenshots/survey_3.png" width="950px" height="1456px" alt="survey_3">

### Mechanical Turk
Once the third survey set is complete, the participant is presented with instructions on how to record completion in Mechanical Turk. At this point, the participant is finished with the experiment. 