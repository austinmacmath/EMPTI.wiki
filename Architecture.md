This page describes the architecture of EMPTI. 

This section is meant to describe the technical details of how EMPTI is designed. It should help researchers understand how the system works and how to modify it.

EMPTI is a web application built with the [Express](https://expressjs.com/) framework. [Jade](https://jade-lang.com/) is used as the template engine and [PostgreSQL](https://www.postgresql.org/) is used for data storage. Participants access and interact with EMPTI through the client side. They cannot access their own data from the front end. The server is responsible for storing participant behavior data from the front end to the database. Researchers query data directly from the database.

![Architecture Diagram](https://github.com/austinmacmath/EMPTI/blob/master/empti_architecture.png)

# Frontend
The frontend consists of Jade template files, their corresponding JavaScript files, and their corresponding stylesheets. 

The code and for [Predictionary](https://github.com/asterics/predictionary), the word prediction library used in EMPTI, lives in the frontend as well and can be found in [email.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/email.js), [jquery-3.4.1.min.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/jquery-3.4.1.min.js), and [lz-string.min.js](https://github.com/austinmacmath/EMPTI/blob/master/public/javascripts/lz-string.min.js). This code lives in the frontend rather than the backend to avoid client requests to the server every time a word needs to be processed by Predictionary. 

## Directories
* [views](https://github.com/austinmacmath/EMPTI/tree/master/views): Contains all `.jade` files used to render HTML.
* [public/javascripts](https://github.com/austinmacmath/EMPTI/tree/master/public/javascripts): Contains client-side `.js` files. Each JavaScript file corresponds to a `.jade` file of the same name.
* [public/stylesheets](https://github.com/austinmacmath/EMPTI/tree/master/public/stylesheets): Contains all `.css` files. Each CSS file corresponds to multiple `.jade` files of similar name.
* [public/images](https://github.com/austinmacmath/EMPTI/tree/master/public/images): Contains any images used in EMPTI.
* [public/dictionaries](https://github.com/austinmacmath/EMPTI/tree/master/public/dictionaries): Contains text corpora used to train Predictionary.

# Backend
The backend consists of router code located in the server and a database. 
## Directories
* [routes/index.js](https://github.com/austinmacmath/EMPTI/blob/master/routes/index.js): Routes for GET and POST requests for EMPTI.
## Database
Each database table corresponds with a view of the same or similar name for easy data organization and access.
* [synergy_dump.sql](https://github.com/austinmacmath/EMPTI/blob/master/synergy_dump.sql): SQL for database table creation and default email prompt insertion.
### Tables
* dprime: user reactions to predictive text suggestions
* email_prompts: text based experimental stimulation directed towards the user
* manipulation_check_1: user responses to the first manipulation check
* manipulation_check_2: user responses to the second manipulation check
* participants: users of EMPTI
* questionnaire_1: user responses to the first writing habits questionnaire
* questionnaire_2: user responses to the second writing habits questionnaire
* questionnaire_3: user responses to the third writing habits questionnaire
* questionnaire_4: user responses to the fourth writing habits questionnaire
* questionnaire_5: user responses to the fifth writing habits questionnaire
* questionnaire_6: user responses to the sixth writing habits questionnaire
* responses: user responses to text based experimental stimulation
* survey_1: user responses to the first set of survey questions for the Smart Predictor algorithm and the CS Predictor algorithm
* survey_2: user responses to the second set of survey questions for the Smart Predictor algorithm and the CS Predictor algorithm
* survey_3: user responses to the third set of survey questions for the Smart Predictor algorithm and the CS Predictor algorithm
* survey_4: user responses to the fourth set of survey questions for the Smart Predictor algorithm and the CS Predictor algorithm
* survey_5: user responses to the fifth set of survey questions for the Smart Predictor algorithm and the CS Predictor algorithm
* survey_6: user responses to the sixth set of survey questions for the Smart Predictor algorithm and the CS Predictor algorithm
* survey_gen_1: user responses to the first set of general survey questions
* survey_gen_2: user responses to the second set of general survey questions
* survey_gen_3: user responses to the third set of general survey questions
* survey_gen_4: user responses to the fourth set of general survey questions
* survey_gen_5: user responses to the fifth set of general survey questions
* survey_gen_6: user responses to the sixth set of general survey questions
* survey_gen_7: user responses to the seventh set of general survey questions