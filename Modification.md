This page describes how researchers can use and modify EMPTI. 

This section should describe what researchers can manipulate and change in order to study user behavior.
# Manipulations
## User Interface
* Font 
    * [style.css](https://github.com/austinmacmath/EMPTI/blob/master/public/stylesheets/style.css)
    * [minimal.css](https://github.com/austinmacmath/EMPTI/blob/master/public/stylesheets/minimal.css)
* Colors
    * [style.css](https://github.com/austinmacmath/EMPTI/blob/master/public/stylesheets/style.css)
    * [minimal.css](https://github.com/austinmacmath/EMPTI/blob/master/public/stylesheets/minimal.css)
* [Images](https://github.com/austinmacmath/EMPTI/tree/master/public/images)
* Page Layout
    * [email_0.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/email_0.jade)
    * [email_1.jade](https://github.com/austinmacmath/EMPTI/blob/master/views/email_1.jade)
## Text Prompts
* [synergy_dump.sql](https://github.com/austinmacmath/EMPTI/blob/master/db/synergy_dump.sql#L465-L476)
## Predictive Text Algorithm
* GPT-3 Model Parameters
    * [index.js](https://github.com/austinmacmath/EMPTI/blob/master/routes/index.js#L1367-L1377)
* Word Spelling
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
* Change questions to measure different things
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


