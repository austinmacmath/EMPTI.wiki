This section should describe the components of EMPTI researchers can manipulate and change in order to study user behavior.
# Manipulations
## User Interface
* Font: Researchers are able to modify font style, size, spacing, weight, etc.
    * [style.css](https://github.com/austinmacmath/EMPTI/blob/master/public/stylesheets/style.css)
    * [minimal.css](https://github.com/austinmacmath/EMPTI/blob/master/public/stylesheets/minimal.css)
* Colors & Element Style: Researchers are able to modify the colors of font and webpage elements.
    * [style.css](https://github.com/austinmacmath/EMPTI/blob/master/public/stylesheets/style.css)
    * [minimal.css](https://github.com/austinmacmath/EMPTI/blob/master/public/stylesheets/minimal.css)
* [Images](https://github.com/austinmacmath/EMPTI/tree/master/public/images)
* Page Layout: Researchers are able to change the layout of the page and reorganize webpage elements, as well as change the introductory instruction messages. 
    * [email_0.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/email_0.jade)
    * [email_1.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/email_1.jade)
## Text Prompts
Researchers are able to modify the text stimuli to which users respond.
* [synergy_dump.sql](https://github.com/austinmacmath/EMPTI/blob/master/db/synergy_dump.sql#L465-L476)
## Predictive Text Algorithm
* GPT-3 Model Parameters: Researchers are able to modify the GPT-3 model parameters to elicit different output from the language model. For more information on parameters, see OpenAI official documentation. _Note:_ GPT-3 is currently only being used in the testing page.
    * [index.js](https://github.com/austinmacmath/EMPTI/blob/master/routes/index.js#L1367-L1377)
* Word Spelling: Researchers are able to change the way words are misspelled as well as increase or decrease the amount of misspelled words.
    * Currently, all misspelled words are located in [email.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/email.js#L13-L527)
## Questionnaire
* Change questions to measure different things
* Questionnaire questions are located in the following:
    * [questionnaire_1.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/questionnaire_1.jade)
    * [questionnaire_2.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/questionnaire_2.jade)
    * [questionnaire_3.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/questionnaire_3.jade)
    * [questionnaire_4.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/questionnaire_4.jade)
    * [questionnaire_5.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/questionnaire_5.jade)
    * [questionnaire_6.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/questionnaire_6.jade)
## Survey
* Change questions to measure different things. Note: The actual survey questions are located in the corresponding `.js` files so they can be randomized within each page upon display. 
* Survey questions are located in the following:
    * [survey_1.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_1.jade), [survey_1.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_1.js)
    * [survey_2.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_2.jade), [survey_2.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_2.js)
    * [survey_3.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_3.jade), [survey_3.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_3.js)
    * [survey_4.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_4.jade), [survey_4.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_4.js)
    * [survey_5.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_5.jade), [survey_5.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_5.js)
    * [survey_6.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_6.jade), [survey_6.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_6.js)
    * [survey_gen_1.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_gen_1.jade), [survey_gen_1.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_gen_1.js)
    * [survey_gen_2.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_gen_2.jade), [survey_gen_2.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_gen_2.js)
    * [survey_gen_3.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_gen_3.jade), [survey_gen_3.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_gen_3.js)
    * [survey_gen_4.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_gen_4.jade), [survey_gen_4.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_gen_4.js)
    * [survey_gen_5.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_gen_5.jade), [survey_gen_5.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_gen_5.js)
    * [survey_gen_6.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_gen_6.jade), [survey_gen_6.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_gen_6.js)
    * [survey_gen_7.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/survey_gen_7.jade), [survey_gen_7.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/survey_gen_7.js)

# Metrics Collected
* User Behavior Code
* Predictive Text Suggestion
* Predictive Text Suggestion Time
* Text Stem Preceding User Behavior
* User Behavior Time
* Email Response
* Email Response Time
* Writing Habit Questionnaire Answer
* Writing Habit Questionnaire Answer Time
* Survey Question Answer
* Survey Question Answer Time
* Manipulation Check Answer
* Manipulation Check Answer Time


